
## 1. 데이터 모델 개요

BidWin은 회원, 경매, 입찰, 보증금과 거래 데이터를 MySQL에 저장합니다. 관계형 스키마는 `member`를 사용자 식별의 기준으로 삼고, `auction`을 중심으로 입찰·이미지·보증금·거래 데이터를 연결합니다.

- 스키마 변경은 Flyway 마이그레이션으로 관리합니다.
- Hibernate는 스키마를 생성하지 않고 시작 시 엔티티와 스키마의 일치 여부를 검증합니다.
- 물리 스키마는 총 14개 테이블로 구성됩니다.
- 기본 테이블은 InnoDB, `utf8mb4` 문자셋을 사용합니다.
- 가격, 포인트와 보증금은 원 단위 정수인 `BIGINT`로 저장합니다.
- 일반 생성·수정 시각은 `DATETIME(6)`으로 저장합니다.
- JPA 연관관계는 자식에서 부모를 참조하는 단방향 지연 로딩 구조입니다.
- 외래키와 JPA 연관관계에 삭제 전파 설정은 두지 않습니다.

Redis의 로그인 세션·입찰가 캐시와 S3의 실제 이미지 객체는 관계형 데이터베이스 밖에서 관리하므로 이 ERD에 포함하지 않습니다. Redis 데이터는 이 스키마에 저장하지 않으며, S3 이미지에는 파일 대신 객체 키만 저장합니다.

### 1.1 스키마 기준의 우선순위

| 우선순위 | 기준 | 역할 |
| --- | --- | --- |
| 1 | `db/migration/V1~V9` | 운영 데이터베이스에 적용되는 최종 물리 스키마 |
| 2 | JPA 엔티티 | 애플리케이션의 객체 모델과 연관관계 |
| 3 | ERD 이미지 | 테이블과 관계를 한눈에 확인하는 시각 자료 |

---

## 2. ERD

<img width="2809" height="700" alt="BIDWIN_ERD" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/8d7a5ade-acf5-4a19-bf37-85e4f8347cc4.png" />

---

## 3. 테이블 구성

### 3.1 회원과 인증

| 테이블 | 책임 | 주요 데이터 |
| --- | --- | --- |
| `member` | 회원 계정과 포인트의 기준 정보 | 이름, 연락처, 이메일, 닉네임, 암호화된 비밀번호, 프로필 객체 키, 회원 상태, 포인트, 인증 버전 |
| `email_verification_token` | 회원가입 이메일 인증 토큰 | 회원, 토큰 해시, 만료·사용·폐기 시각, 낙관적 잠금 버전 |
| `password_reset_token` | 비밀번호 재설정 토큰 | 회원, 토큰 해시, 만료·사용·폐기 시각, 낙관적 잠금 버전 |

#### `member`

`member`는 판매자와 구매자를 별도 테이블로 나누지 않습니다. 하나의 회원이 경매를 등록하고 다른 경매에 입찰하거나 구매할 수 있습니다.

| 컬럼 | 의미 |
| --- | --- |
| `total_point` | 현재 사용할 수 있는 포인트 |
| `locked_point` | 입찰 또는 구매를 위해 잠긴 포인트 |
| `status` | 회원의 인증·이용 상태 |
| `auth_version` | 비밀번호 변경 후 기존 세션을 구분하기 위한 버전 |
| `profile_object_key` | 프로필 이미지의 S3 객체 키 |

이메일과 닉네임에는 각각 고유 제약이 적용됩니다.

#### 인증 토큰

이메일로 전달하는 원문 토큰은 저장하지 않고 `token_hash`를 저장합니다. 두 토큰 테이블은 동일한 생명주기 정보를 갖습니다.

- `expires_at`: 유효기간
- `used_at`: 사용 완료 시각
- `revoked_at`: 폐기 시각
- `version`: 동시 갱신을 확인하는 JPA `@Version`

한 회원은 재발급 이력을 포함하여 여러 토큰 행을 가질 수 있습니다.

### 3.2 경매

