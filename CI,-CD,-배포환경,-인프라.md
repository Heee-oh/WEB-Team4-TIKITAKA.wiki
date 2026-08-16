
## 1. 전체 구성

BidWin은 GitHub Actions에서 프론트엔드와 백엔드를 각각 검증하고, `main` 브랜치에 코드가 반영되면 빌드 결과물을 AWS 환경에 배포합니다.

- 프론트엔드는 React·Vite로 빌드한 정적 파일을 S3에 배포하고 CloudFront를 통해 제공합니다.
- 백엔드는 Java 21·Spring Boot로 만든 실행 가능한 JAR을 EC2에 배포합니다.
- 백엔드는 MySQL을 영속 저장소로, Redis를 세션과 캐시 저장소로 사용합니다.
- 상품·프로필 이미지는 애플리케이션 JAR과 분리하여 S3에 저장하고 CloudFront URL로 제공합니다.

```mermaid
flowchart TB
    User[사용자 브라우저]
    Repository[GitHub Repository]
    Actions[GitHub Actions]
    FrontArtifact[Frontend dist]
    BackArtifact[Backend app.jar]

    subgraph AWS[AWS]
        FrontCF[CloudFront<br/>정적 웹 제공]
        FrontS3[(Frontend S3)]
        ApiEndpoint[api.bidwin.site<br/>연결 계층은 저장소 밖]

        subgraph Compute[EC2]
            Jar[배포 경로의 app.jar]
            Spring[Spring Boot Backend<br/>Java 21]
            Jar -.->|프로세스 반영 방식 미확인| Spring
        end

        MySQL[(MySQL<br/>운영 배치 위치 미확인)]
        Redis[(Redis<br/>운영 배치 위치 미확인)]
        ImageS3[(Image S3)]
        ImageCF[CloudFront<br/>이미지 제공]
    end

    Repository --> Actions
    Actions --> FrontArtifact
    Actions --> BackArtifact
    FrontArtifact -->|OIDC · aws s3 sync| FrontS3
    BackArtifact -->|SSH · SCP| Jar

    User -->|정적 파일 요청| FrontCF
    FrontCF --> FrontS3
    User -->|REST · SSE| ApiEndpoint
    ApiEndpoint --> Spring
    Spring --> MySQL
    Spring --> Redis
    Spring -->|Presigned URL 발급| User
    User -->|이미지 직접 업로드| ImageS3
    User -->|이미지 조회| ImageCF
    ImageCF --> ImageS3
```

이 그림에서 **EC2 안의 Spring Boot 애플리케이션이 백엔드 서버**입니다. 배포 워크플로는 JAR을 EC2의 지정 경로로 복사하지만, 실행 중인 프로세스를 어떤 방식으로 재시작하거나 새 JAR로 전환하는지는 저장소에 포함되어 있지 않습니다.

메일 발송을 위한 별도의 자체 메일 서버는 운영하지 않습니다. 백엔드가 외부 Gmail SMTP에 연결하므로 메일 시스템은 위의 핵심 인프라 구성도에서 제외했습니다.

### 1.1 구성 요소

| 영역 | 구성 | 역할 |
| --- | --- | --- |
| 소스 관리·자동화 | GitHub, GitHub Actions | PR 검증, 빌드, 결과물 생성, 배포 |
| 프론트엔드 운영 | S3, CloudFront | SPA 정적 파일 저장과 제공 |
| 백엔드 운영 | EC2, Spring Boot 실행 JAR | REST API, SSE, 비즈니스 로직 실행 |
| 데이터 | MySQL | 회원·경매·입찰·거래·포인트 데이터 저장 |
| 세션·캐시 | Redis | 로그인 세션과 공개입찰 가격 캐시 |
| 이미지 | S3, CloudFront | 이미지 직접 업로드와 조회 URL 제공 |
| 메일 연동 | Gmail SMTP | 이메일 인증·비밀번호 재설정 메일 발송 |
| 로컬 관측성 | Prometheus, Grafana, Loki, Alloy | 메트릭과 컨테이너 로그 수집·조회 |

---

## 2. CI

