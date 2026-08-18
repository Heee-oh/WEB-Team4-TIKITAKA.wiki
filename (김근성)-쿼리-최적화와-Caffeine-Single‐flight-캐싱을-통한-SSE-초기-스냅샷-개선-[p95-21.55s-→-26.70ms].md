
항목 | 내용
-- | --
작업일 | 2026-08-14–2026-08-15
상태 | 확정 · merge 완료 · 부하테스트 완료
관련 | Issue #194 · PR #211 · merge SHA 40ba4fb
작업 브랜치 | feat/#194-optimize-sse-performance
문서 범위 | PR #211의 단계적 개선 중 V9 SQL·실행계획 최적화, Caffeine single-flight, 초기 목록 집계 이벤트. 이후 immutable snapshot·Redis Pub/Sub·접속 permit·timeout jitter는 후속 범위
측정 | k6 2.1.0 · Gatling SSE · Prometheus · cAdvisor · MySQL EXPLAIN ANALYZE/Performance Schema digest
대상 | SSE 신규 연결의 초기 AuctionLiveState·입찰 이력 스냅샷 생성 및 전송
원문 | k6 · 캐시 적용 판단


<aside>
⚡

**핵심 결과**

- 동일 20 RPS에서 공개 상세 초기 스냅샷 p95를 **21.55초 → 26.70ms**, 목록 50개를 **27.87초 → 17.09ms**로 줄였다.
- 두 경로 모두 Hikari pending 최대값이 **91 → 0**, dropped iteration이 각각 **177 → 0**, **325 → 0**이 되었다.
- SQL을 먼저 제거·최적화한 뒤, 동시 재접속 시 남은 동일 조회 폭주만 Caffeine single-flight로 합쳤다. 3,000명 동시 접속의 최초 스냅샷 p95는 별도 실험에서 **25.25초 → 4.76초**로 줄었다.
- 개선 후 병목은 DB에서 **접속 admission, SSE socket write queue, 연결당 메모리**로 이동했다. 즉 빨라졌다는 결과뿐 아니라 다음 한계가 어디인지까지 다시 특정했다.
</aside>

---

## 1. 문제 상황

### 1.1 SSE 연결은 소켓만 여는 작업이 아니었다

기존 SSE 부하테스트에서 연결 수를 늘리자 응답이 밀리고 DB 커넥션 대기가 증가했다. 처음에는 장기 연결 자체나 Tomcat 스레드가 원인일 가능성을 의심했지만, 지표를 분리해보니 최초 연결마다 만드는 **초기 스냅샷**에서 DB 작업이 집중되고 있었다.

SSE 수립 과정은 단순히 `SseEmitter`를 생성하는 것으로 끝나지 않는다. 클라이언트가 연결 직후 현재 화면을 완성할 수 있도록 경매 상태, 현재가, 입찰 수, 최근 입찰 이력, 공개된 밀봉입찰 이력 등을 먼저 조회해 전송한다. 따라서 동일 화면에 수백·수천 명이 동시에 접속하면 장기 연결 수보다 앞서 **동일한 read model을 반복 생성하는 비용**이 폭증할 수 있다.

### 1.2 신규 연결 한 번에 실행되던 SQL

DB 현재 시각 조회를 포함한 서비스 statement 기준으로, 개선 전 수립 흐름은 다음과 같았다.

| 수립 흐름 | SQL 수 | 주요 작업 |
| --- | --- | --- |
| DOWN 상세 | 5 | Auction 조회, 공개입찰 집계, 밀봉입찰 집계, 확정가, DB 시각 |
| UP 상세 · 밀봉 미공개 | 8 | 상태 집계, Auction 중복 조회, 공개입찰 count·history |
| UP 상세 · 밀봉 공개 | 10 | 공개·밀봉 집계/count/history와 Auction 중복 조회 |
| 경매 목록 50개 | 5 | 50개 Auction, 공개입찰 MAX/COUNT, 밀봉입찰 COUNT, 확정가, DB 시각 |

쿼리 개수만 많은 것이 아니라, 각 쿼리가 같은 `bid`·`sealed_bid` 범위를 다시 읽었다. 특히 진행 중인 hot auction 하나에 Bid가 52,677건 있을 때, “최근 10건”을 내려주기 위해 52,677건을 읽고 정렬하고, 현재가와 입찰 수를 구하기 위해 같은 52,677건을 두 번 더 읽었다.

### 1.3 데이터가 작을 때는 구조적 문제가 가려졌다

초기 기능 검증 데이터에서는 PK 조회와 소규모 집계가 모두 빠르게 끝났기 때문에 문제가 드러나지 않았다. 반면 실제 병목 재현용 데이터에서는 다음 특성이 동시에 나타났다.

- `auction` 약 98만 건, `bid` 약 332만 건
- Bid data+index 약 **1.24GiB**, InnoDB buffer pool **256MiB**
- hot auction 한 건에 공개입찰 **52,677건**
- 공개 목록 50개에 공개입찰 **116,254건**인 실행계획 표본
- 별도 worst-case 부하 데이터에서는 52개 경매 각각 Bid·SealedBid **52,677건**, 총 **2,739,204건씩** 구성

첫 실행과 warm 실행의 차이까지 생길 수 있는 크기였고, 단순 단건 latency가 아니라 동시 요청에서 DB CPU와 커넥션 점유가 증폭되는 구조였다.

---

## 2. 병목 특정

### 2.1 한 계층의 숫자만 보고 결론 내리지 않았다

| 계층 | 도구·지표 | 확인한 질문 |
| --- | --- | --- |
| 클라이언트 | k6 arrival-rate, Gatling SSE custom metric | p50/p95/p99, 실제 완료율, dropped iteration, 최초 이벤트 수신 시간 |
| 애플리케이션 | Spring HTTP timer, JVM heap·GC, Tomcat busy | Spring CPU·GC·connector가 먼저 포화되는가 |
| 커넥션 풀 | Hikari active·pending·acquire·usage·timeout | 대기가 원인인가, 느린 DB 작업의 결과인가 |
| DB | MySQL `EXPLAIN ANALYZE`, Performance Schema digest | 실제 rows·loops·filesort·쿼리별 누적 시간을 누가 지배하는가 |
| 호스트·컨테이너 | Prometheus 5초 시계열, cAdvisor CPU·working set | MySQL과 Spring 중 어느 프로세스가 CPU를 소비하는가 |
| 정확성 | 상태별 응답 검증, counter 원본 대조, 이벤트 중복·역순 | 빠르지만 틀린 결과가 되지 않았는가 |

