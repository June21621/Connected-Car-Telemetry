# 🔍 Mobility Query API

Redis(실시간 최신 상태)와 MongoDB(이력)를 조회해 제공하는 **Query 서비스**입니다.
CQRS 패턴에서 **Read(Query) 경로**를 담당하며, 쓰기 부하 없이 Redis/MongoDB를 읽기 전용으로 조회합니다.

## 데이터 흐름

```
Frontend / 외부 클라이언트
    │  GET/WS /api/vehicles/...
    ▼
Query API
    │  SCAN + ZSET(active_ids) → MGET (최신 스냅샷)
    │  XREVRANGE(vehicle:updates) → 증분 업데이트 / 히스토리
    │  MongoDB find (재생용, 선택적)
    ▼
Redis / MongoDB
```

## 기술 스택

- Python 3.12, FastAPI 0.133
- redis-py 7.2.0, pymongo, Pydantic v2

## 디렉토리 구조

```
api/
 ┣ query-api.py    # FastAPI 앱 진입점
 ┣ database.py     # Redis 클라이언트 정의
 ┣ requirements.txt
 ┣ Dockerfile
 └ .dockerignore
```

## Redis 키/스트림 구조

`query-consumer`가 Kafka에서 소비한 이벤트를 아래 3가지 형태로 Redis에 반영하고, Query API는 이를 조합해 응답을 만듭니다.

| 키 | 타입 | 설명 |
| :--- | :--- | :--- |
| `vehicle:{vehicle_id}:latest` | String (JSON) | 차량별 최신 스냅샷. TTL `REDIS_TTL_SEC`(기본 60s) |
| `vehicle:active_ids` | Sorted Set | `vehicle_id → 마지막 갱신 커서(ms)`. `REDIS_ACTIVE_WINDOW_MS`(기본 120s)보다 오래된 항목은 조회 시 자동 정리(prune)됨 |
| `vehicle:active_ids:lex` | Sorted Set (score 0) | `ZRANGEBYLEX` 접두어 검색용 (`/api/vehicles/search`) |
| `vehicle:updates` | Stream | 차량 업데이트 이벤트 로그(`XADD`, maxlen `VEHICLE_UPDATE_STREAM_MAXLEN`). 증분 조회(`since`)와 히스토리 조회의 기반 |

## API 엔드포인트

### 차량 목록 계열 (공통 쿼리 파라미터 지원)

| Method | Path | 설명 |
| :--- | :--- | :--- |
| `GET` | `/api/vehicles` | 전체 차량 최신 상태 (풀 스키마) |
| `GET` | `/api/vehicles/list` | 경량 스냅샷 목록 (`compact` + `summary` 고정) |
| `GET` | `/api/vehicles/compact` | 압축 스냅샷 목록 (`compact` 고정) |
| `GET` | `/api/vehicles/query` | `since` 유무에 따라 스냅샷/증분(delta)을 함께 처리하는 범용 엔드포인트 |
| `GET` | `/api/vehicles/watch` | `query`와 동일한 스냅샷/증분 로직, 기본 응답 모양만 다름(`compact=true, summary=false`) |
| `GET` | `/api/vehicles/delta` | `since` 필수. 이후 발생한 증분 업데이트만 반환 (응답에 `type` 필드 없음) |
| `GET` | `/api/vehicles/changes` | `delta`와 동일한 로직이며 응답에 `"type": "delta"` 필드가 추가로 붙음 |

**공통 쿼리 파라미터** (전부 선택, 미지정 시 필터 없음):

| 파라미터 | 설명 |
| :--- | :--- |
| `state`, `city` | 상태(DRIVE/IDLE/PARK/CHARGE)/도시명 완전일치 필터 |
| `vehicle_id` | 특정 차량 ID로 제한 (다른 파라미터와 달리 camelCase alias 없이 스네이크케이스 그대로 사용) |
| `includeVehicleId` | 다른 필터로 제외되더라도 이 차량만은 항상 결과에 포함 |
| `minSpeed`, `maxSpeed` | 속도(km/h) 범위 필터 |
| `minLat`, `maxLat`, `minLng`, `maxLng` | 지도 뷰포트(bounding box) 필터 |
| `since` (epoch ms) | `query`/`watch`에서 0보다 크면 스냅샷 대신 증분(delta) 응답으로 전환 |
| `compact` | `true`면 경량 스냅샷 형태(`_build_vehicle_snapshot`) 사용 |
| `summary` | `true`면 요약 형태(`_build_vehicle_summary`) 사용 (compact보다 우선) |
| `limit` | 결과 개수 상한. 기본 `VEHICLE_LIST_DEFAULT_LIMIT`(500), 최대 `VEHICLE_LIST_MAX_LIMIT`(5000) |

