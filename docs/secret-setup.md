# Kubernetes Secret 설정 가이드

## 개요

민감한 설정 정보(DB 비밀번호, 외부 API 키 등)를 Kubernetes Secret으로 관리하고,
VWorld 지도 API 키를 프론트엔드 번들에서 제거하여 nginx proxy_pass 방식으로 전환한 작업을 정리합니다.

`k8s-manifests/`는 이후 `mobility-infra` / `mobility-command` / `mobility-query` / `mobility-frontend` 4개의
Helm 차트로 분리되었습니다. 이 문서는 현재의 Helm 차트 구조를 기준으로 작성되었습니다.

---

## 변경 전 문제점

| 문제 | 설명 |
|------|------|
| Secret namespace 불일치 | `secret.yaml`이 `default` namespace였으나 모든 Pod는 별도 namespace(예: `miniproject`)에 배포 → Secret이 실제로 주입되지 않음 |
| MONGO_URI 평문 노출 | 인증 정보가 포함될 URI가 ConfigMap(평문)에 저장됨 |
| MongoDB 인증 비활성화 | `--auth` 없이 실행, Secret의 username/password가 StatefulSet에 주입되지 않음 |
| Redis 인증 비활성화 | `--requirepass` 없이 실행, 비밀번호 없이 누구나 접속 가능 |
| VWorld API 키 번들 포함 | Vite 빌드 시 `VITE_VWORLD_API_KEY`가 JS 번들에 포함되어 브라우저에 노출 |

---

## VWorld API 키 처리 방식

### 왜 nginx proxy_pass를 선택했는가

| 방식 | 설명 | 문제 |
|------|------|------|
| 프론트엔드 직접 호출 | 브라우저가 vworld API를 직접 호출 | API 키가 JS 번들 및 네트워크 탭에 노출 |
| query-api 프록시 | 브라우저 → query-api → vworld | 지도 타일 요청이 백엔드 Pod를 경유 → 레이턴시 누적, 백엔드 부하 |
| **nginx proxy_pass** (채택) | 브라우저 → frontend nginx → vworld | 백엔드 부하 없음, API 키 비노출 |

### 요청 흐름

```
브라우저 → GET /api/map/tiles/10/5/3
  → Ingress (/api/map/ → connected-car-frontend-svc 매칭)
  → frontend Pod (nginx)
  → location /api/map/ 매칭
  → rewrite → /req/wmts/1.0.0/{KEY}/Base/10/5/3.png
  → proxy_pass https://api.vworld.kr
```

브라우저 네트워크 탭에는 `/api/map/tiles/...`만 보이며 API 키는 노출되지 않습니다.

### envsubst 치환 동작

`nginx:alpine` 이미지는 `/etc/nginx/templates/` 디렉터리의 파일을 시작 시 자동으로 `envsubst` 처리합니다.
`Dockerfile`이 이미 `nginx.conf`를 해당 경로에 복사하고 있어 별도 CMD 수정 없이 동작합니다.

```
Secret (VWORLD_API_KEY)
  ↓ env 주입
frontend Pod 시작
  ↓ nginx entrypoint가 envsubst 실행
nginx.conf 내 ${VWORLD_API_KEY} → 실제 키로 치환
  ↓
nginx 프로세스 시작
```

---

## 현재 파일 구조

```
k8s-manifests/
├── mobility-infra/                       # DB, 메시지 브로커, Secret/ConfigMap
│   ├── values.yaml                       # secrets: 기본값(빈 문자열), mongo/redis/kafka 설정
│   └── templates/
│       ├── secret.yaml                   # mobility-secret (MONGO_URI·VWORLD_API_KEY 등)
│       ├── configmap.yaml                # mobility-config (비민감 설정)
│       ├── mongo.yaml                    # StatefulSet(--auth) + 만료 데이터 정리 CronJob
│       ├── redis.yaml                    # StatefulSet(--requirepass) + 정리 CronJob
│       └── kafka.yaml
├── mobility-command/
│   ├── values.yaml                       # secrets: 블록(체크섬 계산용) 포함
│   └── templates/command-deployment.yaml # command-api, command-consumer(MONGO_URI 주입)
├── mobility-query/
│   ├── values.yaml
│   └── templates/query-deployment.yaml   # query-api·query-consumer(REDIS_PASSWORD·MONGO_URI 주입)
└── mobility-frontend/
    ├── values.yaml
    └── templates/
        ├── frontend-deployment.yaml      # VWORLD_API_KEY Secret 주입
        └── ingress.yaml

frontend/
├── nginx.conf               # /api/map/ proxy_pass location 블록
└── src/components/
    └── VehicleMap.tsx       # 직접 API 호출 대신 프록시(/api/map/tiles/...) 경유
```

