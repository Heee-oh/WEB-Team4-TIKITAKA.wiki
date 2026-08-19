> ⭐️ 핵심 결과
> - 개선 전 안정 구간은 밀봉 공개 상세 **5 RPS**, 밀봉 미공개 상세 **20 RPS**, 목록 50개 **10 RPS**였다.
> - `MAX/COUNT/GROUP BY`를 경매의 반정규화 값으로 치환하고, 최신 10건 조회를 **52,677행 스캔·filesort → covering index 10행 + Member PK 10회**로 바꿨다.
> - 최종 5개 수립 경로 **20회** 테스트에서 최대 무손실 표본은 **DOWN 5,000 RPS**, **상향 공개 2,000 RPS**, **상향 미공개 3,000 RPS**, **목록 50개 3,000 RPS**, **거래 상세 2,000 RPS**였다.
> - 병목 3경로의 최대 무손실 지연은 공개 상세 **p95 15.487ms · p99 66.259ms**, 미공개 상세 **p95 36.601ms · p99 98.831ms**, 목록 50개 **p95 309.394ms · p99 369.080ms**였다. 세 경로 모두 dropped 0이었다.
> - 남은 문제는 동일 시각의 burst에서 빠른 쿼리도 동시에 Hikari를 요구한다는 점이다. 이는 다음 문서에서 동시 연결 처리과 single-flight 관점으로 다룬다.

## 1.문제 상황

### 1.1 부하테스트에서 발견한 문제

현재 SSE 구독 요청은 `SseEmitter`를 생성하고 소켓을 연 뒤 클라이언트가 화면을 즉시 그릴 수 있도록 다음 정보를 먼저 조회해 전송한다.

- 경매 상태와 현재가
- 공개입찰 수와 밀봉입찰 수
- 최근 공개입찰 10건
- 공개 시점 이후의 최근 밀봉입찰 10건
- 목록 화면의 50개 경매 상태

따라서 동일 경매에 N명이 동시에 접속하면, 연결은 N개가 되지만 DB에서는 **사실상 동일한 read model을 N번 다시 생성**하고 있었다.

```
flowchart LR
    A["SSE 신규 연결"] --> B["Emitter 생성"]
    B --> C["초기 AuctionLiveState 조회"]
    C --> D["입찰 집계·최근 이력 조회"]
    D --> E["최초 snapshot 전송"]
    E --> F["장기 연결 유지"]

    C -. "동시 접속마다 반복" .-> G["MySQL"]
    D -. "동시 접속마다 반복" .-> G

```

이 확인하고 해결하기위해 SSE 수립 경로 5개의 SQL을 모두 나열하고, 각 SQL에 `EXPLAIN`과 `EXPLAIN ANALYZE`를 적용했다.

## 2. 5개 수립 경로에서 실행되는 SQL

DB 현재 시각을 읽는 `SELECT current_timestamp(6)`은 모든 경로에서 동일하게 실행되는 상수 비용이므로 아래 개수에서는 제외했다.

| 수립 경로 현재 시각 제외 SQL 수 주요 조회 구조적 특징  |   |                                                               |                                          |
| ---------------------------------- | - | ------------------------------------------------------------- | ---------------------------------------- |
| DOWN 상세                            | 4 | Auction, 공개입찰 집계, 밀봉입찰 집계, 확정가                                | 표본 cardinality가 작고 모두 PK·covering lookup |
| UP 상세 · 밀봉 미공개                     | 7 | Auction 2회, 공개 MAX/COUNT, 밀봉 COUNT, 확정가, 공개 count, 공개 history | 같은 Bid 범위를 집계·count·history가 반복해서 읽음     |
| UP 상세 · 밀봉 공개                      | 9 | 미공개 경로 + 밀봉 count·history                                     | 공개·밀봉 두 history와 두 종류의 count가 모두 실행됨     |
| 경매 목록 50개                          | 4 | Auction 50개, 공개 MAX/COUNT, 밀봉 COUNT, 확정가                      | 쿼리 수는 적지만 50개 경매의 입찰을 한 번에 집계            |
| 거래 상세                              | 3 | 거래, 구매자 인가 정보, Auction·판매자                                    | PK·UNIQUE·`eq_ref` 중심                    |

## 3. 실행계획

### 3.1 제외한 경로

| 경로 실행계획 MySQL actual time 판정  |                                                                            |                      |       |
| ----------------------------- | -------------------------------------------------------------------------- | -------------------- | ----- |
| DOWN 상세                       | Auction `PRIMARY const`, Bid·SealedBid covering lookup, Trade UNIQUE const | 네 SQL 단순 합 약 0.042ms | 병목 아님 |
| 거래 상세                         | PK·UNIQUE·`eq_ref` join                                                    | 모두 단건 lookup         | 병목 아님 |