`process_cpu_usage`는 전체 가용 CPU 대비 비율이므로 core 수처럼 해석하지 않았다. 컨테이너별 실제 CPU는 cAdvisor의 `rate(container_cpu_usage_seconds_total[30s])`로 분리했다. MySQL digest도 서버 시작 이후 누적값을 그대로 비교하지 않고 실행 전후 snapshot의 차분을 보존했다.

<aside>
🔎

HTTP 204가 모두 반환되어도 성능 성공으로 보지 않았다. 목표 arrival rate를 시작하지 못한 `dropped_iterations`, Hikari pending, tail latency, CPU ceiling을 함께 보았다. “기능적으로 끝난 요청”과 “운영 가능한 처리량”을 분리한 것이다.

</aside>

### 2.2 부하를 올렸을 때 나타난 포화 지점

개선 전 9회 적응형 부하테스트에서 직전 회차의 p95/p99, dropped, Hikari, CPU를 보고 다음 RPS를 정했다.

| 시나리오 | 측정된 안정 구간 | 포화 cliff 범위 | 특징 |
| --- | --- | --- | --- |
| UP 상세 · 밀봉 공개 | 5 RPS | 5–10 RPS | Bid history와 SealedBid history를 모두 수행해 가장 먼저 포화 |
| UP 상세 · 밀봉 미공개 | 20 RPS | 20–25 RPS | 밀봉 정보를 숨기므로 상대적으로 SQL 작업량이 적음 |
| 경매 목록 50개 | 10 RPS | 10–20 RPS | 호출 수는 적지만 수백만 입찰을 묶어 집계해 connection 점유가 큼 |

포화 회차에서 MySQL은 최대 **7.1–9.8 cores**, Spring은 최대 **0.16–0.37 core**를 사용했다. JVM heap과 GC도 주 병목 신호가 아니었다. Hikari pending은 최대 91까지 늘었지만, 이는 pool이 작아서라기보다 무거운 쿼리가 connection을 오래 점유한 뒤 발생한 결과였다.

```mermaid
flowchart LR
    A["SSE 신규 연결 증가"] --> B["동일 초기 snapshot SQL 반복"]
    B --> C["Bid / SealedBid 대량 scan·aggregate·sort"]
    C --> D["MySQL CPU 포화"]
    D --> E["쿼리 지연과 connection 점유 증가"]
    E --> F["Hikari pending·acquire 증가"]
    F --> G["VU 누적·dropped iteration·tail latency 폭증"]
```

### 2.3 누적 SQL digest가 가리킨 대상

서버 시작 이후 누적 digest는 회차별 기여도를 단독으로 증명하지는 못하지만, 실행된 SQL 형태와 상대 비용을 확인하는 보조 근거로 사용했다.

| SQL 역할 | 호출 수 | 누적 시간 | 평균 | rows examined |
| --- | --- | --- | --- | --- |
| 공개 Bid 최신 history 10건 | 18,765 | 3,149.9초 | 167.9ms | 451,923,224 |
| SealedBid 목록 count/group | 24,862 | 1,866.3초 | 75.1ms | 17,685,934,011 |
| SealedBid 최신 history 10건 | 5,462 | 1,767.7초 | 323.6ms | 575,819,725 |
| Bid 목록 MAX/COUNT group | 11,132 | 1,360.4초 | 122.2ms | 7,819,057,818 |
| Auction PK/IN 조회 | 37,576 | 11.4초 | 0.303ms | 37,594 |

Auction PK 조회를 한 번 줄이는 것보다, **대량 history 정렬과 이미 저장된 값을 다시 세는 집계**를 먼저 없애야 한다는 우선순위가 수치로 정해졌다.

### 2.4 재현성과 해석을 위한 통제

- k6는 `ramping-arrival-rate`를 사용하고, 각 회차마다 summary·meta·Prometheus 5초 시계열·MySQL digest 전후값을 보존했다.
- 개선 후 정식 9회에서는 원시 산출물 **63개**를 남겼다.
- 큰 부하 사이에는 MySQL 30초 CPU rate가 약 0.013–0.015 core로 내려올 때까지 기다렸다.
- ANALYZE TABLE은 부하 전에 한 번만 수행하고 이후 데이터를 바꾸지 않았다.
- k6와 Docker가 같은 호스트를 공유하고 buffer가 warm할 수 있다는 한계를 명시했다.
- 시나리오별 측정점이 3개이고 RPS 간격도 적응형이어서, 중간값이 연속적이라는 오해를 만들 수 있는 선 그래프보다 전체 수치표와 cliff 범위를 원본으로 남겼다.

---

## 3. 원인 분석

### 3.1 이미 저장된 값을 매 연결마다 다시 집계했다

실제 Repository 쿼리에서 성능에 영향을 주는 핵심 형태는 다음과 같았다.

```sql
SELECT
    b.auction_id,
    MAX(b.price) AS current_price,
    COUNT(b.id) AS bid_count
FROM bid b
WHERE b.auction_id IN (:auctionIds)
GROUP BY b.auction_id;
```

```sql
SELECT
    sb.auction_id,
    COUNT(sb.id) AS sealed_bid_count
FROM sealed_bid sb
WHERE sb.auction_id IN (:auctionIds)
GROUP BY sb.auction_id;
```

하지만 일반 입찰의 성공 트랜잭션은 이미 `auction.current_price`와 `auction.bid_count`를 원자적으로 갱신하고 있었다. 실제 진행 중 UP 경매 50건을 대조한 결과 `current_price != MAX(bid.price)` 또는 `bid_count != COUNT(bid)`인 경매는 **0건**이었다.

즉 정확성을 위해 필요한 재계산이 아니라, write model이 보장하는 값을 read path에서 다시 만드는 중복 작업이었다.

### 3.2 `LIMIT 10`인데도 52,677건을 읽고 정렬했다

최근 공개입찰 이력 쿼리의 핵심 형태는 다음과 같다.

```sql
SELECT
    b.id,
    b.price,
    b.created_at,
    m.nickname
FROM bid b
JOIN member m ON m.id = b.bidder_id
WHERE b.auction_id = :auctionId
ORDER BY b.created_at DESC, b.id DESC
LIMIT 10;
```

기존 인덱스에는 `(auction_id, created_at, price)`가 있었지만, API 정렬 계약은 `(created_at DESC, id DESC)`였다. `created_at` 다음에 `price`가 끼어 있고 InnoDB PK `id`는 그 뒤에 암묵적으로 붙으므로, 두 정렬 키를 연속으로 만족하지 못했다.

