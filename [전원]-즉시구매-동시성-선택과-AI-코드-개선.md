# 즉시구매 동시성 선택과 AI 코드 개선

<aside>
🎯

이 문서의 핵심은 “즉시구매를 구현했다”가 아니다. **동시성 제어 후보를 비교해 왜 DB 조건부 UPDATE를 선택했는지**, 그리고 **AI가 생성한 코드에서 어떤 문제를 발견해 실제 흐름과 쿼리를 어떻게 바꿨는지**를 기록한다.

AI는 드라이버처럼 코드를 작성했지만, 문제 정의·불변식·선택지 비교·코드 수정·검증 기준은 세 명이 함께 결정했다.

</aside>

| 항목 | 내용 |
| --- | --- |
| 참여자 | 김근성, 허찬욱, 노승억 |
| 대상 | 하향 경매 즉시구매 |
| 최종 선택 | DB 시각 · 포인트 조건부 UPDATE · 경매 상태 CAS UPDATE · 단일 트랜잭션 |
| 주요 수정 | 경매 선점 후 포인트 처리 → 포인트 선검증 후 경매 CAS · 불필요한 flush 제거 · 벌크 UPDATE 이후 stale 엔티티 재사용 차단 · 잠금 순서 통일 |

---

## 1. 문제

하향 경매의 즉시구매에는 서로 다른 정합성 문제가 한 요청에 겹쳐 있다.

- 현재가는 저장된 고정값이 아니라 DB 기준 시각으로 계산한다.
- 특정 가격에 도달하면 여러 사용자가 같은 경매를 동시에 구매한다.
- 구매와 마감 스케줄러가 같은 경매 상태를 동시에 변경할 수 있다.
- 구매자의 잔액 차감과 경매 완료가 함께 성공하거나 함께 롤백돼야 한다.
- 더블 클릭과 네트워크 재시도로 동일 요청이 여러 번 들어올 수 있다.
- 서버가 여러 대이므로 JVM 내부 락만으로는 정합성을 보장할 수 없다.

필요한 것은 단순히 “락을 건다”가 아니라 다음 불변식을 가장 작은 임계 구역으로 보장하는 설계였다.

1. `OPEN`이며 종료 시각 이전인 경매만 구매할 수 있다.
2. 하나의 경매에는 한 명의 낙찰자만 존재한다.
3. 잔액이 부족한 요청은 경매 상태를 선점하지 않는다.
4. 포인트 이동 뒤 경매 완료가 실패하면 포인트도 원상 복구된다.
5. 완료된 경매는 영속성 컨텍스트의 오래된 값 때문에 다시 `OPEN`으로 돌아가지 않는다.
6. 같은 멱등 요청으로 포인트와 거래가 두 번 생성되지 않는다.

---

## 2. 락 선택

### 후보 비교

| 후보 | 동작 | 장점 | 즉시구매에서의 문제 | 판단 |
| --- | --- | --- | --- | --- |
| `synchronized` / `ReentrantLock` | JVM 내부에서 요청을 직렬화한다. | 구현이 단순하다. | 서버 A의 락을 서버 B가 알 수 없다. 스케일 아웃 시 정합성이 깨진다. | 제외 |
| 비관적 락 | `SELECT ... FOR UPDATE`로 경매 행을 먼저 잠근 뒤 검증하고 변경한다. | 한 트랜잭션씩 명확하게 처리할 수 있다. | 낙찰자는 한 명인데 패자까지 락을 얻기 위해 기다린다. 경매 행을 잠근 채 가격 계산·잔액 처리·거래 생성을 수행하면 핫 로우의 점유 시간이 길어진다. | 제외 |
| JPA 낙관적 락 | `@Version`을 읽고 `WHERE id = ? AND version = ?`로 갱신한다. | 평소 충돌이 적으면 락 대기 없이 처리하기 좋다. | 이 기능은 특정 가격에서 충돌이 예상된다. 패자는 `OptimisticLockException`을 받고, 재시도해도 이미 낙찰자가 정해져 의미가 없다. 상태·마감 조건보다 버전 충돌이 오류의 중심이 된다. | 제외 |
| 분산 락 | Redis·Redisson 등에서 경매 ID 기준 락을 얻는다. | DB 앞단에서 요청 수를 줄일 수 있다. | 락 TTL, 소유권, Redis 장애까지 정합성 문제로 편입된다. 최종 데이터는 DB에 있으므로 DB 조건도 다시 필요하다. | 정합성의 1차 수단으로 제외 |
| 메시지 큐 | 구매 요청을 큐에 넣고 단일 컨슈머가 직렬 처리한다. | 순서를 명시적으로 만들 수 있다. | 동기 구매 API가 비동기 처리로 바뀐다. 지연, 중복 소비, 장애 복구, 아웃박스까지 추가된다. | 현재 규모에 과함 |
| 조건부 UPDATE | 상태와 마감 조건을 `WHERE`에 넣고 영향받은 행 수로 성공 여부를 판단한다. | 조회와 상태 변경을 한 문장에 묶고, 비즈니스 조건 자체가 동시성 제어 조건이 된다. | 동일 행에 트래픽이 몰리면 DB row lock 대기는 여전히 발생한다. | 선택 |

### CAS 선택

**경매의 현재 상태를 비교하고 조건이 유지될 때만 상태를 바꾸는 SQL 조건부 UPDATE**다.

```sql
UPDATE auction
SET status       = 'COMPLETED',
    buyer_id     = :buyerId,
    completed_at = CURRENT_TIMESTAMP(6)
WHERE auction_id = :auctionId
  AND status = 'OPEN'
  AND ended_at > CURRENT_TIMESTAMP(6);
```

- 영향받은 행이 `1`이면 해당 요청이 승자다.
- 영향받은 행이 `0`이면 이미 구매됐거나, 종료됐거나, 존재하지 않는 경매다.
- 서버가 여러 대여도 모든 요청은 같은 DB 행과 조건을 기준으로 경쟁한다.
- 조회 후 변경하는 두 단계가 아니라 한 SQL 안에서 조건 확인과 상태 전이를 수행한다.
- 마감 스케줄러도 `WHERE status = 'OPEN'`을 포함한 조건부 UPDATE를 사용하면 구매와 종료 중 한 쪽만 성공한다.