두 경로는 SQL 수가 존재해도 읽는 행이 거의 1개였고 정렬·대량 집계가 없었다. 이후 부하 탐색은 나머지 세 경로에 집중했다.

### 3.2 UP 상세 · 밀봉 미공개

한 경매에 공개입찰 5만건이 있는 표본에서 상태 집계, 별도 count, 최근 history가 같은 범위를 세 번 읽었다.

- 공개입찰 집계·count·history 실행계획 원문
  ```
  Public Bid aggregate
  EXPLAIN
  b | ref | idx_bid_auction_id_price | estimated rows=103,778 | Using index

  EXPLAIN ANALYZE
  -> Group aggregate: max(b.price), count(b.id)
     (actual time=7.02..7.02 rows=1 loops=1)
      -> Covering index lookup ... (auction_id=1000400)
         (actual time=0.221..4.97 rows=52,677 loops=1)

  Public Bid count
  -> Aggregate: count(b.id)
     (actual time=5.17..5.17 rows=1 loops=1)
      -> Covering index lookup ...
         (actual time=0.278..3.87 rows=52,677 loops=1)

  Recent public Bid history
  EXPLAIN
  b | ref | idx_bid_auction_id_price | estimated rows=103,778 | Using filesort
  m | eq_ref | PRIMARY | rows=1

  EXPLAIN ANALYZE
  -> Limit: 10 row(s) (actual time=83.1..83.1 rows=10 loops=1)
      -> Sort: b.created_at DESC, b.id DESC
         (actual time=82.7..82.7 rows=10 loops=1)
          -> Index lookup ... (auction_id=1000400)
             (actual time=7.8..51.9 rows=52,677 loops=1)
          -> Member PRIMARY lookup (loops=10)

  ```

반복 측정 중앙값을 조합하면 한 연결의 관련 SQL은 약 54.7ms였고, 그중 history 정렬이 약 43.3ms를 차지했다. 이때 5만 행을 한 번 읽는 것이 아니라 MAX/COUNT, count, history가 각각 읽고 있었다.

### 3.2 UP 상세 · 밀봉 공개

초기 소규모 표본에서는 공개입찰 9건·밀봉입찰 1건뿐이라 빨랐다. 하지만 각 경매에 Bid와 SealedBid를 5만 건씩 넣은 부하 표본에서는 다음 작업이 한 연결에 함께 발생했다.

| SQL 읽는 행 문제      |        |                                     |
| ---------------- | ------ | ----------------------------------- |
| Public MAX/COUNT | 52,677 | 상태 생성마다 전체 집계                       |
| Public count     | 52,677 | 같은 범위를 다시 읽음                        |
| Public history   | 52,677 | `created_at DESC, id DESC` filesort |
| Sealed count     | 52,677 | 공개 후에만 필요하지만 매 연결마다 집계              |
| Sealed history   | 52,677 | 정렬과 Member join이 함께 발생              |

이 경로는 **두 history와 두 종류의 count를 모두 수행**하므로, 단건 실행계획보다 동시 요청에서 가장 먼저 무너질 가능성이 높다고 판단했다.

### 3.5 경매 목록 50개

진단용 첫 표본에서도 공개입찰 집계가 116,254행을 읽어 중앙값 20.7ms였다.

- 목록 공개입찰 집계 실행계획
  ```
  -> Group aggregate: max(b.price), count(b.id)
     -> Covering index range lookup on bid by auction_id IN (...)
        actual rows=116,254

  5회 반복 중앙값: 20.7ms

  ```

실제 부하 표본에서는 50개 경매마다 공개입찰과 밀봉입찰을 각각 52,677건씩 구성했다. 목록 한 번이 읽는 입찰은 공개 2,633,850건, 밀봉 2,633,850건이 됐다. 쿼리 수가 네 개뿐이어도 **각 집계가 수백만 행을 읽으며 connection을 오래 점유**할 수 있었다.

## 4. 병목 후보

| 후보 선정 근거 검증할 가설  |                                     |                                          |
| ---------------- | ----------------------------------- | ---------------------------------------- |
| UP 상세 · 밀봉 공개    | Public·Sealed history와 count를 모두 수행 | 가장 낮은 RPS에서 DB CPU와 pool 대기가 발생한다        |
| UP 상세 · 밀봉 미공개   | 공개입찰 52,677행을 집계·count·history가 반복  | 공개 경로보다는 늦지만 history 때문에 cliff가 생긴다      |
| 경매 목록 50개        | 한 요청에서 공개·밀봉 각 263만 건 집계            | 단건 SQL 수보다 대량 집계의 connection usage가 지배한다 |

