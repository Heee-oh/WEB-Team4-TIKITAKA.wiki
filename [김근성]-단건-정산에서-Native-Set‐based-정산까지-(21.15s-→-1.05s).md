
작업일 | 2026-08-16–17
-- | --
상태 | 구현 · PR 병합 · 1·2서버 반복 측정 · 정합성 검증 완료
관련 | Issue #210 · PR #219 · f5203f0 · f20cd6f · fbd4556 · 88f2aa1 · a935de2
측정 | closing-worst-v1 · MySQL Performance Schema digest · EXPLAIN ANALYZE · Prometheus · cAdvisor · 정합성 검증 SQL
대상 | 상향 경매 마감 스케줄러 · 10,000건 동시 마감 · 공개입찰 1,000,000건 + 밀봉입찰 1,000,000건
환경 | MySQL 8.4.10 · InnoDB buffer pool 256MB · 애플리케이션 1서버/2서버 · SSE 전송 구간 제외
원본 | 경매 마감 성능 실험 로그

> 본 문서는 문제 해결, 구현, 테스트 과정 도중 기록한 내용을 바탕으로 AI를 활용하여 초고를 작성 한 뒤 직접 검수, 첨삭을 한 문서입니다. 마지막 첨삭일 : 8월 18일

> [!NOTE]
> - 전편에서 후보 선점 SQL의 누적 검사 행을 50,015,000행 → 10,000행(-99.98%)까지 줄였지만, 1서버 전체 drain은 **26.0953초**였다. 병목이 SQL 탐색에서 **경매별 winner 조회·쓰기·COMMIT 반복**으로 이동한 상태였다.
> - 이번에는 경매마다 정산하던 구조를 **500건 단위 set-based 정산**으로 바꿔 10,000건 동시 마감의 1서버 DB drain median을 **21.1496초 → 1.0500초(-95.04%, 20.14배)** 로 줄였다.
> - Native `INSERT SELECT` 적용 후 일부 회차가 느려졌지만, Performance Schema로 분해하자 bulk INSERT는 전체의 **15%**, `completeAll` UPDATE는 **59%**였다. A/B 실험으로 남은 비용의 주요 원인이 **보조 인덱스 유지비**임을 확인했다.
> - 거래 적재는 처음부터 native `INSERT SELECT`로 작성해 `Member` JOIN 없이 `buyer_id`만 기록했고, batch는 500으로 조정했다. 1·2서버 각 5회, 총 10회에서 상태·가격·낙찰자·거래 중복 오류는 모두 **0건**이었다.
---

# 1. 문제 상황

이 문서는 [전편: 실행계획·인덱스·데이터 분포로 경매 마감 SQL 병목 추적](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B%EA%B9%80%EA%B7%BC%EC%84%B1%5D-%EC%8B%A4%ED%96%89%EA%B3%84%ED%9A%8D%C2%B7%EC%9D%B8%EB%8D%B1%EC%8A%A4%C2%B7%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B6%84%ED%8F%AC%EB%A1%9C-%EA%B2%BD%EB%A7%A4-%EB%A7%88%EA%B0%90-SQL-%EB%B3%91%EB%AA%A9-%EC%B6%94%EC%A0%81-(5,001%EB%A7%8C-%ED%96%89-%E2%86%92-1%EB%A7%8C-%ED%96%89)))의 다음 단계다. 전편에서는 실행계획·인덱스·데이터 분포를 따라 후보 선점과 winner 조회 SQL을 줄였고, 마지막에 **남은 병목이 경매별 트랜잭션과 COMMIT 반복으로 이동했다**고 판단했다. 여기서는 바로 그 지점부터 시작한다.

## 1.1 단건 처리의 선형 비용

이전까지 개선한 마감 스케줄러는 종료 대상 ID를 조회한 뒤 경매마다 별도 트랜잭션을 열어 다음 작업을 반복했다.

```mermaid
flowchart TD
    S[상태별 마감 루프] --> Q1[Q1 LIMIT 1 FOR UPDATE SKIP LOCKED]
    Q1 --> Q2[Q2 Auction 조회]
    Q2 --> Q3[Q3 DB 현재 시각]
    Q3 --> Q4[Q4 공개입찰 winner 조회]
    Q3 --> Q5[Q5 밀봉입찰 winner 조회]
    Q4 --> W[Java에서 winner 비교]
    Q5 --> W
    W --> Q6[Q6 AuctionTrade INSERT]
    Q6 --> Q7[Q7 Auction UPDATE]
    Q7 --> C[COMMIT]
    C --> S
```