각 차트는 독립적으로 `helm upgrade --install` 되므로, `secrets:` 값은 4개 차트의 `values.yaml`
모두에 동일하게 정의되어 있습니다. 실제 Kubernetes `Secret` 객체는 `mobility-infra` 차트에서만
생성되며, 나머지 차트(`mobility-command`, `mobility-query`, `mobility-frontend`)는 이름(`mobility-secret`)으로
`secretKeyRef` 참조만 합니다 — 각 차트의 `secrets:` 값은 아래 체크섬 용도로만 쓰입니다.

---

## 상세 변경 내용

### 1. `k8s-manifests/mobility-infra/templates/secret.yaml`

Secret 값을 YAML에 하드코딩하지 않고, `values.yaml`(또는 Helm 배포 시 `-f`로 전달하는
별도 values 파일)의 `secrets:` 블록에서 주입받는 템플릿입니다. 예전 `secret:` 키(단수형) 값도
`coalesce`로 계속 지원하여 하위 호환을 유지합니다.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mobility-secret
  namespace: {{ .Release.Namespace }}
  labels:
    app: connected-car
type: Opaque
{{- $legacySecrets := default dict .Values.secret }}
{{- $newSecrets := default dict .Values.secrets }}
{{- $mongoRootUsername := coalesce (get $newSecrets "mongoRootUsername") (get $legacySecrets "mongoRootUsername") "" }}
{{- /* mongoRootPassword / mongoUri / redisPassword / vworldApiKey 도 동일한 방식 */ -}}
stringData:
  MONGO_INITDB_ROOT_USERNAME: {{ $mongoRootUsername | quote }}
  MONGO_INITDB_ROOT_PASSWORD: {{ $mongoRootPassword | quote }}
  MONGO_URI: {{ $mongoUri | quote }}
  REDIS_PASSWORD: {{ $redisPassword | quote }}
  VWORLD_API_KEY: {{ $vworldApiKey | quote }}
```

`values.yaml`에는 빈 문자열 기본값만 커밋되어 있습니다:

```yaml
secrets:
  mongoRootUsername: "admin"
  mongoRootPassword: ""
  mongoUri: ""
  redisPassword: ""
  vworldApiKey: ""
```

> **주의:** 실제 값이 채워진 values 파일(예: `secret-values.yaml`)은 git에 커밋하지 않습니다.
> CI(Jenkins)에서는 Jenkins Credentials(`mobility-secret-values`, secret file)로 관리하며,
> `helm upgrade --install ... -f ${SECRET_VALUES_FILE}` 형태로 배포 시점에만 주입합니다
> (`Jenkinsfile` 참고).

---

### 2. `k8s-manifests/mobility-infra/templates/configmap.yaml`

`MONGO_URI`처럼 비밀번호가 포함되는 값은 ConfigMap에 두지 않고, 인증 없이 접속 가능한
정보(Kafka 브로커 주소, Redis host/port, DB/컬렉션 이름 등)만 `mobility-config`에 둡니다.

```yaml
data:
  # --- Kafka ---
  KAFKA_BROKERS: "kafka-svc:9092"
  ...
  # --- MongoDB ---
  MONGO_DB: "car_db"
  MONGO_COLLECTION: "telemetry_history"
  # MONGO_URI는 Secret(mobility-secret)에서 주입

  # --- Redis ---
  REDIS_HOST: "redis-svc"
  REDIS_PORT: "6379"
  # REDIS_PASSWORD는 Secret(mobility-secret)에서 주입
