# Harbor로 Docker Hub 이미지 미러하기: 프록시 캐시와 복제 규칙

- 작성일: 2026-10-02
- 대상: Harbor v2.5.3, Jenkins CI(Docker 에이전트, BuildKit 이미지 빌드)
- 조사 방법: Harbor 공식 문서(release-2.5.0)와 Harbor 소스(v2.5.3~v2.14.0 릴리스 태그)를 직접 확인
- 표기: 레지스트리 주소는 `harbor.example.com`, 미러 프로젝트는 `base`, Docker Hub 엔드포인트는 `dockerhub`로 적는다.

## 1. 결론

- Harbor v2.5.3에서는 **복제 규칙(Pull-based, 예약 실행)**을 쓴다.
- 프록시 캐시는 Harbor를 **v2.9.0 이상**으로 올린 뒤에 검토한다.
- 이유: v2.5.3의 프록시 캐시는 Docker Hub가 429를 돌려주면 캐시에 이미지가 있어도 pull이 실패한다.
  복제 규칙은 빌드 경로에서 Docker Hub 접근을 아예 떼어 내므로 이 문제가 없다.

## 2. 배경

- CI 빌드가 Docker Hub 익명 pull 한도에 걸려 `429 Too Many Requests`로 실패했다.
  사무실 공인 IP 하나를 모든 빌드가 공유하므로 한도가 금방 찬다.
- BuildKit은 기반 이미지가 로컬에 있어도 빌드마다 Docker Hub에 매니페스트를 조회한다.
  Dockerfile 첫 줄의 `# syntax=docker/dockerfile:1.4` 프런트엔드도 마찬가지다. 그래서 로컬 캐시로는 피할 수 없다.
- 지금은 필요한 이미지를 수동으로 `base` 프로젝트에 복사해 두고 CI가 그 경로를 쓴다(8절).
  이 수동 작업을 Harbor 기능으로 자동화하는 방법이 이 문서의 주제다.

## 3. 두 방식 비교

### 3.1. 비교표

| 항목 | 복제 규칙 (Pull-based, 예약) | 프록시 캐시 프로젝트 |
| --- | --- | --- |
| 동작 | 정해진 시각에 Docker Hub에서 `base`로 복사 | pull할 때마다 Docker Hub에서 최신 여부를 확인하고 캐시 |
| 빌드 중 Docker Hub 접근 | 없음 | 태그로 pull할 때마다 HEAD 요청 |
| v2.5.3에서 Docker Hub가 429일 때 | 예약 실행만 실패, 빌드는 기존 사본으로 정상 | 빌드의 pull이 실패 |
| 이미지 경로 | `base/node:20-alpine` (지금 경로 그대로) | `dockerhub/library/node:20-alpine` |
| 새 이미지 추가 | 규칙을 추가하거나 필터를 수정 | 설정 없이 바로 사용 |
| 최신성 | 예약 주기만큼 늦음 | 거의 실시간 |
| 저장 공간 | 대상 태그를 모든 아키텍처로 상시 보관 | pull된 것만 보관, 기본 7일 보존 |
| 필요한 권한 | Harbor 시스템 관리자 | Harbor 시스템 관리자 |

### 3.2. v2.5.3 프록시 캐시가 429를 피하지 못하는 이유

프록시 캐시는 캐시된 이미지를 내주기 전에 Docker Hub에 HEAD 요청을 보내 최신인지 확인한다.
Harbor 문서는 HEAD 요청이 Docker Hub 한도에 집계되지 않는다고 설명한다.
하지만 같은 IP의 한도가 이미 차 있으면 HEAD 요청도 429를 받는다. 실제 CI 로그에서도 HEAD 요청이 429를 받았다.

v2.5.3은 이때 에러를 그대로 돌려준다(`src/controller/proxy/controller.go:155-157`).
문서의 "대상 레지스트리에 접속할 수 없으면 캐시로 응답한다"는 설명은 엔드포인트 상태 점검에서
레지스트리가 비정상(unhealthy)으로 표시된 경우에만 해당하고, 429 응답은 여기에 들어가지 않는다.

v2.9.0부터는 429이고 캐시에 사본이 있으면 캐시로 응답하는 분기(`IsRateLimitError(err) && a != nil`)가 들어갔다.
릴리스 태그별 소스로 확인했다(v2.8.0에는 없고 v2.9.0부터 있음).

## 4. 공통 준비: Docker Hub 엔드포인트 등록

두 방식 모두 Docker Hub 엔드포인트가 필요하다.
메뉴는 **Administration → Registries → NEW ENDPOINT**이다.