DOWN 상세와 거래 상세는 실행계획 단계에서 제외했다. 이 결정으로 부하테스트의 목적은 “모든 API를 무작정 높은 RPS로 호출하기”가 아니라, **서로 다른 SQL 형태가 어느 지점에서 포화되는지 비교하는 것**이 됐다.

## 5. 부하테스트 환경과 지표

### 5.1 환경

| 항목 환경           |                                                      |
| --------------- | ---------------------------------------------------- |
| 애플리케이션          | Docker, `http://127.0.0.1:18080/`                     |
| MySQL           | 8.4.10, `127.0.0.1:13307`, InnoDB buffer pool 256MiB |
| Connection pool | Hikari maximum pool size 10                          |
| 부하 발생기          | k6 2.1.0, darwin/arm64, constant-arrival-rate        |
| 모니터링            | Prometheus 5초 step, Grafana·cAdvisor                 |
| 실행 구간           | 20초 ramp-up + 30초 hold를 포함한 60초 시나리오                 |

### 5.2 부하 데이터

| 대상 데이터    |                                      |
| --------- | ------------------------------------ |
| Auction   | 52건                                  |
| Bid       | 경매당 52,677건, 총 2,739,204건            |
| SealedBid | 경매당 52,677건, 총 2,739,204건            |
| 밀봉 공개 상세  | `auctionId=2,000,001`                |
| 밀봉 미공개 상세 | `auctionId=2,000,002`                |
| 목록        | `auctionId=2,000,100–2,000,149`, 50건 |

### 5.3 함께 본 지표

| 계층 지표 판단 질문  |                                                               |                            |
| ------------ | ------------------------------------------------------------- | -------------------------- |
| k6           | 요청 p50/p95/p99/max, 완료 TPS, dropped iteration, HTTP 204 check | 목표 arrival-rate를 실제로 처리했는가 |
| Hikari       | active, idle, pending, acquire, usage, timeout                | pool 대기가 원인인가, 느린 쿼리의 결과인가 |
| MySQL        | CPU, active session, digest count/time/rows examined          | 어떤 SQL이 누적 작업량을 지배하는가      |
| Spring       | process CPU, heap, GC, Tomcat busy                            | 애플리케이션이 먼저 포화되는가           |
| 정확성          | 현재가·입찰 수 원본 대조, history 순서·중복, HTTP status                    | 빠르지만 틀린 결과가 되지 않았는가        |

## 6. 개선 전 3개 경로 부하테스트

각 경로에 대해 3회의 부하테스트를 수행하였다. 이때 한 회차의 결과를 보고 다음 회차를 조정하는 방식을 취했다.

### 6.1 UP 상세 · 밀봉 공개

| 회차 RPS 완료 / 예정 p95 p99 dropped Hikari pending max 판정  |    |           |          |          |              |    |                 |
| ----------------------------------------------------- | -- | --------- | -------- | -------- | ------------ | -- | --------------- |
| 1                                                     | 20 | 664 / 909 | 25.581s  | 29.200s  | 245 (26.95%) | 91 | 과부하 · 목표 처리율 미달 |
| 2                                                     | 5  | 234 / 234 | 616.23ms | 847.08ms | 0            | 0  | 안정              |
| 3                                                     | 10 | 455 / 460 | 7.607s   | 8.950s   | 5 (1.09%)    | 42 | cliff 진입        |

1회차 20 RPS에서는 245건(26.95%)이 dropped되고 p99가 29.200초까지 증가했다. RPS를 5로 낮추자 pending이 0이 되고 p95 616.23ms·p99 847.08ms로 안정됐지만, 10 RPS에서는 다시 5건(1.09%)이 dropped되고 p95 7.607초·p99 8.950초, pending 42가 발생했다. 따라서 cliff는 5\~10 RPS 사이에 있다고 판단했다.

### 6.2 UP 상세 · 밀봉 미공개

| 회차 RPS 완료 / 예정 p95 p99 dropped Hikari pending max 판정  |    |               |          |          |             |    |             |
| ----------------------------------------------------- | -- | ------------- | -------- | -------- | ----------- | -- | ----------- |
| 1                                                     | 20 | 910 / 910     | 747.61ms | 844.32ms | 0           | 4  | 안정 상한 표본    |
| 2                                                     | 30 | 1,232 / 1,360 | 10.374s  | 13.579s  | 128 (9.41%) | 91 | 과부하         |
| 3                                                     | 25 | 1,058 / 1,134 | 8.949s   | 12.801s  | 76 (6.70%)  | 91 | cliff 이후 구간 |

밀봉 history가 없기 때문에 공개 경로보다 여유가 있었지만, 공개 Bid history는 그대로 남아 있었다. 20 RPS에서는 p95 747.61ms·p99 844.32ms, dropped 0으로 완료했으나 25 RPS에서는 p95 8.949초·p99 12.801초, dropped 76건(6.70%), pending 91로 급격히 악화됐다. 따라서 20 RPS를 측정된 안정 구간의 상한으로 판단했다.