```

---

### 3. `k8s-manifests/mobility-infra/templates/mongo.yaml`

**StatefulSet: 인증 활성화 및 Secret 주입**

```yaml
containers:
- name: mongo
  image: "{{ .Values.mongo.image }}"
  args: ["--auth", "--wiredTigerCacheSizeGB", "0.25"]
  env:
    - name: MONGO_INITDB_ROOT_USERNAME
      valueFrom:
        secretKeyRef:
          name: mobility-secret
          key: MONGO_INITDB_ROOT_USERNAME
    - name: MONGO_INITDB_ROOT_PASSWORD
      valueFrom:
        secretKeyRef:
          name: mobility-secret
          key: MONGO_INITDB_ROOT_PASSWORD
```

**만료 데이터 정리 CronJob: MONGO_URI Secret 주입**

```yaml
env:
  - name: MONGO_URI
    valueFrom:
      secretKeyRef:
        name: mobility-secret
        key: MONGO_URI
```

Pod template에는 `checksum/mobility-secret: {{ include "mobility-infra.mobilitySecretChecksum" . | quote }}`
annotation이 붙어 있어, Secret 값이 바뀌면 StatefulSet/CronJob이 자동으로 롤아웃됩니다
(`_helpers.tpl`의 `mobilitySecretChecksum`이 `.Values.secrets`를 sha256sum한 값).

> **주의:** `--auth` 추가 후 기존 PVC에 데이터가 있다면 root 계정이 자동 생성되지 않습니다.
> 신규 배포 시에는 기존 PVC를 삭제 후 재배포해야 합니다.

---

### 4. `k8s-manifests/mobility-infra/templates/redis.yaml`

`args`로는 환경변수를 참조할 수 없으므로 `command`로 `$REDIS_PASSWORD`를 `--requirepass`에 주입합니다.

```yaml
command:
  - "sh"
  - "-c"
  - "redis-server --requirepass \"$REDIS_PASSWORD\" --save '' --appendonly no --maxmemory 256mb --maxmemory-policy allkeys-lru"
env:
  - name: REDIS_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mobility-secret
        key: REDIS_PASSWORD
```

정리(cleanup) CronJob은 `REDISCLI_AUTH` 환경변수(redis-cli가 자동으로 비밀번호로 사용)로 인증합니다.

```yaml
env:
  - name: REDIS_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mobility-secret
        key: REDIS_PASSWORD
  - name: REDISCLI_AUTH
    valueFrom:
      secretKeyRef:
        name: mobility-secret
        key: REDIS_PASSWORD
```

이 리소스들도 동일하게 `checksum/mobility-secret` annotation으로 Secret 변경 시 자동 롤아웃됩니다.

---

### 5. `k8s-manifests/mobility-command/templates/command-deployment.yaml`

`connected-car-command-consumer`(MongoDB Consumer)에 `MONGO_URI`를 Secret에서 주입합니다.
`connected-car-command`(Ingest API)는 비밀 값이 필요 없어 `mobility-config` ConfigMap만 참조합니다.

```yaml
env:
  - name: KAFKA_GROUP_ID
    valueFrom:
      configMapKeyRef:
        name: mobility-config
        key: KAFKA_GROUP_ID_COMMAND
  - name: MONGO_URI
    valueFrom:
      secretKeyRef:
        name: mobility-secret
        key: MONGO_URI
```

---

### 6. `k8s-manifests/mobility-query/templates/query-deployment.yaml`

`connected-car-query`(Query API)와 `connected-car-query-consumer`(Redis Consumer) 모두
`REDIS_PASSWORD`를 Secret에서 주입하며, Query API는 `MONGO_URI`도 함께 주입받습니다
(장애 조회 등 MongoDB 조회 경로용).

```yaml
- name: REDIS_PASSWORD
  valueFrom:
    secretKeyRef:
      name: mobility-secret
      key: REDIS_PASSWORD
- name: MONGO_URI
  valueFrom:
    secretKeyRef:
      name: mobility-secret
      key: MONGO_URI
```

---

### 7. `k8s-manifests/mobility-frontend/templates/frontend-deployment.yaml`

`VWORLD_API_KEY`를 Secret에서 주입하여 nginx entrypoint의 envsubst 치환에 사용합니다.

```yaml
env:
  - name: VWORLD_API_KEY
    valueFrom:
      secretKeyRef:
        name: mobility-secret
        key: VWORLD_API_KEY