| 구간 | 단건 최적화 상태 | 10,000건 burst에서 남는 비용 |
| --- | --- | --- |
| 후보 선점 | `LIMIT 1`  • `(status, ended_at)` 인덱스 | 쿼리 자체는 충분히 작아짐 |
| winner 조회 | 공개·밀봉 각각 인덱스 `LIMIT 1` | 경매마다 2회, 최대 20,000회 반복 |
| 거래·경매 쓰기 | 각각 단건 INSERT·UPDATE | 경매마다 반복 |
| COMMIT | 경매 1건 = 트랜잭션 1개 | 10,000건에 고정비가 선형 누적 |

이 구조는 한 경매의 실패가 다른 경매를 롤백시키지 않고, `FOR UPDATE SKIP LOCKED`와 `auction_trade.auction_id` 유니크 제약으로 중복 정산을 방어한다는 장점이 있었다. 그러나 같은 시각에 `K`건이 끝나면 winner 조회, INSERT, UPDATE, COMMIT도 거의 `K`번 반복된다.

## 1.2 단건 선점 최적화의 한계

먼저 후보 선점 쿼리를 상태별 동등 조건과 `(status, ended_at)` 인덱스 경로로 고정했다.

```sql
SELECT id
FROM auction FORCE INDEX (idx_auction_status_ended_at)
WHERE status = :status
  AND ended_at <= NOW(6)
ORDER BY ended_at, id
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

선점 쿼리 자체는 크게 좋아졌다.

| 선점 지표 | 개선 전 | 개선 후 | 변화 |
| --- | --- | --- | --- |
| drain당 검사 행 | 50,015,000 | 10,000 | **-99.98%** |
| 선점 1회 평균 | 5.284ms | 0.0678ms | **-98.72%** |
| filesort | 발생 | 없음 | 제거 |

하지만 전체 drain은 다음과 같았다.

| 단계 | 1서버 DB drain | 2서버 DB drain |
| --- | --- | --- |
| 최초: 전체 후보 목록 + 건별 트랜잭션 | 21.1496초 | 21.7215초 |
| 상태별 단건 선점 + 인덱스 경로 고정 | 26.0953초 | 16.5580초 |

1서버에서는 오히려 느려졌고, 2서버에서만 작업 분배 효과가 일부 나타났다. **후보를 찾는 비용은 제거했지만, 경매마다 반복되는 winner 조회·쓰기·COMMIT 비용은 그대로**였기 때문이다. 

후보 선점의 검사 행을 99.98% 줄였는데도 전체 drain은 수십 초에 머물렀다. 따라서 다음 개선 단위는 더 빠른 `LIMIT 1`이나 추가 인덱스가 아니라 **여러 경매를 한 번의 트랜잭션과 set-based DML로 정산해 반복 횟수 자체를 줄이는 것**이어야 했다.

---

# 2. 재현 환경과 측정 기준

## 2.1 측정 방식

장마감의 작업량은 사용자 요청 수가 아니라 **같은 시각에 종료되는 경매 수**가 결정한다. 그래서 첫 기준선은 k6로 API RPS를 올리는 대신 다음 절차로 측정했다.

1. 미래 마감 상태의 10,000건을 준비한다.
2. DB 시각으로 `ended_at`을 과거로 변경하고 commit한다.
3. 자동 스케줄러 대신 키로 보호된 수동 endpoint를 즉시 호출한다.
4. 마지막 경매가 `COMPLETED`가 될 때까지 polling한다.
5. activation commit 시각부터 마지막 `completed_at`까지를 drain time으로 계산한다.

## 2.2 환경과 토폴로지

| **항목** | **조건** |
| --- | --- |
| DB | Docker MySQL 8.4.10, InnoDB buffer pool 256MB |
| 애플리케이션 | 동일 이미지의 서버 컨테이너 1대 / 2대 비교 |
| 2서버 라우팅 | Nginx round-robin, `X-Bidwin-Upstream`으로 서로 다른 인스턴스 도달 확인 |
| 실행 | `load-test` profile에서 자동 scheduler OFF, 수동 endpoint ON |
| 관측 | Prometheus 5초 scrape, Grafana, cAdvisor, MySQL Exporter, JVM/HikariCP |
| SQL 집계 | 구성별 실행 전 Performance Schema statement digest 초기화 |
| 제외 | 사용자 트래픽 없음, SSE subscriber 0명 |

## 2.3 테스트 데이터

| **데이터** | **규모** | **의도** |
| --- | --- | --- |
| UP 경매 | 10,000건 | 모두 `BID_ONGOING`, 한 시각에 종료 |
| 공개입찰 | 1,000,000건 | 경매당 100건, 공개 winner SQL 반복 |
| 밀봉입찰 | 1,000,000건 | 경매당 100건, 밀봉 winner SQL 반복 |
| 밀봉 동률 | 가격·제출시각 동일 | `price DESC → submitted_at ASC → id ASC`의 마지막 tie-break까지 실행 |
| marker | `closing-worst-v1` | 데이터 준비·복원·정합성 검증 범위 고정 |

---

# 3. LATERAL winner 일괄 조회

## 3.1 경매별 winner를 한 SQL로 조회

가장 단순한 개선은 `LIMIT 100 FOR UPDATE SKIP LOCKED`로 여러 경매를 선점한 뒤 기존 단건 정산을 100번 호출하는 것이다. 그러나 이 경우 COMMIT은 줄일 수 있어도 공개 winner와 밀봉 winner 조회가 경매마다 남다.

그래서 이러한 방법 대신 “선점한 100개 경매를 넘겨 서브쿼리에서 각 경매의 최고 입찰 한 건을 가져오면 경매 ID·낙찰자·가격을 한 SQL에서 얻을 수 있지 않을까?” 라는 생각을 하게 되었다.

이를 위해 검색을 하던 중 `LATERAL` 서브쿼리를 사용하면 외부 테이블의 컬럼에 접근할 수 있다는 사실을 알게되어 구조를 작성해보았다.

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

## 3.2 LATERAL 실행계획 비교

작성 이후에 실행계획을 확인해보았다. 단일 경매 ID를 상수로 넣은 조회는 예상대로 한 건에서 멈췄다.

```
Limit: 1 row
└─ Covering index lookup
   condition: auction_id = 1157957 AND status = 'UP'
   rows = 1