### 6.3 경매 목록 50개

| 회차 RPS 완료 / 예정 p95 p99 dropped Hikari pending max 판정  |    |           |          |          |             |    |          |
| ----------------------------------------------------- | -- | --------- | -------- | -------- | ----------- | -- | -------- |
| 1                                                     | 20 | 813 / 910 | 10.825s  | 15.811s  | 97 (10.66%) | 91 | 과부하      |
| 2                                                     | 5  | 235 / 235 | 558.57ms | 759.17ms | 0           | 0  | 안정       |
| 3                                                     | 10 | 460 / 460 | 576.16ms | 741.07ms | 0           | 0  | 안정 상한 표본 |

5→10 RPS에서 p95는 558.57→576.16ms, p99는 759.17→741.07ms로 큰 변화가 없고 dropped도 0이었다. 반면 20 RPS에서는 p95 10.825초·p99 15.811초, dropped 97건(10.66%), pending 91로 급격히 악화됐다. 목록의 cliff는 **10–20 RPS 사이**에 있었다.

### 6.4 세 번째 회차가 확인한 것

| 경로 안정 구간 안정 표본 p95 / p99 포화 cliff 주 원인  |        |                     |           |                                    |
| --------------------------------------- | ------ | ------------------- | --------- | ---------------------------------- |
| 밀봉 공개 상세                                | 5 RPS  | 616.23ms / 847.08ms | 5–10 RPS  | Public·Sealed 두 history + 반복 count |
| 밀봉 미공개 상세                               | 20 RPS | 747.61ms / 844.32ms | 20–25 RPS | Public history + 반복 MAX/COUNT      |
| 목록 50개                                  | 10 RPS | 576.16ms / 741.07ms | 10–20 RPS | 공개·밀봉 각 263만 행 집계                  |

동일 20 RPS에서 p95 / p99는 공개 상세 **25.581초 / 29.200초**, 목록 50개 **10.825초 / 15.811초**, 미공개 상세 **747.61ms / 844.32ms**였다. 같은 도착률에서도 두 history와 반복 count를 수행하는 공개 상세의 tail이 가장 크고, 대량 집계를 수행하는 목록이 그다음, history가 하나 적은 미공개 상세이 가장 낮았다. 경로별 SQL 작업량의 순서와 부하 결과가 일치했다.

## 7. 개선 1 - 이미 저장된 반정규화 값

### 7.1 조회 경로에서 놓치고 있던 값

다른 팀원분이 진행한 성능 개선 과정에서 Auction은 이미 다음 값을 가지고 있었다.

- `auction.current_price`: 상향 경매의 현재 최고가
- `auction.bid_count`: 공개입찰 수

하지만 SSE 상태 생성은 여전히 `bid`에서 `MAX(price)`와 `COUNT(id)`를 다시 계산했다.

쓰기 경로에서 유지하는 값을 두고, 읽기 경로가 원본 이벤트를 다시 집계하고 있었다. 가장 먼저 이를 사용하도록 개선하였다.

| 상태 값 개선 전 개선 후 제거되는 작업  |                           |                         |                        |
| ----------------------- | ------------------------- | ----------------------- | ---------------------- |
| UP 현재가                  | `MAX(bid.price)`          | `auction.current_price` | Bid 전체 range aggregate |
| 공개입찰 수                  | `COUNT(bid.id)`           | `auction.bid_count`     | 상태 집계와 별도 count        |
| 목록 50개 현재가·입찰 수         | 50개 Auction의 Bid GROUP BY | Auction 컬럼 직접 조회        | 263만 행 공개입찰 집계         |

## 8. 개선 2 — 밀봉입찰 수 반정규화

### 8.1 `bid_count`에 섞지 않은 이유

기존 입찰은 경매 컬럼에서 bid\_count라는 컬럼으로 반정규화 되어있었다.

밀봉입찰 수를 또한 `bid_count`에 더하면 컬럼 하나로 끝나지만 의미가 깨진다.

- `bid_count`는 공개입찰 수라는 기존 의미를 가진다.
- 밀봉 미공개 상태에서는 밀봉입찰 수를 클라이언트에 노출하면 안 된다.
- 공개 전후에 응답의 입찰 수 계산 규칙이 달라진다.

따라서 `auction.sealed_bid_count`를 별도로 추가하고, 공개된 경로에서만 `bid_count + sealed_bid_count`를 조합했다.

```
ALTER TABLE auction
    ADD COLUMN sealed_bid_count BIGINT NOT NULL DEFAULT 0;

UPDATE auction a
LEFT JOIN (
    SELECT auction_id, COUNT(*) AS sealed_bid_count
    FROM sealed_bid
    GROUP BY auction_id
) counts ON counts.auction_id = a.id
SET a.sealed_bid_count = COALESCE(counts.sealed_bid_count, 0);

```

