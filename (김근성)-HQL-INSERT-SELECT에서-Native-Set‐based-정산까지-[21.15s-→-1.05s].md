
작업일 | 2026-08-16–17
-- | --
상태 | 구현 · PR 병합 · 1·2서버 반복 측정 · 정합성 검증 완료
관련 | Issue #210 · PR #219 · f5203f0 · f20cd6f · fbd4556 · 88f2aa1 · a935de2
측정 | closing-worst-v1 · MySQL Performance Schema digest · EXPLAIN ANALYZE · Prometheus · cAdvisor · 정합성 검증 SQL
대상 | 상향 경매 마감 스케줄러 · 10,000건 동시 마감 · 공개입찰 1,000,000건 + 밀봉입찰 1,000,000건
환경 | MySQL 8.4.10 · InnoDB buffer pool 256MB · 애플리케이션 1서버/2서버 · SSE 전송 구간 제외
원본 | 경매 마감 성능 실험 로그

<aside>
🚀

**최종 결과:** 경매마다 winner 조회·거래 생성·상태 변경·COMMIT을 반복하던 구조를 **500건 단위 set-based 정산(행별 반복이 아닌 집합 단위 처리)**으로 전환했습니다. 10,000건 동시 마감의 1서버 DB drain median은 **21.1496초 → 1.0500초(-95.04%, 20.14배)**, 처리량은 **472.82건/초 → 9,523.81건/초**로 개선됐습니다. 1·2서버 각 5회, 총 10회에서 상태·가격·낙찰자·거래 중복 오류는 모두 0건이었습니다.

</aside>

---

## 1. 무엇이 문제였나

### 1.1 단건 처리는 안전했지만, 대량 마감의 고정비가 선형으로 누적됐다

기존 마감 스케줄러는 종료 대상 ID를 조회한 뒤 경매마다 별도 트랜잭션을 열어 다음 작업을 반복했습니다.

```
경매 1건 선점
→ 경매 엔티티 조회
→ 공개입찰 winner 조회
→ 밀봉입찰 winner 조회
→ 두 winner 비교
→ 낙찰 거래 INSERT 또는 유찰 처리
→ 경매 UPDATE
→ COMMIT
```

이 구조는 한 경매의 실패가 다른 경매를 롤백시키지 않고, `FOR UPDATE SKIP LOCKED`와 `auction_trade.auction_id` 유니크 제약으로 중복 정산을 방어한다는 장점이 있었습니다. 그러나 같은 시각에 `K`건이 끝나면 winner 조회, INSERT, UPDATE, COMMIT도 거의 `K`번 반복됩니다.

사용자 관점에서는 종료 시각이 지났는데도 경매가 진행 중으로 남고, 낙찰 결과와 거래 단계 시작이 늦어집니다. 특히 뒤쪽 경매일수록 `completed_at - ended_at`이 커지기 때문에 평균 응답시간이 아니라 **backlog 전체를 비우는 시간**이 문제였습니다.

### 1.2 단건 선점 쿼리를 아무리 빠르게 해도 전체 시간은 줄지 않았다

먼저 후보 선점 쿼리를 상태별 동등 조건과 `(status, ended_at)` 인덱스 경로로 고정했습니다.