- 개선 전 공개 Bid history `EXPLAIN ANALYZE` 핵심
    
    ```
    -> Limit: 10 row(s) (actual time=83.1..83.1 rows=10 loops=1)
        -> Nested loop inner join (actual time=83.1..83.1 rows=10 loops=1)
            -> Sort: b.created_at DESC, b.id DESC
               (actual time=82.7..82.7 rows=10 loops=1)
                -> Index lookup on b (auction_id=1000400)
                   (actual time=7.8..51.9 rows=52677 loops=1)
            -> Single-row index lookup on m using PRIMARY
               (rows=1 loops=10)
    ```
    

`LIMIT 10`은 정렬이 끝난 뒤 10건을 반환할 뿐, 정렬 전 읽기 작업을 10건으로 제한하지 못했다.

### 3.3 한 연결 안에서 같은 범위를 반복 접근했다

5회 반복 중앙값 기준으로 hot UP 상세 한 번의 주요 비용은 다음과 같았다.

| 쿼리 | 실제 읽은 행 | 중앙값 | 문제 |
| --- | --- | --- | --- |
| 공개입찰 MAX/COUNT 집계 | 52,677 | 6.29ms | 이미 Auction에 저장된 값을 재계산 |
| 공개입찰 단건 count | 52,677 | 5.10ms | 상태 생성 뒤 history 서비스가 다시 count |
| 최근 공개입찰 10건 | 52,677 + member 10 | 43.3ms | 정렬 인덱스 불일치로 filesort |
| 목록 50개 공개입찰 집계 | 116,254 | 20.7ms | 후보를 줄이지 않고 전체 MAX/COUNT |

`AuctionLiveStateService.getState()`와 `BidHistoryService.getBidHistory()`가 각각 Auction을 읽었고, 상태용 집계와 history용 count도 분리돼 있었다. 개별 PK 조회는 빠르더라도 read transaction과 connection acquisition이 중복되고, 상태와 이력이 서로 다른 read view를 볼 여지도 있었다.

### 3.4 Hikari 증설은 원인을 가리는 해결책이었다

Hikari active가 10에 붙고 pending이 증가했으므로 pool을 늘리는 선택이 가장 쉽게 떠오를 수 있다. 그러나 당시 MySQL은 이미 최대 7–10 cores를 사용했고 statement 처리량도 ceiling에 도달했다. pool을 늘리면 더 많은 heavy query를 동시에 DB에 투입해 임계점만 늦추거나 CPU 경합을 악화시킬 가능성이 높았다.

따라서 판단 순서를 다음처럼 정했다.

1. 요청당 불필요한 SQL과 읽는 행 수를 제거한다.
2. 실행계획이 의도한 인덱스와 조인 순서를 실제로 사용하는지 검증한다.
3. 같은 부하에서 Hikari pending과 DB CPU가 사라지는지 확인한다.
4. 그 뒤에도 동일 read burst가 남을 때만 cache를 도입한다.

---

## 4. 대안 검토

| 안 | 장점 | 문제·비용 | 판단 |
| --- | --- | --- | --- |
| Hikari pool 증설 | connection 대기 시작점을 늦춤 | 이미 CPU ceiling에 도달한 MySQL에 heavy query 동시성만 늘릴 수 있음 | 보류 |
| Redis/Caffeine을 먼저 적용 | 반복 read를 빠르게 숨길 수 있음 | 불필요한 SQL을 남긴 채 stale·무효화·장애 의존성을 추가함 | SQL 개선 전 기각 |
| Auction 중복 PK 조회만 제거 | 변경이 작고 read view 통합 가능 | digest 평균 0.303ms로 대량 집계·정렬보다 우선순위가 낮음 | 집계 제거와 함께 적용 |
| history wide covering index | 10건의 clustered lookup까지 제거 가능 | 이미 큰 Bid index에 bidder·price를 더해 쓰기 증폭과 저장 공간을 증가시킴 | 실측 전 보류 |
| 기존 snapshot 컬럼 재사용 + 별도 sealed counter | 정확성을 유지하며 대량 MAX/COUNT를 통째로 제거 | counter 불변식·migration backfill·상태별 비노출 검증 필요 | **채택** |
| 정렬 계약에 맞는 최소 history index | 전체 filesort 대신 최신 10건에서 즉시 중단 | write index 유지 비용, optimizer 조인 순서 검증 필요 | **채택** |
| SQL 개선 후 로컬 single-flight cache | 동시 재접속의 동일 snapshot miss를 한 번의 load로 합침 | TTL·무효화 경쟁·다중 인스턴스 한계 | 별도 burst 근거 확인 후 **채택** |

핵심은 cache로 느린 SQL을 가린 것이 아니라, **원본 DB read path를 먼저 정상화하고 cache가 해결할 문제를 “동일한 동시 miss의 합치기”로 좁힌 것**이다.

---

## 5. DB·SQL 개선

### 5.1 `current_price`와 `bid_count`를 초기 스냅샷의 진실 원천으로 사용

`AuctionLiveStateService`에서 삭제한 조회는 다음과 같다.

- 공개입찰 `MAX(price), COUNT(id) GROUP BY auction_id`
- 밀봉입찰 `COUNT(id) GROUP BY auction_id`

대체 값은 다음과 같다.

- UP 현재가: `auction.current_price`
- 공개입찰 수: `auction.bid_count`
- 공개된 밀봉입찰 수: `auction.sealed_bid_count`
- 완료 경매의 확정가는 기존처럼 `auction_trade.final_price`
- DOWN 가격 계산에는 동일 DB 시각이 필요하므로 DB 시각 조회는 유지

값을 무조건 재사용하지 않고 도메인별 진실 원천을 구분했다. 진행 중 UP은 Auction의 원자 갱신 컬럼을 사용하고, 완료 경매의 최종 가격은 거래 테이블을 사용하며, DOWN은 시간 함수로 계산한다.

### 5.2 밀봉입찰 수를 별도 counter로 분리한 이유

밀봉입찰 수를 기존 `bid_count`에 섞으면 공개 전 추천순·정렬·응답 값의 변화로 참여 규모를 추측할 수 있다. 성능을 위해 정보 공개 정책을 깨뜨리지 않도록 `sealed_bid_count`를 별도 컬럼으로 두고, `isSealedBidRevealed()`인 상태에서만 공개입찰 수와 합산했다.

<aside>
🔐