CI는 `.github/workflows/build-test.yml`에서 프론트엔드와 백엔드 작업을 병렬로 실행합니다.

### 2.1 실행 조건

| 이벤트 | 실행 내용 |
| --- | --- |
| PR 생성·동기화·재오픈 | 프론트엔드와 백엔드 빌드·검증 |
| `main` 브랜치 push | 빌드·검증, 배포용 아티팩트 생성, CD 실행 |

같은 PR에서 새 커밋이 들어오면 진행 중인 이전 실행을 취소하고 최신 커밋만 검증합니다. 반면 `main` 실행은 같은 ref에서 동시에 진행되지 않도록 직렬화하며, 이미 진행 중인 실행은 취소하지 않습니다.

### 2.2 프론트엔드 검증

GitHub의 Ubuntu runner에 Node.js 22를 설치하고 다음 순서로 실행합니다.

1. `npm ci`로 lockfile 기준 의존성을 설치합니다.
2. `npm run lint`로 Oxlint 검사를 수행합니다.
3. `VITE_API_BASE_URL=https://api.bidwin.site`를 주입하고 `npm run build`를 실행합니다.
4. `npm test --if-present`로 등록된 단위 테스트를 실행합니다.

`npm run build`는 TypeScript 프로젝트 빌드와 Vite 프로덕션 빌드를 함께 수행합니다. `main` push에서만 생성된 `dist` 디렉터리를 `frontend` 아티팩트로 업로드합니다.

### 2.3 백엔드 검증

GitHub의 Ubuntu runner에 Temurin Java 21을 설치하고, MySQL 8.4와 Redis 7.4를 service container로 실행합니다. 이 컨테이너들은 CI 테스트용이며 운영 데이터베이스나 운영 Redis가 아닙니다.

검증은 다음 순서로 진행합니다.

1. 테스트 전용 저장소 Secret인 `BACKEND_TEST_ENV`를 실행 환경에 주입합니다.
2. `./gradlew clean build --no-daemon`으로 컴파일, 테스트, 패키징을 수행합니다.
3. JaCoCo 보고서를 만들고 전체 line coverage가 70% 이상인지 검증합니다.
4. PR에는 테스트 개수, 실패한 테스트, 클래스·메서드·라인·브랜치 커버리지를 코멘트로 남깁니다.
5. 빌드가 실패했다면 결과 코멘트를 작성한 뒤 백엔드 job도 실패 처리합니다.

`main` push에서 검증을 통과하면 실행 가능한 JAR을 `backend` 아티팩트로 업로드합니다. 백엔드 빌드 설정에서 파일명은 `app.jar`로 고정되어 있습니다.

### 2.4 PR 규칙 자동 검증

별도의 `pr-lint.yml` 워크플로가 다음 협업 규칙을 검사합니다.

- PR 제목은 `[Feat] 작업 요약`과 같은 형식을 사용합니다.
- 허용하는 타입은 `Feat`, `Bug`, `Fix`, `Refactor`, `Chore`, `Docs`, `Release`입니다.
- PR에는 라벨이 하나 이상 있어야 합니다.

`.github/labels.yml`이 `main`에 반영되면 `label-sync.yml`이 저장소 라벨을 동기화합니다. 이 작업은 저장소 운영 자동화이며 애플리케이션 배포 과정에는 포함되지 않습니다.

---

## 3. CD

CD는 `main` push에서 프론트엔드와 백엔드 CI가 모두 성공한 경우에만 실행됩니다.

### 3.1 배포 순서

1. CI에서 생성한 `backend`, `frontend` 아티팩트를 내려받습니다.
2. 필요한 GitHub Variables와 Secrets가 등록되어 있는지 검사합니다.
3. SSH로 EC2에 접속하여 백엔드 JAR을 `BACKEND_DEPLOY_PATH`로 복사합니다.
4. `BACKEND_HEALTH_URL`이 설정된 경우 백엔드 상태 확인을 수행합니다.
5. GitHub OIDC로 AWS IAM Role을 위임받습니다.
6. 프론트엔드 `dist`를 대상 S3 URI에 동기화합니다.