```sql
SELECT id
FROM auction FORCE INDEX (idx_auction_status_ended_at)
WHERE status = :status
  AND ended_at <= NOW(6)
ORDER BY ended_at, id
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

선점 쿼리 자체는 크게 좋아졌습니다.

| 선점 지표 | 개선 전 | 개선 후 | 변화 |
| --- | --- | --- | --- |
| drain당 검사 행 | 50,015,000 | 10,000 | **-99.98%** |
| 선점 1회 평균 | 5.284ms | 0.0678ms | **-98.72%** |
| filesort | 발생 | 없음 | 제거 |

하지만 전체 drain은 다음과 같았습니다.

| 단계 | 1서버 DB drain | 2서버 DB drain |
| --- | --- | --- |
| 최초: 전체 후보 목록 + 건별 트랜잭션 | 21.1496초 | 21.7215초 |
| 상태별 단건 선점 + 인덱스 경로 고정 | 26.0953초 | 16.5580초 |

1서버에서는 오히려 느려졌고, 2서버에서만 작업 분배 효과가 일부 나타났습니다. **후보를 찾는 비용은 제거했지만, 경매마다 반복되는 winner 조회·쓰기·COMMIT 비용은 그대로**였기 때문입니다. 최초 구조에서 COMMIT은 10,100회, 누적 7.7521초였습니다. COMMIT은 단순한 Java 메서드 호출이 아니라 durability·lock release의 경계이며, 설정과 로그 상태에 따라 redo flush 대기까지 포함할 수 있습니다. 여기서는 fsync 횟수를 추정하지 않고, Performance Schema에 실제 귀속된 COMMIT 누적시간을 근거로 고정비를 판단했습니다.

따라서 다음 개선 단위는 “더 빠른 `LIMIT 1`”이 아니라 **트랜잭션 한 번에 여러 경매를 끝내는 것**이어야 했습니다.

---

## 2. 무엇을 기준으로 성능을 판정했나

### 2.1 HTTP RPS가 아니라 backlog drain을 주 지표로 삼았다

마감의 시작점은 사용자 요청이 아니라 scheduler입니다. 그래서 일반 API처럼 RPS를 올리는 대신, DB에서 10,000건을 같은 시각에 종료 대상으로 활성화한 뒤 마지막 경매가 완료될 때까지를 측정했습니다.

| 지표 | 정의 | 판정 목적 |
| --- | --- | --- |
| DB drain | DB 활성화 시각부터 마지막 `completed_at`까지 | backlog 전체를 실제로 비우는 시간 |
| closing lag | `completed_at - ended_at`의 p50·p95·p99·max | 마지막 일부 경매에만 tail이 남는지 확인 |
| 처리량 | `10,000 / DB drain` | 구조와 서버 수 비교 |
| SQL digest | 호출 수·누적시간·평균시간·rows examined | 느린 한 문장과 빠른 문장의 반복을 구분 |
| 정합성 | 상태·현재가·최종가·낙찰자·거래 수·중복 | 결과가 달라진 성능 개선을 실패로 판정 |
| 자원 | JVM·Hikari·MySQL·컨테이너 CPU/메모리 | 병목이 다른 계층으로 이동했는지 확인 |

### 2.2 빠른 유찰 경로가 아니라 가장 무거운 낙찰 경로를 강제했다

| 데이터 | 값 | 의도 |
| --- | --- | --- |
| 상향 경매 | 10,000건, 모두 `BID_ONGOING` | winner 정산 경로 강제 |
| 공개입찰 | 경매당 100건, 총 1,000,000건 | 공개 winner 조회 반복 |
| 밀봉입찰 | 경매당 100건, 총 1,000,000건 | 밀봉 winner 조회 반복 |
| 공개 최고가 | 200,000원 | `current_price`와 일치 |
| 밀봉 최고가 | 전원 201,000원 동가 | 가격뿐 아니라 제출 시각·ID tie-break까지 수행 |
| 활성화 | 한 UPDATE로 `ended_at = DB 시각 - 1초` | 동일 시각 burst 재현 |

데이터는 `contact='closing-worst-v1'` marker로 격리했고, topology를 바꿀 때마다 같은 데이터셋을 다시 생성했습니다. 자동 scheduler는 `load-test` profile에서 끄고 수동 endpoint만 사용했습니다. 2서버에서는 gateway 응답 헤더로 두 요청이 서로 다른 컨테이너에 정확히 한 번씩 도달했는지도 확인했습니다.

### 2.3 짧은 배치에서는 대시보드만으로 원인을 단정하지 않았다

최종 drain은 약 1초, 100건 배치도 1.34~2.24초였습니다. Prometheus scrape interval 5초보다 짧아 CPU peak가 한 점에 뭉개지거나 아예 빠질 수 있습니다. 따라서 성능 판정 우선순위를 다음처럼 두었습니다.

```
DB drain / completed_at 분포
> Performance Schema statement digest
> MySQL GLOBAL STATUS delta
> Prometheus·cAdvisor의 JVM/컨테이너 지표
```

Performance Schema digest는 회차마다 초기화해 이전 실행의 누적값이 섞이지 않게 했습니다. 또한 2서버의 statement time은 서로 겹쳐 실행되므로 **두 스레드의 누적 SQL 시간을 wall time에서 단순 차감하지 않았습니다.**

수집한 보조 지표는 다음과 같습니다.

| 계층 | 지표 | 해석 |
| --- | --- | --- |
| 애플리케이션 | JVM CPU·heap·GC, Hikari active/pending | DB drain 개선이 thread/connection 고갈로 바뀌지 않았는지 확인 |
| 컨테이너 | CPU usage, memory working set | 1서버·2서버의 자원 이동 확인 |
| MySQL | `Threads_running`, row lock time, buffer pool reads/read requests | 공유 DB의 경합·cache miss 확인 |
| SQL | digest count, sum/avg timer, rows examined/affected | 벽시계 변동을 실제 statement에 귀속 |

<aside>
⚠️

`EXPLAIN ANALYZE`는 실제 문장을 실행합니다. INSERT·UPDATE 계획은 전용 데이터셋과 명시적 트랜잭션에서 확인하고 `ROLLBACK`한 뒤, 행 수와 상태가 원복됐는지 다시 검증했습니다.

</aside>

---

## 3. 첫 가설 — LATERAL로 경매별 winner를 한 번에 가져오면 어떨까

### 3.1 여러 경매를 선점해도 winner를 한 건씩 조회하면 절반짜리 배치다

가장 단순한 개선은 `LIMIT 100 FOR UPDATE SKIP LOCKED`로 여러 경매를 선점한 뒤 기존 단건 정산을 100번 호출하는 것입니다. 그러나 이 경우 COMMIT은 줄일 수 있어도 공개 winner와 밀봉 winner 조회가 경매마다 남습니다.

그래서 다음 가설을 세웠습니다.

> “선점한 100개 경매를 외부 테이블로 두고, `LATERAL` 서브쿼리에서 각 경매의 최고 입찰 한 건을 가져오면 경매 ID·낙찰자·가격을 한 SQL에서 얻을 수 있지 않을까?”
> 

대표적인 실험 구조는 다음과 같습니다.

```sql
SELECT target.id,
       winner.bidder_id,
       winner.price
FROM (
    SELECT id
    FROM auction FORCE INDEX (idx_auction_status_ended_at)
    WHERE status = 'BID_ONGOING'
      AND ended_at <= NOW(6)
    ORDER BY ended_at, id
    LIMIT 100
) AS target
JOIN LATERAL (
    SELECT bid.bidder_id,
           bid.price
    FROM bid FORCE INDEX (idx_bid_winner)
    WHERE bid.auction_id = target.id
      AND bid.status = 'UP'
    ORDER BY bid.price DESC,
             bid.created_at ASC,
             bid.id ASC
    LIMIT 1
) AS winner ON TRUE;
```

### 3.2 단건 상수에서는 완벽했던 인덱스가 상관 서브쿼리에서는 같은 계획을 만들지 않았다

단일 경매 ID를 상수로 넣은 조회는 예상대로 한 건에서 멈췄습니다.

```
Limit: 1 row
└─ Covering index lookup
   condition: auction_id = 1157957 AND status = 'UP'
   rows = 1
```

하지만 `auction_id = target.id`로 바꾸자 실제 `EXPLAIN ANALYZE`는 다음 구조가 됐습니다.

```
LATERAL
└─ Limit 1
   └─ Sort: price DESC, created_at, id
      └─ Covering index lookup
         rows = 100, loops = 100