```

하지만 `auction_id = target.id`로 바꾸자 실제 `EXPLAIN ANALYZE`는 다음 구조가 됐다.

```
LATERAL
└─ Limit 1
   └─ Sort: price DESC, created_at, id
      └─ Covering index lookup
         rows = 100, loops = 100
```

현재 MySQL 버전·통계·인덱스 조합에서 옵티마이저는 외부 컬럼을 참조하는 parameterized lookup에 대해 단건 상수 조회와 같은 인덱스 정렬 경로를 선택하지 않았다. 그 결과 경매마다 입찰 100행을 읽고 정렬했고, 100개 경매에서는 그 작업을 100번 반복했다.

winner를 마감 시점에 입찰 테이블에서 다시 계산하는 한, SQL 모양만 바꿔서는 원하는 set-based 경로를 만들기 어려웠다.

---

# 4. Winner 반정규화

## 4.1 읽기 비용의 쓰기 전환

winner 조회가 배치화를 막고 있기에 고민하던 중, 현재 입찰시 current_price, bid_count 등을 업데이트 하고 있다는 사실이 떠올랐다.

이때 업데이트 과정에 입찰자를 같이 넣는다면 경매 마감 과정에서 낙찰자를 찾는 비용을 제거할 수 있다.

이를 위해 `auction`에 다음 스냅샷을 반정규화했다.

| 컬럼 | 의미 | 갱신 시점 |
| --- | --- | --- |
| `current_bidder_id` | 공개입찰 현재 최고 입찰자 | 공개입찰의 조건부 가격 UPDATE와 같은 문장 |
| `sealed_top_price` | 밀봉입찰 최고가 | 밀봉입찰 성공 시 |
| `sealed_top_bidder_id` | 밀봉입찰 최고 입찰자 | `sealed_top_price`와 원자적으로 함께 갱신 |

이를 통해 최종 winner는 입찰 테이블을 다시 읽지 않고 아래 조건으로 결정할 수 있다.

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

## 4.2 반정규화 비용과 불변식

하지만 이 선택은 공짜가 아니다.

- 입찰 성공 경로의 UPDATE 대상 컬럼이 늘어난다.
- 일부 컬럼만 갱신되면 낙찰자와 낙찰가가 어긋날 수 있으므로 한 문장에서 원자적으로 바꿔야 한다.
- 기존 데이터 전체를 백필하는 migration 비용이 생긴다.

그 대신 마감 경로의 공개 winner 10,000회 + 밀봉 winner 10,000회 조회를 **0회**로 만들 수 있었다. 읽기가 집중되는 마감 burst에서 반복 조회를 없애기 위해, 이미 입찰 시 수행하던 원자 UPDATE에 작은 쓰기 비용을 추가하기로 하였다.

---

# 5. Native set-based 정산 적용

## 5.1 경매별 가격 전달 제약

이제 모든 문제가 해소되었기에 set-based를 적용한다. 

만약 JdbcTemplate를 사용하는 경우, 다음처럼 경매별 값을 조립할 수 있다.

```
(auction_id=1, final_price=201000)
(auction_id=2, final_price=187000)
(auction_id=3, final_price=255000)
```

하지만 한 문장으로 묶으면 사정이 달라진다. UPDATE에 `List<Long>`을 `IN` 절로 넘길 수는 있어도, MySQL에는 table-valued parameter가 없어 임의 길이의 `(id, price)` pair를 조인 대상으로 넘길 수 없다. JPQL bulk UPDATE도 같은 제약을 받는다.

가능한 우회도 각각 문제가 있었다.

- 경매마다 UPDATE → 다시 N회 왕복으로 돌아간다.
- 동적 `CASE WHEN id = ... THEN ...` SQL → 쿼리 길이와 parameter 수가 batch에 비례하고 유지보수가 어렵다.
- 임시 테이블 → JPA 추상화 밖의 별도 수명·권한·정리 정책이 필요하다.

즉 set-based에 id와 price를 제공할 방법을 찾아야했다.

## 5.2 거래 선생성 후 JOIN UPDATE

이를 해결할 방법을 찾던 도중 거래에서 해결책을 찾았다.

낙찰 거래는 이미 `auction_id`, `buyer_id`, `final_price`를 갖는 관계형 행이다. 그렇다면 애플리케이션에서 pair를 전달하는 대신 **DB 안에 거래 행을 먼저 만든 뒤,** **그 테이블을 UPDATE의 입력**으로 사용한다면 id와 price를 제공할 수 있게 된다.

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

거래를 만들 수 없는 경우, 즉 유찰 경매는 낙찰자 판정을 한뒤 별도 set-based UPDATE로 유찰 처리했다.

```sql
UPDATE auction FORCE INDEX (PRIMARY)
SET status = 'UNSOLD',
    completed_at = :settledAt,
    revision = revision + 1,
    last_modified_at = :settledAt