이후 밀봉 입찰 count 또한 이 반정규화 값을 사용하도록 하여 개선하였다.

## 9. 개선 3 — history 정렬 인덱스 추가

### 9.1 인덱스 추가

최신 10건 쿼리의 조건과 정렬은 명확했다. 또한 실행 계획을 확인해보았을 때 인덱스가 없는 것이 문제였다.

```
WHERE auction_id = ?
ORDER BY created_at DESC, id DESC
LIMIT 10

```

따라서 정렬 순서를 그대로 만족하는 인덱스(V9)를 추가했다.

```
CREATE INDEX idx_bid_auction_history
    ON bid (auction_id, created_at DESC, id DESC);

CREATE INDEX idx_sealed_bid_auction_history
    ON sealed_bid (auction_id, submitted_at DESC, id DESC);

```

이론상 `auction_id` 범위의 첫 10개만 읽으면 되므로 52,677행 스캔과 filesort가 사라져야 했다.

### 9.2 “인덱스가 있다”와 “원하는 실행계획이 나온다”는 달랐다

마이그레이션 후 다시 `EXPLAIN ANALYZE`를 찍자 일부 쿼리는 새 인덱스를 기대대로 사용하지 않았다.

- Bid history는 기존의 더 작은 인덱스를 선택해 filesort를 유지하는 계획이 나타났다.
- SealedBid history는 optimizer가 `member`를 먼저 읽어 52,678행을 선행한 뒤 SealedBid를 조인하는 계획을 선택했다.
- 인덱스 이름이 실행계획에 보여도, 최신 10행에서 조인을 멈추지 못하면 목적을 달성한 것이 아니었다.
- 밀봉 history의 잘못된 조인 순서
  ```
  일반 JOIN
  -> Member scan / lookup 52,678 rows
      -> SealedBid join
          -> ORDER BY submitted_at DESC, id DESC
              -> LIMIT 10

  측정: 약 418ms, 일부 실행계획 약 512ms

  ```

### 9.3 입찰 테이블에서 LIMIT한 뒤 Member를 조인했다

history는 “모든 회원과 입찰을 조인한 뒤 10개를 고르는 쿼리”가 아니라, “해당 경매의 최신 입찰 10개를 고른 뒤 그 10명의 nickname을 가져오는 쿼리”여야 한다. JPQL의 조인 순서를 optimizer에 맡기지 않고 native query와 `STRAIGHT_JOIN`으로 입찰 테이블을 먼저 읽도록 고정했다.

```
SELECT /* 필요한 history projection */
FROM bid b
STRAIGHT_JOIN member m ON m.id = b.bidder_id
WHERE b.auction_id = :auctionId
ORDER BY b.created_at DESC, b.id DESC
LIMIT 10;

```

실행계획이 다음 형태로 바뀌는 것을 확인했다.

```
history index에서 최신 Bid 10행
-> Member PRIMARY lookup 10 loops
-> filesort 없음

```

### 9.4 V9 적용 후 SQL 수 변화

| 수립 경로 개선 전 개선 후 제거된 SQL  |   |   |                                                        |
| ------------------------ | - | - | ------------------------------------------------------ |
| DOWN 상세                  | 4 | 2 | Public·Sealed aggregate                                |
| UP 상세 · 밀봉 미공개           | 7 | 4 | Public MAX/COUNT, Sealed COUNT, 별도 Public count        |
| UP 상세 · 밀봉 공개            | 9 | 5 | Public MAX/COUNT, Sealed COUNT, Public·Sealed 별도 count |
| 목록 50개                   | 4 | 2 | Public MAX/COUNT GROUP BY, Sealed COUNT GROUP BY       |
| 거래 상세                    | 3 | 3 | 변경 없음                                                  |

## 10. V9 적용 후 9회 부하테스트

반정규화와 history 정렬 인덱스, `STRAIGHT_JOIN`, 중복 Auction 조회 제거까지 적용한 **Flyway V9 상태**에서 세 경로를 각각 3회, 총 9회 다시 측정했다. 1회차는 개선 전과 직접 비교하기 위해 20 RPS로 맞추고, 이후에는 V9에서 새로 생긴 포화 경계를 찾기 위해 RPS를 높였다.