<aside>
⚠️

CAS라고 해서 DB 락이 사라지는 것은 아니다. 선행 트랜잭션이 행을 잡고 있으면 후속 UPDATE도 기다릴 수 있다. 다만 비관적 락처럼 패자가 경매 행을 획득한 뒤 애플리케이션 로직 전체를 수행하지 않고, 락을 얻은 시점에 조건을 다시 평가해 빠르게 `0 rows`로 끝낸다.

</aside>

### 왜 버전 락이 아닌가

`@Version`은 “내가 읽은 뒤 누군가 이 엔티티를 바꿨는가”를 검증한다. 즉시구매가 정말 묻고 싶은 것은 버전이 아니라 다음 조건이다.

```
현재 상태가 OPEN인가?
현재 DB 시각이 종료 시각 이전인가?
이 요청이 상태를 COMPLETED로 바꾼 첫 요청인가?
```

조건부 UPDATE는 이 질문을 그대로 SQL에 표현한다. 충돌을 예외로 변환한 뒤 다시 비즈니스 오류로 해석할 필요도 없다. 실패 사유를 세분화해야 한다면 CAS 실패 후 별도 조회를 수행할 수 있지만, **정합성의 기준은 첫 UPDATE 한 문장에 남긴다.**

---

## 3. AI 초안

AI가 처음 작성한 흐름을 단순화하면 다음과 같았다.

```java
@Transactional
public void buyNow(Long auctionId, Long buyerId) {
    // 1. 경매를 먼저 완료 상태로 변경
    int completed = auctionRepository.completeForBuyNow(auctionId, buyerId);
    if (completed == 0) {
        throw new BuyNowFailedException();
    }

    // 2. 그 다음 구매자 포인트 잠금
    int moved = memberRepository.movePointToLockedIfEnough(buyerId, finalPrice);
    if (moved == 0) {
        throw new InsufficientPointException();
    }

    // 3. 즉시 DB 반영
    tradeRepository.saveAndFlush(trade);
}
```

경매 UPDATE에는 다음 설정도 포함돼 있었다.

```java
@Modifying(flushAutomatically = true)
@Query("...")
int completeForBuyNow(...);
```

기능 테스트만 보면 트랜잭션 롤백 때문에 동작할 수 있다. 그러나 동시 요청, 실제 SQL 실행 순서, 영속성 컨텍스트까지 보면 여러 문제가 남는다.

---

## 4. 코드 수정

### 4.1 처리 순서

#### 발견

AI 코드는 가장 경쟁이 심한 `auction` 행을 먼저 변경한 뒤 구매자의 잔액을 확인했다.

잔액이 부족한 사용자도 일단 경매 행 UPDATE를 시도하므로 다음 문제가 생긴다.

- 구매 자격이 없는 요청이 핫 로우 락을 먼저 점유한다.
- 정상 구매자는 앞선 실패 요청의 롤백을 기다릴 수 있다.
- 경매 행을 잡고 있는 트랜잭션의 수행 시간이 길어진다.
- 트랜잭션 경계나 예외 처리에 실수가 생기면 완료 상태와 금액 잠금이 분리될 위험이 커진다.

#### 수정

구매자 포인트를 먼저 조건부 UPDATE하고, 성공한 요청만 경매 CAS에 진입하도록 순서를 바꿨다.

```java
@Transactional
public BuyNowResult buyNow(Long auctionId, Long buyerId) {
    LocalDateTime priceCalculatedAt = timeRepository.currentDatabaseTime();
    long finalPrice = priceCalculator.calculate(auctionId, priceCalculatedAt);

    int moved = memberRepository.movePointToLockedIfEnough(buyerId, finalPrice);
    if (moved == 0) {
        throw new InsufficientPointException();
    }

    int completed = auctionRepository.completeForBuyNow(auctionId, buyerId);
    if (completed == 0) {
        throw new BuyNowUnavailableException();
    }

    tradeRepository.save(Trade.confirmed(auctionId, buyerId, finalPrice));
    return BuyNowResult.success(finalPrice);
}
```

포인트 이동 성공 후 경매 CAS가 실패해도 두 UPDATE가 같은 트랜잭션 안에 있으므로 포인트 이동까지 롤백된다. 반대로 잔액이 부족하면 경매 행에 접근하지 않고 즉시 실패한다.

#### 선택의 비용

이제 즉시구매의 잠금 순서는 `Member → Auction`이다. 입찰 기능이 `Auction → Member` 순서로 처리되면 다음 ABBA 데드락이 가능하다.

```
트랜잭션 A: Member 잠금 → Auction 대기
트랜잭션 B: Auction 잠금 → Member 대기
```

따라서 **포인트와 경매를 함께 변경하는 모든 기능의 전역 잠금 순서를 `Member → Auction`으로 통일**한다. 즉시구매에는 반영했고, 입찰 구현에도 같은 순서를 적용해야 한다.

### 4.2 자동 flush

#### 발견

`@Modifying(flushAutomatically = true)`는 벌크 UPDATE 직전에 영속성 컨텍스트의 모든 변경을 DB로 내보낸다. AI는 “안전하게 먼저 반영한다”는 이유로 이를 추가했지만, 현재 흐름에서 벌크 쿼리가 앞선 dirty checking 결과에 의존하지 않았다.

오히려 다음 문제가 생긴다.

- 의도하지 않은 UPDATE가 경매 CAS보다 먼저 실행된다.
- SQL 순서와 락 획득 시점이 코드에서 보이는 순서와 달라진다.
- 아직 커밋할 필요가 없는 엔티티까지 flush돼 임계 구역이 길어진다.
- 처리 순서를 `Member → Auction`으로 바꿨을 때 포인트 변경이 예상보다 일찍 DB에 반영된다.

