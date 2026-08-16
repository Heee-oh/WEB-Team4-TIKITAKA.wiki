
## 1. API 개요

BidWin은 일반 요청에 REST API를 사용하고, 경매와 거래의 실시간 상태 변경에는 SSE(Server-Sent Events)를 사용합니다.

| 항목 | 규칙 |
| --- | --- |
| 공통 API prefix | `/api/v1` |
| 일반 요청·응답 | `application/json` |
| 실시간 응답 | `text/event-stream` |
| 인증 방식 | Redis 기반 HTTP Session |
| 인증 쿠키 | `JSESSIONID` |
| 금액 | 원 단위 JSON `number` |
| 페이지 번호 | 1부터 시작 |
| enum 값 | 문서에 표시된 영문 값과 대소문자까지 일치해야 함 |

Springdoc가 생성하는 문서는 다음 경로에서 확인할 수 있습니다.

- Swagger UI: `/swagger-ui.html`
- OpenAPI JSON: `/v3/api-docs`

Swagger에는 별도의 세션 인증 스키마가 선언되어 있지 않습니다. 인증 API를 호출하려면 먼저 로그인하여 같은 브라우저 세션에 `JSESSIONID` 쿠키를 저장해야 합니다.

---

## 2. 공통 규약

### 2.1 성공 응답

SSE를 제외한 일반 API는 모두 `ApiResponse<T>` 형식으로 응답합니다.

```json
{
  "success": true,
  "data": {
    "auctionId": 1
  },
  "error": null
}
```

반환할 데이터가 없는 경우에도 동일한 형식을 사용하며 `data`는 `null`입니다.

```json
{
  "success": true,
  "data": null,
  "error": null
}
```

### 2.2 오류 응답

비즈니스 오류와 일반적인 검증 오류는 다음 형식으로 반환됩니다.

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "AUCTION_404_1",
    "message": "존재하지 않는 경매입니다.",
    "timestamp": "2026-08-16T14:30:00.123456"
  }
}
```

| HTTP 상태 | 의미 | 대표 상황 |
| --- | --- | --- |
| `400 Bad Request` | 요청 형식 또는 값 오류 | DTO 검증 실패, 잘못된 enum, 가격 단위 오류 |
| `401 Unauthorized` | 인증 실패 | 로그인 정보 불일치, 세션 없음·만료 |
| `403 Forbidden` | 접근 권한 없음 | 본인 경매 입찰, 거래 참여자 외 접근 |
| `404 Not Found` | 리소스 없음 | 회원·경매·거래를 찾을 수 없음 |
| `405 Method Not Allowed` | 지원하지 않는 HTTP 메서드 | GET 경로에 POST 요청 |
| `409 Conflict` | 현재 상태 또는 동시 요청과 충돌 | 종료된 경매, 중복 밀봉입찰, 동시 구매 |
| `410 Gone` | 토큰 만료 | 이메일 인증·비밀번호 재설정 토큰 만료 |
| `422 Unprocessable Content` | 도메인 조건을 충족하지 못함 | 입찰가 또는 보증금 부족 |
| `500 Internal Server Error` | 처리되지 않은 서버 오류 | 예기치 못한 내부 오류 |
| `503 Service Unavailable` | 일시적으로 처리 불가 | 세션 저장소 장애, SSE 연결 한도 초과 |

요청 DTO 검증에 실패하면 `COMMON_400_1` 코드와 첫 번째 검증 메시지가 반환됩니다. SSE 컨트롤러에서 처리하는 파라미터 검증·리소스·권한 오류는 콘텐츠 협상을 위해 **빈 본문과 HTTP 상태 코드만** 반환합니다. 단, 거래 SSE 요청이 인증 필터에서 먼저 거절되면 일반 JSON 오류 형식으로 `401` 또는 `503`을 반환합니다.

### 2.3 세션 인증

BidWin은 JWT나 Bearer Token을 사용하지 않습니다. 로그인 성공 시 발급된 `JSESSIONID` 쿠키를 이후 인증 요청에 포함해야 합니다.

```javascript
await fetch("/api/v1/mypage", {
  method: "GET",
  credentials: "include"
});
```

현재 세션 쿠키의 기본 속성은 다음과 같습니다.

- `HttpOnly: true`
- `Secure: true`
- `SameSite: Lax`
- `Path: /`
- 유휴 만료: 3시간
- 로그인 시점부터의 절대 만료: 24시간

보호 API는 세션뿐 아니라 회원의 현재 상태와 인증 버전도 확인합니다. 비밀번호가 변경되면 기존 인증 버전의 다른 세션은 더 이상 사용할 수 없습니다.

현재 API는 `X-CSRF-Token`이나 `Idempotency-Key` 헤더를 요구하지 않습니다. 즉시구매의 멱등 키는 요청 본문의 `idempotencyKey`로 전달합니다.

브라우저의 교차 출처 요청은 `https://bidwin.site`, `https://www.bidwin.site`, 임의 포트의 `localhost`와 `127.0.0.1`에서 허용합니다. 허용 메서드는 `GET`, `POST`, `PATCH`, `DELETE`, `OPTIONS`이고 credentials를 허용합니다. 사용자 지정 요청 헤더로는 현재 `Content-Type`만 허용합니다.