```mermaid
flowchart LR
    Main[main push]
    FrontCI[Frontend CI]
    BackCI[Backend CI]
    FrontArtifact[frontend artifact]
    BackArtifact[backend artifact]
    EC2[EC2 배포 경로]
    Health{Health URL 설정?}
    Check[백엔드 상태 확인]
    OIDC[GitHub OIDC<br/>AWS Role 위임]
    S3[Frontend S3]

    Main --> FrontCI
    Main --> BackCI
    FrontCI --> FrontArtifact
    BackCI --> BackArtifact
    BackArtifact -->|SCP| EC2
    EC2 --> Health
    Health -->|예| Check
    Health -->|아니오| OIDC
    Check --> OIDC
    FrontArtifact --> OIDC
    OIDC -->|aws s3 sync| S3
```

### 3.2 백엔드 배포

백엔드는 컨테이너 이미지가 아니라 **Spring Boot 실행 JAR** 형태로 배포합니다.

- GitHub Actions runner에서 임시 SSH 개인 키와 `known_hosts` 파일을 생성합니다.
- `StrictHostKeyChecking=yes`를 적용하여 등록된 EC2 호스트 키를 검증합니다.
- `scp`로 JAR을 `EC2_USER@EC2_HOST:BACKEND_DEPLOY_PATH`에 복사합니다.
- 상태 확인 URL이 있으면 실패 시 최대 12회, 5초 간격으로 재시도합니다.

현재 워크플로에는 EC2에서 Spring Boot 프로세스를 시작·재시작하는 명령이 없습니다. 따라서 JAR 복사 이후 실제 프로세스 반영 방식은 EC2 내부 설정과 함께 별도로 문서화해야 합니다.

### 3.3 프론트엔드 배포

프론트엔드는 CI가 만든 정적 파일을 다음 명령과 같은 방식으로 S3에 동기화합니다.

```bash
aws s3 sync frontend-artifact/ "$FRONTEND_S3_URI" --cache-control "no-cache"
```

- AWS 접근 권한은 장기 Access Key를 GitHub에 저장하는 방식이 아니라 GitHub OIDC와 IAM Role 위임으로 얻습니다.
- 현재는 모든 배포 파일에 `Cache-Control: no-cache`를 적용합니다.
- 워크플로에는 CloudFront invalidation 단계가 없습니다.
- SPA 경로 새로고침을 지원하려면 CloudFront에 403·404 응답을 `/index.html`의 200 응답으로 변환하는 설정이 필요합니다. 이 설정은 저장소가 아니라 CloudFront에서 관리됩니다.

### 3.4 현재 자동화 범위

| 항목 | 현재 상태 |
| --- | --- |
| PR 빌드·테스트 | 자동 |
| `main` 빌드·배포 | 자동 |
| 프론트엔드 S3 동기화 | 자동 |
| 백엔드 JAR EC2 전송 | 자동 |
| 백엔드 상태 확인 | URL이 설정된 경우 자동 |
| EC2 프로세스 재시작·교체 | 저장소에서 확인되지 않음 |
| CloudFront invalidation | 자동화되어 있지 않음 |
| 배포 버전 보관·자동 롤백 | 자동화되어 있지 않음 |
| Docker 이미지 빌드·레지스트리 배포 | 운영 CD에 사용하지 않음 |

---

## 4. 배포 환경

| 환경 | 실행 위치 | 주요 구성 | 목적 |
| --- | --- | --- | --- |
| 로컬 | 개발자 PC | Docker Compose, Spring Boot, MySQL, Redis, Prometheus, Loki, Alloy, Grafana | 기능 개발, 통합 확인, 부하 테스트 보조 |
| CI | GitHub-hosted Ubuntu runner | Node.js 22, Java 21, MySQL 8.4, Redis 7.4 | 빌드, 정적 검사, 테스트, 커버리지 검증 |
| 운영 | AWS | S3·CloudFront 프론트엔드, EC2의 Spring Boot JAR | 실제 서비스 제공 |

운영 환경에서 MySQL과 Redis가 어느 AWS 리소스 또는 네트워크에 배치되는지는 현재 저장소만으로 확인할 수 없습니다. 로컬 Docker Compose 구성을 운영 구성으로 해석하지 않습니다.