| 테이블 | 책임 | 주요 데이터 |
| --- | --- | --- |
| `auction` | 모든 경매가 공유하는 정보와 상태 | 판매자, 유형, 상품 정보, 상태, 가격, 진행 시각, 거래 방식, 연락처, revision |
| `up_auction` | 상향 경매 전용 정보 | 즉시구매가 |
| `down_auction` | 하향 경매 전용 정보 | 최저가, 인하 금액, 인하 주기 |

#### 공통 경매 데이터

`auction`에는 유형과 관계없이 필요한 값을 저장합니다.

| 컬럼 | 의미 |
| --- | --- |
| `seller_id` | 경매를 등록한 회원 |
| `auction_type` | 상속 유형을 구분하는 `UP` 또는 `DOWN` 값 |
| `status` | 경매 진행 상태 |
| `start_price` | 경매 시작 가격 |
| `current_price` | 상향 경매의 공개 현재가를 저장하는 필드 |
| `bid_count` | 목록 조회에 사용하는 입찰 수 요약값 |
| `started_at`, `ended_at` | 경매 진행 구간 |
| `completed_at` | 낙찰·즉시구매·유찰로 종료된 시각 |
| `revision` | 화면에 공개되는 상태 변경 순서 |
| `trade_type`, `contact` | 거래 방식과 판매자 연락처 |

`current_price`는 스키마상 nullable이며 기존 데이터에 값이 없으면 도메인에서 시작가를 사용합니다. 하향 경매의 진행 중 현재가는 `start_price`, `minimum_price`, `drop_price`, `price_drop_interval`과 경과 시간으로 계산합니다.

#### 상향·하향 경매 상속

경매 유형은 JPA의 `JOINED` 상속으로 표현합니다.

```text
auction
├── up_auction
│   └── buy_now_price
└── down_auction
    ├── minimum_price
    ├── drop_price
    └── price_drop_interval
```

- `up_auction.auction_id`와 `down_auction.auction_id`는 각각 PK이면서 `auction.id`를 참조하는 FK입니다.
- `auction.auction_type`은 `VARCHAR(4)` discriminator입니다.
- 애플리케이션은 경매 유형과 일치하는 자식 테이블 하나를 생성합니다.
- `buy_now_price`는 즉시구매를 제공하지 않는 상향 경매에서 null일 수 있습니다.
- `price_drop_interval`은 분 단위이며 DB에서 `1`, `3`, `5`, `10`만 허용합니다.

### 3.3 입찰, 보증금과 거래

| 테이블 | 책임 | 주요 데이터 |
| --- | --- | --- |
| `bid` | 공개입찰과 즉시구매로 생성된 가격 기록 | 경매, 구매자, 가격, 기록 유형, 생성 시각 |
| `sealed_bid` | 마감 구간의 비공개 입찰 | 경매, 입찰자, 가격, 제출 시각 |
| `auction_deposit` | 회원이 경매별로 잠근 보증금 | 회원, 경매, 예약 금액, 정산 상태 |
| `auction_trade` | 가격 결정 이후의 최종 거래 | 경매, 구매자, 거래 상태, 최종 가격, 구매 시각 |
| `instant_purchase_request` | 즉시구매 요청의 멱등 처리 결과 | 멱등키, 구매자 ID, 경매 ID, 거래 ID, 최종 가격 |

#### 일반입찰과 밀봉입찰

일반입찰 기록과 밀봉입찰은 서로 다른 테이블에 저장합니다.

- `bid`는 경매·입찰자를 외래키로 참조하고 기록 유형을 `status`에 저장합니다.
- `sealed_bid`는 공개 전 가격을 일반입찰 내역과 분리합니다.
- `(auction_id, bidder_id)` 고유 제약으로 한 회원의 경매별 밀봉입찰을 한 건으로 제한합니다.

`bid.status`의 허용값에는 `SEALED`가 포함되어 있지만 현재 밀봉입찰 데이터 자체는 `sealed_bid`에 저장합니다.

#### 보증금

`auction_deposit`은 회원과 경매 사이의 보증금 연결 엔티티입니다.

```text
member 1 ── N auction_deposit N ── 1 auction
```

- `(member_id, auction_id)`는 고유합니다.
- `reserved_amount`는 해당 경매에 잠긴 금액입니다.
- `status`는 잠금 이후 반환·사용·몰수 여부를 나타냅니다.
- 사용 가능한 포인트는 `member.total_point`, 잠긴 포인트 합계는 `member.locked_point`에 저장합니다.

