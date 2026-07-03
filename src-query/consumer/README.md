# ⚡ Mobility Query Consumer

Kafka 토픽에서 차량 텔레메트리 이벤트를 소비해 **Redis에 최신 상태를 캐싱**하는 Query 서비스입니다.  
CQRS 패턴에서 **Read Model 동기화(Projection)** 역할을 합니다.

## 데이터 흐름

```
Kafka (car.telemetry.events)
    │  poll (latest offset, 배치 최대 200건)
    ▼
Query Consumer
    │  SET vehicle:{id}:latest  (TTL 60s)
    ▼
Redis
    │  GET vehicle:*:latest
    ▼
Query API → Frontend
```

## 기술 스택

- Python 3.12
- kafka-python 2.3.0, redis-py 7.2.0

## 디렉토리 구조

```
consumer/
 ┣ query-consumer.py   # 소비자 메인 로직
 ┣ database.py         # Redis 클라이언트 모듈
 ┣ requirements.txt
 ┣ Dockerfile
 └ .dockerignore
```

## 동작 방식

1. Kafka 토픽 `car.telemetry.events` 구독 (**latest** offset — 최신 상태만 유지)
2. `poll()`로 최대 `KAFKA_BATCH_SIZE`건 배치 수집
3. `vehicle_id` 기준으로 `vehicle:{id}:latest` 키에 JSON 저장 (TTL 적용), `vehicle:active_ids`/`vehicle:active_ids:lex` Sorted Set 갱신
4. 같은 스냅샷을 `vehicle:updates` Redis Stream에 `XADD` — Query API의 증분(delta)/이력 조회가 이 스트림을 읽음
5. 성공한 메시지만 Kafka offset `commit()`
6. Kafka 연결 실패 시 `KAFKA_RETRY_SEC` 후 재시도 (무한 루프)
7. SIGTERM / SIGINT 수신 시 graceful shutdown

> **MongoDB Consumer와의 차이:** MongoDB Consumer는 `earliest` offset으로 이력 전체를 저장하고,  
> Query Consumer는 `latest` offset으로 최신 스냅샷만 유지합니다.

## 환경변수

| 변수 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `KAFKA_BOOTSTRAP` | `kafka-svc:9092` | Kafka 브로커 주소 (`KAFKA_BROKERS`가 아닌 `KAFKA_BOOTSTRAP`을 읽음에 주의) |
| `KAFKA_TOPIC` | `car.telemetry.events` | 구독 토픽 |
| `KAFKA_GROUP_ID` | `vehicle-projector` | 컨슈머 그룹 ID. K8s에서는 ConfigMap의 `KAFKA_GROUP_ID_QUERY`(`vehicle-query`)로 오버라이드됨 |
| `KAFKA_POLL_TIMEOUT_MS` | `1000` | poll 대기 시간 (ms) |
| `KAFKA_RETRY_SEC` | `3` | 연결 실패 시 재시도 간격 (초) |
| `KAFKA_BATCH_SIZE` | `200` | 한 번에 처리할 최대 메시지 수 |
| `REDIS_HOST` | `localhost` | Redis 호스트 |
| `REDIS_PORT` | `6379` | Redis 포트 |
| `REDIS_DB` | `0` | Redis DB 번호 |
| `REDIS_PASSWORD` | — | Redis 비밀번호 (**Secret 주입**) |
| `REDIS_TTL_SEC` | `60` | 최신 스냅샷 키(`vehicle:{id}:latest`) TTL (초) |
| `VEHICLE_UPDATE_STREAM` | `vehicle:updates` | 증분 업데이트를 적재할 Redis Stream 키 |
| `VEHICLE_UPDATE_STREAM_MAXLEN` | `5000` | Stream 최대 길이 (초과분은 `XADD ... maxlen`으로 트리밍) |
| `REDIS_ACTIVE_IDS_KEY` | `vehicle:active_ids` | 활성 차량 ID Sorted Set 키 |
| `REDIS_ACTIVE_IDS_LEX_KEY` | `vehicle:active_ids:lex` | 접두어 검색용 Sorted Set 키 |
| `METRICS_PORT` | `9102` | Prometheus 메트릭 노출 포트 (`start_http_server`) |

> `REDIS_PASSWORD`는 반드시 **Kubernetes Secret**(`mobility-secret`)으로 주입해야 합니다.

## 로컬 실행

```bash
pip install -r requirements.txt
KAFKA_BOOTSTRAP=localhost:9092 \
REDIS_HOST=localhost \
REDIS_PASSWORD=yourpassword \
python query-consumer.py
```

## Docker 빌드

```bash
docker build -t mobility-query-consumer:local .
docker run \
  -e KAFKA_BOOTSTRAP=kafka:9092 \
  -e REDIS_HOST=redis \
  -e REDIS_PASSWORD=yourpassword \
  mobility-query-consumer:local
```

## K8s 리소스

| 리소스 | 값 |
| :--- | :--- |
| Deployment | `connected-car-query-consumer` |
| replicas | 2 |
| Metrics | `:9102/metrics` (Prometheus) |
| REDIS_PASSWORD | `mobility-secret` Secret에서 주입 |