WHERE id IN (:auctionIds)
  AND status IN ('OPEN', 'BID_ONGOING');
```

거래가 존재하면 낙찰, 존재하지 않으면 유찰이라는 관계도 명확해졌다. 후속 정리에서는 이 관계를 이용해 낙찰·유찰 UPDATE도 한 문장으로 통합했다.

---

# 7. GenerationType.IDENTITY 벌크 인서트 문제

## 7.1 saveAll()의 행별 INSERT

이제 로직은 거래를 먼저 INSERT 한다. 하지만 `AuctionTrade.id`는 `GenerationType.IDENTITY`이다. 

IDENTITY는 INSERT 후 DB가 생성한 키를 즉시 받아야 하므로 Hibernate가 INSERT를 지연해 한 번에 묶을 수 없고, 따라서 `saveAll()`은 API 이름과 달리 이 경로에서 **100개의 엔티티 INSERT를 한 SQL로 바꾸지 못한다.**

즉, UPDATE는 set-based로 만들었지만, 이번엔 거래 생성이 다시 행 단위로 INSERT 해야하는 병목이 됐다.

## 7.2 Native INSERT SELECT

어쩔 수 없는 부분인가 생각하던 도중, 거래 행을 만드는 데 필요한 값이 반정규화 덕분에 이미 `auction`에 다 있다는 점을 다시 봤다.

그러면 엔티티를 Java에서 100개 만들 이유가 없다. `INSERT ... SELECT` 한 문장으로 DB가 `auction`에서 낙찰자와 낙찰가를 계산해 `auction_trade`에 직접 삽입하게 할 수 있다.

```java
@Modifying
@Query(value = """
        INSERT INTO auction_trade
            (auction_id, buyer_id, status, final_price,
             purchased_at, created_at, last_modified_at)
        SELECT winner.auction_id,
               winner.buyer_id,
               :status,
               winner.final_price,
               :settledAt,
               :settledAt,
               :settledAt
        FROM (
            SELECT auction.id AS auction_id,
                   CASE WHEN auction.current_bidder_id IS NOT NULL
                             AND (auction.sealed_top_bidder_id IS NULL
                                  OR COALESCE(auction.current_price, auction.start_price)
                                     >= auction.sealed_top_price)
                        THEN auction.current_bidder_id
                        ELSE auction.sealed_top_bidder_id
                   END AS buyer_id,
                   CASE WHEN auction.current_bidder_id IS NOT NULL
                             AND (auction.sealed_top_bidder_id IS NULL
                                  OR COALESCE(auction.current_price, auction.start_price)
                                     >= auction.sealed_top_price)
                        THEN COALESCE(auction.current_price, auction.start_price)
                        ELSE auction.sealed_top_price
                   END AS final_price
            FROM auction
            WHERE auction.id IN (:auctionIds)
        ) AS winner
        LEFT JOIN auction_trade settled ON settled.auction_id = winner.auction_id
        WHERE winner.buyer_id IS NOT NULL
          AND settled.auction_id IS NULL
        """, nativeQuery = true)