#### 경매와 거래의 분리

`auction`은 가격을 결정하는 과정이고 `auction_trade`는 최종 구매자와 판매자가 거래를 완료하는 과정입니다.

- `auction_trade.auction_id`는 고유하므로 한 경매에는 거래가 최대 한 건 존재합니다.
- 입찰자가 없어 `UNSOLD`로 종료된 경매에는 거래가 생성되지 않습니다.
- `final_price`는 거래에서 확정된 최종 금액입니다.
- 일반 낙찰 거래와 즉시구매 거래는 서로 다른 초기 거래 상태로 생성될 수 있습니다.

#### 즉시구매 요청

`instant_purchase_request`는 같은 즉시구매 요청을 구분하고 완료 결과를 다시 찾기 위한 테이블입니다.

- `idempotency_key`는 대소문자를 구분하는 ASCII 값이며 고유합니다.
- 처리 전에는 `trade_id`와 `final_price`가 null일 수 있습니다.
- 완료되면 생성된 거래와 최종 가격을 기록합니다.
- `trade_id`에도 고유 제약이 있어 하나의 거래가 여러 요청 결과에 연결되지 않습니다.
- `buyer_id`와 `auction_id`는 논리적 식별자이지만 현재 FK는 아닙니다.

### 3.4 이미지

| 테이블 | 책임 | 주요 데이터 |
| --- | --- | --- |
| `image` | 등록이 완료된 경매 이미지 | 경매 ID, S3 객체 키 |
| `pending_auction_image` | 경매 생성 전 상품 이미지 업로드 예약 | 회원 ID, draft ID, upload ID, 객체 키, 파일 메타데이터 |
| `pending_profile_image` | 프로필 반영 전 이미지 업로드 예약 | 회원 ID, 객체 키 |

`image.object_key`는 실제 이미지가 아니라 S3 객체의 위치를 식별하는 값입니다. 한 경매는 여러 `image` 행을 가질 수 있지만 같은 객체 키를 두 경매에서 공유할 수는 없습니다.

경매 등록 전 이미지는 다음 단계로 관리합니다.

```text
pending_auction_image
  → S3 직접 업로드
  → draftId와 uploadId 검증
  → 경매 생성
  → image
```

- `draft_id`는 한 번의 경매 등록 시도에 속한 여러 이미지를 묶습니다.
- `upload_id`는 개별 업로드를 식별합니다.
- `content_type`, `content_length`, `checksum_sha256`는 업로드한 객체를 검증할 때 사용합니다.
- 이전 마이그레이션에서 생성된 대기 행을 보존하기 위해 업로드 메타데이터는 DB에서 null을 허용합니다.
- pending 테이블의 `member_id`는 애플리케이션에서 소유자를 확인하지만 FK는 아닙니다.

---

## 4. 주요 연관관계

아래 표는 실제 외래키와 고유 제약을 기준으로 한 물리 관계입니다.

| 부모 | 자식 | 관계 | FK·제약 |
| --- | --- | --- | --- |
| `member` | `auction` | 1:N | `auction.seller_id` FK |
| `member` | `bid` | 1:N | `bid.bidder_id` FK |
| `member` | `sealed_bid` | 1:N | `sealed_bid.bidder_id` FK |
| `member` | `auction_deposit` | 1:N | `auction_deposit.member_id` FK |
| `member` | `auction_trade` | 1:N | `auction_trade.buyer_id` FK |
| `member` | 인증 토큰 | 1:N | 각 토큰의 `member_id` FK |
| `auction` | `up_auction` | 1:0..1 | 자식의 PK이자 FK인 `auction_id` |
| `auction` | `down_auction` | 1:0..1 | 자식의 PK이자 FK인 `auction_id` |
| `auction` | `bid` | 1:N | `bid.auction_id` FK |
| `auction` | `sealed_bid` | 1:N | `sealed_bid.auction_id` FK |
| `auction` | `auction_deposit` | 1:N | `auction_deposit.auction_id` FK |
| `auction` | `image` | 1:N | `image.auction_id` FK |
| `auction` | `auction_trade` | 1:0..1 | `auction_id` FK와 UNIQUE |
| `auction_trade` | `instant_purchase_request` | 1:0..1 | nullable `trade_id` FK와 UNIQUE |