응답의 `vehicles`/`updates` 항목은 `compact`/`summary` 값에 따라 필드 구성이 다른 3가지 모양 중 하나입니다: **full**(전체 상세, 기본), **snapshot**(`compact=true`), **summary**(`summary=true`).

### 실시간 스트리밍

| Method | Path | 설명 |
| :--- | :--- | :--- |
| `GET` | `/api/vehicles/stream` | Server-Sent Events (`text/event-stream`). 최초 `snapshot` 이벤트 1회 → 이후 폴링 주기마다 `delta`(변경 있음) 또는 `heartbeat`(변경 없음) 이벤트 push |
| `WS` | `/api/vehicles/ws` | 동일한 스냅샷+증분 로직을 WebSocket으로 제공. 폴링 주기 1초 고정, 최초 연결 시 `subscribed` 이벤트 먼저 전송 |

`stream`/`ws` 모두 위의 공통 쿼리 파라미터(필터)를 그대로 지원하며, `compact`/`summary` 기본값은 둘 다 `true`입니다.

**`/api/vehicles/stream` 전용 파라미터:**

| 파라미터 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `heartbeat_ms` | `1000` | 폴링 주기(ms). 최소 500ms로 clamp됨 (`max(0.5, heartbeat_ms/1000)`초) |
| `max_updates` | `1000` | 한 번의 `delta` 이벤트에 담을 최신 업데이트 개수 상한 (초과분은 잘라냄) |

> `/api/vehicles/ws`(WebSocket)는 `heartbeat_ms`/`max_updates` 파라미터가 없습니다 — 폴링 주기가 1초로 고정되어 있고, `delta` 메시지에 업데이트 개수 캡도 없습니다(전체 전송).

연결이 끊기면(`request.is_disconnected()`) SSE 제너레이터가 루프를 종료합니다. Ingress에는 SSE/WebSocket이 프록시 버퍼링에 막히지 않도록 `proxy-buffering: "off"`, `proxy-read-timeout`/`proxy-send-timeout: "3600"` 등이 이미 설정되어 있습니다 (`mobility-frontend/templates/ingress.yaml`).

**메시지 `type` 필드 값** (SSE는 `data: {...}\n\n` 형식, WS는 JSON 텍스트 프레임):

| `type` | 발생 시점 | 비고 |
| :--- | :--- | :--- |
| `subscribed` | WS 연결 직후 1회 | SSE에는 없음 |
| `snapshot` | 연결 직후 1회 | 현재 필터 조건에 맞는 전체 스냅샷 |
| `delta` | 변경분이 있을 때마다 | `updates` 배열 포함 |
| `heartbeat` | 변경분이 없을 때마다 | 연결 유지용, `vehicles`/`updates` 없음 |
| `error` | 스냅샷/증분 조회 중 예외 발생 시 | `message` 필드에 에러 내용 포함, 연결은 유지됨 |

### 단건/이력/재생

| Method | Path | 설명 |
| :--- | :--- | :--- |
| `GET` | `/api/vehicles/ids` | 활성 차량 ID 목록 전체 |
| `GET` | `/api/vehicles/search` | `q`(접두어/부분일치) + `limit`로 차량 ID 검색 (자동완성용) |
| `GET` | `/api/vehicles/{vehicle_id}` | 특정 차량 최신 상태 (풀 스키마) |
| `GET` | `/api/vehicles/{vehicle_id}/history` | `vehicle:updates` 스트림에서 뽑은 해당 차량 이력 (최대 500건) |
| `GET` | `/api/vehicles/replay` | MongoDB 이력을 시간 버킷(`bucketMs`)으로 묶어 재생용 프레임 목록 반환. `MONGO_URI` 미설정 시 빈 결과 |
| `GET` | `/health` | 헬스체크 (Redis 연결 여부는 확인하지 않고 설정값만 반환) |