```

현재 MySQL 버전·통계·인덱스 조합에서 옵티마이저는 외부 컬럼을 참조하는 parameterized lookup에 대해 단건 상수 조회와 같은 인덱스 정렬 경로를 선택하지 않았습니다. 그 결과 경매마다 입찰 100행을 읽고 정렬했고, 100개 경매에서는 그 작업을 100번 반복했습니다.

<aside>
🧪

여기서 얻은 결론은 “LATERAL은 느리다”가 아닙니다. **논리적으로 `LIMIT 1`이 있으니 한 행만 읽을 것이라고 가정하지 않고, 상수 조건과 상관 조건의 실제 계획을 각각 확인한 결과 이 데이터셋에서는 이 가설을 폐기했다**는 것입니다.

</aside>

winner를 마감 시점에 입찰 테이블에서 다시 계산하는 한, SQL 모양만 바꿔서는 원하는 set-based 경로를 만들기 어려웠습니다.

---

## 4. 두 번째 가설 — winner 계산을 마감 경로에서 제거하자

### 4.1 읽기 병목을 쓰기 시점으로 이동했다

winner 조회가 배치화를 막고 있다면, 마감할 때 winner를 찾지 않도록 만들 수 있습니다. `auction`에 다음 스냅샷을 반정규화했습니다.

| 컬럼 | 의미 | 갱신 시점 |
| --- | --- | --- |
| `current_bidder_id` | 공개입찰 현재 최고 입찰자 | 공개입찰의 조건부 가격 UPDATE와 같은 문장 |
| `sealed_top_price` | 밀봉입찰 최고가 | 밀봉입찰 성공 시 |
| `sealed_top_bidder_id` | 밀봉입찰 최고 입찰자 | `sealed_top_price`와 원자적으로 함께 갱신 |

현재 `dev` 기준으로 컬럼 추가와 기존 데이터 백필은 `V15__add_auction_winner_columns.sql`, `V16__backfill_auction_winner_columns.sql`에 분리했습니다. 백필도 운영 winner 규칙과 동일한 정렬 기준을 사용했습니다.

반정규화 불변식은 다음과 같이 정의했습니다.

```
current_bidder_id가 있으면 current_price의 공개 최고 입찰자와 일치한다.
sealed_top_bidder_id와 sealed_top_price는 항상 함께 갱신된다.
밀봉 동가에서는 submitted_at ASC, id ASC 기준으로 먼저 온 입찰을 유지한다.
공개가와 밀봉가가 같으면 기존 정책대로 공개입찰을 선택한다.
```

최종 winner는 입찰 테이블을 다시 읽지 않고 아래 조건으로 결정할 수 있습니다.

```sql
CASE
    WHEN current_bidder_id IS NOT NULL
     AND (
          sealed_top_bidder_id IS NULL
          OR COALESCE(current_price, start_price) >= sealed_top_price
     )
    THEN current_bidder_id
    ELSE sealed_top_bidder_id
END
```

### 4.2 반정규화의 비용도 함께 받아들였다

이 선택은 공짜가 아닙니다.

- 입찰 성공 경로의 UPDATE 대상 컬럼이 늘어납니다.
- 애플리케이션 UPDATE와 백필 SQL이 같은 tie-break 규칙을 가져야 합니다.
- 일부 컬럼만 갱신되면 낙찰자와 낙찰가가 어긋날 수 있으므로 한 문장에서 원자적으로 바꿔야 합니다.
- 기존 데이터 전체를 백필하는 migration 비용이 생깁니다.

그 대신 마감 경로의 공개 winner 10,000회 + 밀봉 winner 10,000회 조회를 **0회**로 만들 수 있었습니다. 읽기가 집중되는 마감 burst에서 반복 조회를 없애기 위해, 이미 입찰 시 수행하던 원자 UPDATE에 작은 쓰기 비용을 추가한 선택입니다.

---

## 5. 먼저 JdbcTemplate으로 set-based 구조가 실제로 빠른지 검증했다

### 5.1 ORM 제약을 풀기 전에 DB 작업 형태부터 검증했다

첫 구현은 JdbcTemplate 기반 실험이었습니다. 선점한 100건을 한 트랜잭션에서 다음처럼 처리했습니다.

```
1. 최대 100건 SELECT ... FOR UPDATE SKIP LOCKED
2. 반정규화 컬럼으로 낙찰/유찰 분류
3. 낙찰 거래 multi-row INSERT
4. 낙찰 경매 bulk UPDATE
5. 유찰 경매 bulk UPDATE
6. COMMIT 1회
```

이 단계의 목적은 “JPA에서 어떻게 예쁘게 표현할까”가 아니라 **winner 조회와 건별 COMMIT을 없앤 set-based 구조 자체가 유효한지**를 먼저 확인하는 것이었습니다.

JdbcTemplate 검증 버전에서는 Java가 낙찰·유찰을 분류했으므로, 엔티티 전체가 아니라 판정에 필요한 반정규화 스냅샷만 projection으로 읽었습니다.

```sql
SELECT auction.id,
       auction.current_bidder_id,
       auction.current_price,
       auction.sealed_top_bidder_id,
       auction.sealed_top_price,
       auction.revision
FROM auction FORCE INDEX (idx_auction_status_ended_at)
WHERE auction.status = :status
  AND auction.ended_at <= NOW(6)
ORDER BY auction.ended_at, auction.id
LIMIT :batchSize
FOR UPDATE SKIP LOCKED;
```

이후 HQL `INSERT SELECT`가 winner 판정까지 DB 안에서 수행하게 되면서, 최종 repository 선점 projection은 SSE versioning에 필요한 `id`, `revision`만 남길 수 있었습니다.

```sql
SELECT auction.id AS auctionId,
       auction.revision AS revision
FROM auction FORCE INDEX (idx_auction_status_ended_at)
WHERE auction.status = :status
  AND auction.ended_at <= NOW(6)