JPA 엔티티는 부모 컬렉션을 두지 않습니다. 예를 들어 `Auction`이 `List<Bid>`를 소유하지 않고 `Bid`가 `Auction`을 참조합니다. FK에도 `ON DELETE CASCADE`가 없으므로 관련 데이터 삭제가 필요하면 애플리케이션에서 순서를 명시해야 합니다.

### 4.1 FK가 없는 논리 관계

| 컬럼 | 논리적으로 가리키는 대상 | 물리 FK |
| --- | --- | --- |
| `instant_purchase_request.buyer_id` | `member.id` | 없음 |
| `instant_purchase_request.auction_id` | `auction.id` | 없음 |
| `pending_auction_image.member_id` | `member.id` | 없음 |
| `pending_profile_image.member_id` | `member.id` | 없음 |
| 각 `object_key` | S3 객체 | 관계형 DB 외부 대상 |

`pending_auction_image.draft_id`는 별도 draft 테이블을 참조하지 않습니다. 여러 대기 이미지 행을 하나의 등록 단위로 묶는 UUID 값입니다.

---

## 5. 가격과 상태 데이터의 기준

### 5.1 가격 저장

| 값 | 저장 위치 | 설명 |
| --- | --- | --- |
| 회원 포인트 | `member.total_point`, `locked_point` | 사용 가능 포인트와 잠긴 포인트 |
| 경매 시작가 | `auction.start_price` | 경매 등록 시 설정한 가격 |
| 상향 공개 현재가 | `auction.current_price` | 수락된 공개입찰에 따라 갱신 |
| 상향 즉시구매가 | `up_auction.buy_now_price` | 설정하지 않으면 null |
| 하향 가격 조건 | `down_auction` | 최저가, 인하 금액, 인하 주기 |
| 입찰·구매 기록 가격 | `bid.price`, `sealed_bid.price` | 각 가격 제안 또는 구매 기록 |
| 보증금 | `auction_deposit.reserved_amount` | 회원·경매별 잠금 금액 |
| 최종 거래가 | `auction_trade.final_price` | 생성된 거래의 확정 금액 |
| 즉시구매 처리 결과 | `instant_purchase_request.final_price` | 멱등 요청의 완료 결과 |

하향 경매는 진행 중인 가격을 주기마다 DB에 쓰지 않습니다. 시작 시각과 하향 경매 조건을 이용해 현재 가격을 계산하고, 실제 거래의 최종 금액은 `auction_trade.final_price`에 저장합니다.

가격 값 사이의 일치 관계는 별도 DB `CHECK`로 묶여 있지 않습니다. 경매 종료와 거래 생성 서비스가 하나의 업무 흐름에서 필요한 값을 함께 기록합니다.

### 5.2 revision과 version

비슷한 이름의 버전 값은 목적이 다릅니다.

| 컬럼 | 목적 |
| --- | --- |
| `auction.revision` | 경매 상태 SSE의 중복·역순 이벤트 판별 |
| 인증 토큰의 `version` | JPA 낙관적 잠금 |
| `member.auth_version` | 비밀번호 변경 전 생성된 세션 무효화 판단 |

`auction.revision`은 JPA `@Version` 컬럼이 아닙니다. 화면에 공개되는 경매 상태가 바뀔 때 증가하는 애플리케이션 데이터입니다.

### 5.3 시각 데이터

`BaseTimeEntity`를 상속하는 테이블은 `created_at`, `last_modified_at`을 공통으로 가집니다. 별도 의미를 갖는 시각은 다음과 같습니다.

| 컬럼 | 의미 |
| --- | --- |
| `auction.started_at` | DB가 기록한 경매 시작 시각 |
| `auction.ended_at` | 예정된 경매 마감 시각 |
| `auction.completed_at` | 실제 완료 또는 유찰 시각 |
| `sealed_bid.submitted_at` | 밀봉입찰 제출 시각 |
| `auction_trade.purchased_at` | 구매가 결정된 시각 |
| 토큰의 `expires_at`, `used_at`, `revoked_at` | 토큰 유효성과 생명주기 |