반정규화는 단순 조회 최적화가 아니라 새로운 불변식을 만든다. 이 작업에서는 **원자 증가, 트랜잭션 롤백, 기존 데이터 backfill, 공개 전 비노출**을 한 묶음으로 검증했다.

</aside>

### 5.3 Flyway V9 원문

```sql
ALTER TABLE auction
    ADD COLUMN sealed_bid_count BIGINT NOT NULL DEFAULT 0 AFTER bid_count;

UPDATE auction AS a
LEFT JOIN (
    SELECT auction_id, COUNT(*) AS sealed_bid_count
    FROM sealed_bid
    GROUP BY auction_id
) AS counts ON counts.auction_id = a.id
SET a.sealed_bid_count = COALESCE(counts.sealed_bid_count, 0);

CREATE INDEX idx_bid_auction_history
    ON bid (auction_id, created_at DESC, id DESC);

CREATE INDEX idx_sealed_bid_auction_history
    ON sealed_bid (auction_id, submitted_at DESC, id DESC);
```

적용 결과는 다음과 같았다.

- Flyway schema version `8 → 9`, success
- 실행 시간 **5.038초**
- `SUM(auction.sealed_bid_count) = 2,739,204`
- 실제 `COUNT(sealed_bid) = 2,739,204`
- 경매별 count 불일치 **0건**
- 인덱스 컬럼 방향까지 `auction_id ASC, created_at/submitted_at DESC, id DESC`로 확인

### 5.4 counter 갱신을 입찰 트랜잭션에 포함

밀봉입찰 승인과 Auction counter 증가는 같은 트랜잭션에서 수행한다.

- 첫 밀봉입찰은 expected status `OPEN`, revision 증가량 `1`로 조건부 UPDATE한다.
- 0행이면 후속 밀봉입찰 후보로 보고 expected status `BID_ONGOING`, revision 증가량 `0`으로 한 번 더 시도한다.
- 동시 첫 밀봉입찰은 Auction 행의 조건부 UPDATE로 직렬화된다. 한 요청만 `OPEN → BID_ONGOING`과 revision 증가에 성공한다.
- 이후 `SealedBid` 저장이 unique 제약 등으로 실패하면 트랜잭션 전체가 롤백돼 먼저 증가한 counter도 원복된다.
- 후속 밀봉입찰은 UPDATE가 최대 한 번 늘지만, 동일 revision으로 만들어졌다가 writer에서 버려질 state의 SELECT 5개를 제거했다. 순 statement는 **4개 감소**한다.

조건부 UPDATE의 핵심 의도는 다음과 같다.

```sql
UPDATE auction
SET sealed_bid_count = sealed_bid_count + 1,
    status = :nextStatus,
    revision = revision + :revisionIncrement
WHERE id = :auctionId
  AND status = :expectedStatus;
```

### 5.5 history 정렬 인덱스와 조인 순서 고정

공개 history는 새 `idx_bid_auction_history`를 사용해 최신순 10건에서 멈췄다. 그러나 밀봉 history는 인덱스를 추가한 뒤에도 원래 JPQL 조인에서 MySQL이 다음 계획을 선택했다.

- `member.uk_member_nickname`을 52,678행 스캔
- 회원마다 `uk_sealed_bid_auction_bidder`를 52,678회 lookup
- 마지막에 top-N sort
- 단일 `EXPLAIN ANALYZE` 약 **512ms**

즉 “인덱스를 만들었다”만으로 끝내지 않고 actual plan을 다시 확인했다. `STRAIGHT_JOIN` 네이티브 쿼리로 입찰 테이블을 먼저 읽게 하자 history index에서 최신 10행을 읽고 member PK를 10회 조회하는 계획으로 바뀌었다.

```sql
SELECT
    b.id,
    b.price,
    b.created_at,
    m.nickname
FROM bid b
STRAIGHT_JOIN member m ON m.id = b.bidder_id
WHERE b.auction_id = :auctionId
ORDER BY b.created_at DESC, b.id DESC
LIMIT 10;
```

밀봉 history도 같은 원리로 `sealed_bid → member` 순서를 고정했다. 단발 plan 검증에서 일반 history는 약 **8.41ms**, 밀봉 history는 약 **18.8ms**였지만 cache 상태가 통제되지 않은 수치이므로 정식 성능 결과로 과장하지 않고, **전체 스캔·filesort 제거와 10행 조기 종료를 확인한 근거**로만 사용했다.

### 5.6 왜 더 넓은 covering index를 바로 만들지 않았나

`bidder_id`, `price`까지 포함하면 최근 10건 조회의 clustered lookup을 줄일 수 있다. 그러나 기존 Bid index만 878.2MiB였고, 입찰은 쓰기 빈도가 높은 테이블이다. 10건의 PK lookup이 실제 다음 병목이라는 측정 없이 wide index를 추가하면 read 몇 ms를 위해 저장 공간·buffer 효율·INSERT 비용을 지불하게 된다.

따라서 `(auction_id, created_at DESC, id DESC)`라는 **정렬과 조기 종료에 필요한 최소 인덱스**만 먼저 적용했다.

### 5.7 서비스 경로에서 중복 조회와 무의미한 이벤트 제거

SSE 상세 전용 호출을 다음 형태로 바꿨다.

```java
getBidHistory(auctionId, state.status(), state.bidCount())
```

`getState()`에서 이미 읽은 상태와 count를 전달하므로 history 서비스가 Auction을 다시 조회하지 않는다. 독립 REST API는 404와 밀봉 공개 상태 검증이 필요하므로 Auction 조회를 유지하되 count 쿼리는 제거했다.

또한 revision이 바뀌지 않는 후속 밀봉입찰은 `AuctionStateChanged`를 발행하지 않았다. writer가 같은 revision을 나중에 버리기 전에 state를 생성하던 SQL 자체를 없앤 것이다.

### 5.8 SSE 수립 SQL 수 변화

| 수립 흐름 | 변경 전 | 변경 후 | 제거 내용 |
| --- | --- | --- | --- |
| DOWN 상세 | 5 | 3 | 공개입찰 집계, 밀봉입찰 집계 |
| UP 상세 · 밀봉 미공개 | 8 | 4 | 상태 집계, Auction 재조회, 공개입찰 count |
| UP 상세 · 밀봉 공개 | 10 | 5 | 상태 집계, Auction 재조회, 공개·밀봉 count |
| 경매 목록 50개 | 5 | 3 | 50개 공개입찰 집계, 50개 밀봉입찰 집계 |
| 독립 Bid history API | 미공개 3 / 공개 5 | 미공개 2 / 공개 3 | count 쿼리 제거, 존재·공개 검증은 유지 |