### 2.4 시간 형식

현재 API의 시간 형식은 응답에 따라 다릅니다.

| 형식 | 적용 필드 |
| --- | --- |
| epoch milliseconds `number` | 경매 목록·상세·입찰 내역, 거래 상세, 마이페이지, SSE heartbeat |
| ISO-8601 local datetime `string` | 입찰 생성의 `bidAt`, 즉시구매의 `purchasedAt`, 오류의 `timestamp`; UTC offset 없음 |
| ISO-8601 UTC instant `string` | Presigned URL의 `expiresAt` |

epoch milliseconds는 서비스 기준 시간대인 `Asia/Seoul`의 시각을 Instant로 변환한 값입니다. 하향 경매의 `priceDropIntervalMs`도 milliseconds 단위입니다.

### 2.5 페이지 응답

마이페이지 활동 내역은 다음 공통 페이지 형식을 사용합니다.

```json
{
  "success": true,
  "data": {
    "items": [],
    "page": 1,
    "totalPages": 1,
    "totalCount": 0
  },
  "error": null
}
```

경매 목록은 같은 페이지 필드에 `serverTime`과 `asOf`를 추가한 별도 응답을 사용합니다.

빈 마이페이지 이력의 `totalPages`는 현재 구현이 완전히 통일되어 있지 않습니다. `/bids`는 `1`을 반환하고, Spring Data 페이지를 그대로 변환하는 `/sales`, `/trades`, `/deposits`는 `0`을 반환할 수 있으므로 클라이언트는 두 값을 모두 빈 결과로 처리해야 합니다.

---

## 3. 인증 API

### 3.1 엔드포인트