int insertWinnerTradesAll(
        @Param("auctionIds") List<Long> auctionIds,
        @Param("status") String status,
        @Param("settledAt") LocalDateTime settledAt
);
```

이 쿼리의 역할은 네 가지이다.

1. 반정규화된 공개·밀봉 최고가를 비교해 winner를 결정한다.
2. winner가 있는 경매만 거래 행으로 변환한다.
3. 이미 거래가 있는 경매는 `LEFT JOIN`으로 제외한다.
4. batch 전체를 한 번의 `INSERT ... SELECT`로 저장한다.

`EXPLAIN ANALYZE`에서도 행별 INSERT 100문장이 아니라, **한 번의 INSERT 아래에서 batch 100행을 훑는 단일 경로**가 확인됐다. winner 판정은 그 스캔 안의 `CASE` 계산이고, `member` 조회는 계획에 아예 없다.

```
Insert into auction_trade
└─ Left join (settled.auction_id = winner.auction_id)
   ├─ winner: auction, batch ID filter, rows=100
   └─ settled: auction_trade, auction_id unique key probe
```

즉 IDENTITY 때문에 100번으로 쪼개졌던 엔티티 INSERT는 batch당 한 문장으로 접혔고, 낙찰자를 채우기 위한 추가 조회도 남지 않았다.

측정 버전의 트랜잭션은 다음 순서가 됐다.

```
후보 batch 선점
→ DB current_timestamp(6) 조회
→ native INSERT SELECT로 낙찰 거래 일괄 생성
→ auction JOIN auction_trade bulk UPDATE
→ 유찰 bulk UPDATE
→ COMMIT
```

---

# 8. 인덱스 유지비

## 8.1 completeAll의 보조 인덱스 유지비

`completeAll`은 다음 세 주요 컬럼을 바꾼다.

```
status
current_price
completed_at
```

측정 DB의 `auction`에는 보조 인덱스가 13개 있었고, 그중 9개가 이 세 컬럼을 포함했다.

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

InnoDB에서 인덱스 키가 바뀌면 기존 secondary index entry를 delete-mark하고 새 entry를 삽입해야 한다. 따라서 경매 1건 마감은 clustered row 갱신 외에도, 논리적으로 최대 **9개 보조 인덱스 × delete/insert = 18개 index entry 변경**을 동반한다.

## 8.2 인덱스 유지비 A/B 검증

정말 인덱스가 원인인지 확인하기 위해 drain 전에 `current_price`를 최종 낙찰가 201,000원으로 미리 맞췄다. 그러면 `completeAll`이 같은 값을 다시 대입하므로 가격 인덱스 2개의 key 변경이 생략된다.

| 실험 | 변경되는 인덱스 | `completeAll` 평균 |
| --- | --- | --- |
| A: `current_price`가 200,000 → 201,000 | 9개 | 0.500초 |
| B: `current_price`가 이미 201,000 | 7개 | 0.446초 |

9개 중 2개만 제외했는데도 **약 11% 감소**했고, 네 회차에서 두 분포가 겹치지 않았다. 이 결과로 다음을 판단했다.

- bulk INSERT SELECT는 전체의 15%라 큰 변동을 설명하지 못한다.
- `completeAll`이 전체의 59%를 차지한다.
- 그 UPDATE 안에서도 비즈니스 조건 계산보다 다수 보조 인덱스의 key 유지비가 큰 부분을 차지한다.
- 이 비용은 JdbcTemplate 버전과 native INSERT SELECT 버전 모두 같은 `auction` UPDATE를 수행하므로 동일하다.

즉 두 구현의 시간이 비슷하거나 캐시 상태에 따라 순서가 뒤바뀌는 것이 오히려 자연스러운 결과였다.

---

# 9. 최종 구조

## 9.1 낙찰·유찰 마감 통합

거래가 있으면 낙찰, 없으면 유찰이므로 두 UPDATE를 따로 돌릴 이유가 없었다. 두 문장으로 두면 뒤 문장이 이미 마감된 행까지 `IN` 목록만큼 다시 훑는다. 그래서 후속 정리에서 이 관계를 그대로 이용해 `LEFT JOIN` 한 문장으로 합쳤다.

```sql
UPDATE auction FORCE INDEX (PRIMARY)
LEFT JOIN auction_trade ON auction_trade.auction_id = auction.id
SET auction.status = CASE WHEN auction_trade.auction_id IS NULL
                          THEN 'UNSOLD'
                          ELSE 'COMPLETED'
                     END,
    auction.current_price =
            COALESCE(auction_trade.final_price, auction.current_price),
    auction.completed_at = :settledAt,
    auction.revision = auction.revision + 1,
    auction.last_modified_at = :settledAt