#### 수정

불필요한 자동 flush를 제거하고, 저장도 즉시 flush가 필요하지 않은 `save`로 바꿨다.

```java
// 수정 전
@Modifying(flushAutomatically = true)
int completeForBuyNow(...);

tradeRepository.saveAndFlush(trade);
```

```java
// 수정 후
@Modifying
int completeForBuyNow(...);

tradeRepository.save(trade);
```

트랜잭션 커밋 시점의 flush에 맡겨도 원자성은 동일하다. 명시적 `flush()`는 뒤이어 실행할 쿼리가 영속성 컨텍스트의 미반영 변경을 반드시 조회해야 하는 경우에만 사용한다.

### 4.3 stale 엔티티

#### 발견

JPQL·네이티브 벌크 UPDATE는 DB를 직접 바꾸고 영속성 컨텍스트를 갱신하지 않는다.

```
DB의 Auction.status        = COMPLETED
영속성 컨텍스트의 status = OPEN
```

이 상태에서 같은 트랜잭션이 기존 `Auction` 엔티티를 수정하면 dirty checking이 오래된 `OPEN` 값을 다시 DB에 덮어쓸 수 있다. 즉 “종료 상태는 되돌릴 수 없다”는 불변식이 코드 한 줄 추가로 깨질 수 있다.

#### 수정

벌크 UPDATE의 결과는 엔티티 상태가 아니라 `affected rows`로만 판단하도록 서비스 흐름을 정리했다.

- 조회한 `Auction`은 가격 계산과 검증을 위한 스냅샷으로만 사용한다.
- CAS 실행 이후 기존 `Auction`을 다시 변경하거나 `save`하지 않는다.
- 변경 결과가 필요하면 기존 엔티티를 믿지 않고 새로 조회한다.
- 향후 같은 트랜잭션에서 관리 엔티티를 반드시 다시 사용해야 한다면 그때 `clearAutomatically = true`, `EntityManager.clear()` 또는 `refresh()`를 선택한다.

`clearAutomatically = true`를 무조건 추가하지 않은 이유도 있다. 전체 영속성 컨텍스트를 비우면 같은 트랜잭션에서 관리하던 `Member`, `Trade`까지 detach될 수 있다. 현재는 **CAS 이후 엔티티 재사용 금지**가 더 작은 수정이었다.

현재 흐름에서는 벌크 UPDATE 뒤 기존 경매 엔티티를 건드리지 않았을 때 `COMPLETED → OPEN` 회귀 UPDATE가 발생하지 않음을 통합 테스트로 확인했다. 이후 서비스 로직이 바뀌면 이 테스트가 회귀를 잡는다.

### 4.4 시각 원천

#### 발견

AI 초안에는 시각이 세 번 조회되는 경로가 있었다.

```
t1: 경매 검증용 DB 시각
t2: 가격 계산·완료 기록용 DB 시각
t3: CAS WHERE 절의 CURRENT_TIMESTAMP(6)
```

`t1 ≤ t2 ≤ t3`이므로 마감 게이트 자체는 안전했지만, DB 왕복이 중복되고 기록 시각과 실제 상태 변경 시각이 달라질 수 있었다.

#### 수정

시각의 역할을 둘로 명확히 나눴다.

1. 가격 계산에는 한 번 조회한 DB 시각을 사용한다.
2. 실제 마감 통과 여부와 `completed_at`은 같은 CAS UPDATE 안의 `CURRENT_TIMESTAMP(6)`로 결정한다.

검증용과 가격 계산용으로 DB 시각을 반복 조회하지 않는다. 최종 상태를 바꾸는 순간의 시각은 애플리케이션이 넘긴 JVM 시간이 아니라 DB가 기록한다.

<aside>
💡

가격 계산 시각과 실제 CAS 시각 사이에는 짧은 차이가 남는다. 두 시각을 완전히 동일하게 해야 하는 정책이라면 가격 계산까지 같은 SQL 안으로 옮기거나 Quote를 발급해야 한다. 현재 설계는 마감 이후 구매를 허용하지 않는 것을 우선하고, 가격 경계는 별도 테스트로 검증한다.

</aside>

### 4.5 도메인 오해

#### 발견

AI는 즉시구매를 일반 경매 기능으로 확장해 다음 조건을 제안했다.

- `BID_ONGOING`에서도 즉시구매 허용
- 즉시구매가가 현재 최고 입찰가보다 높은지 검증

그러나 우리 정책에서 즉시구매는 하향 경매의 `OPEN` 상태에만 존재한다. 첫 입찰이 발생해 `BID_ONGOING`이 된 상향 경매에는 같은 즉시구매 규칙을 적용하지 않는다.

#### 수정

검증과 CAS 조건을 `status = 'OPEN'`으로 제한했다. 필요하지 않은 최고 입찰가 검증을 제거하고, AI가 임의로 넓힌 상태 전이를 도메인 정책에 맞게 축소했다.

이는 컴파일 오류가 아니라 **정상 실행되지만 잘못된 비즈니스 규칙을 구현하는 오류**였다. AI 코드에서 가장 먼저 확인해야 할 것이 문법보다 불변식인 이유다.

### 4.6 멱등키 범위

#### 발견

AI 초안은 `idempotency_key` 단독으로 UNIQUE를 걸었다. 이 구조에서는 다른 사용자가 우연히 같은 키를 사용하거나 짧은 키를 먼저 선점하면 정상 사용자의 구매가 `IDEMPOTENCY_KEY_REUSED`로 거절된다.

#### 수정

유일성 범위를 사용자와 키의 조합으로 바꿨다.

```sql
UNIQUE KEY uk_buy_now_idempotency (
    buyer_id,
    idempotency_key
);
```

같은 사용자의 같은 요청만 중복으로 판단한다. 멱등 기록은 영구 데이터가 아니므로 운영 정책에 따라 약 24시간 이후 정리한다.

---