ORDER BY auction.ended_at, auction.id
LIMIT :batchSize
FOR UPDATE SKIP LOCKED;
```

마감 시각은 애플리케이션 서버 시계가 아니라 batch마다 한 번 조회한 DB `current_timestamp(6)`을 사용했습니다. 같은 batch의 거래·경매에 동일한 `settledAt`을 넣고, 2서버의 시계 편차가 정산 결과에 섞이지 않게 했습니다.

### 5.2 100건 배치 결과

| 지표 | 1서버 | 2서버 |
| --- | --- | --- |
| HTTP wall | 1.9186초 | 1.0441초 |
| DB drain | 2.2433초 | 1.3413초 |
| 처리량 | 4,457.72건/초 | 7,455.45건/초 |
| closing lag p99 | 2.233895초 | 1.334172초 |
| 정합성 오류 | 0건 | 0건 |

최초 구조와 비교하면 DB drain은 1서버 **89.39%**, 2서버 **93.83%** 줄었습니다. 이 시점에 “배치화가 맞는 방향”이라는 것은 확인됐습니다.

HTTP 요청 표본은 1서버 1개, 2서버 2개뿐이므로 HTTP p50/p95/p99는 일반화하지 않았습니다. 성능 판정에는 10,000개 `completed_at`으로 만든 DB lag 분포와 DB drain을 사용했습니다.

### 5.3 Performance Schema에서 실제로 단건 경로가 사라졌는지 확인했다

| statement | 1서버 호출 / 누적 | 2서버 호출 / 누적 |
| --- | --- | --- |
| bulk `completeAll` | 100회 / 0.5239초 | 100회 / 0.5862초 |
| COMMIT | 101회 / 0.1708초 | 104회 / 0.1634초 |
| multi-row 거래 INSERT | 100회 / 0.1375초 | 100회 / 0.1510초 |
| 후보 선점 | 101회 / 0.0401초 | 104회 / 0.0719초 |
| DB 시각 조회 | 100회 / 0.0070초 | 100회 / 0.0077초 |

경매 엔티티 단건 조회, 공개 winner 조회, 밀봉 winner 조회, 단건 INSERT·UPDATE는 모두 0회였습니다. 임시 테이블은 메모리에서 처리됐고 disk temporary table도 0이었습니다.

대표 선점 실행계획도 `(status, ended_at)` 인덱스에서 100행을 순서대로 읽고 멈췄습니다.

```
Limit: 100 row(s)
(actual time=0.0704..0.170 rows=100 loops=1)
└─ Index range scan on auction
   using idx_auction_status_ended_at
   condition: status='BID_ONGOING' AND ended_at <= NOW(6)
```

---

## 6. JPA로 옮기자 새로운 문제가 생겼다 — “경매 ID와 가격의 쌍”을 어떻게 넘길 것인가

### 6.1 JPQL bulk UPDATE에는 임의의 `(auctionId, finalPrice)` 목록을 넘길 수 없다

JdbcTemplate에서는 다음처럼 경매별 값을 조립할 수 있습니다.

```
(auction_id=1, final_price=201000)
(auction_id=2, final_price=187000)
(auction_id=3, final_price=255000)
```

하지만 JPQL bulk UPDATE는 `List<Long>`을 `IN` 절에 넘길 수는 있어도, 임의 길이의 `(id, price)` pair를 table-valued parameter처럼 조인할 수 없습니다.

가능한 우회도 각각 문제가 있었습니다.

- 경매마다 UPDATE하면 다시 N회 왕복으로 돌아갑니다.
- 동적 `CASE WHEN id = ... THEN ...` SQL은 쿼리 길이와 parameter 수가 batch에 비례하고 유지보수가 어렵습니다.
- 임시 테이블은 JPA 추상화 밖의 별도 수명·권한·정리 정책이 필요합니다.

### 6.2 “거래를 먼저 만들고, 거래와 JOIN해 경매를 갱신한다”로 순서를 뒤집었다

낙찰 거래는 이미 `auction_id`, `buyer_id`, `final_price`를 갖는 관계형 행입니다. 그렇다면 Java에서 pair를 전달하는 대신 **DB 안에 거래 행을 먼저 만든 뒤, 그 테이블을 UPDATE의 입력으로 사용**할 수 있습니다.

```sql
UPDATE auction FORCE INDEX (PRIMARY)
JOIN auction_trade
  ON auction_trade.auction_id = auction.id
SET auction.status = 'COMPLETED',
    auction.current_price = auction_trade.final_price,
    auction.completed_at = :settledAt,
    auction.revision = auction.revision + 1,
    auction.last_modified_at = :settledAt
WHERE auction.id IN (:auctionIds)
  AND auction.status IN ('OPEN', 'BID_ONGOING');
```

낙찰자가 없는 경매는 측정 버전에서 별도 set-based UPDATE로 유찰 처리했습니다.

```sql
UPDATE auction FORCE INDEX (PRIMARY)
SET status = 'UNSOLD',
    completed_at = :settledAt,
    revision = revision + 1,
    last_modified_at = :settledAt
WHERE id IN (:auctionIds)
  AND status IN ('OPEN', 'BID_ONGOING');
```

이 설계는 단순한 SQL 트릭이 아니라 데이터 흐름을 바꾼 것입니다.

```
Java가 경매별 가격을 기억해 UPDATE에 전달
→ 거래가 낙찰 사실과 최종가를 먼저 영속화
→ 경매 UPDATE는 거래를 JOIN해 확정값을 읽음
```

거래가 존재하면 낙찰, 존재하지 않으면 유찰이라는 관계도 명확해졌습니다. 후속 정리에서는 이 관계를 이용해 낙찰·유찰 UPDATE도 한 문장으로 통합했습니다.

---

## 7. 그런데 `GenerationType.IDENTITY` 때문에 `saveAll()`은 벌크 INSERT가 아니었다

### 7.1 엔티티 100개를 넘긴다고 SQL 한 문장이 되지는 않는다

`AuctionTrade.id`는 `GenerationType.IDENTITY`입니다. IDENTITY는 INSERT 후 DB가 생성한 키를 즉시 받아야 하므로 Hibernate가 INSERT를 지연해 한 번에 묶기 어렵습니다. 따라서 `saveAll()`은 API 이름과 달리 이 경로에서 **100개의 엔티티 INSERT를 한 SQL로 바꾸지 못합니다.**

즉, UPDATE는 set-based로 만들었지만 거래 생성이 다시 행 단위 병목이 됐습니다.

### 7.2 JPQL에는 INSERT가 없지만 Hibernate HQL에는 `INSERT ... SELECT`가 있다

Hibernate HQL의 bulk DML을 사용하면 엔티티를 Java에서 100개 만들지 않고, DB가 `auction`에서 낙찰자와 낙찰가를 계산해 `auction_trade`에 직접 삽입할 수 있습니다.

```java
@Modifying
@Query("""
    insert into AuctionTrade
        (auction, buyer, status, finalPrice,
         purchasedAt, createdAt, lastModifiedAt)
    select target,
           winner,
           :status,
           case
               when target.currentBidderId is not null
                and (
                     target.sealedTopBidderId is null
                     or coalesce(target.currentPrice, target.startPrice)
                        >= target.sealedTopPrice
                )
               then coalesce(target.currentPrice, target.startPrice)
               else target.sealedTopPrice
           end,
           :settledAt,
           :settledAt,
           :settledAt
    from Auction target
    join Member winner
      on winner.id =
         case
             when target.currentBidderId is not null
              and (
                   target.sealedTopBidderId is null
                   or coalesce(target.currentPrice, target.startPrice)
                      >= target.sealedTopPrice
              )
             then target.currentBidderId
             else target.sealedTopBidderId
         end
    where target.id in :auctionIds
    """)
