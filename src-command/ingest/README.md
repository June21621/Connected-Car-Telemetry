# 📥 Telemetry Ingest API

차량 텔레메트리 데이터를 수신해 Kafka로 발행하는 **Command 서비스**입니다.
CQRS 패턴에서 **Write(Command) 경로**를 담당합니다.

## 데이터 흐름

```
외부 클라이언트 (Dummy Server / 실제 차량)
    │  POST /api/telemetry/batch
    ▼
Ingest API  ──Kafka Produce(aiokafka, gzip)──▶  car.telemetry.events
```

## 기술 스택

- Python 3.11, FastAPI 0.133
- aiokafka 0.12.0 (비동기 Kafka Producer), Pydantic v2

> `requirements.txt`에는 `prometheus-client`/`prometheus-fastapi-instrumentator`도 남아 있지만
> 현재 `ingest_server.py` 코드에서는 사용하지 않습니다(예전 동기 프로듀서 버전의 흔적).

## 디렉토리 구조

```
ingest/
 ┣ ingest_server.py       # FastAPI 앱 진입점 (실제 운영 서버, Docker CMD가 실행)
 ┣ was_ingest_server.py   # 실험적인 대안 버전 (Docker/CI 어디에서도 참조되지 않음)
 ┣ requirements.txt
 ┣ Dockerfile
 └ .dockerignore
```

## API 엔드포인트

| Method | Path | 설명 |
| :--- | :--- | :--- |
| `POST` | `/api/telemetry/batch` | 차량 텔레메트리 배치 수신 및 Kafka 발행 (메인 엔드포인트) |
| `POST` | `/api/telemetry` | 단건 수신 (하위 호환용, 내부적으로 batch 엔드포인트를 호출) |
| `GET` | `/health` | 헬스체크 (Kafka 연결 상태 포함) |
| `GET` | `/` | 서비스 정보 및 엔드포인트 목록 |

### POST /api/telemetry/batch 요청 예시

배치 엔드포인트는 `ConnectedCarData` 객체의 **리스트**를 받습니다 (단건도 리스트로 감싸서 전송).

```json
[
  {
    "vehicle": {
      "vehicle_id": "CAR-1001",
      "vin": "KICF9AA1001000001",
      "model": "Hyundai IONIQ 5",
      "driver": "김도윤",
      "timestamp": "2026-02-24T07:01:08Z"
    },
    "location": {
      "city": "서울 강남",
      "coordinates": { "latitude": 37.4979, "longitude": 127.0276 },
      "heading_deg": 82.0,
      "altitude_m": 32.5,
      "gps_accuracy_m": 4.1
    },
    "trip": {
      "state": "DRIVE",
      "duration_s": 617,
      "duration_hms": "00:10:17",
      "speed_kmh": 40.1,
      "odometer_km": 18670.78,
      "odometer_delta_km": 0.0208
    },
    "battery": {
      "soc_pct": 92.44,
      "health_pct": 99.2,
      "pack_voltage_v": 373.82,
      "pack_current_a": -0.04,
      "aux_12v_battery_v": 12.37,
      "is_charging": false
    },
    "temperatures_c": { "cabin": 25.2, "ambient": 16.7 },
    "dynamics": { "acceleration_mps2": 0.62, "brake_pct": 14.1 },
    "status": { "ignition_on": true, "gear": "D" },
    "diagnostics": { "abs_warning": false, "sensor_health": "good" },
    "events": ["교차로 대기 중"]
  }
]
```

응답:

```json
{
  "status": "success",
  "processed_count": 1,
  "vehicle_ids": ["CAR-1001"],
  "kafka_enabled": true
}
```

### Kafka 발행 메시지 구조

`_build_kafka_message()`가 원본 페이로드를 아래 형태로 가공해 발행합니다 (`raw`에 원본 전체 보존).

```json
{
  "vehicle_id": "CAR-1001",
  "timestamp": "2026-02-24T07:01:08Z",
  "received_at": "2026-02-24T07:01:09Z",
  "state": "DRIVE",
  "speed_kmh": 40.1,
  "soc_pct": 92.44,
  "location": { "latitude": 37.4979, "longitude": 127.0276 },
  "recent_event": "교차로 대기 중",
  "raw": { /* 원본 전체 페이로드 (vehicle/location/trip/battery/... 전체) */ }
}
```

## 환경변수

| 변수 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `KAFKA_BROKERS` | `localhost:9092` | Kafka 브로커 주소 (콤마 구분) |
| `KAFKA_TOPIC` | `car.telemetry.events` | 발행할 토픽명 |
| `KAFKA_CLIENT_ID` | `command-api-producer` | Kafka 프로듀서 클라이언트 ID |
| `KAFKA_ENABLED` | `false` | Kafka 발행 활성화 여부. 코드 기본값은 로컬 테스트용 `false`이며, K8s ConfigMap(`mobility-config`)에서 `true`로 오버라이드됨 |
| `ENABLE_SCHEMA_LOG` | `false` | 수신 페이로드 일부를 디버그 로그로 출력할지 여부 |

`KAFKA_ENABLED=false`일 때는 Kafka로 실제 전송하지 않고 로그만 남긴 뒤 성공 응답을 반환합니다(로컬 테스트 모드).
`KAFKA_ENABLED=true`인데 producer 초기화에 실패하면 `/api/telemetry/batch`가 `503`을 반환합니다.

## 로컬 실행

```bash
pip install -r requirements.txt
KAFKA_BROKERS=localhost:9092 KAFKA_ENABLED=true uvicorn ingest_server:app --host 0.0.0.0 --port 8000
```

## Docker 빌드

```bash
docker build -t telemetry-ingest-api:local .
docker run -e KAFKA_BROKERS=kafka:9092 -e KAFKA_ENABLED=true -p 8000:8000 telemetry-ingest-api:local
```

## K8s 리소스

| 리소스 | 값 |
| :--- | :--- |
| Deployment | `connected-car-command` |
| Service | `connected-car-command-svc` (ClusterIP, port 80 → 8000) |
| HPA | CPU 50% 기준, 2~10 replicas |
| Readiness Probe | `GET /health` |