## 5. 최종 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant A as BuyNow Service
    participant D as MySQL

    C->>A: 즉시구매 요청 + Idempotency-Key
    A->>D: 멱등키 확인
    A->>D: 가격 계산용 DB 시각 조회
    A->>A: 최종 가격 계산
    A->>D: Member 포인트 조건부 이동

    alt 잔액 부족 또는 비활성 사용자
        D-->>A: affected rows = 0
        A-->>C: 구매 불가
    else 포인트 이동 성공
        D-->>A: affected rows = 1
        A->>D: Auction OPEN → COMPLETED CAS

        alt 이미 구매됨 또는 종료됨
            D-->>A: affected rows = 0
            A->>D: 트랜잭션 롤백
            A-->>C: 구매 실패
        else 단일 승자
            D-->>A: affected rows = 1
            A->>D: 거래·멱등 결과 저장
            A->>D: 커밋
            A-->>C: 구매 성공
        end
    end
```

커밋 이후에만 낙찰 SSE 이벤트를 발행한다. SSE는 정합성을 결정하지 않고 커밋된 결과를 전달한다. 서버가 여러 대라면 인스턴스별 SSE 연결에 동일 이벤트를 전달하기 위한 Redis Pub/Sub 등이 별도로 필요하다.

---

## 6. 검증

### 확인한 항목

- 벌크 UPDATE 이후 기존 `Auction`을 다시 수정하지 않는 현재 흐름에서 상태 회귀 UPDATE가 발생하지 않음을 통합 테스트로 확인했다.
- 잔액 부족은 `available_point >= finalPrice` 조건부 UPDATE의 `0 rows`로 판별한다.
- 경매 완료 여부는 CAS의 `affected rows`로 판별한다.
- 경매 CAS 실패 시 앞선 포인트 이동도 같은 트랜잭션에서 롤백되는 구조다.

### 추가 검증

- 동일 경매에 100개 동시 요청을 보내 성공 응답과 낙찰자가 정확히 한 명인지 확인한다.
- 잔액 부족 사용자와 정상 사용자가 동시에 요청했을 때 부족 사용자가 경매 행을 먼저 점유하지 않는지 확인한다.
- 종료 직전·정확히 종료 시각·종료 직후 요청을 나눠 `ended_at > CURRENT_TIMESTAMP(6)` 경계를 검증한다.
- 동일 사용자의 동일 멱등키 재요청은 기존 결과를 반환하고 포인트가 한 번만 이동하는지 확인한다.
- 서로 다른 사용자의 같은 문자열 멱등키는 서로 방해하지 않는지 확인한다.
- 입찰과 즉시구매가 동시에 `Member`, `Auction`을 수정할 때 잠금 순서가 역전되지 않는지 확인한다.
- 데드락, lock wait timeout, CAS 실패율, p95·p99 지연을 함께 관측한다.

---

## 7. 트레이드오프

### DB 핫 로우

조건부 UPDATE도 동일 경매 행에 요청이 몰리면 DB에서 직렬화된다. 현재 선택은 락을 없애는 것이 아니라 **정합성의 최종 중재자를 DB 한 곳으로 줄이고 임계 구역을 짧게 만드는 것**이다.

트래픽이 더 커지면 Redis 플래그나 rate limiting으로 명백한 패자를 앞단에서 거를 수 있다. 다만 이는 부하 완화 수단이며, 최종 CAS를 제거하지 않는다.

### Member 선처리

`Member → Auction` 순서는 잔액 부족 요청을 빠르게 제거하지만, 한 사용자가 여러 경매를 동시에 구매하면 `Member` 행이 병목이 된다. 이는 같은 잔액을 동시에 차감할 수 없다는 요구사항에서 발생하는 의도된 직렬화다.

### 실패 사유

CAS `0 rows`만으로는 이미 구매됨, 종료됨, 없는 경매를 즉시 구분할 수 없다. 정확한 오류 메시지가 필요하면 실패 후 조회를 한 번 더 수행한다. 다만 두 번째 조회는 설명을 위한 것이며 성공 여부를 뒤집는 정합성 판단에는 사용하지 않는다.

---

## 8. 결과

이번 작업에서 AI가 만든 코드를 단순히 정리한 것이 아니라 다음 판단과 수정을 수행했다.

- 비관적 락, JPA 낙관적 락, 분산 락, 메시지 큐, 조건부 UPDATE를 비교했다.
- 충돌이 예외가 아니라 정상적으로 예상되는 도메인이라는 점을 근거로 `@Version` 대신 비즈니스 조건 CAS를 선택했다.
- 잔액이 없는 사용자가 경매 핫 로우를 먼저 잡던 흐름을 `Member → Auction`으로 변경했다.
- 순서 변경 이후 발생할 수 있는 기능 간 ABBA 데드락까지 찾아 전역 잠금 순서를 정의했다.
- AI가 과하게 넣은 `flushAutomatically`와 `saveAndFlush`를 제거해 SQL 실행 순서와 임계 구역을 단순화했다.
- 벌크 UPDATE가 영속성 컨텍스트를 우회한다는 점을 확인하고 stale 엔티티를 다시 저장하지 않는 규칙과 회귀 테스트를 남겼다.
- AI가 임의로 확장한 `BID_ONGOING` 즉시구매 규칙을 실제 도메인 정책에 맞게 제거했다.
- 전역 멱등키 UNIQUE를 `(buyer_id, idempotency_key)`로 좁혀 사용자 간 충돌을 막았다.

<aside>
✅

결과적으로 즉시구매의 정합성을 애플리케이션 인스턴스나 AI가 만든 제어 흐름에 맡기지 않고, **DB 조건부 UPDATE·트랜잭션 롤백·잠금 순서·영속성 컨텍스트 규칙**으로 설명할 수 있는 구조를 만들었다.

</aside>

---

## 원본

- [즉시구매-1](https://app.notion.com/p/1-3ad6b34e4aac80f89577df982e24ad85?pvs=21)
- [즉시구매 - 2](https://app.notion.com/p/2-3ae6b34e4aac8057b0dbc2fc6a191498?pvs=21)

<aside>
🎯

이 문서의 핵심은 “즉시구매를 구현했다”가 아니다. **동시성 제어 후보를 비교해 왜 DB 조건부 UPDATE를 선택했는지**, 그리고 **AI가 생성한 코드에서 어떤 문제를 발견해 실제 흐름과 쿼리를 어떻게 바꿨는지**를 기록한다.

AI는 드라이버처럼 코드를 작성했지만, 문제 정의·불변식·선택지 비교·코드 수정·검증 기준은 세 명이 함께 결정했다.

</aside>

| 항목 | 내용 |
| --- | --- |
| 참여자 | 김근성, 허찬욱, 노승억 |
| 대상 | 하향 경매 즉시구매 |
| 최종 선택 | DB 시각 · 포인트 조건부 UPDATE · 경매 상태 CAS UPDATE · 단일 트랜잭션 |
| 주요 수정 | 경매 선점 후 포인트 처리 → 포인트 선검증 후 경매 CAS · 불필요한 flush 제거 · 벌크 UPDATE 이후 stale 엔티티 재사용 차단 · 잠금 순서 통일 |

---

## 1. 문제

하향 경매의 즉시구매에는 서로 다른 정합성 문제가 한 요청에 겹쳐 있다.

- 현재가는 저장된 고정값이 아니라 DB 기준 시각으로 계산한다.
- 특정 가격에 도달하면 여러 사용자가 같은 경매를 동시에 구매한다.
- 구매와 마감 스케줄러가 같은 경매 상태를 동시에 변경할 수 있다.
- 구매자의 잔액 차감과 경매 완료가 함께 성공하거나 함께 롤백돼야 한다.
- 더블 클릭과 네트워크 재시도로 동일 요청이 여러 번 들어올 수 있다.
- 서버가 여러 대이므로 JVM 내부 락만으로는 정합성을 보장할 수 없다.

필요한 것은 단순히 “락을 건다”가 아니라 다음 불변식을 가장 작은 임계 구역으로 보장하는 설계였다.

1. `OPEN`이며 종료 시각 이전인 경매만 구매할 수 있다.
2. 하나의 경매에는 한 명의 낙찰자만 존재한다.
3. 잔액이 부족한 요청은 경매 상태를 선점하지 않는다.
4. 포인트 이동 뒤 경매 완료가 실패하면 포인트도 원상 복구된다.
5. 완료된 경매는 영속성 컨텍스트의 오래된 값 때문에 다시 `OPEN`으로 돌아가지 않는다.
6. 같은 멱등 요청으로 포인트와 거래가 두 번 생성되지 않는다.

---

## 2. 락 선택

### 후보 비교

| 후보 | 동작 | 장점 | 즉시구매에서의 문제 | 판단 |
| --- | --- | --- | --- | --- |
| `synchronized` / `ReentrantLock` | JVM 내부에서 요청을 직렬화한다. | 구현이 단순하다. | 서버 A의 락을 서버 B가 알 수 없다. 스케일 아웃 시 정합성이 깨진다. | 제외 |
| 비관적 락 | `SELECT ... FOR UPDATE`로 경매 행을 먼저 잠근 뒤 검증하고 변경한다. | 한 트랜잭션씩 명확하게 처리할 수 있다. | 낙찰자는 한 명인데 패자까지 락을 얻기 위해 기다린다. 경매 행을 잠근 채 가격 계산·잔액 처리·거래 생성을 수행하면 핫 로우의 점유 시간이 길어진다. | 제외 |
| JPA 낙관적 락 | `@Version`을 읽고 `WHERE id = ? AND version = ?`로 갱신한다. | 평소 충돌이 적으면 락 대기 없이 처리하기 좋다. | 이 기능은 특정 가격에서 충돌이 예상된다. 패자는 `OptimisticLockException`을 받고, 재시도해도 이미 낙찰자가 정해져 의미가 없다. 상태·마감 조건보다 버전 충돌이 오류의 중심이 된다. | 제외 |
| 분산 락 | Redis·Redisson 등에서 경매 ID 기준 락을 얻는다. | DB 앞단에서 요청 수를 줄일 수 있다. | 락 TTL, 소유권, Redis 장애까지 정합성 문제로 편입된다. 최종 데이터는 DB에 있으므로 DB 조건도 다시 필요하다. | 정합성의 1차 수단으로 제외 |
| 메시지 큐 | 구매 요청을 큐에 넣고 단일 컨슈머가 직렬 처리한다. | 순서를 명시적으로 만들 수 있다. | 동기 구매 API가 비동기 처리로 바뀐다. 지연, 중복 소비, 장애 복구, 아웃박스까지 추가된다. | 현재 규모에 과함 |
| 조건부 UPDATE | 상태와 마감 조건을 `WHERE`에 넣고 영향받은 행 수로 성공 여부를 판단한다. | 조회와 상태 변경을 한 문장에 묶고, 비즈니스 조건 자체가 동시성 제어 조건이 된다. | 동일 행에 트래픽이 몰리면 DB row lock 대기는 여전히 발생한다. | 선택 |

### CAS 선택

**경매의 현재 상태를 비교하고 조건이 유지될 때만 상태를 바꾸는 SQL 조건부 UPDATE**다.

```sql
UPDATE auction
SET status       = 'COMPLETED',
    buyer_id     = :buyerId,
    completed_at = CURRENT_TIMESTAMP(6)