| 경로 회차 Target RPS 완료 요청 p95 p99 dropped 판정  |   |       |        |            |            |        |                        |
| ------------------------------------------ | - | ----- | ------ | ---------- | ---------- | ------ | ---------------------- |
| 밀봉 공개 상세                                   | 1 | 20    | 909    | 26.70ms    | 39.03ms    | 0      | 동일 부하 병목 제거            |
| 밀봉 공개 상세                                   | 2 | 100   | 4,510  | 11.30ms    | 16.45ms    | 0      | V9 최대 무손실 표본           |
| 밀봉 공개 상세                                   | 3 | 500   | 20,055 | 5,508.15ms | 5,844.64ms | 2,454  | MySQL CPU·Hikari cliff |
| 밀봉 미공개 상세                                  | 1 | 20    | 909    | 21.49ms    | 26.32ms    | 0      | 동일 부하 병목 제거            |
| 밀봉 미공개 상세                                  | 2 | 500   | 22,509 | 6.70ms     | 12.29ms    | 0      | V9 최대 무손실 표본           |
| 밀봉 미공개 상세                                  | 3 | 1,000 | 32,636 | 3,510.84ms | 3,676.80ms | 12,373 | MySQL CPU·Hikari cliff |
| 목록 50개                                     | 1 | 20    | 910    | 17.09ms    | 24.27ms    | 0      | 동일 부하 병목 제거            |
| 목록 50개                                     | 2 | 500   | 22,509 | 2.98ms     | 5.27ms     | 0      | 무손실                    |
| 목록 50개                                     | 3 | 2,000 | 90,009 | 4.61ms     | 20.32ms    | 0      | V9 범위 내 최대 무손실         |

동일 20 RPS 대조에서는 p95가 공개 상세 **21,553.14ms → 26.70ms**, 미공개 상세 **699.17ms → 21.49ms**, 목록 50개 **27.87초 → 17.09ms**로 감소했고 세 경로 모두 dropped와 Hikari pending이 0이었다. 다만 RPS를 더 올리자 공개 상세은 500 RPS, 미공개 상세은 1,000 RPS에서 다시 MySQL CPU와 Hikari가 포화됐다. 반면 history가 없는 목록은 2,000 RPS까지 무손실이었다.

즉 V9로 대량 `MAX/COUNT/GROUP BY`와 52,677행 filesort는 제거했지만, **두 상세 경로에서는 최근 history 조회가 다음 병목 후보로 남았다.** 그래서 다음 단계에서는 V9 실행계획을 다시 확인해 "인덱스를 탔는데도 왜 상세 경로만 먼저 포화되는가"를 추적했다.

## 11. 실행계획 재확인

| 쿼리 V9 실행계획 관측                   |                                     |                                                   |
| ------------------------------- | ----------------------------------- | ------------------------------------------------- |
| 목록 상태                           | Auction 범위 조회 + Trade UNIQUE lookup | Bid·SealedBid 접근 자체가 사라짐                          |
| Public history                  | history index 10행 + Member PK 10회   | filesort는 사라졌지만 첫 실행이 12.6–22.3ms, 후속 1.66–2.40ms |
| Sealed history · 일반 JOIN        | Member 52,678행 선행                   | 약 418ms                                           |
| Sealed history · STRAIGHT\_JOIN | history index 10행 + Member PK 10회   | 약 1.720ms                                         |

조인 순서 문제는 native query로 바로잡았지만 Public history의 첫 실행과 동시 부하 지연은 여전히 컸다.

## 12. history가 여전히 느린 이유

### 12.1 인덱스는 정렬만 해결한다

기존에 추가한 인덱스는 `(auction_id, 시간 DESC, id DESC)`만 포함했다. history 응답에는 `bidder_id`, `price` 등 추가 컬럼이 필요하므로 MySQL은 secondary index에서 최신 10개의 PK를 찾은 뒤 clustered index의 실제 row를 다시 읽어야 했다.

```
flowchart LR
    A["V9 secondary index<br>최신 ID 10개"] --> B["clustered PK lookup 10회"]
    B --> C["bidder_id·price 로드"]
    C --> D["Member PK lookup 10회"]

```

10회 lookup은 작아 보이지만 Bid data+index 1.24GiB가 256MiB buffer pool보다 훨씬 컸다. 필요한 data page가 cache에 있지 않으면 random page read가 발생하고, 동시 연결에서는 이 비용이 여러 요청에서 겹쳤다.

## 13. 커버링 인덱스

### 13.1 인덱스 구성

V10에서는 정렬 키 뒤에 history projection에 필요한 `bidder_id`, `price`를 포함했다.

```
DROP INDEX idx_bid_auction_history ON bid;
CREATE INDEX idx_bid_auction_history
    ON bid (auction_id, created_at DESC, id DESC, bidder_id, price);

DROP INDEX idx_sealed_bid_auction_history ON sealed_bid;
CREATE INDEX idx_sealed_bid_auction_history
    ON sealed_bid (auction_id, submitted_at DESC, id DESC, bidder_id, price);

```

쿼리도 Entity 전체가 아니라 history 응답에 필요한 컬럼만 projection하도록 유지했다.