| Method | Path | 인증 | 성공 상태 | 설명 |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/auth/signups/email/verify` | 불필요 | `200` | 이메일 중복 확인 |
| `POST` | `/api/v1/auth/signups/nickname/verify` | 불필요 | `200` | 닉네임 중복 확인 |
| `POST` | `/api/v1/auth/signups` | 불필요 | `201` | 회원가입 |
| `POST` | `/api/v1/auth/signups/email/send` | 불필요 | `200` | 가입 인증 메일 발송 |
| `POST` | `/api/v1/auth/signups/email/confirm` | 불필요 | `200` | 이메일 인증 토큰 확인 |
| `POST` | `/api/v1/auth/login` | 불필요 | `200` | 로그인 및 세션 생성 |
| `GET` | `/api/v1/auth/session` | 필요 | `200` | 현재 세션 유효성 확인 |
| `POST` | `/api/v1/auth/password-resets` | 불필요 | `202` | 비밀번호 재설정 메일 요청 |
| `POST` | `/api/v1/auth/password-resets/confirm` | 불필요 | `200` | 비밀번호 재설정 |
| `POST` | `/api/v1/auth/logout` | 필요 | `200` | 로그아웃 및 세션 폐기 |

`/signups/email/verify`는 경로 이름과 달리 이메일 토큰을 확인하는 API가 아니라 **이메일 사용 가능 여부를 확인하는 API**입니다. 토큰 확인은 `/signups/email/confirm`에서 수행합니다.

### 3.2 중복 확인

이메일 요청:

```json
{
  "email": "user@example.com"
}
```

닉네임 요청:

```json
{
  "nickname": "입찰왕"
}
```

사용 가능한 경우의 `data`는 다음과 같습니다.

```json
{
  "available": true
}
```

이미 사용 중이면 `available: false`를 반환하지 않고 이메일은 `MEMBER_409_1`, 닉네임은 `MEMBER_409_2` 오류를 반환합니다.

### 3.3 회원가입

```http
POST /api/v1/auth/signups
Content-Type: application/json
```

```json
{
  "email": "user@example.com",
  "password": "password!",
  "name": "홍길동",
  "phoneNumber": "01012345678",
  "nickname": "입찰왕"
}
```

| 필드 | 제약 |
| --- | --- |
| `email` | 이메일 형식, 최대 320자 |
| `password` | 8~64자, 공백 불가, 특수문자 1개 이상 포함 |
| `name` | 최대 17자 |
| `phoneNumber` | 하이픈 없는 국내 휴대전화 번호 |
| `nickname` | 2~10자, 한글·영문·숫자만 허용 |

성공 응답의 `data`:

```json
{
  "memberId": 1,
  "email": "user@example.com",
  "nickname": "입찰왕"
}
```

가입 직후 회원은 이메일 인증 대기 상태입니다. 다음 순서로 인증을 완료합니다.

```text
회원가입 → POST /signups/email/send → 메일의 token 수신 → POST /signups/email/confirm
```

인증 메일 발송 API는 이메일 존재 여부를 노출하지 않기 위해 대상이 없거나 발송하지 않은 경우에도 동일하게 `200`을 반환합니다.

### 3.4 로그인과 세션 확인

로그인 요청:

```json
{
  "email": "user@example.com",
  "password": "password!"
}
```

성공하면 응답 `data`는 `null`이고 `JSESSIONID` 쿠키가 발급됩니다. 이메일·비밀번호가 틀렸거나 활성화되지 않은 회원은 모두 `MEMBER_401_1`로 처리합니다.

`GET /api/v1/auth/session`은 별도의 사용자 정보를 반환하지 않습니다. `200`이면 유효한 세션이고, 세션이 없거나 만료되었으면 `401`입니다.

### 3.5 비밀번호 재설정

재설정 메일 요청:

```json
{
  "email": "user@example.com"
}
```

회원 존재 여부를 노출하지 않기 위해 대상 이메일이 없어도 동일하게 `202 Accepted`를 반환합니다.

비밀번호 변경 요청:

```json
{
  "token": "password-reset-token",
  "newPassword": "newPassword!",
  "newPasswordConfirm": "newPassword!"
}
```

---

## 4. 카테고리와 경매 조회 API

카테고리, 경매 목록과 경매 상세는 로그인하지 않은 사용자도 조회할 수 있습니다.

### 4.1 카테고리 조회

```http
GET /api/v1/categories
```

성공 응답의 `data`:

```json
[
  { "code": "HOUSEHOLD", "label": "생활용품" },
  { "code": "FOOD", "label": "먹거리" },
  { "code": "FURNITURE", "label": "가구" }
]
```

### 4.2 경매 목록 조회

```http
GET /api/v1/auctions
```

| Query | 필수 | 기본값 | 허용값·설명 |
| --- | --- | --- | --- |
| `auctionType` | 아니요 | 전체 | `UP`, `DOWN` |
| `sort` | 아니요 | `recommended` | `recommended`, `deadline`, `latest`, `priceLow`, `priceHigh` |
| `keyword` | 아니요 | 없음 | 상품명 키워드 |
| `status` | 아니요 | 전체 | `ACTIVE`, `ENDED` |
| `category` | 아니요 | 전체 | `HOUSEHOLD`, `FOOD`, `FURNITURE`; 여러 값은 파라미터를 반복 |
| `page` | 아니요 | `1` | 1부터 시작 |
| `size` | 아니요 | `16` | 최대 100; 0 이하는 16으로 보정 |
| `asOf` | 아니요 | DB 현재 시각 | 목록 계산 기준 시각인 epoch milliseconds |

요청 예시:

```http
GET /api/v1/auctions?auctionType=DOWN&category=HOUSEHOLD&category=FURNITURE&sort=deadline&page=1&size=16
```

> **현재 `dev` 구현 상태:** `status`와 `category`는 요청 시 유효성 검증까지 수행하지만 실제 데이터베이스 조회 조건에는 아직 전달되지 않습니다. 따라서 두 파라미터를 보내도 현재 목록 결과는 필터링되지 않습니다.

목록 응답의 `data`:

```json
{
  "items": [
    {
      "auctionId": 1,
      "auctionType": "DOWN",
      "title": "원목 의자",
      "sellerName": "입찰왕",
      "category": "FURNITURE",
      "thumbnailUrl": "https://cdn.example.com/image.jpg",
      "currentPrice": 25000,
      "startPrice": 30000,
      "bidCount": 0,
      "deadline": 1786860000000,
      "listedAt": 1786856400000,
      "status": "OPEN",
      "revision": 3,
      "downPricing": {
        "minimumPrice": 10000,
        "dropPrice": 1000,
        "priceDropIntervalMs": 300000,
        "startedAt": 1786856400000
      }
    }
  ],
  "serverTime": 1786856700000,
  "asOf": 1786856700000,
  "page": 1,
  "totalPages": 1,
  "totalCount": 1
}
```

- `downPricing`은 하향 경매에만 존재하고 상향 경매에서는 `null`입니다.
- `thumbnailUrl`은 등록된 이미지가 없으면 `null`일 수 있습니다.
- `page`가 범위를 벗어나면 1과 마지막 페이지 사이로 보정됩니다.
- 데이터가 없어도 `totalPages`는 1입니다.
- `recommended` 정렬은 전달한 `asOf`를 사용하지 않고 요청 시점의 DB 현재 시각을 새로 사용합니다.
- 나머지 정렬에서 첫 페이지의 `asOf`를 다음 페이지 요청에도 전달하면 같은 기준 시각으로 페이지를 조회할 수 있습니다.

### 4.3 경매 상세 조회

```http
GET /api/v1/auctions/{auctionId}
```

공통 필드:

| 필드 | 설명 |
| --- | --- |
| `auctionId` | 경매 ID |
| `auctionType` | `UP` 또는 `DOWN` |
| `title`, `description` | 상품명과 상품 설명 |
| `category` | 카테고리 코드 |
| `status` | 경매 상태 |
| `revision` | 경매 공개 상태의 변경 순서 |
| `images` | 상품 이미지 URL 목록 |
| `startPrice` | 시작 가격 |
| `deadline` | 마감 시각, epoch milliseconds |
| `serverTime` | 응답 기준 서버 시각, epoch milliseconds |
| `tradeType` | `DELIVERY` 또는 `DIRECT` |
| `seller` | 판매자 정보 |

`seller`의 구조:

```json
{
  "sellerId": 1,
  "name": "입찰왕",
  "profileImageUrl": "https://cdn.example.com/profile.jpg",
  "verified": true,
  "dealCount": 5
}
```

상향 경매에 추가되는 필드:

| 필드 | 설명 |
| --- | --- |
| `sealedBidStartsAt` | 밀봉입찰 시작 시각 |
| `buyNowPrice` | 즉시구매 미설정 시 `null` |
| `currentPrice` | 현재 공개 입찰가, 입찰이 없으면 시작가 |
| `bidCount` | 현재 공개 가능한 입찰 수; 밀봉입찰은 공개 후 포함 |

하향 경매에 추가되는 필드:

| 필드 | 설명 |
| --- | --- |
| `startedAt` | 경매 시작 시각 |
| `finalPrice` | 거래 가격이 확정되지 않았으면 `null` |
| `minimumPrice` | 최저 가격 |
| `dropPrice` | 1회 인하 금액 |
| `priceDropIntervalMs` | 가격 인하 간격, milliseconds |

경매 상태로는 `OPEN`, `BID_ONGOING`, `WINNER_DETERMINING`, `COMPLETED`, `UNSOLD`가 사용됩니다.

---

## 5. 이미지 업로드와 경매 등록 API

이미지는 백엔드 서버에 multipart로 전송하지 않습니다. 백엔드가 Presigned URL을 발급하고 클라이언트가 S3에 직접 `PUT`한 뒤, 발급받은 식별자를 경매 등록 요청에 포함합니다.

이 절의 이미지 업로드와 경매 등록 API는 모두 로그인이 필요합니다.

### 5.1 경매 이미지 업로드 순서

```text
1. draftId 발급
2. 이미지별 Presigned URL 발급
3. S3에 이미지 직접 PUT
4. draftId와 imageUploadIds로 경매 등록
```

#### 1단계: draft 발급

```http
POST /api/v1/uploads/auction-images/drafts
```

인증이 필요하며 `201 Created`로 다음 `data`를 반환합니다.

```json
{
  "draftId": "3b4cc728-4e3e-4f19-98ba-a883c19c3ea1"
}
```

#### 2단계: Presigned URL 발급

```http
POST /api/v1/uploads/auction-images/presign
Content-Type: application/json
```

```json
{
  "draftId": "3b4cc728-4e3e-4f19-98ba-a883c19c3ea1",
  "images": [
    {
      "fileName": "chair.jpg",
      "contentType": "image/jpeg",
      "size": 524288,
      "checksumSha256": "LPJNul+wow4m6DsqxbninhsWHlwfp0JecwQzYpOLmCQ="
    }
  ]
}
```

| 규칙 | 값 |
| --- | --- |
| 허용 형식 | JPEG, PNG, WEBP; 파일 확장자와 Content-Type이 일치해야 함 |
| 업로드 개수 | 1~10장 |
| 파일당 최대 크기 | 10MB |
| 체크섬 | 파일 내용의 SHA-256을 Base64로 인코딩한 44자 값 |

응답의 각 항목은 다음 필드를 가집니다.

```json
{
  "uploadId": "328d93cd-20f9-4408-ae74-4cfe44b5693f",
  "presignedUrl": "https://s3.example.com/...",
  "signedHeaders": {
    "Content-Type": ["image/jpeg"]
  },
  "expiresAt": "2026-08-16T05:40:00Z"
}
```

#### 3단계: S3 직접 업로드

`presignedUrl`로 `PUT` 요청을 보내면서 응답의 `signedHeaders`를 값까지 동일하게 포함해야 합니다. 이 요청은 BidWin API 요청이 아니므로 `ApiResponse` 형식으로 응답하지 않습니다.

별도의 업로드 완료 API는 없습니다. 경매 등록 시 서버가 S3 객체의 크기, Content-Type과 체크섬을 다시 확인합니다.

### 5.2 경매 등록

```http
POST /api/v1/auctions
Content-Type: application/json
```

공통 요청 예시:

```json
{
  "draftId": "3b4cc728-4e3e-4f19-98ba-a883c19c3ea1",
  "title": "원목 의자",
  "description": "사용감이 적은 원목 의자입니다.",
  "category": "FURNITURE",
  "contact": "01012345678",
  "auctionType": "DOWN",
  "tradeType": "DIRECT",
  "durationMinutes": 60,
  "startPrice": 30000,
  "buyNowPrice": null,
  "minimumPrice": 10000,
  "dropPrice": 1000,
  "priceDropInterval": 5,
  "imageUploadIds": [
    "328d93cd-20f9-4408-ae74-4cfe44b5693f"
  ]
}
```

| 필드 | 공통 규칙 |
| --- | --- |
| `draftId` | 이미지 업로드 시 발급받은 UUID |
| `title` | 필수, 최대 30자 |
| `description` | 필수 |
| `category` | `HOUSEHOLD`, `FOOD`, `FURNITURE` |
| `contact` | 최대 100자, 하이픈 없는 휴대전화 번호 또는 `http(s)` URL |
| `auctionType` | `UP`, `DOWN` |
| `tradeType` | `DELIVERY`, `DIRECT` |
| `durationMinutes` | `30`, `60`, `180`, `360` |
| `startPrice` | 1,000원 이상, 1,000원 단위, 1,000억 원 미만 |
| `imageUploadIds` | 같은 회원과 `draftId`로 업로드한 이미지 1~10개의 UUID; 배열 순서가 노출 순서 |

경매 유형별 필드:

| 유형 | 필드 | 규칙 |
| --- | --- | --- |
| `UP` | `buyNowPrice` | 선택, 설정 시 시작가보다 높고 1,000원 단위 |
| `UP` | `minimumPrice`, `dropPrice`, `priceDropInterval` | 사용하지 않음 |
| `DOWN` | `minimumPrice` | 필수, 시작가보다 낮고 1,000원 단위 |
| `DOWN` | `dropPrice` | 필수, 1,000원 이상·1,000원 단위 |
| `DOWN` | `priceDropInterval` | 필수, 분 단위 `1`, `3`, `5`, `10` |
| `DOWN` | `buyNowPrice` | 사용하지 않음 |

성공 시 `201 Created`와 다음 `data`를 반환합니다.

```json
{
  "auctionId": 1
}
```

### 5.3 프로필 이미지 업로드

```http
POST /api/v1/uploads/profile-images/presign
Content-Type: application/json
```

```json
{
  "fileName": "profile.webp",
  "contentType": "image/webp",
  "size": 204800
}
```

- JPEG, PNG, WEBP를 지원합니다.
- 파일 크기는 최대 5MB입니다.
- 응답에는 `presignedUrl`, `objectKey`, `signedHeaders`, `expiresAt`이 포함됩니다.
- 경매 이미지와 마찬가지로 `presignedUrl`에 `signedHeaders`를 포함하여 S3로 직접 `PUT`합니다.
- S3 업로드가 끝나면 `PATCH /api/v1/mypage/profile-image`에 `objectKey`를 전달합니다.

---

## 6. 입찰과 즉시구매 API

입찰 내역 조회는 공개 API이고, 입찰 생성과 즉시구매는 로그인이 필요합니다.

### 6.1 입찰 내역 조회

```http
GET /api/v1/auctions/{auctionId}/bids
```

인증 없이 조회할 수 있습니다. `bidCount`는 현재 공개 가능한 입찰 수이고 `bidLog`는 공개 가능한 최신 10건입니다. 입찰자 닉네임은 마스킹되며, 밀봉입찰의 개수와 내역은 경매가 공개 가능한 단계가 된 뒤에만 포함됩니다. `entryId`는 일반 기록이면 `BID:{id}`, 밀봉입찰이면 `SEALED:{id}` 형식입니다.

```json
{
  "bidCount": 12,
  "bidLog": [
    {
      "entryId": "BID:15",
      "bidder": "입*왕",
      "amount": 35000,
      "biddedAt": 1786857000000
    }
  ]
}
```

### 6.2 상향 경매 입찰

```http
POST /api/v1/auctions/up/{auctionId}/bids
Content-Type: application/json
```

```json
{
  "price": 35000,
  "bidType": "OPEN"
}
```

| `bidType` | 사용 구간 | 공개 범위 |
| --- | --- | --- |
| `OPEN` | 마감 5분 전까지 | 가격과 입찰 내역 공개 |
| `SEALED` | 마감 5분 전부터 | 경매 종료 전 가격 비공개, 회원당 한 번 |

가격은 양수여야 하며 도메인 규칙상 1,000원 단위로 현재가보다 높아야 합니다. 본인이 등록한 경매에는 입찰할 수 없습니다. 한 회원이 해당 경매에 처음 입찰할 때 시작가의 30%를 보증금으로 잠그고, 같은 경매의 이후 입찰에서는 새 보증금을 만들지 않습니다.

공개입찰 성공 응답의 `data`:

```json
{
  "bidId": 15,
  "auctionId": 1,
  "bidderId": 3,
  "price": 35000,
  "status": "UP",
  "bidAt": "2026-08-16T14:30:00.123456"
}
```

밀봉입찰 응답은 종료 전 가격이 노출되지 않도록 `price` 필드를 포함하지 않습니다.

```json
{
  "bidId": 16,
  "auctionId": 1,
  "bidderId": 3,
  "status": "SEALED",
  "bidAt": "2026-08-16T14:55:00.123456"
}
```

주요 오류는 본인 경매 입찰 `403`, 현재가보다 낮은 입찰 또는 보증금 부족 `422`, 입찰 단계 변경·동시 입찰 충돌·중복 밀봉입찰 `409`입니다.

### 6.3 즉시구매

| Method | Path | 설명 |
| --- | --- | --- |
| `POST` | `/api/v1/auctions/up/{auctionId}/buy-now` | 상향 경매의 설정된 즉시구매가로 구매 |
| `POST` | `/api/v1/auctions/down/{auctionId}/buy-now` | 요청 시점의 하향 경매 현재가로 구매 |

두 API는 같은 요청 형식을 사용합니다.

```json
{
  "idempotencyKey": "buy-1-550e8400-e29b-41d4-a716-446655440000"
}
```

`idempotencyKey`는 필수이며 최대 100자입니다. 첫 문자는 영문 또는 숫자여야 하고 이후에는 영문, 숫자, `.`, `_`, `:`, `-`를 사용할 수 있습니다.

- 같은 회원이 같은 경매 구매를 동일한 키로 재시도하면 기존 완료 결과를 반환합니다.
- 같은 키를 다른 회원이나 다른 경매 요청에 재사용하면 `BID_409_3`을 반환합니다.
- 멱등 키는 HTTP 헤더가 아니라 JSON 본문에 전달합니다.
- 구매가 확정되면 최종 구매가 전액을 구매자의 포인트에서 잠급니다.

성공 응답의 `data`:

```json
{
  "tradeId": 10,
  "auctionId": 1,
  "finalPrice": 25000,
  "purchasedAt": "2026-08-16T14:35:00.123456"
}
```

상향 경매는 즉시구매가가 설정되어 있고 아직 첫 입찰이 발생하지 않은 `OPEN` 상태에서만 구매할 수 있습니다. 마감 5분 전 밀봉입찰 구간에서도 즉시구매할 수 없습니다. 두 유형 모두 판매자 본인은 구매할 수 없고, 이미 거래가 확정된 경우에는 `409`가 반환됩니다.

---

## 7. 거래 API

모든 거래 API는 로그인이 필요합니다. 거래 상세와 실시간 채널은 해당 거래의 구매자 또는 판매자만 접근할 수 있습니다.

### 7.1 엔드포인트

| Method | Path | 성공 상태 | 설명 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/trades/{tradeId}` | `200` | 거래 상세 조회 |
| `POST` | `/api/v1/trades/{tradeId}/buyer-confirmation` | `200` | 구매자의 구매 확정 |
| `POST` | `/api/v1/trades/{tradeId}/seller-confirmation` | `200` | 판매자의 거래 완료 확정 |
| `GET` | `/api/v1/trades/{tradeId}/events` | `200` | 거래 상태 SSE 구독 |