WHERE auction_id = :auctionId
  AND status = 'OPEN'
  AND ended_at > CURRENT_TIMESTAMP(6);
```

- 영향받은 행이 `1`이면 해당 요청이 승자다.
- 영향받은 행이 `0`이면 이미 구매됐거나, 종료됐거나, 존재하지 않는 경매다.
- 서버가 여러 대여도 모든 요청은 같은 DB 행과 조건을 기준으로 경쟁한다.
- 조회 후 변경하는 두 단계가 아니라 한 SQL 안에서 조건 확인과 상태 전이를 수행한다.
- 마감 스케줄러도 `WHERE status = 'OPEN'`을 포함한 조건부 UPDATE를 사용하면 구매와 종료 중 한 쪽만 성공한다.

<aside>
⚠️

CAS라고 해서 DB 락이 사라지는 것은 아니다. 선행 트랜잭션이 행을 잡고 있으면 후속 UPDATE도 기다릴 수 있다. 다만 비관적 락처럼 패자가 경매 행을 획득한 뒤 애플리케이션 로직 전체를 수행하지 않고, 락을 얻은 시점에 조건을 다시 평가해 빠르게 `0 rows`로 끝낸다.

</aside>

### 왜 버전 락이 아닌가

`@Version`은 “내가 읽은 뒤 누군가 이 엔티티를 바꿨는가”를 검증한다. 즉시구매가 정말 묻고 싶은 것은 버전이 아니라 다음 조건이다.

```
현재 상태가 OPEN인가?
현재 DB 시각이 종료 시각 이전인가?
이 요청이 상태를 COMPLETED로 바꾼 첫 요청인가?
```

조건부 UPDATE는 이 질문을 그대로 SQL에 표현한다. 충돌을 예외로 변환한 뒤 다시 비즈니스 오류로 해석할 필요도 없다. 실패 사유를 세분화해야 한다면 CAS 실패 후 별도 조회를 수행할 수 있지만, **정합성의 기준은 첫 UPDATE 한 문장에 남긴다.**

---

## 3. AI 초안

AI가 처음 작성한 흐름을 단순화하면 다음과 같았다.

```java
@Transactional
public void buyNow(Long auctionId, Long buyerId) {
    // 1. 경매를 먼저 완료 상태로 변경
    int completed = auctionRepository.completeForBuyNow(auctionId, buyerId);
    if (completed == 0) {
        throw new BuyNowFailedException();
    }

    // 2. 그 다음 구매자 포인트 잠금
    int moved = memberRepository.movePointToLockedIfEnough(buyerId, finalPrice);
    if (moved == 0) {
        throw new InsufficientPointException();
    }

    // 3. 즉시 DB 반영
    tradeRepository.saveAndFlush(trade);
}
```

경매 UPDATE에는 다음 설정도 포함돼 있었다.

```java
@Modifying(flushAutomatically = true)
@Query("...")
int completeForBuyNow(...);
```

기능 테스트만 보면 트랜잭션 롤백 때문에 동작할 수 있다. 그러나 동시 요청, 실제 SQL 실행 순서, 영속성 컨텍스트까지 보면 여러 문제가 남는다.

---

## 4. 코드 수정

### 4.1 처리 순서

#### 발견

AI 코드는 가장 경쟁이 심한 `auction` 행을 먼저 변경한 뒤 구매자의 잔액을 확인했다.

잔액이 부족한 사용자도 일단 경매 행 UPDATE를 시도하므로 다음 문제가 생긴다.

- 구매 자격이 없는 요청이 핫 로우 락을 먼저 점유한다.
- 정상 구매자는 앞선 실패 요청의 롤백을 기다릴 수 있다.
- 경매 행을 잡고 있는 트랜잭션의 수행 시간이 길어진다.
- 트랜잭션 경계나 예외 처리에 실수가 생기면 완료 상태와 금액 잠금이 분리될 위험이 커진다.

#### 수정

구매자 포인트를 먼저 조건부 UPDATE하고, 성공한 요청만 경매 CAS에 진입하도록 순서를 바꿨다.

```java
@Transactional
public BuyNowResult buyNow(Long auctionId, Long buyerId) {
    LocalDateTime priceCalculatedAt = timeRepository.currentDatabaseTime();
    long finalPrice = priceCalculator.calculate(auctionId, priceCalculatedAt);

    int moved = memberRepository.movePointToLockedIfEnough(buyerId, finalPrice);
    if (moved == 0) {
        throw new InsufficientPointException();
    }

    int completed = auctionRepository.completeForBuyNow(auctionId, buyerId);
    if (completed == 0) {
        throw new BuyNowUnavailableException();
    }

    tradeRepository.save(Trade.confirmed(auctionId, buyerId, finalPrice));
    return BuyNowResult.success(finalPrice);
}
```

포인트 이동 성공 후 경매 CAS가 실패해도 두 UPDATE가 같은 트랜잭션 안에 있으므로 포인트 이동까지 롤백된다. 반대로 잔액이 부족하면 경매 행에 접근하지 않고 즉시 실패한다.

#### 선택의 비용

이제 즉시구매의 잠금 순서는 `Member → Auction`이다. 입찰 기능이 `Auction → Member` 순서로 처리되면 다음 ABBA 데드락이 가능하다.

```
트랜잭션 A: Member 잠금 → Auction 대기
트랜잭션 B: Auction 잠금 → Member 대기
```

따라서 **포인트와 경매를 함께 변경하는 모든 기능의 전역 잠금 순서를 `Member → Auction`으로 통일**한다. 즉시구매에는 반영했고, 입찰 구현에도 같은 순서를 적용해야 한다.

### 4.2 자동 flush

#### 발견

`@Modifying(flushAutomatically = true)`는 벌크 UPDATE 직전에 영속성 컨텍스트의 모든 변경을 DB로 내보낸다. AI는 “안전하게 먼저 반영한다”는 이유로 이를 추가했지만, 현재 흐름에서 벌크 쿼리가 앞선 dirty checking 결과에 의존하지 않았다.

오히려 다음 문제가 생긴다.

- 의도하지 않은 UPDATE가 경매 CAS보다 먼저 실행된다.
- SQL 순서와 락 획득 시점이 코드에서 보이는 순서와 달라진다.
- 아직 커밋할 필요가 없는 엔티티까지 flush돼 임계 구역이 길어진다.
- 처리 순서를 `Member → Auction`으로 바꿨을 때 포인트 변경이 예상보다 일찍 DB에 반영된다.

#### 수정

불필요한 자동 flush를 제거하고, 저장도 즉시 flush가 필요하지 않은 `save`로 바꿨다.

```java
// 수정 전
@Modifying(flushAutomatically = true)
int completeForBuyNow(...);