| 항목 | 값 |
| --- | --- |
| Provider | `Docker Hub` |
| Name | `dockerhub` |
| Endpoint URL | 자동 입력 |
| Access ID | Docker Hub 계정 이름 |
| Access Secret | 읽기 전용 Access Token (비밀번호 대신) |

입력 후 **TEST CONNECTION**으로 연결을 확인한다.

**인증을 넣는 이유.** 인증하면 사무실 IP의 익명 한도가 아니라 계정 한도가 적용된다.
현재 계정 한도 수치는 Docker 공식 정책을 확인해야 한다. 개인 계정보다 회사 공용 계정을 쓰는 것이 좋다.

## 5. 복제 규칙 (지금 권장)

### 5.1. 규칙 설계

메뉴는 **Administration → Replications → NEW REPLICATION RULE**이다.
규칙은 **소스 저장소마다 하나씩** 만든다.
태그 필터가 이름 필터에 걸린 모든 저장소에 함께 적용되기 때문이다.
여러 저장소를 한 규칙에 묶으면 `golang:20-alpine`처럼 의도하지 않은 조합이 우연히 존재할 때 함께 복제된다.

공식 이미지와 그 외 이미지는 경로 평탄화(Flattening) 설정이 다르다.

- 공식 이미지는 소스 경로가 `library/node`다. **Flattening 1 level**로 `library/`를 떼어 `base/node`로 만든다.
- 그 외 이미지(`docker/dockerfile` 등)는 **No Flattening**으로 `base/docker/dockerfile`처럼 경로를 그대로 둔다.
- 공식 이미지의 Name 필터에는 반드시 `library/`를 넣는다(Harbor 문서 명시).

### 5.2. 공통 설정

| 항목 | 값 |
| --- | --- |
| Replication mode | Pull-based |
| Source registry | `dockerhub` |
| Source resource filter: Resource | image |
| Destination namespace | `base` |
| Trigger Mode | Scheduled |
| Cron | `0 0 18 * * *` (매일 03:00 KST) |
| Bandwidth | `-1` (제한 없음) |
| Override | 체크 (갱신되는 태그를 덮어쓰기) |

### 5.3. 저장소별 규칙

| 규칙 이름 | Name 필터 | Tag 필터 | Flattening |
| --- | --- | --- | --- |
| `dockerhub-gradle` | `library/gradle` | `8.14.3-jdk21` | 1 level |
| `dockerhub-eclipse-temurin` | `library/eclipse-temurin` | `{21-jdk-alpine,21.0.5_11-jre-alpine-3.21}` | 1 level |
| `dockerhub-node` | `library/node` | `{20-alpine,20.20-alpine3.23}` | 1 level |
| `dockerhub-nginx` | `library/nginx` | `1.28-alpine` | 1 level |
| `dockerhub-golang` | `library/golang` | `1.26.2-alpine3.23` | 1 level |
| `dockerhub-dockerfile` | `docker/dockerfile` | `1.4` | No Flattening |
| `dockerhub-sftp` | `atmoz/sftp` | `alpine` | No Flattening |
| `dockerhub-ryuk` | `testcontainers/ryuk` | `{0.13.0,0.14.0}` | No Flattening |
| `dockerhub-keycloak` | `keycloak/keycloak` | `26.3` | No Flattening |

**필터 문법.** `{a,b}`는 쉼표로 나열한 값 중 하나와 일치한다는 뜻이다.
`*`(구분자 `/` 제외 임의 문자열), `**`(구분자 포함), `?`(한 글자)도 쓸 수 있다.

### 5.4. cron과 시간대

- Harbor의 cron은 **초를 포함한 6자리**(`초 분 시 일 월 요일`)다. 예: 매시 정각은 `0 0 * * * *`.
- UI 안내 문구에 따르면 cron은 **UTC 기준**이다. 그래서 `0 0 18 * * *`는 03:00 KST다.
- 규칙이 여러 개라 같은 시각에 몰리면 Docker Hub 요청이 한꺼번에 나간다.
  `0 0 18`, `0 5 18`, `0 10 18`처럼 몇 분씩 떨어뜨리면 한도 부담이 줄어든다.

### 5.5. 설정 후 검증

1. 규칙을 선택하고 **REPLICATE**로 한 번 수동 실행한다.
2. 실행 기록에서 모든 태스크가 성공인지 확인한다.
3. `base` 프로젝트에서 태그가 생겼는지 확인한다.
4. 다이제스트를 원본과 비교한다.

```sh
docker buildx imagetools inspect harbor.example.com/base/node:20-alpine
curl -s https://hub.docker.com/v2/repositories/library/node/tags/20-alpine | jq -r .digest
```

복제는 이미지 인덱스 전체(모든 아키텍처)를 복사한다.
그래서 수동으로 amd64·arm64만 담아 둔 태그가 전체 아키텍처 버전으로 덮어써진다.
동작에는 영향이 없고 저장 용량만 늘어난다. 덮어쓴 뒤에는 인덱스 다이제스트가 Docker Hub 원본과 같아진다.