`image`, `sealed_bid`, `instant_purchase_request`는 `BaseTimeEntity`를 상속하지 않습니다. 각 테이블은 필요한 시각만 저장하거나 시각 컬럼을 두지 않습니다.

---

## 6. 상태 모델

### 6.1 회원

현재 회원가입과 이메일 인증 흐름에서 사용하는 상태 전이는 다음과 같습니다.

```text
PENDING → ACTIVE
```

스키마에는 `DORMANT`, `BANNED`, `WITHDRAWN_PENDING`, `WITHDRAWN`도 저장할 수 있습니다. 현재 `Member` 엔티티가 직접 제공하는 상태 변경 메서드는 이메일 인증을 완료하는 `PENDING → ACTIVE`입니다.

### 6.2 경매

```text
상향 경매
OPEN ──입찰──> BID_ONGOING ──낙찰──> COMPLETED
OPEN ───────────즉시구매───────────> COMPLETED
OPEN ─────────입찰 없이 마감────────> UNSOLD

하향 경매
OPEN ──즉시구매──> COMPLETED
OPEN ───마감────> UNSOLD
```

| 상태 | 의미 |
| --- | --- |
| `OPEN` | 경매가 진행 중인 초기 상태 |
| `BID_ONGOING` | 상향 경매에서 입찰이 발생한 상태 |
| `WINNER_DETERMINING` | 스키마와 enum에 정의된 낙찰자 결정 상태 |
| `COMPLETED` | 낙찰 또는 즉시구매로 구매자가 결정된 상태 |
| `UNSOLD` | 구매자 없이 종료된 상태 |

`WINNER_DETERMINING`은 현재 조회 모델에서 처리할 수 있는 값이지만, 현재 정산 코드가 경매에 이 값을 직접 설정하는 흐름은 없습니다.

### 6.3 거래

```text
일반 낙찰: WAITING_CONFIRM → CONFIRMED → COMPLETED
즉시구매:                  CONFIRMED → COMPLETED
```

- `WAITING_CONFIRM`: 낙찰자가 구매를 확정하기 전
- `CONFIRMED`: 구매가 확정되어 거래를 진행하는 상태
- `COMPLETED`: 판매자가 거래 완료를 확인한 상태

`BUYER_FAILED`, `SELLER_FAILED`도 스키마에 정의되어 있지만 현재 `AuctionTrade` 엔티티의 정상 거래 전이 메서드는 위 세 상태를 사용합니다.

### 6.4 보증금

```text
HELD ─┬─> REFUNDED
      ├─> USED
      └─> FORFEITED
```

- `HELD`: 경매 참여 또는 구매를 위해 포인트가 잠긴 상태
- `REFUNDED`: 낙찰되지 않아 반환된 상태
- `USED`: 정상 거래 정산에 사용된 상태
- `FORFEITED`: 몰수 처리된 상태

정산은 `HELD` 상태이면서 예상 금액과 저장된 예약 금액이 일치할 때만 최종 상태로 변경합니다.

---

## 7. 데이터 무결성 제약

### 7.1 고유 제약

| 테이블 | 고유 값 | 보장하는 규칙 |
| --- | --- | --- |
| `member` | `email` | 이메일 중복 가입 방지 |
| `member` | `nickname` | 닉네임 중복 방지 |
| 인증 토큰 | `token_hash` | 동일 토큰 해시 중복 방지 |
| `sealed_bid` | `(auction_id, bidder_id)` | 회원별 경매당 밀봉입찰 한 건 |
| `auction_deposit` | `(member_id, auction_id)` | 회원·경매별 보증금 한 건 |
| `auction_trade` | `auction_id` | 경매당 최종 거래 최대 한 건 |
| `instant_purchase_request` | `idempotency_key` | 멱등 요청 키 중복 방지 |
| `instant_purchase_request` | `trade_id` | 하나의 거래와 요청 결과의 중복 연결 방지 |
| `image` | `object_key` | 하나의 최종 객체 키를 한 번만 사용 |
| `pending_auction_image` | `object_key`, `upload_id` | 대기 객체와 업로드 ID 중복 방지 |
| `pending_profile_image` | `object_key` | 대기 프로필 객체 키 중복 방지 |