int insertWinnerTradesAll(
    @Param("auctionIds") List<Long> auctionIds,
    @Param("status") TradeStatus status,
    @Param("settledAt") LocalDateTime settledAt
);
```

이 쿼리의 역할은 세 가지입니다.

1. 반정규화된 공개·밀봉 최고가를 비교해 winner를 결정합니다.
2. winner가 있는 경매만 거래 행으로 변환합니다.
3. batch 전체를 한 번의 `INSERT ... SELECT`로 저장합니다.

Hibernate가 생성한 SQL의 `EXPLAIN ANALYZE`에서도 행별 INSERT 100문장이 아니라, **한 번의 INSERT 아래에서 batch target 100행과 Member PK lookup 100회를 조인**하는 구조가 확인됐습니다.

```
Insert into auction_trade
└─ Nested loop inner join
   actual time=0.86..0.98ms, rows=100, loops=1
   ├─ target: batch ID filter, rows=100
   └─ winner: Member PRIMARY KEY single-row lookup, loops=100
```

즉 IDENTITY로 인한 엔티티 INSERT 반복은 제거했지만, HQL 연관관계 표현 때문에 Member lookup은 남아 있었습니다. 이 관찰이 이후 native SQL로 JOIN을 제거한 근거가 됐습니다.

측정 버전의 트랜잭션은 다음 순서가 됐습니다.

```
후보 batch 선점
→ DB current_timestamp(6) 조회
→ HQL INSERT SELECT로 낙찰 거래 일괄 생성
→ auction JOIN auction_trade bulk UPDATE
→ 유찰 bulk UPDATE
→ COMMIT
```

### 7.3 bulk DML은 영속성 컨텍스트를 우회한다

HQL·native bulk DML은 managed entity를 하나씩 dirty checking하지 않습니다. 따라서 같은 트랜잭션에서 이미 적재된 `Auction` 엔티티를 다시 믿으면 stale state를 읽을 수 있습니다.

이 경로에서는 다음 원칙을 지켰습니다.

- 선점 결과는 필요한 식별자·revision projection으로만 받습니다.
- bulk DML 전에 필요한 flush 순서를 명시합니다.
- bulk UPDATE 뒤 managed `Auction`을 다시 사용하지 않습니다.
- transaction 종료를 영속성 컨텍스트의 경계로 삼습니다.

ORM을 사용하되, bulk DML이 ORM의 단위 작업 모델과 다르다는 점을 코드 구조에 반영했습니다.

---

## 8. HQL 적용 후 조금 느려졌다 — 정말 HQL이 원인이었을까

### 8.1 단발 결과만 보면 HQL `INSERT SELECT`가 의심스러웠다

JdbcTemplate multi-row INSERT를 HQL `INSERT SELECT`로 바꾼 뒤 일부 회차에서 0.56~1.01초 느려진 것처럼 보였습니다. 새로 바꾼 코드가 HQL이었기 때문에 가장 먼저 의심하기 쉬웠습니다.

하지만 “변경한 부분”과 “시간을 가장 많이 쓰는 부분”은 같지 않을 수 있습니다. 그래서 추측 대신 2서버 × 6회마다 Performance Schema digest를 초기화하고 statement 종류별 시간을 귀속시켰습니다.

### 8.2 먼저 측정 환경의 변동 폭을 확인했다

`compose.local.yaml`의 InnoDB buffer pool은 **256MB**인데, 측정 DB는 **3,046MB**였습니다. `auction` 테이블만 **885MB**, 그중 인덱스가 **575MB**였습니다.

```
DB working set / buffer pool ≈ 3,046MB / 256MB ≈ 11.9배
```

주요 테이블과 인덱스를 메모리에 모두 올릴 수 없으므로, 각 회차는 앞 실행이 남긴 buffer pool page와 eviction 상태에 영향을 받았습니다. 같은 HQL을 이미 한 번 실행한 서버에서 재실행이 더 느린 회차도 있어 최초 HQL parsing·plan 생성 비용이 큰 차이의 지배 원인이라는 가설도 맞지 않았습니다.

따라서 단발 wall time으로 JdbcTemplate과 HQL을 단정하지 않고, SQL별 누적시간과 반복 median을 함께 봤습니다.

### 8.3 실제 시간은 어디에 쓰였나

2서버 × 6회, 단위는 초입니다.

| 구문 | 회차별 누적시간 | 전체 비중 |
| --- | --- | --- |
| `completeAll` — `UPDATE auction JOIN auction_trade` | 0.443 ~ 0.561 | **59%** |
| COMMIT | 0.123 ~ 0.195 | 19% |
| **`insertWinnerTradesAll` — HQL bulk insert** | **0.108 ~ 0.146** | **15%** |
| 후보 선점 `SELECT ... SKIP LOCKED` | 0.030 ~ 0.049 | 5% |
| `markUnsoldAll` | 0.019 ~ 0.026 | 2% |
| `select current_timestamp(6)` | 약 0 | 0% |

의심받던 HQL INSERT는 전체의 15%였습니다. 이 문장이 통째로 2배 느려져도 추가되는 시간은 약 0.11~0.15초입니다. 관찰된 0.56~1.01초 차이를 설명할 수 없습니다.

<aside>
🔍

**결론:** “HQL로 바꾼 뒤 느려졌다”는 시간적 선후관계만으로 HQL을 원인으로 지목하지 않았습니다. statement digest로 비용을 분해하자 지배 항목은 HQL INSERT가 아니라 `completeAll` UPDATE와 COMMIT이었습니다.

</aside>

---

## 9. 진짜 비용은 `completeAll`, 그중에서도 보조 인덱스 유지비였다

### 9.1 UPDATE는 행 한 번만 바꾸는 작업이 아니었다

`completeAll`은 다음 세 주요 컬럼을 바꿉니다.

```
status
current_price
completed_at
```

측정 DB의 `auction`에는 보조 인덱스가 13개 있었고, 그중 9개가 이 세 컬럼을 포함했습니다.

| 변경 컬럼 | 영향받는 보조 인덱스 | 개수 |
| --- | --- | --- |
| `status` | `idx_auction_status_ended_at` | 1 |
| `current_price` | `idx_auction_current_price_asc_id_desc`
`idx_auction_current_price_desc_id_desc` | 2 |
| `completed_at` | `idx_auction_count`
`idx_auction_count2`
`idx_auction_recommended`
`idx_auction_snapshot_deadline`
`idx_auction_snapshot_latest`
`idx_auction_snapshot_price` | 6 |
| 합계 | 변경 컬럼을 포함하는 보조 인덱스 | **9** |

InnoDB에서 인덱스 키가 바뀌면 기존 secondary index entry를 delete-mark하고 새 entry를 삽입해야 합니다. 따라서 경매 1건 마감은 clustered row 갱신 외에도, 논리적으로 최대 **9개 보조 인덱스 × delete/insert = 18개 index entry 변경**을 동반합니다.

이는 “디스크 I/O가 정확히 18번”이라는 뜻은 아닙니다. buffer pool, change buffering, page 상태에 따라 물리 I/O는 달라집니다. 다만 SELECT용 인덱스가 UPDATE hot path에 쓰기 증폭을 부과한다는 구조적 비용은 피할 수 없습니다.

### 9.2 A/B 실험으로 인덱스 유지비를 분리했다

정말 인덱스가 원인인지 확인하기 위해 drain 전에 `current_price`를 최종 낙찰가 201,000원으로 미리 맞췄습니다. 그러면 `completeAll`이 같은 값을 다시 대입하므로 가격 인덱스 2개의 key 변경이 생략됩니다.

| 실험 | 변경되는 인덱스 | `completeAll` 평균 |
| --- | --- | --- |
| A: `current_price`가 200,000 → 201,000 | 9개 | 0.500초 |
| B: `current_price`가 이미 201,000 | 7개 | 0.446초 |

9개 중 2개만 제외했는데도 **약 11% 감소**했고, 네 회차에서 두 분포가 겹치지 않았습니다. 이 결과로 다음을 판단했습니다.

- HQL bulk INSERT는 전체의 15%라 큰 변동을 설명하지 못합니다.
- `completeAll`이 전체의 59%를 차지합니다.
- 그 UPDATE 안에서도 비즈니스 조건 계산보다 다수 보조 인덱스의 key 유지비가 큰 부분을 차지합니다.
- 이 비용은 JdbcTemplate 버전과 HQL 버전 모두 같은 `auction` UPDATE를 수행하므로 동일합니다.

즉 두 구현의 시간이 비슷하거나 캐시 상태에 따라 순서가 뒤바뀌는 것이 오히려 자연스러운 결과였습니다.

### 9.3 이후 인덱스를 “읽기 성능만 올리는 무료 구조”로 보지 않게 됐다

이번 작업 이후 인덱스 검토 기준을 다음처럼 바꿨습니다.

1. 인덱스를 추가할 때 해당 컬럼을 바꾸는 INSERT·UPDATE·DELETE hot path를 함께 나열합니다.
2. 기존 인덱스와 prefix·정렬 방향이 중복되는지 확인합니다.
3. 읽기 개선값뿐 아니라 write latency, rows updated, redo·buffer pool 지표도 함께 측정합니다.
4. 제거 후보는 바로 DROP하지 않고 invisible index/A-B 환경에서 조회 계획 회귀를 먼저 확인합니다.
5. lifecycle 전환 컬럼인 `status`, `completed_at`을 여러 목록 인덱스에 반복 포함시키는 설계를 별도 비용으로 관리합니다.

---

## 10. HQL은 끝이 아니라 DB-side bulk DML을 검증한 중간 다리였다

### 10.1 HQL의 `Member` 연관 JOIN은 최종 쿼리에 불필요했다

HQL에서는 `AuctionTrade.buyer`가 `Member` 연관관계이므로 buyer를 채우기 위해 `join Member winner`가 필요했습니다. 그러나 거래 생성에 실제로 필요한 값은 이미 반정규화된 `buyer_id`였습니다.

이 JOIN은 다음 비용을 만들 수 있습니다.

- batch의 각 winner마다 `member` PK lookup이 추가됩니다.
- 측정 환경의 REPEATABLE READ에서 `INSERT ... SELECT`가 읽는 source row에 공유 잠금이 남을 수 있습니다.
- 같은 회원의 입찰·보증금 경로가 member row의 배타 잠금을 요구하면 불필요한 경합 범위가 생깁니다.

따라서 최종 PR에서는 HQL로 set-based 가능성을 검증한 뒤, native `INSERT ... SELECT`로 buyer ID를 직접 기록했습니다.

```sql
INSERT INTO auction_trade
    (
        auction_id,
        buyer_id,
        status,
        final_price,
        purchased_at,
        created_at,
        last_modified_at
    )