### 5.6. 운영 고려사항

- **새 이미지는 규칙부터 추가한다.** CI에서 새 이미지를 쓰기 전에 복제 규칙을 만들고 한 번 수동 실행한다.
- **갱신되는 태그는 다음 예약 실행 때 바뀐다.** `20-alpine` 같은 태그는 그때부터 새 이미지가 된다.
  빌드 재현성이 중요하면 고정 태그나 다이제스트를 쓴다.
- **실행이 실패해도 빌드는 멈추지 않는다.** 기존 사본이 남아 있으므로 최신화만 늦어진다.
- **삭제는 복제되지 않는다.** Scheduled 모드는 Docker Hub에서 지워진 태그를 `base`에서 지우지 않는다.

## 6. 프록시 캐시 (v2.9.0 이상으로 올린 뒤)

### 6.1. 설정

1. 4절의 엔드포인트를 그대로 쓴다.
2. **Projects → NEW PROJECT**에서 프로젝트를 만든다.
   - 이름: `dockerhub`
   - Access Level: Public (CI가 인증 없이 pull하려면)
   - **Proxy Cache**를 켜고 엔드포인트 `dockerhub`를 선택
3. 이미지 경로를 프록시 프로젝트 기준으로 바꾼다.
   공식 이미지는 `library/`를 반드시 넣는다.

```sh
docker pull harbor.example.com/dockerhub/library/node:20-alpine
docker pull harbor.example.com/dockerhub/docker/dockerfile:1.4
```

### 6.2. 동작

| 상황 | 프록시 캐시의 응답 |
| --- | --- |
| 캐시에 없음 | Docker Hub에서 받아 응답하고 캐시 |
| 캐시에 있고 원본이 그대로 | 캐시로 응답 |
| 원본이 갱신됨 | 새 이미지를 받아 응답하고 캐시 |
| 엔드포인트가 비정상(unhealthy) | 캐시로 응답 |
| Docker Hub가 429 (v2.9.0 이상) | 캐시에 있으면 캐시로 응답 |
| Docker Hub가 429 (v2.8.x 이하) | 실패 |
| 원본에서 이미지가 삭제됨 | 응답하지 않음 |

### 6.3. 운영 고려사항

- **기본 보존 정책이 7일이다.** 프록시 캐시 프로젝트를 만들면 Harbor가 7일 보존 규칙을 자동으로 만든다.
  오래 쓰지 않은 이미지는 지워졌다가 다음 pull 때 Docker Hub에서 다시 받는다.
- **push할 수 없다.** 프록시 캐시 프로젝트는 pull 전용이다.
- **엔드포인트 계정이 볼 수 있는 이미지는 모두 pull할 수 있다.**
  Public으로 두면 사내 누구나 그 계정 권한으로 pull한다.
- **전환 시 이미지 경로를 모두 바꿔야 한다.** `base/node:20-alpine`을 `dockerhub/library/node:20-alpine`으로 바꾼다.

## 7. 확인할 때 빠지기 쉬운 함정

**Harbor pull 집계가 오르지 않는 경우.** Docker는 pull할 때 HEAD로 다이제스트를 먼저 확인하고,
같은 내용을 이미 갖고 있으면 매니페스트를 다시 받지 않고 태그만 붙인다. Harbor는 HEAD를 pull로 세지 않는다.
그래서 원본과 인덱스 다이제스트가 같은 미러는, 같은 이미지를 가진 호스트에서 써도
`pull_count`·`pull_time`이 그대로다.
집계가 안 올랐다고 "미러를 쓰지 않았다"고 단정하면 틀릴 수 있다.

**공식 이미지의 `library/`.** 복제 규칙의 Name 필터와 프록시 캐시 pull 경로 모두 `library/`가 필요하다.
빠뜨리면 필터가 아무것도 잡지 못하거나 pull이 404가 된다.

**대체 출처의 요청 한도.** 수동 미러에 쓴 AWS ECR Public도 짧은 간격으로 연속 요청하면 429를 준다.
이미지 사이에 간격을 두고, 실패하면 `mirror.gcr.io`로 다시 시도한다.

## 8. 현재 상태: 수동 미러 (복제 규칙 설정 전까지)

### 8.1. 미러 방법

사무실 IP에서는 Docker Hub가 429를 주므로, Docker 공식 이미지의 공개 미러에서 복사했다.

- 공식 이미지(`library/…`): `public.ecr.aws/docker/library`
- 그 외: `mirror.gcr.io`, keycloak은 원래 배포처인 `quay.io`