### 13.2 최종 실행계획

```
-> Limit: 10 rows
    -> Covering index lookup on Bid/SealedBid history index
       actual rows=10
        -> Member PRIMARY lookup
           loops=10

filesort 없음
Bid/SealedBid clustered table lookup 없음

```

| 쿼리 V9 V10 감소       |         |         |        |
| ------------------ | ------- | ------- | ------ |
| Public Bid history | 2.050ms | 0.202ms | 90.1%  |
| SealedBid history  | 1.720ms | 0.193ms | 88% 이상 |

초기 구조와 비교하면 Public history는 52,677행을 읽고 filesort하던 중앙값 43.3ms에서, covering index 10행과 Member PK 10회만 수행하는 sub-ms executor 경로로 바뀌었다.

### 13.3 트레이드오프

- history 인덱스가 넓어져 저장공간과 insert/update 비용이 증가한다.
- Bid는 쓰기 빈도가 높은 테이블이므로 인덱스 추가를 무제한으로 반복할 수 없다.
- native query와 `STRAIGHT_JOIN`은 JPQL보다 MySQL 의존성과 유지보수 비용이 높다.
- 대신 최신 history는 모든 신규 SSE 연결에서 반복되는 hot read이며, 기존 Bid index만 878.2MiB인 데이터 규모에서 clustered lookup 변동성을 제거하는 효과가 컸다.

## 14. V10 covering index 적용 후 9회 부하테스트

V9에서 상세 history가 새로운 ceiling으로 남은 원인을 추적한 뒤, `bidder_id`, `price`까지 포함한 covering history index를 V10으로 적용했다. 같은 세 경로를 다시 각각 3회 측정해 **V9에서 발생했던 상세 경로 cliff가 실제로 사라졌는지** 확인했다.

### 14.1 밀봉 공개 상세

| 회차 Target RPS 완료 요청 p95 p99 dropped 판정  |       |        |         |          |   |                     |
| --------------------------------------- | ----- | ------ | ------- | -------- | - | ------------------- |
| 1                                       | 100   | 4,509  | 6.958ms | 15.822ms | 0 | 전달 성공               |
| 2                                       | 500   | 22,509 | 2.931ms | 4.752ms  | 0 | V9 500 RPS cliff 제거 |
| 3                                       | 1,000 | 45,009 | 2.794ms | 5.048ms  | 0 | 범위 내 최대 무손실         |

V9에서는 500 RPS에서 **p95 5,508.15ms · p99 5,844.64ms · dropped 2,454**가 발생했지만 V10에서는 같은 500 RPS가 **p95 2.931ms · p99 4.752ms · dropped 0**으로 바뀌었다. 1,000 RPS까지 올려도 drop 없이 p95 2.794ms를 유지해, V9의 공개 상세 cliff가 covering index 이후 재현되지 않았다.

### 14.2 밀봉 미공개 상세

| 회차 Target RPS 완료 요청 p95 p99 dropped 판정  |       |        |         |         |   |                       |
| --------------------------------------- | ----- | ------ | ------- | ------- | - | --------------------- |
| 1                                       | 500   | 22,509 | 2.897ms | 5.014ms | 0 | 전달 성공                 |
| 2                                       | 1,000 | 45,009 | 2.403ms | 5.138ms | 0 | V9 1,000 RPS cliff 제거 |
| 3                                       | 2,000 | 90,009 | 3.225ms | 7.887ms | 0 | 범위 내 최대 무손실           |

V9에서는 1,000 RPS에서 **p95 3,510.84ms · p99 3,676.80ms · dropped 12,373**이 발생했다. V10에서는 같은 1,000 RPS가 **p95 2.403ms · p99 5.138ms · dropped 0**이었고, 2,000 RPS까지도 무손실로 처리했다.

### 14.3 경매 목록 50개

| Target RPS p95 p99 dropped 판정  |           |           |       |                       |
| ------------------------------ | --------- | --------- | ----- | --------------------- |
| 2,000                          | 3.912ms   | 21.282ms  | 0     | 전달 성공                 |
| 3,000                          | 8.847ms   | 48.678ms  | 0     | 최대 무손실 · 임계 접근        |
| 4,000                          | 584.386ms | 648.390ms | 6,380 | Cliff · max VUs 2,000 |

목록은 V10에서 2,000 RPS **p95 3.912ms · p99 21.282ms**, 3,000 RPS **p95 8.847ms · p99 48.678ms**를 dropped 0으로 처리했다. 4,000 RPS에서는 p95 584.386ms, p99 648.390ms, dropped 6,380과 max VUs 2,000이 발생했다. 이때 Auction IN 50 SQL 자체는 여전히 sub-ms 수준이었으므로, 이 cliff는 다시 대량 집계 SQL이 생긴 것이 아니라 **애플리케이션 CPU·Tomcat·connection 동시성 한계가 드러난 구간**으로 해석했다.