---

## 6. DB 개선 검증

### 6.1 `EXPLAIN ANALYZE` 전후

| 대상 | 개선 전 | 개선 후 | 판정 |
| --- | --- | --- | --- |
| 공개 Bid history 10건 | 52,677행 + filesort, 중앙값 43.3ms | Bid 10행 + member PK 10회, filesort 없음, 중앙값 1.960ms | 정렬 전체 스캔 제거 |
| 밀봉 history 10건 | 인덱스 추가 후에도 member 52,678행 선행, 약 512ms | `STRAIGHT_JOIN`, SealedBid 10행 + member 10회, 단발 약 18.8ms | optimizer의 잘못된 조인 순서 교정 |
| 단건 공개 MAX/COUNT | 52,677행, 중앙값 6.29ms | 실행하지 않음 | Auction 저장값 재사용 |
| 단건 공개 count | 52,677행, 중앙값 5.10ms | 실행하지 않음 | state의 count 전달 |
| 목록 50개 공개집계 | 116,254행, 중앙값 20.7ms | 실행하지 않음 | 목록 대량 집계 제거 |

개선 후 공개 history의 5회 범위는 1.660–22.300ms, 미공개 history는 1.830–21.700ms였다. 첫 touch가 이후보다 느렸지만 actual rows는 계속 10건이었으므로, cache 상태가 달라도 알고리즘적 작업량 감소는 유지됐다.

### 6.2 동일 20 RPS 전후 비교

환경·데이터·Hikari 10·k6 stage를 동일하게 맞춘 비교다.

| 시나리오 | p95 전 → 후 | p95 감소 | 평균 전 → 후 | dropped 전 → 후 | Hikari pending 최대 전 → 후 |
| --- | --- | --- | --- | --- | --- |
| UP 상세 · 밀봉 공개 | 21,553.14ms → **26.70ms** | 99.876% | 10,088.27ms → 15.64ms | 177 → **0** | 91 → **0** |
| UP 상세 · 밀봉 미공개 | 699.17ms → **21.49ms** | 96.927% | 434.15ms → 11.99ms | 0 → 0 | 4 → **0** |
| 경매 목록 50개 | 27,866.48ms → **17.09ms** | 99.939% | 16,478.95ms → 9.27ms | 325 → **0** | 91 → **0** |

세 시나리오 모두 HTTP 실패·check 실패·dropped iteration·Hikari pending이 0이었다. 단순 평균만 낮아진 것이 아니라, arrival rate를 따라가지 못해 요청이 시작조차 되지 않던 상태가 사라졌다.

### 6.3 제거 대상 SQL이 실제로 0회 실행됐는지 확인

매 회차 직전·직후 MySQL digest를 차분한 결과, SSE 부하 구간의 실행 증분은 다음과 같았다.

- Bid 목록 `MAX(price) + COUNT(id) GROUP BY`: **0**
- SealedBid 목록 `COUNT(id) GROUP BY`: **0**
- Bid 단건 `COUNT`: **0**
- SealedBid 단건 `COUNT`: **0**
- 공개 상세 Auction 중복 PK 조회: 제거된 경로로 동작
- 공개·밀봉 history: 실행당 rows examined 약 20으로 유지

이는 “코드를 바꿨다”가 아니라 실제 runtime에서 이전 SQL이 사라지고 새 실행계획이 사용됐음을 확인한 것이다.

### 6.4 개선 후 처리 용량과 다음 DB 병목

| 시나리오 | 안정적으로 처리한 지점 | 다음 cliff | 해석 |
| --- | --- | --- | --- |
| UP 상세 · 밀봉 공개 | 100 RPS, p95 11.30ms, drop 0 | 500 RPS, p95 5.51초, drop 2,454 | 두 history 쿼리의 MySQL CPU가 다음 ceiling |
| UP 상세 · 밀봉 미공개 | 500 RPS, p95 6.70ms, drop 0 | 1,000 RPS, p95 3.51초, drop 12,373 | 공개 Bid history 한 개가 다음 ceiling |
| 경매 목록 50개 | 2,000 RPS, p95 4.61ms, drop 0 | 정확한 cliff 미측정 | pending 27·최대 1.07초 단발 tail이 있어 운영 안전치로 단정하지 않음 |

공개 500 RPS와 미공개 1,000 RPS에서 MySQL CPU는 각각 최대 9.10·8.99 cores, Hikari pending은 90·91이었다. InnoDB physical read와 buffer wait는 모든 회차에서 0이었다. 따라서 다음 상세 cliff도 디스크 I/O가 아니라 history index/table page를 처리하는 **DB CPU ceiling**으로 판단했다.

### 6.5 실제 장기 SSE와 입찰 이벤트에서도 확인

초기 snapshot 전용 endpoint만 빠른 것이 아닌지 확인하기 위해, 실제 SSE 연결을 유지하고 50개 경매에 초당 10건의 입찰을 발생시켰다.

| 연결 | 입찰 성공 | 최초 snapshot p95 / p99 | commit → event p95 / p99 | Hikari pending | RSS peak | 판정 |
| --- | --- | --- | --- | --- | --- | --- |
| 500 | 600/600 | 24ms / 40ms | 4.8ms / 5.0ms | 0 | 562MiB | 통과 |
| 1,000 | 600/600 | 19ms / 164ms | 4.8ms / 12.3ms | 0 | 646MiB | 통과 |
| 2,000 | 600/600 | 26ms / 238ms | 9.3ms / 30.7ms | 0 | 879MiB | 통과 |
| 3,000 | 598/600 | 54ms / 314ms | 9.83초 / 24.99초 | 0 | 960MiB | 실패 |

3,000 연결 실패 시에도 Hikari pending은 0이었고, 단일 연결 큐 사용률이 100%, SSE pending high-water가 195,781까지 올라갔다. 완료 구간의 이벤트 중복·역순은 모두 0이었다.

이 시점부터 병목은 더 이상 DB가 아니라 **메모리 압박과 SSE socket write backlog**였다. DB 개선으로 첫 병목을 제거했기 때문에 다음 병목을 구분할 수 있게 되었다.

---

## 7. Caffeine Single-flight 캐시 적용

### 7.1 SQL 개선 후에도 cache가 필요했던 조건

정상 입찰 부하에서는 2,000 SSE 연결·10입찰/s까지 Hikari pending 없이 통과했다. 따라서 steady-state DB 조회를 줄이기 위한 일반 cache는 우선순위가 아니었다.