일반 낙찰 거래의 상태는 다음 순서로 변경됩니다.

```text
WAITING_CONFIRM --구매자 확정--> CONFIRMED --판매자 완료 확정--> COMPLETED
```

즉시구매 거래는 구매가 이미 확정되었으므로 `CONFIRMED` 상태에서 생성됩니다. 실패 상태로는 `BUYER_FAILED`, `SELLER_FAILED`가 정의되어 있습니다.

### 7.2 거래 상세

```json
{
  "tradeId": 10,
  "auctionId": 1,
  "title": "원목 의자",
  "thumbnailUrl": "https://cdn.example.com/image.jpg",
  "auctionType": "DOWN",
  "status": "CONFIRMED",
  "role": "BUYER",
  "finalPrice": 25000,
  "purchasedAt": 1786857300000,
  "sellerContact": "01012345678"
}
```

- `role`은 요청 회원을 기준으로 `BUYER` 또는 `SELLER`입니다.
- `sellerContact`는 구매자가 조회하고 거래 상태가 `CONFIRMED` 또는 `COMPLETED`일 때만 제공됩니다.
- 그 외의 경우 `sellerContact`는 `null`입니다.

### 7.3 거래 확정

구매자 확정과 판매자 확정 API에는 요청 본문이 없습니다. 성공 응답의 `data`는 동일합니다.