WHERE auction.id IN (:auctionIds)
  AND auction.status IN ('OPEN', 'BID_ONGOING');
```

유찰분의 `current_price`는 `COALESCE`로 원래 값을 그대로 대입한다. 값이 같으면 MySQL이 변경으로 치지 않으므로, 9절에서 확인한 가격 인덱스 2개의 key 유지비가 유찰 경매에는 붙지 않는다.

## 9.2 기존 거래 제외와 재시도

`LEFT JOIN auction_trade ... WHERE settled.auction_id IS NULL`은 단순 중복 방지 이상의 의미가 있다.

앞선 실행이 거래를 INSERT한 뒤 경매 UPDATE 전에 중단되는 비정상 상태가 생겨도, 다음 실행은 유니크 제약 예외로 계속 실패하지 않는다. 기존 거래는 다시 INSERT하지 않고, 뒤따르는 경매 UPDATE가 그 거래를 그대로 사용해 마감을 완료할 수 있다.

유니크 제약은 최종 방어선으로 유지하고, 쿼리 자체도 재실행 가능한 방향으로 만들었다.

---

# 10. 전체 개선 결과

최종값은 각 topology 5회 median이다.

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

## 10.1 1·2서버 성능 비교

batch 100에서는 두 서버가 `SKIP LOCKED`로 일을 나눠 1.3413초까지 줄었다. 그러나 batch 500 median에서는 2서버가 1.0923초로 1서버 1.0500초보다 **4.03% 느렸다.**

애플리케이션 서버를 늘려도 두 서버가 같은 MySQL, 같은 buffer pool, 같은 `auction` 보조 인덱스를 갱신한다. 후보 분배가 병목일 때는 scale-out이 도움이 됐지만, 트랜잭션 수를 20번까지 줄인 뒤에는 공유 DB의 UPDATE·COMMIT이 병목이 됐다.

이는 “2서버 확장 실패”가 아니라 **병목이 애플리케이션 작업 분배에서 단일 MySQL 쓰기 경로로 이동했다는 관측**이다.

---

# 11. 트레이드오프와 추가 검증

| 선택 | 얻은 것 | 지불한 비용 / 남은 검증 |
| --- | --- | --- |
| winner 반정규화 | 마감 시 winner 조회 20,000회 제거 | 입찰 UPDATE 복잡도·백필·불변식 관리 |
| batch 500 | 10,000건을 20개 성공 트랜잭션으로 처리 | 잠금 행·`IN` parameter·rollback 범위 5배 |
| Native bulk DML | IDENTITY 엔티티 반복 INSERT 제거 | 영속성 컨텍스트 우회와 SQL 종속성 |
| `SKIP LOCKED` | 2서버가 기다리지 않고 작업 분배 | 순서가 엄격하지 않으며 짧은 batch 종료 조건 주의 |
| 다수 조회 인덱스 | 목록·snapshot 읽기 가속 | 마감 UPDATE의 보조 인덱스 write amplification |