### 4.1 로컬 Docker 환경

`compose.local.yaml`은 팀원이 저장소를 받은 뒤 백엔드와 의존 서비스를 한 번에 실행하기 위한 **로컬 테스트 환경**입니다.

| 서비스 | 버전·구성 | 역할 |
| --- | --- | --- |
| `server` | Java 21 Spring Boot | API와 Actuator 제공 |
| `mysql` | MySQL 8.4.10 | 로컬 영속 데이터 저장 |
| `redis` | Redis 7.4 | 로컬 세션·캐시 저장 |
| `prometheus` | Prometheus 3.13.2 | 메트릭 수집·보관 |
| `loki` | Loki 3.7.4 | 컨테이너 로그 보관 |
| `alloy` | Grafana Alloy 1.18.0 | Docker 로그 수집·Loki 전달 |
| `grafana` | Grafana 13.1.0 | 메트릭·로그 조회 |

백엔드용 Dockerfile은 JDK 21 빌드 이미지와 JRE 21 실행 이미지를 분리하는 multi-stage build를 사용합니다. 최종 컨테이너는 root가 아닌 `spring` 사용자로 `app.jar`를 실행합니다. 이 Docker 구성은 로컬 Compose에서 사용되며 현재 운영 CD는 Docker 이미지를 배포하지 않습니다.

### 4.2 로컬 포트

외부 노출 포트의 기본 바인딩 주소는 `127.0.0.1`입니다.

| 대상 | 호스트 포트 | 컨테이너 포트 |
| --- | --- | --- |
| Spring API | `8080` | `8080` |
| Spring Actuator | `9292` | `9090` |
| Prometheus | `9090` | `9090` |
| Grafana | `3000` | `3000` |
| MySQL | `3307` | `3306` |
| Redis | `6379` | `6379` |

MySQL, Prometheus, Loki, Alloy, Grafana 데이터는 Docker volume에 보관합니다. 컨테이너 로그에는 `json-file` driver를 사용하고 파일당 10MB, 최대 3개로 순환시킵니다.

---

## 5. 상태 확인과 로컬 관측성

```mermaid
flowchart LR
    Spring[Spring Boot]
    Actuator["/actuator/prometheus"]
    Prometheus[Prometheus]
    Grafana[Grafana]
    Docker[Docker container logs]
    Alloy[Alloy]
    Loki[Loki]

    Spring --> Actuator
    Actuator -->|15초 간격 scrape| Prometheus
    Prometheus --> Grafana
    Docker --> Alloy
    Alloy --> Loki
    Loki --> Grafana
```

### 5.1 상태 확인

- 로컬 Spring 컨테이너는 `GET /api/v1/health` 응답의 `success: true` 여부로 상태를 확인합니다.
- MySQL과 Redis가 healthy 상태가 된 뒤 Spring 컨테이너를 시작합니다.
- Spring 컨테이너는 최대 1GiB 메모리를 사용하며 OOM이 발생하면 JVM을 종료하도록 설정합니다.
- 운영 배포에서는 `BACKEND_HEALTH_URL`이 등록된 경우에만 GitHub Actions가 상태를 확인합니다.

### 5.2 메트릭과 로그

- Prometheus는 15초마다 Spring의 `/actuator/prometheus`를 수집합니다.
- Prometheus 로컬 보관 한도는 기본 2일 또는 512MB입니다.
- Alloy는 `bidwin-local` Compose 프로젝트의 Docker 로그만 수집하여 Loki로 전달합니다.
- Loki는 로컬 filesystem에 로그를 저장하며 보관 기간은 168시간입니다.
- Grafana에는 Prometheus와 Loki datasource가 자동으로 등록됩니다.

이 관측성 구성은 로컬 Docker 환경에 한정됩니다. 운영 환경에 동일한 Prometheus·Loki·Grafana 구성이 배포되어 있는지는 저장소에서 확인되지 않습니다.

---

## 6. 설정과 자격 증명 관리

### 6.1 GitHub Actions 설정