반면 서버를 재시작한 뒤 500–4,000명이 한 번에 같은 50개 경매 목록을 구독하는 재접속 시나리오에서는, 모든 요청이 거의 동시에 동일한 초기 스냅샷을 요구했다.

| 동시 연결 | cache 전 최초 snapshot p95 / p99 | 연결 결과 |
| --- | --- | --- |
| 500 | 2.398초 / 2.480초 | 500/500 |
| 1,000 | 4.583초 / 4.917초 | 1,000/1,000 |
| 2,000 | 8.927초 / 9.785초 | 2,000/2,000 |
| 3,000 | 25.246초 / 29.049초 | 3,000/3,000 |
| 4,000 | 25.831초 / 29.166초 | 4,000/4,000 |
| 4,500 | 측정 완료 전 OOM | 4,015 성공 후 재시작 |

이 문제는 오래 유지되는 cache hit율을 높이는 것보다, **같은 시점에 들어온 N개의 동일 miss를 하나의 DB load로 합치는 것**이 핵심이었다. 그래서 Redis L2가 아니라 단일 인스턴스 내부의 Caffeine `AsyncLoadingCache`를 선택했다.

### 7.2 cache 경계와 설정

| 항목 | 설계 | 판단 근거 |
| --- | --- | --- |
| 구현 | Caffeine `AsyncLoadingCache` | 동일 key의 진행 중 `CompletableFuture`를 공유해 single-flight 구성 |
| key | 정렬된 **경매 ID 전체 목록** | 실제 화면 구독 단위와 같고, 순서만 다른 동일 목록도 같은 key로 합침 |
| 만료 | write 후 500ms | 재접속 burst를 흡수하되 시간 의존 상태의 정체 시간을 제한 |
| 최대 크기 | 256개 snapshot 형태 | 임의 목록 조합으로 인한 무제한 key 증가 방지 |
| loader | 전용 4 threads, queue 100 | Hikari 10보다 작게 제한해 서로 다른 miss가 DB connection을 독점하지 않도록 함 |
| 트랜잭션 | cache miss에서만 DB `REQUIRES_NEW` | hit는 새 transaction과 connection acquisition을 만들지 않음 |
| 관측 | hit·miss·load·size·eviction Micrometer 지표 | `cache=auctionSseSnapshot`으로 부하 중 실제 동작 검증 |

per-auction cache도 검토했지만, 동시 `getAll`에서 중복 bulk query가 발생했다. 요청 스레드가 직접 load하도록 하면 무효화와 겹칠 때 연결 수립이 막혔다. 실제 접속 패턴에 맞춘 **전체 ID 목록 key + 전용 executor**가 가장 작은 single-flight 경계였다.

```mermaid
flowchart TD
    A["동일 목록을 구독하는 N개 SSE 연결"] --> B["정렬된 auction ID list key"]
    B --> C{"진행 중 load 또는 cache 값 존재?"}
    C -- "hit / in-flight" --> D["같은 CompletableFuture 공유"]
    C -- "miss" --> E["전용 executor에서 DB snapshot 1회 생성"]
    E --> D
    D --> F["각 연결에 초기 snapshot 전송"]
    G["입찰 transaction commit"] --> H["관련 key 무효화"]
    H --> C
```

### 7.3 TTL만 믿지 않고 무효화 경쟁을 설계

짧은 TTL이 있어도 갱신 이벤트와 진행 중 load가 경쟁하면 오래된 값이 최신 cache를 덮을 수 있다. 다음 규칙을 추가했다.

- 커밋 이벤트는 현재 구독자 유무를 확인하기 전에 해당 경매를 포함한 key를 무효화한다. 구독자가 없던 변경도 다음 신규 연결에 stale snapshot을 주지 않는다.
- 롤백된 변경은 무효화하지 않는다.
- 무효화와 이전 revision의 in-flight load가 겹치면 이전 load를 기다리지 않고 세대·key를 분리한다. 늦게 끝난 이전 결과가 최신 cache를 덮지 못한다.
- DB가 반환한 순서와 무관하게 요청한 경매 ID 순서를 보존한다.
- loader에서 발생한 원래 `AuctionException`을 감추지 않고 SSE 예외 처리까지 전달한다.
- DOWN 경매의 시간 의존 가격은 TTL로 인해 최대 500ms 정체될 수 있음을 명시적인 trade-off로 받아들였다.

정합성 테스트에는 다음 경쟁 조건을 포함했다.

- 동일 목록 20개 동시 조회가 DB snapshot을 한 번만 생성하는가
- 목록과 단건이 같은 singleton key를 공유하는가
- in-flight 이전 revision과 invalidation이 경쟁해도 최신 값이 남는가
- 500ms 뒤 다시 load하는가
- commit 시 무효화하고 rollback 시 유지하는가
- 구독자가 없는 변경도 무효화하는가

### 7.4 동시 재접속 전후 결과

각 단계 전에 애플리케이션을 재시작해 JVM·연결·histogram·cache 상태를 분리했다. 지연은 Gatling의 `요청 시작 → 첫 auction-state 수신` custom metric이다.

| 연결 | cache 전 p95 / p99 | Caffeine p95 / p99 | 개선율 p95 / p99 | hit / miss | RSS peak |
| --- | --- | --- | --- | --- | --- |
| 500 | 2.398초 / 2.480초 | 2.312초 / 2.462초 | 3.6% / 0.7% | 498 / 2 | 546MiB |
| 1,000 | 4.583초 / 4.917초 | 2.392초 / 2.478초 | 47.8% / 49.6% | 996 / 4 | 616MiB |
| 2,000 | 8.927초 / 9.785초 | 4.621초 / 4.924초 | 48.2% / 49.7% | 1,995 / 5 | 795MiB |
| 3,000 | 25.246초 / 29.049초 | 4.763초 / 4.953초 | 81.1% / 82.9% | 2,992 / 8 | 941MiB |
| 4,000 | 25.831초 / 29.166초 | 9.080초 / 9.851초 | 64.8% / 66.2% | 3,989 / 11 | 940MiB |

500–4,000명에서 cache hit율은 모두 **99.6% 이상**, Hikari pending은 0이었다. Hikari acquire p95도 500명 약 2ms, 4,000명 약 4ms였다. 동일 snapshot DB 조회 폭주는 제거되었다.

그러나 최초 snapshot p95 1초·p99 2초라는 진단 기준은 500명부터 여전히 넘었다. cache가 거의 모두 hit인데도 느리다는 사실은 다음 병목이 DB 밖에 있다는 근거가 되었다.