SELECT winner.auction_id,
       winner.buyer_id,
       :status,
       winner.final_price,
       :settledAt,
       :settledAt,
       :settledAt
FROM (
    SELECT auction.id AS auction_id,
           CASE
               WHEN auction.current_bidder_id IS NOT NULL
                AND (
                     auction.sealed_top_bidder_id IS NULL
                     OR COALESCE(auction.current_price, auction.start_price)
                        >= auction.sealed_top_price
                )
               THEN auction.current_bidder_id
               ELSE auction.sealed_top_bidder_id
           END AS buyer_id,
           CASE
               WHEN auction.current_bidder_id IS NOT NULL
                AND (
                     auction.sealed_top_bidder_id IS NULL
                     OR COALESCE(auction.current_price, auction.start_price)
                        >= auction.sealed_top_price
                )
               THEN COALESCE(auction.current_price, auction.start_price)
               ELSE auction.sealed_top_price
           END AS final_price
    FROM auction
    WHERE auction.id IN (:auctionIds)
) AS winner
LEFT JOIN auction_trade AS settled
  ON settled.auction_id = winner.auction_id
WHERE winner.buyer_id IS NOT NULL
  AND settled.auction_id IS NULL;
```

### 10.2 이미 거래가 있는 경매를 제외해 재시도 가능성을 높였다

`LEFT JOIN auction_trade ... WHERE settled.auction_id IS NULL`은 단순 중복 방지 이상의 의미가 있습니다.

앞선 실행이 거래를 INSERT한 뒤 경매 UPDATE 전에 중단되는 비정상 상태가 생겨도, 다음 실행은 유니크 제약 예외로 계속 실패하지 않습니다. 기존 거래는 다시 INSERT하지 않고, 뒤따르는 경매 UPDATE가 그 거래를 그대로 사용해 마감을 완료할 수 있습니다.

유니크 제약은 최종 방어선으로 유지하고, 쿼리 자체도 재실행 가능한 방향으로 만들었습니다.

### 10.3 후속 정리는 벽시계가 아니라 결정적 지표로 판정했다

회원 JOIN 제거와 낙찰·유찰 UPDATE 통합의 벽시계 차이는 256MB buffer pool 환경의 회차 간 편차보다 작았습니다. 그래서 “몇 ms 빨라졌다”고 과장하지 않고 다음 결정적 변화만 확인했습니다.

```
drain당 rows examined: 50,000 → 30,500
batch당 핵심 statement: 4 → 3
member lookup: 제거
이미 거래가 있는 경매 재삽입: 제거
```

HQL은 실패한 선택이 아닙니다. **IDENTITY 엔티티 반복 INSERT를 DB-side set operation으로 바꿀 수 있음을 검증하고, 최종적으로 ORM이 강제한 불필요한 관계 JOIN까지 걷어내는 중간 단계**였습니다.

---

## 11. 최종적으로 batch size를 500으로 올렸다

### 11.1 100건에서 500건으로 올린 이유

100건 배치에서 구조적 병목은 제거됐지만, 10,000건을 비우려면 성공 트랜잭션이 100번 필요했습니다. 500건이면 20번이면 됩니다.

```
batch 100: 성공 transaction·INSERT·UPDATE·COMMIT 약 100회
batch 500: 성공 transaction·INSERT·UPDATE·COMMIT 약 20회
```

트랜잭션 고정비가 80% 줄어드는 대신, 한 트랜잭션의 잠금 행·`IN` parameter·rollback 범위가 5배가 됩니다. 1,000 이상으로 무작정 올리지 않고 500에서 반복 측정한 이유입니다.

### 11.2 전체 개선 단계 비교

최종값은 각 topology 5회 median입니다.

| 단계 | 1서버 drain / 처리량 | 2서버 drain / 처리량 |
| --- | --- | --- |
| 최초: 전체 후보 + 건별 트랜잭션 | 21.1496초 / 472.82건·초⁻¹ | 21.7215초 / 460.37건·초⁻¹ |
| 상태별 단건 선점 + 인덱스 고정 | 26.0953초 / 383.21건·초⁻¹ | 16.5580초 / 603.94건·초⁻¹ |
| set-based batch 100 | 2.2433초 / 4,457.72건·초⁻¹ | 1.3413초 / 7,455.45건·초⁻¹ |
| **set-based batch 500, 5회 median** | **1.0500초 / 9,523.81건·초⁻¹** | **1.0923초 / 9,155.00건·초⁻¹** |

| 최종 개선 | 1서버 | 2서버 |
| --- | --- | --- |
| drain 감소 | **-95.04%** | **-94.97%** |
| 속도 배수 | **20.14배** | **19.89배** |
| 정합성 오류 | 0건 | 0건 |

### 11.3 최종 구간에서는 2서버가 더 빠르지 않았다

batch 100에서는 두 서버가 `SKIP LOCKED`로 일을 나눠 1.3413초까지 줄었습니다. 그러나 batch 500 median에서는 2서버가 1.0923초로 1서버 1.0500초보다 **4.03% 느렸습니다.**

애플리케이션 서버를 늘려도 두 서버가 같은 MySQL, 같은 buffer pool, 같은 `auction` 보조 인덱스를 갱신합니다. 후보 분배가 병목일 때는 scale-out이 도움이 됐지만, 트랜잭션 수를 20번까지 줄인 뒤에는 공유 DB의 UPDATE·COMMIT이 병목이 됐습니다.

이는 “2서버 확장 실패”가 아니라 **병목이 애플리케이션 작업 분배에서 단일 MySQL 쓰기 경로로 이동했다는 관측**입니다.

---

## 12. 빠르기만 한 배치가 되지 않도록 정합성과 동시성을 검증했다

### 12.1 검증한 시나리오

- 공개입찰 낙찰
- 밀봉입찰 낙찰
- 공개·밀봉 동가에서 정책에 맞는 winner 선택
- 무입찰 유찰
- 낙찰·유찰 혼합 batch
- 후보 없음
- 기존 거래가 섞인 재실행
- 1서버·2서버 동시 drain
- 거래 중복, 가격 불일치, buyer 불일치 전수 검사

전체 `./gradlew test` **571개**가 통과했고, 마감 배치 통합 테스트와 10,000건 실제 drain을 별도로 수행했습니다. batch 500은 1서버 5회 + 2서버 5회, 총 10회 모두 다음 오류가 0건이었습니다.

```
마감되지 않은 경매
auction.current_price ≠ auction_trade.final_price
정책상 winner ≠ auction_trade.buyer_id
경매별 거래 2건 이상
기존 거래의 final_price 변경
배치 실패 로그
```

대표적인 전수 검증 SQL은 다음과 같습니다.

```sql
-- closing-worst-v1은 모든 경매의 예상 winner가 밀봉 최고 입찰자,
-- 예상 최종가가 201,000원이 되도록 만든 dataset이다.
SELECT COUNT(*) AS mismatch_count
FROM auction AS a
LEFT JOIN auction_trade AS t
  ON t.auction_id = a.id