```json
{
  "tradeId": 10,
  "auctionId": 1,
  "status": "COMPLETED",
  "finalPrice": 25000
}
```

현재 상태에서 허용되지 않는 확정 요청, 이미 처리된 요청 또는 다른 역할의 회원이 보낸 요청은 `403` 또는 `409`로 처리됩니다.

---

## 8. 마이페이지 API

모든 마이페이지 API는 로그인이 필요합니다.

### 8.1 마이페이지 조회

```http
GET /api/v1/mypage
```

응답의 `data`는 화면에서 사용하는 다섯 블록으로 구성됩니다.

| 필드 | 구성 |
| --- | --- |
| `profile` | `nickname`, `profileImageUrl`, `joinedAt`, `sellCount`, `auctionJoinCount` |
| `deposit` | 사용 가능 포인트 `balance`, 잠긴 포인트 `inUse` |
| `activeTrades` | `tradeId`, `auctionId`, `title`, `thumbnailUrl`, `role`, `status`, `price` |
| `sellingItems` | `auctionId`, `title`, `thumbnailUrl`, `auctionType`, `startPrice`, `price`, `status`, `downPricing` |
| `buyingItems` | `auctionId`, `title`, `thumbnailUrl`, `auctionType`, `startPrice`, `price`, `status` |