tradeRepository.saveAndFlush(trade);
```

```java
// 수정 후
@Modifying
int completeForBuyNow(...);

tradeRepository.save(trade);
```

트랜잭션 커밋 시점의 flush에 맡겨도 원자성은 동일하다. 명시적 `flush()`는 뒤이어 실행할 쿼리가 영속성 컨텍스트의 미반영 변경을 반드시 조회해야 하는 경우에만 사용한다.

### 4.3 stale 엔티티

#### 발견

JPQL·네이티브 벌크 UPDATE는 DB를 직접 바꾸고 영속성 컨텍스트를 갱신하지 않는다.

```
DB의 Auction.status        = COMPLETED
영속성 컨텍스트의 status = OPEN
```

이 상태에서 같은 트랜잭션이 기존 `Auction` 엔티티를 수정하면 dirty checking이 오래된 `OPEN` 값을 다시 DB에 덮어쓸 수 있다. 즉 “종료 상태는 되돌릴 수 없다”는 불변식이 코드 한 줄 추가로 깨질 수 있다.

#### 수정

벌크 UPDATE의 결과는 엔티티 상태가 아니라 `affected rows`로만 판단하도록 서비스 흐름을 정리했다.

- 조회한 `Auction`은 가격 계산과 검증을 위한 스냅샷으로만 사용한다.
- CAS 실행 이후 기존 `Auction`을 다시 변경하거나 `save`하지 않는다.
- 변경 결과가 필요하면 기존 엔티티를 믿지 않고 새로 조회한다.
- 향후 같은 트랜잭션에서 관리 엔티티를 반드시 다시 사용해야 한다면 그때 `clearAutomatically = true`, `EntityManager.clear()` 또는 `refresh()`를 선택한다.

`clearAutomatically = true`를 무조건 추가하지 않은 이유도 있다. 전체 영속성 컨텍스트를 비우면 같은 트랜잭션에서 관리하던 `Member`, `Trade`까지 detach될 수 있다. 현재는 **CAS 이후 엔티티 재사용 금지**가 더 작은 수정이었다.

현재 흐름에서는 벌크 UPDATE 뒤 기존 경매 엔티티를 건드리지 않았을 때 `COMPLETED → OPEN` 회귀 UPDATE가 발생하지 않음을 통합 테스트로 확인했다. 이후 서비스 로직이 바뀌면 이 테스트가 회귀를 잡는다.

### 4.4 시각 원천

#### 발견

AI 초안에는 시각이 세 번 조회되는 경로가 있었다.

```
t1: 경매 검증용 DB 시각
t2: 가격 계산·완료 기록용 DB 시각
t3: CAS WHERE 절의 CURRENT_TIMESTAMP(6)
```

`t1 ≤ t2 ≤ t3`이므로 마감 게이트 자체는 안전했지만, DB 왕복이 중복되고 기록 시각과 실제 상태 변경 시각이 달라질 수 있었다.

#### 수정

시각의 역할을 둘로 명확히 나눴다.

1. 가격 계산에는 한 번 조회한 DB 시각을 사용한다.
2. 실제 마감 통과 여부와 `completed_at`은 같은 CAS UPDATE 안의 `CURRENT_TIMESTAMP(6)`로 결정한다.

검증용과 가격 계산용으로 DB 시각을 반복 조회하지 않는다. 최종 상태를 바꾸는 순간의 시각은 애플리케이션이 넘긴 JVM 시간이 아니라 DB가 기록한다.

<aside>
💡

가격 계산 시각과 실제 CAS 시각 사이에는 짧은 차이가 남는다. 두 시각을 완전히 동일하게 해야 하는 정책이라면 가격 계산까지 같은 SQL 안으로 옮기거나 Quote를 발급해야 한다. 현재 설계는 마감 이후 구매를 허용하지 않는 것을 우선하고, 가격 경계는 별도 테스트로 검증한다.

</aside>

### 4.5 도메인 오해

#### 발견

AI는 즉시구매를 일반 경매 기능으로 확장해 다음 조건을 제안했다.

- `BID_ONGOING`에서도 즉시구매 허용
- 즉시구매가가 현재 최고 입찰가보다 높은지 검증

그러나 우리 정책에서 즉시구매는 하향 경매의 `OPEN` 상태에만 존재한다. 첫 입찰이 발생해 `BID_ONGOING`이 된 상향 경매에는 같은 즉시구매 규칙을 적용하지 않는다.

#### 수정

검증과 CAS 조건을 `status = 'OPEN'`으로 제한했다. 필요하지 않은 최고 입찰가 검증을 제거하고, AI가 임의로 넓힌 상태 전이를 도메인 정책에 맞게 축소했다.

이는 컴파일 오류가 아니라 **정상 실행되지만 잘못된 비즈니스 규칙을 구현하는 오류**였다. AI 코드에서 가장 먼저 확인해야 할 것이 문법보다 불변식인 이유다.

### 4.6 멱등키 범위

#### 발견

AI 초안은 `idempotency_key` 단독으로 UNIQUE를 걸었다. 이 구조에서는 다른 사용자가 우연히 같은 키를 사용하거나 짧은 키를 먼저 선점하면 정상 사용자의 구매가 `IDEMPOTENCY_KEY_REUSED`로 거절된다.

#### 수정

유일성 범위를 사용자와 키의 조합으로 바꿨다.

```sql
UNIQUE KEY uk_buy_now_idempotency (
    buyer_id,
    idempotency_key
);
```

같은 사용자의 같은 요청만 중복으로 판단한다. 멱등 기록은 영구 데이터가 아니므로 운영 정책에 따라 약 24시간 이후 정리한다.

---

## 5. 최종 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant A as BuyNow Service
    participant D as MySQL

    C->>A: 즉시구매 요청 + Idempotency-Key
    A->>D: 멱등키 확인
    A->>D: 가격 계산용 DB 시각 조회
    A->>A: 최종 가격 계산
    A->>D: Member 포인트 조건부 이동

    alt 잔액 부족 또는 비활성 사용자
        D-->>A: affected rows = 0
        A-->>C: 구매 불가
    else 포인트 이동 성공
        D-->>A: affected rows = 1
        A->>D: Auction OPEN → COMPLETED CAS

        alt 이미 구매됨 또는 종료됨
            D-->>A: affected rows = 0
            A->>D: 트랜잭션 롤백
            A-->>C: 구매 실패
        else 단일 승자
            D-->>A: affected rows = 1
            A->>D: 거래·멱등 결과 저장
            A->>D: 커밋
            A-->>C: 구매 성공
        end
    end
```