WHERE a.contact = 'closing-worst-v1'
  AND (
       a.status <> 'COMPLETED'
       OR t.auction_id IS NULL
       OR a.current_price <> 201000
       OR t.final_price <> 201000
       OR t.buyer_id <> a.sealed_top_bidder_id
  );

-- 경매별 중복 거래
SELECT auction_id, COUNT(*) AS trade_count
FROM auction_trade
WHERE auction_id IN (
    SELECT id
    FROM auction
    WHERE contact = 'closing-worst-v1'
)
GROUP BY auction_id
HAVING COUNT(*) > 1;
```

### 12.2 `SKIP LOCKED`에서 “짧은 batch”는 “큐가 비었다”가 아니다

초기 loop는 조회 결과가 `batchSize`보다 작으면 종료했습니다. 그러나 2서버에서는 다른 서버가 일부 행을 잠근 순간 `SKIP LOCKED`가 그 행을 건너뛰므로, 아직 후보가 남아 있어도 짧은 batch가 반환될 수 있습니다.

```
요청: LIMIT 500
서버 A가 300행 잠금
서버 B 조회 결과: 200행
```

서버 B가 `200 < 500`을 큐 종료로 해석하면 남은 후보를 버릴 수 있습니다. 따라서 종료 조건을 batch 길이가 아니라 **실제로 닫힌 행 수가 0인지**로 바꿨습니다.

이 문제는 단위 테스트만으로 발견하기 어려워, 실제 2서버 동시 선점과 반복 drain으로 검증했습니다.

### 12.3 중복 정산은 여러 층에서 방어했다

```
1차: SELECT ... FOR UPDATE SKIP LOCKED로 동일 시점 중복 선점 회피
2차: 현재 status 조건으로 이미 마감된 경매 제외
3차: INSERT SELECT의 anti-join으로 기존 거래 제외
4차: auction_trade.auction_id UNIQUE 제약
5차: 후속 UPDATE가 기존 거래를 재사용하도록 설계
```

동시성 안전성을 애플리케이션의 한 번의 `if`에 맡기지 않고, 잠금·조건부 DML·멱등성·DB 제약으로 겹쳐 두었습니다.

---

## 13. 트레이드오프와 남은 검증

| 선택 | 얻은 것 | 지불한 비용 / 남은 검증 |
| --- | --- | --- |
| winner 반정규화 | 마감 시 winner 조회 20,000회 제거 | 입찰 UPDATE 복잡도·백필·불변식 관리 |
| batch 500 | 10,000건을 20개 성공 트랜잭션으로 처리 | 잠금 행·`IN` parameter·rollback 범위 5배 |
| HQL/native bulk DML | IDENTITY 엔티티 반복 INSERT 제거 | 영속성 컨텍스트 우회와 SQL 종속성 |
| `SKIP LOCKED` | 2서버가 기다리지 않고 작업 분배 | 순서가 엄격하지 않으며 짧은 batch 종료 조건 주의 |
| 다수 조회 인덱스 | 목록·snapshot 읽기 가속 | 마감 UPDATE의 보조 인덱스 write amplification |

아직 다음은 운영 일반화 전에 추가로 확인해야 합니다.

- 실제 입찰이 계속 들어오는 mixed workload에서 batch 500의 lock hold와 입찰 latency
- deadlock·lock wait 분포와 retry 정책
- 기존 전체 `auction`을 갱신하는 winner backfill의 운영 데이터 소요 시간
- 더 큰 buffer pool·운영 스토리지에서의 절대 drain
- batch 1,000 이상에서 얻는 COMMIT 절감과 잠금 범위 증가의 교차점
- SSE 구독·이벤트 전송까지 포함한 end-to-end 완료 체감 시간

<aside>
⚖️

최종 수치가 좋다는 이유만으로 batch를 계속 키우지 않았습니다. 현재 10,000건에서는 500이 충분했지만, 온라인 입찰과의 충돌을 측정하지 않은 상태에서 1,000 이상을 운영 기본값으로 올릴 근거는 없다고 판단했습니다.

</aside>

---

## 14. 이번 작업에서 얻은 핵심 판단 기준

| 관찰 | 처음 떠올릴 수 있는 결론 | 실제 판단 |
| --- | --- | --- |
| 선점 쿼리가 98% 빨라짐 | 전체도 빨라질 것 | 전체 drain은 COMMIT·winner·쓰기 고정비가 지배 |
| LATERAL에 `LIMIT 1` 존재 | 경매당 한 행만 읽을 것 | `EXPLAIN ANALYZE`에서 100행 정렬 × 100 loops 확인 후 폐기 |
| HQL 전환 뒤 단발 시간이 증가 | HQL이 원인 | digest에서 HQL 15%, `completeAll` 59%로 반증 |
| SELECT 인덱스가 많음 | 읽기가 빨라져 좋은 것 | 마감 1건마다 9개 secondary index key 유지비 발생 |
| 2서버가 중간 단계에서 빠름 | 계속 서버를 늘리면 됨 | 최종 병목은 공유 MySQL UPDATE·COMMIT, 2서버가 4.03% 느림 |
| `saveAll()` 사용 | 자동으로 bulk INSERT | IDENTITY에서는 행별 INSERT, HQL/native `INSERT SELECT` 필요 |

<aside>
💡

**면접에서 이 작업을 한 문장으로 설명한다면:** “10,000건 동시 마감에서 단건 쿼리를 튜닝하는 데 그치지 않고, 실행계획으로 실패 가설을 제거하고 winner를 쓰기 시점에 반정규화한 뒤 HQL/native set-based DML로 트랜잭션 수를 줄였습니다. 이후 Performance Schema와 A/B 실험으로 남은 병목이 ORM이 아니라 보조 인덱스 유지비임을 분리해, 1서버 drain을 21.15초에서 1.05초로 줄였습니다.”

</aside>

---

## 15. 관련 코드와 기록

- [PR #219 — 경매 마감을 set-based 배치로 전환](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/219)
- `f5203f0` — 경매 낙찰자 반정규화 컬럼과 백필
- `f20cd6f` — 입찰 성공 시 최고 입찰자 함께 갱신
- `fbd4556` — HQL INSERT SELECT와 일괄 UPDATE 추가
- `88f2aa1` — 마감 실행을 batch 단위로 전환
- `a935de2` — 낙찰 거래 INSERT에서 불필요한 Member JOIN 제거
- `15074b4` — 낙찰·유찰 마감을 한 문장으로 통합