목록별 상태 값:

| 목록 | 상태 |
| --- | --- |
| `activeTrades.role` | `BUYER`, `SELLER` |
| `activeTrades.status` | `PAYMENT_PENDING`, `IN_PROGRESS` |
| `sellingItems.status` | `ON_SALE`, `SOLD`, `FAILED` |
| `buyingItems.status` | `PAYMENT_PENDING`, `IN_PROGRESS`, `DONE` |

진행 중인 하향 경매의 `sellingItems`에는 `startPrice`, `minimumPrice`, `dropPrice`, `priceDropIntervalMs`, `startedAt`, `serverTime`으로 구성된 `downPricing`이 포함됩니다. 상향 경매와 종료된 하향 경매에서는 `null`입니다.

### 8.2 계정과 프로필 변경

| Method | Path | 요청 본문 | 성공 응답 `data` |
| --- | --- | --- | --- |
| `PATCH` | `/api/v1/mypage/nickname` | `{ "nickname": "새닉네임" }` | `{ "nickname": "새닉네임" }` |
| `PATCH` | `/api/v1/mypage/password` | 현재·새 비밀번호 | `null` |
| `PATCH` | `/api/v1/mypage/profile-image` | `{ "objectKey": "profiles/..." }` | `{ "profileImageUrl": "..." }` |
| `DELETE` | `/api/v1/mypage/profile-image` | 없음 | 기본 `profileImageUrl` |