```

---

### 8. `frontend/nginx.conf`

`/api/map/` location 블록이 `/api/` 보다 먼저 선언되어 더 구체적인 경로가 우선 매칭됩니다.

```nginx
location /api/map/ {
    rewrite ^/api/map/tiles/(.*)$ /req/wmts/1.0.0/${VWORLD_API_KEY}/Base/$1.png break;
    proxy_pass https://api.vworld.kr;
    proxy_ssl_server_name on;
}

location /api/ {
    proxy_pass ${QUERY_API_URL}/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

---

### 9. `frontend/src/components/VehicleMap.tsx`

브라우저가 vworld를 직접 호출하지 않고, nginx 프록시 경로(`/api/map/tiles/{z}/{y}/{x}`)를 사용합니다.

```typescript
const TILE_URL = '/api/map/tiles/{z}/{y}/{x}'

url={TILE_URL}
```

---

## Secret 분류 기준

| 항목 | 분류 | 근거 |
|------|------|------|
| `MONGO_INITDB_ROOT_USERNAME/PASSWORD` | Secret | DB 인증 자격증명 |
| `MONGO_URI` | Secret | 비밀번호가 URI에 포함 |
| `REDIS_PASSWORD` | Secret | DB 인증 자격증명 |
| `VWORLD_API_KEY` | Secret | 외부 서비스 API 키 |
| Kafka 브로커 주소/토픽 | ConfigMap | 인증 없는 연결 정보 |
| Redis host/port | ConfigMap | 인증 정보 아님 |
| MongoDB DB명/컬렉션명 | ConfigMap | 민감 정보 아님 |

---

## 배포 순서

배포는 Helm 차트 단위로 이루어지며, `mobility-infra`(Secret/ConfigMap/DB)가 먼저 배포되어야
나머지 차트가 참조하는 `mobility-secret`/`mobility-config`가 존재합니다. `Jenkinsfile`의
배포 스테이지가 실제로 아래 순서를 그대로 실행합니다.

```bash
# 실제 값이 채워진 secret values 파일 경로 (git 미포함, CI에서는 Jenkins Credentials로 관리)
SECRET_VALUES_FILE=./secret-values.yaml

# 1. Infra (Secret, ConfigMap, MongoDB, Redis, Kafka) 먼저 배포
helm upgrade --install mobility-infra k8s-manifests/mobility-infra \
  -n miniproject --create-namespace \
  --wait --timeout 10m --atomic --cleanup-on-fail \
  -f ${SECRET_VALUES_FILE} \
  --set persistence.storageClass=<storage-class>

# 2. Command (Ingest API, MongoDB Consumer)
helm upgrade --install mobility-command k8s-manifests/mobility-command \
  -n miniproject --create-namespace \
  --wait --timeout 10m --atomic --cleanup-on-fail \
  -f ${SECRET_VALUES_FILE} \
  --set command.api.image=<registry>/telemetry-ingest-api:<tag> \
  --set command.consumer.image=<registry>/telemetry-mongo-consumer:<tag>

# 3. Query (Query API, Redis Consumer)
helm upgrade --install mobility-query k8s-manifests/mobility-query \
  -n miniproject --create-namespace \
  --wait --timeout 10m --atomic --cleanup-on-fail \
  -f ${SECRET_VALUES_FILE} \
  --set query.api.image=<registry>/mobility-query-api:<tag> \
  --set query.consumer.image=<registry>/mobility-query-consumer:<tag>

# 4. Frontend (React 대시보드 + Ingress)
helm upgrade --install mobility-frontend k8s-manifests/mobility-frontend \
  -n miniproject --create-namespace \
  --wait --timeout 10m --atomic --cleanup-on-fail \
  -f ${SECRET_VALUES_FILE} \
  --set frontend.image=<registry>/k8s-mini-frontend:<tag>
```

> MongoDB는 `--auth` 옵션 특성상 기존 PVC가 있으면 root 계정이 재생성되지 않습니다.
> 인증을 새로 활성화하는 경우 기존 PVC를 삭제한 뒤 `mobility-infra`를 재배포해야 합니다.
> Redis는 PVC를 유지한 채로도 `command` 변경만으로 비밀번호가 적용됩니다.