커밋 이후에만 낙찰 SSE 이벤트를 발행한다. SSE는 정합성을 결정하지 않고 커밋된 결과를 전달한다. 서버가 여러 대라면 인스턴스별 SSE 연결에 동일 이벤트를 전달하기 위한 Redis Pub/Sub 등이 별도로 필요하다.

---

## 6. 검증

### 확인한 항목

- 벌크 UPDATE 이후 기존 `Auction`을 다시 수정하지 않는 현재 흐름에서 상태 회귀 UPDATE가 발생하지 않음을 통합 테스트로 확인했다.
- 잔액 부족은 `available_point >= finalPrice` 조건부 UPDATE의 `0 rows`로 판별한다.
- 경매 완료 여부는 CAS의 `affected rows`로 판별한다.
- 경매 CAS 실패 시 앞선 포인트 이동도 같은 트랜잭션에서 롤백되는 구조다.

### 추가 검증

- 동일 경매에 100개 동시 요청을 보내 성공 응답과 낙찰자가 정확히 한 명인지 확인한다.
- 잔액 부족 사용자와 정상 사용자가 동시에 요청했을 때 부족 사용자가 경매 행을 먼저 점유하지 않는지 확인한다.
- 종료 직전·정확히 종료 시각·종료 직후 요청을 나눠 `ended_at > CURRENT_TIMESTAMP(6)` 경계를 검증한다.
- 동일 사용자의 동일 멱등키 재요청은 기존 결과를 반환하고 포인트가 한 번만 이동하는지 확인한다.
- 서로 다른 사용자의 같은 문자열 멱등키는 서로 방해하지 않는지 확인한다.
- 입찰과 즉시구매가 동시에 `Member`, `Auction`을 수정할 때 잠금 순서가 역전되지 않는지 확인한다.
- 데드락, lock wait timeout, CAS 실패율, p95·p99 지연을 함께 관측한다.