비밀번호 변경 요청:

```json
{
  "currentPassword": "currentPassword!",
  "newPassword": "newPassword!",
  "newPasswordConfirm": "newPassword!"
}
```

프로필 이미지의 `objectKey`는 사용자가 임의로 만드는 값이 아니라 프로필 이미지 Presigned URL 응답에서 받은 값을 사용해야 합니다.

### 8.3 활동 내역

| Method | Path | `status` 허용값 |
| --- | --- | --- |
| `GET` | `/api/v1/mypage/bids` | `WINNING`, `LOSING` |
| `GET` | `/api/v1/mypage/sales` | `ON_SALE`, `SOLD`, `FAILED` |
| `GET` | `/api/v1/mypage/trades` | `WAITING_CONFIRM`, `CONFIRMED`, `COMPLETED`, `BUYER_FAILED`, `SELLER_FAILED` |
| `GET` | `/api/v1/mypage/deposits` | `HELD`, `REFUNDED`, `FORFEITED`, `USED` |

네 API는 같은 query 규칙을 사용합니다.

| Query | 기본값 | 설명 |
| --- | --- | --- |
| `status` | 전체 | 표에 표시된 상태로 필터링 |
| `page` | `1` | 1부터 시작 |
| `size` | `10` | 0 이하는 10으로 보정 |
| `sort` | `latest` | `latest`, `oldest` |

응답 item 구조:

| API | item 필드 |
| --- | --- |
| `/bids` | `auctionId`, `title`, `thumbnailUrl`, `myBidAmount`, `deadline`, `isWinning`, `isSealedPhase`, `biddedAt` |
| `/sales` | `auctionId`, `title`, `thumbnailUrl`, `auctionType`, `startPrice`, `price`, `status`, `listedAt` |
| `/trades` | `auctionId`, `title`, `thumbnailUrl`, `finalPrice`, `purchasedAt`, `status`, `route` |
| `/deposits` | `depositId`, `auctionId`, `auctionTitle`, `amount`, `status`, `changedAt` |

`/sales`의 query `status`는 화면용 그룹 값이지만 item의 `status`는 실제 경매 상태인 `OPEN`, `BID_ONGOING`, `WINNER_DETERMINING`, `COMPLETED`, `UNSOLD` 중 하나입니다.

`/trades`의 `route`는 현재 구매 동작이 아니라 경매 유형만으로 계산합니다. 따라서 모든 상향 경매 거래는 상향 즉시구매를 포함해 `WON`, 모든 하향 경매 거래는 `BUY_NOW`입니다.