### 7.5 cache hit 이후에도 남은 50배 frame fan-out

목록 구독 한 연결은 경매 50개의 초기 상태를 50개 SSE frame으로 보냈다.

```
500명  × 50개 =  25,000 frames
2,000명 × 50개 = 100,000 frames
4,000명 × 50개 = 200,000 frames
```

연결마다 writer, bounded queue, revision map, 50개 채널 Set 등록도 생성된다. custom latency에는 cache 조회뿐 아니라 connector admission, 채널 등록, writer scheduling, 첫 socket write가 모두 포함된다.

따라서 목록의 초기 50개 상태를 하나의 `auction-state-snapshot` 집계 이벤트로 전송했다.

| 연결 | 집계 전 p95 / p99 | 집계 후 p95 / p99 | p95 개선 | 초기 frame | RSS / heap peak |
| --- | --- | --- | --- | --- | --- |
| 500 | 2.312초 / 2.462초 | 2.307초 / 2.461초 | 0.2% | 25,000 → 500 | 518MiB / 158MiB |
| 1,000 | 2.392초 / 2.478초 | 2.226초 / 2.445초 | 6.9% | 50,000 → 1,000 | 595MiB / 228MiB |
| 2,000 | 4.621초 / 4.924초 | 2.427초 / 3.980초 | 47.5% | 100,000 → 2,000 | 755MiB / 365MiB |
| 3,000 | 4.763초 / 4.953초 | 4.497초 / 4.899초 | 5.6% | 150,000 → 3,000 | 934MiB / 494MiB |
| 4,000 | 9.080초 / 9.851초 | 4.727초 / 4.945초 | 47.9% | 200,000 → 4,000 | 929MiB / 592MiB |

성공 회차에서 서버의 집계 snapshot delivery p95/p99는 모두 62ms 이하였다. Hikari pending은 0, acquire p95는 1.7–2.6ms였다. 따라서 클라이언트가 본 2.2–4.9초의 대부분은 payload 생성·DB 조회·SSE `send()`가 아니라, at-once 사용자와 socket 생성, Tomcat connector admission 전후의 스케줄링에 남아 있었다.

### 7.6 상세 이력 cache도 실제 부하에서 single-flight 확인

목록 SSE는 bid history를 전송하지 않으므로, hot auction 하나를 500명이 동시에 상세 구독하는 별도 회차를 수행했다.

| 항목 | 결과 |
| --- | --- |
| 연결 | 500/500 성공, 오류 0 |
| state cache | 498 hit / 2 miss |
| bid history cache | 498 hit / 2 miss |
| history delivery p95 / p99 | 17.4ms / 21.7ms |
| 첫 snapshot p95 / p99 | 2.295초 / 2.459초 |
| Hikari / SSE pending | 0 / 0 |

동일 revision의 state와 history가 실제 접속 폭주에서도 각각 두 번의 miss만 만들었다. 동시에 첫 snapshot 전체 지연은 2초 이상 남아, service 내부 load와 접속 admission 시간을 구분할 수 있었다.

---

## 8. 개선 후 드러난 다음 병목과 트레이드오프

### 8.1 DB 병목을 제거하자 메모리 한계가 선명해졌다

10,000 연결을 5분 동안 점진적으로 늘린 시험에서는 약 4,161개 연결 성공, 마지막 정상 Prometheus scrape 3,881개에서 heap OOM이 발생했다.

| 지표 | OOM 직전 |
| --- | --- |
| 최초 snapshot p95 / p99 | 355ms / 723ms |
| RSS / heap peak | 932MiB / 575MiB |
| Hikari acquire p95 / p99 | 0.95ms / 0.99ms |
| Hikari pending / Tomcat busy | 0 / 17 |
| 종료 원인 | `OutOfMemoryError: Java heap space` |

DB와 Tomcat에 여유가 있는 상태에서 heap이 먼저 한계에 도달했다. 설정상 SSE 상한 10,000은 물리 수용량을 의미하지 않았다.

집계 이벤트까지 적용한 at-once 시험에서는 4,000개를 1분 유지했지만 heap이 592MiB로 JVM 최대 약 614MiB에 근접했다. 4,500명은 최초 4,303 성공·197 실패 후 OOM과 재연결 폭주가 발생했다. 따라서 **4,000은 실험상 물리 유지점이지 운영 안전 용량이 아니며**, 안전 경계는 그보다 낮게 잡아야 한다.

### 8.2 3,000 연결·입찰 부하의 실패는 socket queue였다

초당 10입찰을 함께 발생시킨 3,000 연결에서는 Hikari pending이 0인데도 commit→event p95가 9.83초, SSE pending high-water가 195,781까지 증가했다. heap도 약 595MiB였다.

이는 DB snapshot 생성이 아니라 느린 socket write와 connection별 queue가 이벤트를 소비하는 속도보다 빠르게 쌓인 결과다. cache나 pool 증설로 해결할 문제가 아니라 다음 항목을 봐야 한다.

- 연결당 event buffer와 queue 크기
- 동일 이벤트 fan-out 방식
- 느린 소비자 격리·종료 정책
- writer executor와 socket backpressure
- 연결당 emitter·revision map·channel Set 메모리

### 8.3 평균 처리량이 같아도 burst는 다른 문제였다

300 연결에서 평균 10입찰/s를 유지하되 한 번에 묶는 크기를 바꿨다.

| burst | 결과 | Hikari acquire | pending / Tomcat busy | 판정 |
| --- | --- | --- | --- | --- |
| 2건 / 0.2초 | 600/600 성공 | p95 0.95ms / p99 0.99ms | 0 / 2 | 통과 |
| 5건 / 0.5초 | 290 성공, 100 KO, 210 미완료 | p95/p99 30초 | 101 / 100 | 실패 |
| 20건 / 2초 | 20 성공, 262 KO, 318 미완료 | p95/p99 30초 | 101 / 100 | 실패 |

실패 시 RSS는 약 536–552MiB여서 메모리 원인이 아니었다. 실행 흐름을 따라가자 구조적 pool 고갈이 있었다.

1. 입찰의 바깥 `@Transactional`이 connection을 보유한 채 commit한다.
2. `AFTER_COMMIT` listener가 초기 state 조회를 호출한다.
3. `AuctionLiveStateService.getState()`의 `REQUIRES_NEW`가 두 번째 connection을 요구한다.
4. 여러 바깥 transaction이 Hikari 10개를 모두 보유하고 각자 안쪽 connection을 기다린다.
5. acquire 30초 timeout 뒤 Tomcat 100개까지 포화된다.