---

## 7. 트레이드오프

### DB 핫 로우

조건부 UPDATE도 동일 경매 행에 요청이 몰리면 DB에서 직렬화된다. 현재 선택은 락을 없애는 것이 아니라 **정합성의 최종 중재자를 DB 한 곳으로 줄이고 임계 구역을 짧게 만드는 것**이다.

트래픽이 더 커지면 Redis 플래그나 rate limiting으로 명백한 패자를 앞단에서 거를 수 있다. 다만 이는 부하 완화 수단이며, 최종 CAS를 제거하지 않는다.

### Member 선처리

`Member → Auction` 순서는 잔액 부족 요청을 빠르게 제거하지만, 한 사용자가 여러 경매를 동시에 구매하면 `Member` 행이 병목이 된다. 이는 같은 잔액을 동시에 차감할 수 없다는 요구사항에서 발생하는 의도된 직렬화다.

### 실패 사유

CAS `0 rows`만으로는 이미 구매됨, 종료됨, 없는 경매를 즉시 구분할 수 없다. 정확한 오류 메시지가 필요하면 실패 후 조회를 한 번 더 수행한다. 다만 두 번째 조회는 설명을 위한 것이며 성공 여부를 뒤집는 정합성 판단에는 사용하지 않는다.

---

## 8. 결과

이번 작업에서 AI가 만든 코드를 단순히 정리한 것이 아니라 다음 판단과 수정을 수행했다.

- 비관적 락, JPA 낙관적 락, 분산 락, 메시지 큐, 조건부 UPDATE를 비교했다.
- 충돌이 예외가 아니라 정상적으로 예상되는 도메인이라는 점을 근거로 `@Version` 대신 비즈니스 조건 CAS를 선택했다.
- 잔액이 없는 사용자가 경매 핫 로우를 먼저 잡던 흐름을 `Member → Auction`으로 변경했다.
- 순서 변경 이후 발생할 수 있는 기능 간 ABBA 데드락까지 찾아 전역 잠금 순서를 정의했다.
- AI가 과하게 넣은 `flushAutomatically`와 `saveAndFlush`를 제거해 SQL 실행 순서와 임계 구역을 단순화했다.
- 벌크 UPDATE가 영속성 컨텍스트를 우회한다는 점을 확인하고 stale 엔티티를 다시 저장하지 않는 규칙과 회귀 테스트를 남겼다.
- AI가 임의로 확장한 `BID_ONGOING` 즉시구매 규칙을 실제 도메인 정책에 맞게 제거했다.
- 전역 멱등키 UNIQUE를 `(buyer_id, idempotency_key)`로 좁혀 사용자 간 충돌을 막았다.

<aside>
✅

결과적으로 즉시구매의 정합성을 애플리케이션 인스턴스나 AI가 만든 제어 흐름에 맡기지 않고, **DB 조건부 UPDATE·트랜잭션 롤백·잠금 순서·영속성 컨텍스트 규칙**으로 설명할 수 있는 구조를 만들었다.

</aside>

---

## 원본

- [즉시구매-1](https://app.notion.com/p/1-3ad6b34e4aac80f89577df982e24ad85?pvs=21)
- [즉시구매 - 2](https://app.notion.com/p/2-3ae6b34e4aac8057b0dbc2fc6a191498?pvs=21)