---

## 9. SSE 실시간 API

### 9.1 구독 엔드포인트

| Path | 인증 | 초기 이벤트 |
| --- | --- | --- |
| `GET /api/v1/auctions/{auctionId}/events` | 불필요 | `auction-state`, 상향 경매는 `bid-history-snapshot` 추가 |
| `GET /api/v1/auctions/events?auctionIds=1&auctionIds=2` | 불필요 | 각 경매의 `auction-state` |
| `GET /api/v1/trades/{tradeId}/events` | 필요 | `trade-state` |

경매 목록 구독의 `auctionIds`는 각 값이 양수여야 합니다. 중복 ID는 제거하며 한 연결에서 구독할 수 있는 서로 다른 채널은 최대 50개입니다.

인증이 필요한 거래 SSE는 쿠키를 포함해야 합니다.

```javascript
const source = new EventSource(`/api/v1/trades/${tradeId}/events`, {
  withCredentials: true
});
```

### 9.2 이벤트 형식

SSE의 `data`는 `ApiResponse`로 감싸지 않은 원본 JSON입니다.

#### `auction-state`

```json
{
  "auctionId": 1,
  "revision": 3,
  "auctionType": "UP",
  "status": "BID_ONGOING",
  "currentPrice": 35000,
  "bidCount": 12
}
```

#### `bid-created`

```json
{
  "entryId": "BID:15",
  "bidder": "입*왕",
  "amount": 35000,
  "biddedAt": 1786857000000
}
```

#### `bid-history-snapshot`

```json
{
  "bidCount": 12,
  "bidLog": []
}
```

#### `trade-state`

```json
{
  "tradeId": 10,
  "auctionId": 1,
  "status": "CONFIRMED"
}
```

#### `heartbeat`

`heartbeat`의 data는 객체가 아니라 DB 서버 시각을 나타내는 epoch milliseconds 숫자입니다.

```text
event:heartbeat
retry:3000
data:1786857000000
```

### 9.3 연결 동작

- 기본 heartbeat 간격은 15초입니다.
- 기본 연결 timeout은 300초입니다.
- 서버가 전송하는 재연결 대기 시간은 3초입니다.
- 서버는 SSE `id`와 `Last-Event-ID` 복구를 사용하지 않습니다.
- 재연결하면 서버가 현재 상태 snapshot을 다시 전송합니다.
- 거래 상태 이벤트에는 판매자 연락처가 포함되지 않습니다. 상태가 변경되면 거래 상세 API를 다시 조회해야 합니다.
- 구독 파라미터 오류는 빈 본문의 `400`, 존재하지 않는 리소스는 빈 본문의 `404`, 거래 참여자 외 접근은 빈 본문의 `403`, 연결 한도 초과는 빈 본문의 `503`으로 응답합니다.
- 거래 SSE에 세션 쿠키가 없거나 세션을 검증할 수 없으면 인증 필터가 일반 JSON 형식의 `401` 또는 `503`을 반환합니다.

클라이언트는 `revision`이 현재 화면에 반영한 값보다 큰 `auction-state`만 적용하면 오래된 상태로 되돌아가는 것을 방지할 수 있습니다.

---

## 10. Health API

```http
GET /api/v1/health
```

인증 없이 호출할 수 있습니다.

```json
{
  "success": true,
  "data": "UP",
  "error": null
}
```

---

## 11. 현재 제공하지 않는 API

Notion의 초기 명세에 있었더라도 현재 `dev`에는 다음 API가 구현되어 있지 않습니다.

- 경매 수정·삭제 API
- 외부 결제 API
- 배송지·배송 상태 API
- 취소·환불·관리자 환불 API
- 이미지 업로드 완료 알림 API
- cursor와 `nextCursor`를 사용하는 페이지네이션
- 하향 경매 일반입찰 API

경매는 공개 후 수정하거나 삭제할 수 없으며, 결제 대신 내부 포인트와 보증금으로 거래 금액을 정산합니다.

---

## 12. 주요 호출 흐름

### 12.1 회원가입과 로그인

```text
이메일·닉네임 중복 확인
→ 회원가입
→ 인증 메일 발송
→ 이메일 토큰 확인
→ 로그인
→ JSESSIONID를 포함하여 인증 API 호출
```

### 12.2 경매 등록

```text
경매 이미지 draft 발급
→ Presigned URL 발급
→ S3 직접 업로드
→ 경매 등록
→ 경매 상세 또는 SSE 구독
```

### 12.3 입찰과 거래

```text
경매 상세·입찰 이력 조회
→ 경매 SSE 구독
→ 입찰 또는 즉시구매
→ 입찰한 경우 경매 종료와 낙찰 결정 대기
→ 거래 상세 조회
→ 거래 SSE 구독
→ 구매자 확정
→ 판매자 완료 확정
```