| 구분 | 이름 | 용도 |
| --- | --- | --- |
| Secret | `BACKEND_TEST_ENV` | 백엔드 CI의 테스트 전용 환경 변수 |
| Secret | `EC2_SSH_PRIVATE_KEY` | EC2 JAR 전송용 SSH 개인 키 |
| Secret | `EC2_KNOWN_HOSTS` | 접속 대상 EC2 호스트 키 검증 |
| Variable | `AWS_REGION` | 배포 대상 AWS Region |
| Variable | `AWS_ROLE_ARN` | GitHub OIDC로 위임할 IAM Role |
| Variable | `FRONTEND_S3_URI` | 프론트엔드 정적 파일 배포 경로 |
| Variable | `EC2_HOST` | 백엔드 배포 대상 호스트 |
| Variable | `EC2_USER` | EC2 SSH 사용자 |
| Variable | `BACKEND_DEPLOY_PATH` | JAR을 복사할 EC2 경로 |
| Variable | `BACKEND_HEALTH_URL` | 선택적인 배포 후 상태 확인 URL |

CI에서 실행되는 PR 코드는 주입된 값을 사용할 수 있으므로 `BACKEND_TEST_ENV`에는 운영 자격 증명이 아닌 테스트 전용 값만 저장합니다.

### 6.2 백엔드 런타임 설정

Spring Boot 애플리케이션은 환경 변수로 다음 외부 연결 정보를 받습니다.

- MySQL URL, 사용자명, 비밀번호
- Redis 호스트, 포트, 비밀번호와 timeout
- S3 bucket, AWS Region, CloudFront domain
- Gmail SMTP 계정 정보
- 이메일 인증·비밀번호 재설정 링크
- 세션 cookie 보안 설정

CD 워크플로는 JAR만 EC2에 전송하며 이러한 런타임 값을 EC2에 주입하지 않습니다. 실제 운영 값과 Spring Boot 실행 명령은 서버 측에서 별도로 관리해야 합니다. 비밀 값은 문서나 저장소에 직접 기록하지 않습니다.

---

## 7. 저장소에서 확인되지 않는 운영 정보

다음 항목은 현재 `dev` 코드만으로 확정할 수 없으므로 운영 구성으로 단정하지 않습니다.

- VPC, public·private subnet, NAT, security group과 같은 네트워크 토폴로지
- DNS, TLS 인증서, reverse proxy, ALB 등 `api.bidwin.site`와 EC2 사이의 연결 구성
- EC2 instance type, OS, EBS 용량과 백업 정책
- EC2에서 Spring Boot 프로세스를 관리하고 새 JAR을 반영하는 방식
- 운영 MySQL·Redis의 호스팅 위치, 고가용성, 백업·복구 정책
- 프론트엔드 S3와 이미지 S3가 동일 bucket인지 여부
- CloudFront distribution, OAC, cache policy의 실제 콘솔 값
- 운영 메트릭·로그 수집과 알림 구성

현재 저장소에는 Terraform, CloudFormation, CDK와 같은 IaC 정의가 없습니다. 위 항목을 위키에 추가할 때는 AWS 콘솔의 실제 구성이나 별도 운영 문서를 확인해야 합니다.

---

## 8. 관련 파일

| 파일 | 역할 |
| --- | --- |
| `.github/workflows/build-test.yml` | 프론트엔드·백엔드 CI와 운영 CD |
| `.github/workflows/pr-lint.yml` | PR 제목과 라벨 규칙 검증 |
| `.github/workflows/label-sync.yml` | GitHub 라벨 동기화 |
| `bidwin-front/package.json` | 프론트엔드 빌드·검사·테스트 명령 |
| `bidwin-back/build.gradle` | 백엔드 빌드, JAR 이름, JaCoCo 기준 |
| `bidwin-back/Dockerfile` | 로컬 백엔드 컨테이너 이미지 구성 |
| `compose.local.yaml` | 로컬 애플리케이션·데이터·관측성 환경 |
| `deploy/prometheus/prometheus.yml` | Prometheus 수집 대상과 주기 |
| `deploy/loki/loki-config.yml` | Loki 저장·보관 설정 |
| `deploy/alloy/config.alloy` | Docker 로그 수집·전달 설정 |
| `deploy/grafana/provisioning` | Grafana datasource 자동 등록 |