### 14.4 V9 cliff 제거 확인

| 수립 경로 V10 SQL 수 V10 9회 실행계획·부하 결과 판정  |   |                                                 |          |
| ------------------------------------- | - | ----------------------------------------------- | -------- |
| DOWN 상세                               | 2 | PK·UNIQUE·covering lookup, executor 합계 sub-ms   | DB 병목 아님 |
| UP 상세 · 밀봉 미공개                        | 4 | 2,000 RPS · p95 3.225ms · p99 7.887ms · drop 0  | 통과       |
| UP 상세 · 밀봉 공개                         | 5 | 1,000 RPS · p95 2.794ms · p99 5.048ms · drop 0  | 통과       |
| 경매 목록 50개                             | 2 | 3,000 RPS · p95 8.847ms · p99 48.678ms · drop 0 | 통과       |
| 거래 상세                                 | 3 | PK·UNIQUE·`eq_ref`, 기존 계획 유지                    | DB 병목 아님 |


## 15. 최종 5개 수립 경로 20회 부하테스트

V10 covering index까지 적용한 뒤에는 앞선 세 경로만 다시 보는 데서 끝내지 않고, **다섯 SSE 수립 경로 전체를 1,000 RPS부터 1,000 RPS씩 증가시키며 총 20회** 측정했다.

경로별로 `dropped iteration > 0`이 발생하면서 `max VUs = 2,000`에 도달한 최초 회차에서 해당 경로의 테스트를 중단했다.

20회 모두 `HTTP request failed = 0`, `checks failed = 0`, SSE 수립 실패 0, Hikari timeout 0이었다. 처리 불능 회차의 손실은 서버가 오류 응답을 반환한 것이 아니라, 처리 지연으로 k6가 예정된 iteration을 시작하지 못해 `dropped`로 기록된 값이다.

### 15.1 경로별 최종 결과

| 수립 경로 | 실행한 Target RPS | 최대 무손실 | 최대 무손실 p95 | 최대 무손실 p99 | 최초 처리 불능 | 실패 p95 | 실패 p99 | 실패 dropped  |            
| ------------------------------------------------------------------------------------ | --------------------------------------------- | ------------- | ------------- | ------------- | --------- | --------- | ----------- | ------ |
| DOWN 상세                                                                              | 1,000 → 2,000 → 3,000 → 4,000 → 5,000 → 6,000 | **5,000 RPS** | **136.096ms** | **265.247ms** | 6,000 RPS | 411.787ms | 605.620ms   | 13,289 |
| 상향 공개 상세                                                                             | 1,000 → 2,000 → 3,000                         | **2,000 RPS** | **15.487ms**  | **66.259ms**  | 3,000 RPS | 803.379ms | 1,778.695ms | 6,519  |
| 상향 미공개 상세                                                                            | 1,000 → 2,000 → 3,000 → 4,000                 | **3,000 RPS** | **36.601ms**  | **98.831ms**  | 4,000 RPS | 647.498ms | 717.239ms   | 11,089 |
| 경매 목록 50개                                                                            | 1,000 → 2,000 → 3,000 → 4,000                 | **3,000 RPS** | **309.394ms** | **369.080ms** | 4,000 RPS | 952.753ms | 1,290.338ms | 35,611 |
| 거래 상세                                                                                | 1,000 → 2,000 → 3,000                         | **2,000 RPS** | **29.147ms**  | **110.888ms** | 3,000 RPS | 812.062ms | 1,013.841ms | 5,272  |

### 15.2 결과 해석

개선 전 병목 탐색에서는 상향 공개 상세가 **5\~10 RPS**, 미공개 상세가 **20\~25 RPS**, 목록 50개가 **10\~20 RPS** 사이에서 급격히 포화됐다. 최종 20회 테스트에서는 마지막 무손실 표본이 각각 **2,000 / 3,000 / 3,000 RPS**까지 이동했다.

하지만 최대 무손실 회차에서도 RPS가 올라갈수록 tail latency와 필요한 VU가 증가했다. 그리고 다섯 경로 모두 다음 1,000 RPS 단계에서는 `max VUs=2,000`과 dropped iteration이 동시에 나타났다. 즉 SQL 구조적 병목을 제거한 뒤에는 **개별 쿼리의 대량 scan·filesort보다 서버 CPU, Tomcat 처리량, connection pool 대기 같은 애플리케이션 전체 동시성 한계가 다음 병목으로 이동했다.**

또한 이는 실제 SSE 연결이 아닌 SSE 수립 과정에 대한 지표이다. 즉 다음 개선에선 실제 SSE 연결을 수행하며 성능을 측정해야한다.