> **참고:** `k8s-manifests/mobility-frontend/templates/ingress.yaml`은 `/api/health`도 Query API로 라우팅하지만,
> 현재 `query-api.py`에는 `/api/health` 핸들러가 없고 `/health`만 존재합니다 (Ingress 경로 쪽이 실제 코드와 어긋나 있음).

### GET /api/vehicles 응답 예시 (full)

```json
{
  "count": 1,
  "vehicles": [
    {
      "vehicle_id": "CAR-1001",
      "timestamp": "2026-02-24T07:01:08Z",
      "received_at": "2026-02-24T07:01:08Z",
      "event_ts": 1771916468000,
      "state": "DRIVE",
      "speed_kmh": 40.1,
      "soc_pct": 92.44,
      "model": "Hyundai IONIQ 5",
      "driver": "김도윤",
      "location": {
        "latitude": 37.4979, "longitude": 127.0276, "city": "서울 강남",
        "heading_deg": 82.0, "altitude_m": 32.5, "gps_accuracy_m": 4.1
      },
      "recent_event": "교차로 대기 중",
      "raw": { /* Kafka 메시지 원본 */ }
    }
  ],
  "stream_last_id": 1771916468000
}
```

## 환경변수

| 변수 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `REDIS_HOST` | `localhost` | Redis 호스트 |
| `REDIS_PORT` | `6379` | Redis 포트 |
| `REDIS_DB` | `0` | Redis DB 번호 |
| `REDIS_PASSWORD` | — | Redis 비밀번호 (**Secret 주입**) |
| `REDIS_KEY_PATTERN` | `vehicle:*:latest` | 최신 스냅샷 키 SCAN 패턴 |
| `REDIS_ACTIVE_IDS_KEY` | `vehicle:active_ids` | 활성 차량 ID Sorted Set 키 |
| `REDIS_ACTIVE_IDS_LEX_KEY` | `vehicle:active_ids:lex` | 접두어 검색용 Sorted Set 키 |
| `REDIS_ACTIVE_WINDOW_MS` | `120000` | 이 시간(ms)보다 갱신이 없으면 비활성으로 간주해 제외 |
| `VEHICLE_UPDATE_STREAM` | `vehicle:updates` | 증분 업데이트 Redis Stream 키 |
| `VEHICLE_UPDATE_BATCH` | `500` | 증분 조회 시 한 번에 스캔할 Stream 엔트리 수 |
| `VEHICLE_LIST_DEFAULT_LIMIT` | `500` | 목록 조회 기본 `limit` |
| `VEHICLE_LIST_MAX_LIMIT` | `5000` | 목록 조회 최대 `limit` |
| `MONGO_URI` | — | `/api/vehicles/replay` 조회용 MongoDB URI (**Secret 주입**, 미설정 시 replay는 빈 결과) |
| `MONGO_DB` | `car_db` | 조회할 DB명 |
| `MONGO_COLLECTION` | `telemetry_history` | 조회할 컬렉션명 |
| `QUERY_API_PORT` | `8000` | 서버 리슨 포트 |
| `QUERY_API_HOST` | `0.0.0.0` | 서버 바인드 호스트 |

> `REDIS_PASSWORD`, `MONGO_URI`는 반드시 **Kubernetes Secret**(`mobility-secret`)으로 주입해야 합니다.

## 로컬 실행

```bash
pip install -r requirements.txt
REDIS_HOST=localhost REDIS_PASSWORD=yourpassword uvicorn query-api:app --host 0.0.0.0 --port 8000
```

## Docker 빌드

```bash
docker build -t mobility-query-api:local .
docker run \
  -e REDIS_HOST=redis \
  -e REDIS_PASSWORD=yourpassword \
  -p 8000:8000 \
  mobility-query-api:local
```

## K8s 리소스

| 리소스 | 값 |
| :--- | :--- |
| Deployment | `connected-car-query` |
| Service | `connected-car-query-svc` (ClusterIP, port 80 → 8000) |
| HPA | CPU 50% 기준, 2~10 replicas |
| Readiness Probe | `GET /health` |
| REDIS_PASSWORD / MONGO_URI | `mobility-secret` Secret에서 주입 |