pool을 늘리면 동시에 겹칠 수 있는 요청 수만 늘어날 뿐 이 구조는 남는다. 다음 변경은 `AFTER_COMMIT` snapshot 조회를 **바깥 connection 반환 이후의 비동기 작업**으로 분리하는 것이다.

### 8.4 개선 단계별 병목 이동

| 단계 | 주 병목 | 근거 | 다음 행동 |
| --- | --- | --- | --- |
| 개선 전 | 대량 집계·history filesort | MySQL 7–10 cores, Hikari pending 91, 수십 초 p95 | counter 재사용·index·중복 SQL 제거 |
| SQL 개선 후 | 동시 재접속의 동일 snapshot 생성 | steady-state는 정상, at-once에서 동일 read 폭주 | Caffeine single-flight |
| cache 후 | 초기 50-frame fan-out | hit 99.6% 이상인데 최초 snapshot 지연 지속 | 목록 집계 이벤트 |
| 집계 이벤트 후 | connector admission·연결당 메모리 | delivery 62ms 이하, DB pending 0, 4,500 OOM | admission 계측·연결 구조 최적화·수평 확장 |
| 입찰 burst | `AFTER_COMMIT` 중첩 transaction | 낮은 RSS에서 acquire 30초·pending 101 | 외부 transaction 반환 후 비동기 snapshot |

---

## 9. 검증 범위

### 9.1 SQL·도메인 변경 검증

- `AuctionLiveStateServiceTest` 11개
- `BidHistoryServiceTest` 7개
- `BidServiceTest` 25개
- `AuctionSseControllerTest` 5개
- `SseEstablishmentLoadTestControllerTest` 12개
- `AuctionBidControllerTest` 11개
- `AuctionBidSseListenerTest` 3개
- 관련 단위·컨트롤러 테스트 **74개**, failure 0, error 0
- 실제 V9 MySQL 대상 `AuctionRepositoryIntegrationTest` **6개** 통과
- 관련 테스트 합계 **80개 통과**
- `git diff --check` 통과

검증한 불변식에는 첫·후속 밀봉입찰의 revision, counter 누적, 동시 상태 전이, 공개 전 밀봉 수 비노출, history 응답 조합을 포함했다.

### 9.2 cache·SSE 검증

- 동일 key 동시 load single-flight
- 단건·목록 key 공유와 요청 순서 보존
- TTL 만료와 명시적 invalidation
- commit/rollback·무구독 변경의 무효화 경계
- in-flight 이전 revision 경쟁
- 원본 예외 전파
- 실제 Docker Spring Boot 기동과 `bootJar`
- Gatling 이벤트 중복·경매별 역순 0
- 부하 종료 후 server health, liveness, readiness UP

### 9.3 데이터·운영 상태 검증

- Auction 52, Bid 2,739,204, SealedBid 2,739,204: 정식 부하 전후 동일
- `SUM(sealed_bid_count)`와 실제 `COUNT(sealed_bid)` 일치
- 경매별 counter mismatch 0
- Flyway V9 success
- 부하 종료 후 Hikari active 0
- SQL 개선 9회에서 OOM, Hikari timeout, DB connection unavailable 0건

용량 한계를 찾기 위해 의도적으로 수행한 4,500 연결 시험의 OOM은 기능 회귀와 분리해 기록했다.

---

## 10. 트레이드오프

### 10.1 반정규화 counter

읽기 비용은 크게 줄지만 write path가 counter 불변식을 책임져야 한다. 모든 생성·취소·복구 경로가 같은 트랜잭션에서 counter를 맞춰야 하며, 운영 중 불일치 탐지 query와 reconciliation 절차가 필요하다.

### 10.2 history index

정렬 전체 스캔을 없애는 대신 Bid·SealedBid INSERT마다 추가 B-tree 유지 비용이 생긴다. 현재는 최소 정렬 키만 넣었고, covering 확장은 실제 clustered lookup 병목이 확인될 때만 검토한다.

### 10.3 500ms 로컬 cache

- DOWN 현재가는 최대 500ms 정체될 수 있다.
- 임의의 ID 조합이 많으면 key cardinality가 증가하므로 최대 256으로 제한했다.
- 단일 인스턴스에는 네트워크 hop 없이 적합하지만, 다중 인스턴스에서는 각 인스턴스의 local cache와 SSE 구독자가 분리된다.
- 이 cache를 도입한 시점에는 Redis cache보다 먼저 **입찰 이벤트의 인스턴스 간 fan-out과 구독 라우팅**을 해결해야 했다. cache를 공유해도 다른 인스턴스에 열린 SSE 연결로 이벤트가 자동 전달되지는 않기 때문이다. 후속 단계에서는 PR #211에서 Redis Pub/Sub fan-out을 적용했으며, local cache는 여전히 인스턴스별로 유지된다.

### 10.4 집계 snapshot 이벤트

frame 수와 transient allocation을 줄이지만 클라이언트 이벤트 계약을 함께 변경해야 한다. 한 경매 단위 부분 실패가 아니라 목록 snapshot 전체의 역직렬화·적용 실패가 되므로, schema version과 fallback 정책이 필요하다.

---

## 11. 남은 과제

1. `AFTER_COMMIT` 안의 `REQUIRES_NEW` snapshot 조회를 바깥 transaction의 connection 반환 이후 비동기 executor로 옮기고 2/5/20 burst를 재시험한다.
2. emitter, writer, bounded queue, revision map, 50개 channel 등록의 연결당 메모리를 heap dump·JFR로 계측한다.
3. 느린 소비자에서 queue가 계속 증가하지 않도록 drop/coalesce/disconnect 정책을 정의한다.
4. Tomcat admission과 Gatling socket 생성 시간을 서버·클라이언트 양쪽 timestamp로 분리한다.
5. 공개 상세 100–500 RPS, 미공개 상세 500–1,000 RPS 사이를 반복 측정해 정확한 cliff와 운영 headroom을 정한다.
6. 동일 RPS를 최소 3회 반복하고 원격 부하 발생기·cold buffer 조건에서도 병목 순위가 유지되는지 확인한다.
7. 후속 PR #211에서 Redis Pub/Sub 기반 인스턴스 간 fan-out까지 적용했다. 현재 남은 과제는 멀티 인스턴스 3,000 연결에서 관측된 `queue_full`과 local writer backpressure를 줄이는 것이다.
8. 4,500 연결은 연결당 메모리를 줄이거나 인스턴스 자원 조건을 바꾸기 전까지 재시험하지 않는다.

---