복사 전에 Docker Hub API의 다이제스트와 같은지 대조했다.
플랫폼은 Jenkins용 amd64와 개발 PC용 arm64만 남겼다.

```sh
docker buildx imagetools create -p linux/amd64 -p linux/arm64 \
  -t harbor.example.com/base/node:20-alpine \
  public.ecr.aws/docker/library/node:20-alpine
```

`docker pull`·`tag`·`push`를 거치면 로컬 아키텍처(arm64 Mac) 이미지 하나만 올라간다.
`imagetools create`는 레지스트리 사이에서 매니페스트를 직접 복사하므로 여러 아키텍처를 그대로 옮긴다.
플랫폼별 매니페스트 다이제스트는 원본과 같게 유지된다.

### 8.2. 미러한 이미지

| 미러 이미지 | 용도 |
| --- | --- |
| `base/gradle:8.14.3-jdk21` | Gradle CI 에이전트 |
| `base/eclipse-temurin:21-jdk-alpine` | Java 빌드 이미지 |
| `base/eclipse-temurin:21.0.5_11-jre-alpine-3.21` | Java 런타임 이미지 |
| `base/node:20-alpine` | Node CI 에이전트, 프런트엔드 빌드 |
| `base/node:20.20-alpine3.23` | 프런트엔드 빌드 이미지 |
| `base/nginx:1.28-alpine` | 프런트엔드 런타임 이미지 |
| `base/golang:1.26.2-alpine3.23` | Go 빌드 이미지 |
| `base/docker/dockerfile:1.4` | BuildKit 문법 프런트엔드 |
| `base/atmoz/sftp:alpine` | 테스트용 SFTP 서버 (원본도 amd64만) |
| `base/testcontainers/ryuk:0.13.0` | testcontainers-java 정리용 컨테이너 |
| `base/testcontainers/ryuk:0.14.0` | testcontainers-go 정리용 컨테이너 |
| `base/keycloak/keycloak:26.3` | 통합 테스트용 Keycloak |

### 8.3. CI에서 미러를 쓰는 방법

| 대상 | 방법 |
| --- | --- |
| Jenkins Docker 에이전트 | agent `image`를 `harbor.example.com/base/...`로 지정 |
| Dockerfile 기반 이미지 | Dockerfile의 이미지 `ARG`를 `--build-arg`로 덮어쓰기 |
| `# syntax=` 프런트엔드 | `--build-arg BUILDKIT_SYNTAX=<이미지>` (지시어보다 우선) |
| testcontainers | 환경변수 `TESTCONTAINERS_HUB_IMAGE_NAME_PREFIX` |

**`BUILDKIT_SYNTAX`.** BuildKit의 Dockerfile 프런트엔드는 이 build-arg를 `# syntax=` 지시어보다 먼저 확인한다.
그래서 Dockerfile을 고치지 않고 CI에서만 프런트엔드 이미지를 바꿀 수 있다.

**testcontainers 접두사.** 값은 `harbor.example.com/base/`처럼 **끝에 `/`를 붙인다.**
Java 구현(`PrefixingImageNameSubstitutor`)은 접두사와 저장소 이름을 문자열로 그냥 이어 붙인다.
그래서 `/`가 없으면 경로가 깨진다.
Go 구현은 `path.Join`이라 있어도 없어도 같다.
두 구현 모두 레지스트리가 없는(Docker Hub) 이미지에만 접두사를 붙이고, Ryuk 이미지에도 적용한다.

복제 규칙으로 전환해도 이미지 경로(`base/...`)가 같으므로 CI 설정은 바꿀 필요가 없다.

## 9. 확인이 필요한 것

- Harbor 시스템 관리자 권한을 누가 가지고 있는지
- 이미 만들어 둔 비공개 프록시 캐시 프로젝트가 있는지 (익명 조회로는 공개 프로젝트만 보인다)
- Docker Hub 계정별 pull 한도의 현재 수치
- 예약 복제가 실패했을 때 알아챌 방법(실행 기록 확인 주기, 알림)

## 10. 참고 자료

- Harbor v2.5 문서: [Create Replication Rules](https://goharbor.io/docs/2.5.0/administration/configuring-replication/create-replication-rules/)
- Harbor v2.5 문서: [Configure Proxy Cache](https://goharbor.io/docs/2.5.0/administration/configure-proxy-cache/)
- Harbor 소스: `src/controller/proxy/controller.go`의 `UseLocalManifest` (v2.5.3과 v2.9.0 비교)
- Harbor 소스: `src/portal/src/i18n/lang/en-us-lang.json`의 `CRON_TITLE` (cron 형식과 UTC 기준)
- BuildKit 소스: `frontend/dockerfile/builder/build.go`의 `BUILDKIT_SYNTAX` 처리