`instant_purchase_request`의 `(buyer_id, auction_id)`에는 고유 제약이 없습니다. 요청은 멱등키별로 저장되고, 경매당 거래 한 건 제약은 `auction_trade.auction_id`가 보장합니다.

### 7.2 값 제약

- enum 성격의 주요 상태·카테고리·거래 방식은 SQL `ENUM`으로 저장합니다.
- `auction_type`은 `UP`, `DOWN`을 사용하는 `VARCHAR(4)` discriminator입니다.
- `down_auction.price_drop_interval`에는 `1`, `3`, `5`, `10`만 허용하는 DB `CHECK`가 있습니다.
- 금액의 양수 여부, 최대값, 1,000원 단위와 경매 유형별 가격 조합은 서비스 계층에서 검증합니다.

### 7.3 주요 인덱스

| 대상 | 인덱스가 지원하는 조회 |
| --- | --- |
| `auction(status, ended_at)` | 종료 대상 경매 조회 |
| `auction(ended_at, id)`, `(created_at, id)` | 마감·최신 기준 목록 조회 |
| `auction`의 snapshot 계열 복합 인덱스 | 조회 기준 시각을 고정한 가격·최신·마감 정렬 |
| `auction(..., bid_count DESC, ...)` | 추천순 목록 조회 |
| `auction(auction_type, current_price, id)` | 상향 경매 가격 정렬 |
| `down_auction(minimum_price, auction_id)` | 하향 경매 가격 후보 조회 |
| `bid(auction_id, price)` | 경매별 최고 입찰가 조회 |
| `bid(auction_id, created_at, price)` | 경매별 입찰 내역 조회 |
| `sealed_bid(auction_id, price)` | 경매별 최고 밀봉입찰 조회 |
| 인증 토큰의 `member_id` | 회원별 토큰 조회 |
| pending 이미지의 `created_at` | 만료된 업로드 예약 조회 |

인덱스의 조회 방식과 성능 측정은 [하향 경매 조회 최적화](https://github.com/Heee-oh/WEB-Team4-TIKITAKA/wiki/%5B%ED%97%88%EC%B0%AC%EC%9A%B1%5D-%ED%95%98%ED%96%A5%EA%B2%BD%EB%A7%A4-%EB%82%AE%EC%9D%80-%EA%B0%80%EA%B2%A9%EC%88%9C-Top%E2%80%90K-%EC%A1%B0%ED%9A%8C-%EC%B5%9C%EC%A0%81%ED%99%94-(p99-%EC%95%BD-21s-%E2%86%92-33ms))에서 별도로 다룹니다.

---

## 8. 주요 구현 위치

| 주제 | 구현 위치 |
| --- | --- |
| 최초 스키마 | `bidwin-back/src/main/resources/db/migration/V1__create_initial_schema.sql` |
| 이미지 업로드 컬럼 | `V2__secure_auction_image_uploads.sql` |
| 목록 조회 인덱스 | `V3`~`V8` 마이그레이션 |
| `bid_count` | `V8__denormalize_auction_bid_count.sql` |
| 인하 주기 CHECK | `V9__restrict_price_drop_interval_values.sql` |
| 회원 엔티티 | `member/domain/entity/Member.java` |
| 경매 상속 모델 | `auction/domain/entity/Auction.java`, `UpAuction.java`, `DownAuction.java` |
| 입찰·보증금·거래 | `auction/domain/entity/Bid.java`, `SealedBid.java`, `AuctionDeposit.java`, `AuctionTrade.java` |
| 즉시구매 멱등 요청 | `auction/domain/entity/InstantPurchaseRequest.java` |
| 인증 토큰 | `auth/domain/entity/EmailVerificationToken.java`, `PasswordResetToken.java` |
| 이미지 업로드 예약 | `upload/domain/entity/PendingAuctionImage.java`, `PendingProfileImage.java` |

경매·보증금·거래 정책의 선택 배경은 [의사결정과 정책](의사결정과-정책), 계층과 패키지 구성은 [백엔드 아키텍처](백엔드-아키텍처)에서 다룹니다.
