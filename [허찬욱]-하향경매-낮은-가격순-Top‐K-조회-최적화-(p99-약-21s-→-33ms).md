## TL;DR

- **병목:** 하향 가격순 Top-K 후보 조회와 COUNT 쿼리가 대량 데이터를 읽으며 20 RPS에서 p99가 약 21초까지 증가
- **원인:** Top-K 알고리즘은 적용되어 있었지만, 후보 조회에서 의도한 `minimum_price` 정렬 인덱스를 안정적으로 활용하지 못했고 COUNT 역시 조회 조건에 맞는 인덱스가 부족했음
- **개선:** `idx_down_auction_minimum_price_id`를 이용해 후보 ID를 먼저 LIMIT 조회한 뒤 상세 데이터만 조회하도록 분리하고 인덱스 힌트를 적용. COUNT에는 조회 조건을 포함하는 복합 인덱스 `idx_auction_count`를 추가
- **결과:** 하향 후보 조회 개선 후 **p99 약 21s → 71ms**, COUNT 인덱스 적용 후 **71ms → 33ms**

## 요약

> 본 문서는 근성님과 업무를 분할하여 작업하였습니다. 이전 문서는 [이곳](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-Top%E2%80%90K-알고리즘-도입을-통한-가격순-정렬-개선-(45s-→-20s))을 확인해주세요 


> 근성님이 구현한 가격 오름차순 Top-K 조회를 경매 100만 건 중 진행 중인 경매 30만 건에 적용하고, `page=100`, `size=16` API를 초당 20건씩 호출했을 때 p99가 18.22초까지 증가했다. 

| 항목 | 내용 |
| :--- | :--- |
| 작업일 | 2026-08-10(선행 Top-K) · 2026-08-11(실행계획 개선) |
| 상태 | 구현 완료 · `dev` 병합 완료 |
| 선행 작업 | [#176](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/issues/176), [PR #178](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/178), 마이그레이션 V4 — 가격순 Top-K 도입 |
| 개선 작업 | [#179](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/issues/179), [PR #180](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/180), 마이그레이션 V5 — 후보 조회·COUNT 실행계획 최적화 |
| 측정 | k6 20 RPS · 30초 · `GET /api/v1/auctions?sort=priceLow&page=100&size=16` |
| 데이터 | 경매 1,000,000건(UP/DOWN 각 500,000 · 진행 중 각 150,000) · `bid` 5,000,000건 |

## 기여 범위

| 구분 | 담당 | 내용 |
| :--- | :--- | :--- |
| 선행 Top-K 설계·구현 | 김근성 | #176, PR #178에서 상향 경매의 저장 현재가와 하향 경매의 안전한 가격 경계를 함께 탐색하고, 우선순위 큐에 필요한 K건만 유지하는 구조 구현 |
| 후보 SQL 실행계획 개선 | 허찬욱 | #179, PR #180에서 기존 Top-K 후보 SQL의 병목을 실행계획으로 분석하고 인덱스 힌트·후보 ID 분리 조회·COUNT 인덱스 적용 |


- 하향 후보 ID 조회와 상세 조회 분리
- 후보 ID 조회에 `idx_down_auction_minimum_price_id` 힌트 적용
- 동일한 `asOf`를 사용하도록 조회 스냅샷 일관성 보완
- V5에서 활성 경매 COUNT용 인덱스 추가
- 실행계획과 부하테스트를 통한 개선 효과 검증

## 무엇이 문제였나

하향 경매를 낮은 가격순으로 조회할 때 깊은 페이지가 사실상 열리지 않았다. 전체 엔티티를 JVM으로 읽던 구조를 DB 페이지네이션으로 바꾼 뒤에도 이 정렬만 다시 무너졌다.

가격순 조회에는 이미 Top-K 탐색이 적용돼 있었다. 따라서 먼저 Top-K 계산량과 DB 후보 조회 중 어느 쪽이 병목인지 분리해야 했다.

### HikariCP에서 확인한 현상

부하테스트 중 HikariCP 지표는 다음 상태를 보였다.

- 커넥션 풀 사용률 100%
- 커넥션 획득 대기 요청 최대 91개
- 같은 시점의 서버 CPU 사용률 56.6%

CPU가 포화되지 않았는데 커넥션 대기가 증가했으므로, 애플리케이션 계산보다 DB 작업이 커넥션을 오래 점유하고 있을 가능성이 컸다. 이 지표만으로 특정 쿼리를 단정하지 않고 slow query와 `EXPLAIN ANALYZE`를 확인했다.

```text
느린 후보 SQL
→ DB 커넥션 장기 점유
→ HikariCP 사용률 100%
→ pending 요청 최대 91개
→ 요청 대기 누적
→ p99 증가
```

## 선행 구현: Top-K 탐색 방식

아래 내용은 근성님이 구현한 선행 Top-K 구조를 설명하기 위한 배경이다. 이번 개선에서 알고리즘이나 중단 조건을 새로 설계하지 않았다.

요청한 페이지까지 필요한 후보 수를 다음과 같이 계산한다.

```text
K = page × size
```

이번 부하테스트는 `page=100`, `size=16`이므로 최대 Top-1,600을 계산한다. 최종 응답은 16건이지만 정확한 100페이지를 구하려면 앞선 1,600건의 순위가 필요하다.

```text
1. 상향 경매는 current_price 인덱스 순서로 최대 K건을 조회한다.
2. 하향 경매는 안전한 가격 경계 순서로 1,000건씩 조회한다.
3. 하향 경매의 실제 현재가는 모든 배치에서 동일한 asOf로 계산한다.
4. 우선순위 큐에는 지금까지 확인한 후보 중 가장 좋은 K건만 유지한다.
5. 남은 후보가 Top-K에 들어올 수 없으면 DB 조회를 중단한다.
```

### 정렬 기준

`PRICE_LOW`의 최종 정렬 기준은 다음과 같다.

```text
1. asOf 시각의 실제 현재가 오름차순
2. 현재가가 같으면 auction_id 내림차순
```

하향 경매 후보는 다음 순서로 읽는다.

```text
minimum_price ASC, auction_id DESC
```

`minimum_price`는 최종 응답의 정렬값이 아니다. 실제 현재가가 절대 `minimum_price`보다 낮아질 수 없다는 성질을 이용해, 아직 확인하지 않은 후보가 가질 수 있는 가격의 안전한 하한선으로 사용한다.

Top-K가 가득 찬 상태에서 큐의 최악 가격이 아직 읽지 않은 후보의 가격 하한보다 작다면, 이후 후보는 Top-K에 들어올 수 없다.

```text
Top-K 최악 가격 < 남은 후보의 minimum_price
→ 이후 후보의 Top-K 진입 불가능
→ 탐색 종료
```

### 동률 경계 처리

가격이 같으면 `auction_id DESC`로 순위가 달라진다. 따라서 Top-K의 최악 가격과 경계 가격이 같은 경우 즉시 중단하면 안 된다. 아직 읽지 않은 동일 가격 후보가 ID 동률 규칙에 따라 Top-K에 들어올 수 있기 때문이다.

실제 중단 조건은 두 단계로 나뉜다.

```text
동일 가격 경계를 소진하기 전
- Top-K 최악 가격 < 경계 가격일 때만 중단
- 가격이 같으면 해당 minimum_price의 나머지 후보를 추가 조회

동일 가격 경계를 모두 소진한 후
- Top-K 최악 가격 <= 소진한 경계 가격이면 중단
```

즉 중단 조건이 항상 엄격 비교인 것은 아니다. 동률 경계를 모두 확인하기 전에는 엄격 비교를 사용하고, 해당 경계를 소진한 뒤에는 등호를 포함해도 결과가 바뀌지 않는다.

## 테스트 조건

| 항목 | 값 |
| :--- | :--- |
| API | `GET /api/v1/auctions?sort=priceLow&page=100&size=16` |
| 실행 도구 | k6 `constant-arrival-rate` |
| 요청률 | 20 req/s |
| 실행 시간 | 30초 |
| VU | 사전 할당 10, 최대 100 |
| 실행 환경 | 로컬 Docker의 Spring Boot와 MySQL |
| 경매 | 1,000,000건 |
| 상향/하향 | 각 500,000건 |
| 진행 중 | 총 300,000건, 각 150,000건 |
| 입찰 | 5,000,000건 |

로컬 환경의 절대 성능보다 같은 환경에서 변경 전후의 차이와 병목 위치를 비교하는 데 의미가 있다. 이 측정은 `auctionListQueryRepository.count(condition)`으로 실제 전체 건수를 조회하던 버전을 사용했다. k6의 `totalCount >= 200000` 검증도 통과했으므로 실제로 Top-1,600을 계산했다.

## 개선 전 SQL과 실행계획

하향 경매 후보 1,000건을 가져오는 SQL은 다음 형태였다.

```sql
SET @as_of = CURRENT_TIMESTAMP(6);

EXPLAIN ANALYZE
SELECT
    a.id,
    a.start_price,
    d.minimum_price,
    a.started_at,
    d.drop_price,
    d.price_drop_interval
FROM down_auction AS d
JOIN auction AS a
    ON a.id = d.auction_id
WHERE a.started_at <= @as_of
  AND (
      a.completed_at IS NULL
      OR a.completed_at > @as_of
  )
  AND a.ended_at > @as_of
ORDER BY
    d.minimum_price ASC,
    d.auction_id DESC
LIMIT 1000;
```

작성 당시 저장한 일반 `EXPLAIN` 원문은 다음과 같다.

```text
+----+-------------+-------+------------+--------+---------------------------------+---------+---------+-------------+--------+----------+----------------------------------------------+
| id | select_type | table | partitions | type   | possible_keys                   | key     | key_len | ref         | rows   | filtered | Extra                                        |
+----+-------------+-------+------------+--------+---------------------------------+---------+---------+-------------+--------+----------+----------------------------------------------+
|  1 | SIMPLE      | a     | NULL       | ALL    | PRIMARY,idx_auction_ended_at_id | NULL    | NULL    | NULL        | 990171 |     6.67 | Using where; Using temporary; Using filesort |
|  1 | SIMPLE      | d     | NULL       | eq_ref | PRIMARY                         | PRIMARY | 8       | bidwin.a.id |      1 |   100.00 | NULL                                         |
+----+-------------+-------+------------+--------+---------------------------------+---------+---------+-------------+--------+----------+----------------------------------------------+
```

실제 `EXPLAIN ANALYZE` 원문은 다음과 같다.

```text
-> Limit: 1000 row(s)  (actual time=473..473 rows=1000 loops=1)
    -> Sort: d.minimum_price, d.auction_id DESC, limit input to 1000 row(s) per chunk  (actual time=473..473 rows=1000 loops=1)
        -> Stream results  (cost=97080 rows=66000) (actual time=0.0915..465 rows=150000 loops=1)
            -> Nested loop inner join  (cost=97080 rows=66000) (actual time=0.089..450 rows=150000 loops=1)
                -> Filter: ((a.started_at <= <cache>((@as_of))) and ((a.completed_at is null) or (a.completed_at > <cache>((@as_of)))) and (a.ended_at > <cache>((@as_of))))  (cost=58790 rows=66000) (actual time=0.0775..325 rows=300000 loops=1)
                    -> Table scan on a  (cost=58790 rows=990171) (actual time=0.0733..200 rows=1e+6 loops=1)
                -> Single-row index lookup on d using PRIMARY (auction_id=a.id)  (cost=0.48 rows=1) (actual time=341e-6..349e-6 rows=0.5 loops=300000)
```

SQL의 `FROM down_auction` 작성 순서는 실제 조인 순서를 강제하지 않는다. 활성 경매 조건이 모두 `auction`에 있으므로 MySQL 옵티마이저는 `auction`을 먼저 필터링하는 계획을 선택했다.

실제로 수행한 작업은 다음과 같다.

1. `auction` 100만 건 전체 스캔
2. 진행 중인 경매 30만 건 필터링
3. `down_auction` PK 조회 30만 번
4. 하향 경매 15만 건 임시 정렬
5. 정렬 결과 중 1,000건만 반환

활성 조건은 `auction`에 있고 정렬 기준은 `down_auction`에 있어, 하나의 일반적인 복합 인덱스로 필터링과 정렬을 동시에 해결하기 어려운 구조였다.

## 개선: 후보 ID 조회에 USE INDEX 적용

V4에는 이미 다음 복합 인덱스가 존재했다.

```sql
CREATE INDEX idx_down_auction_minimum_price_id
    ON down_auction (minimum_price ASC, auction_id DESC);
```

인덱스 컬럼 순서가 후보 조회의 `ORDER BY`와 같고, 후보 조회에 필요한 `auction_id`도 포함되어 있어 covering index scan이 가능하다.

후보 조회를 두 단계로 분리했다.

1. 정렬 인덱스로 현재 배치의 경매 ID만 최대 1,000건 조회
2. 선택된 ID에 대해서만 현재가 계산에 필요한 상세 필드 조회

### 1단계: 후보 ID 조회

```sql
SET @as_of = CURRENT_TIMESTAMP(6);

SELECT d.auction_id
FROM down_auction AS d
    USE INDEX (idx_down_auction_minimum_price_id)
JOIN auction AS a
    ON a.id = d.auction_id
WHERE a.started_at <= @as_of
  AND (
      a.completed_at IS NULL
      OR a.completed_at > @as_of
  )
  AND a.ended_at > @as_of
ORDER BY
    d.minimum_price ASC,
    d.auction_id DESC
LIMIT 1000;
```

두 번째 배치부터는 이전 배치 마지막 행을 keyset cursor로 사용한다.

```sql
AND (
    d.minimum_price > :cursorMinimumPrice
    OR (
        d.minimum_price = :cursorMinimumPrice
        AND d.auction_id < :cursorAuctionId
    )
)
```

`minimum_price ASC`이므로 다음 배치는 커서 가격보다 큰 값부터 읽는다. 같은 가격에서는 `auction_id DESC`이므로 커서 ID보다 작은 값을 읽는다. 이 조건이 배치 간 중복과 누락을 방지한다.

### 2단계: 선택된 ID 상세 조회

```sql
SELECT
    a.id,
    a.start_price,
    d.minimum_price,
    a.started_at,
    d.drop_price,
    d.price_drop_interval
FROM down_auction AS d
JOIN auction AS a
    ON a.id = d.auction_id
WHERE d.auction_id IN (/* 후보 ID 최대 1,000개 */)
ORDER BY
    d.minimum_price ASC,
    d.auction_id DESC;
```

`IN` 조건은 입력 순서를 보장하지 않으므로 상세 조회에서도 같은 정렬을 명시한다. 모든 배치는 요청 시작 시 얻은 동일한 `asOf`를 사용한다.

## 개선 후 실행계획

작성 당시 저장한 일반 `EXPLAIN` 원문은 다음과 같다.

```text
+----+-------------+-------+------------+--------+---------------------------------+-----------------------------------+---------+----------------------+-------+----------+-------------+
| id | select_type | table | partitions | type   | possible_keys                   | key                               | key_len | ref                  | rows  | filtered | Extra       |
+----+-------------+-------+------------+--------+---------------------------------+-----------------------------------+---------+----------------------+-------+----------+-------------+
|  1 | SIMPLE      | d     | NULL       | index  | NULL                            | idx_down_auction_minimum_price_id | 16      | NULL                 |  1000 |   100.00 | Using index |
|  1 | SIMPLE      | a     | NULL       | eq_ref | PRIMARY,idx_auction_ended_at_id | PRIMARY                           | 8       | bidwin.d.auction_id  |     1 |     6.67 | Using where |
+----+-------------+-------+------------+--------+---------------------------------+-----------------------------------+---------+----------------------+-------+----------+-------------+
```

실제 `EXPLAIN ANALYZE` 원문은 다음과 같다.

```text
-> Limit: 1000 row(s)  (cost=124752 rows=66.7) (actual time=0.0276..1.09 rows=1000 loops=1)
    -> Nested loop inner join  (cost=124752 rows=66.7) (actual time=0.0272..1.05 rows=1000 loops=1)
        -> Covering index scan on d using idx_down_auction_minimum_price_id  (cost=2.03 rows=1000) (actual time=0.017..0.0943 rows=1000 loops=1)
        -> Filter: ((a.started_at <= <cache>((@as_of))) and ((a.completed_at is null) or (a.completed_at > <cache>((@as_of)))) and (a.ended_at > <cache>((@as_of))))  (cost=0.25 rows=0.0667) (actual time=783e-6..844e-6 rows=1 loops=1000)
            -> Single-row index lookup on a using PRIMARY (id=d.auction_id)  (cost=0.25 rows=1) (actual time=560e-6..579e-6 rows=1 loops=1000)
```

원문 실행계획을 해석하면 다음처럼 실행 흐름이 바뀌었다.

```text
개선 전
auction 전체 스캔 → 30만 번 조인 → 15만 건 정렬 → 1,000건 반환

개선 후
down_auction 정렬 인덱스 스캔 → 필요한 auction만 PK 조회 → 1,000건에서 중단
```

`USE INDEX`는 `FORCE INDEX`보다 약한 힌트다. MySQL이 해당 인덱스를 고려하도록 유도하지만 테이블 스캔 자체를 절대 금지하지 않는다. 현재 데이터와 쿼리에서는 `USE INDEX`만으로 원하는 실행계획이 선택되어 더 강한 `FORCE INDEX`와 조인 순서를 고정하는 `STRAIGHT_JOIN`은 사용하지 않았다.

## Querydsl JPA 적용

후보 ID 조회에는 Hibernate의 DB 힌트를 적용했다.

```java
List<Long> candidateAuctionIds = queryFactory
        .select(downAuction.id)
        .from(downAuction)
        .where(
                downSearchPredicate(condition),
                minimumPriceCursorAfter(cursor)
        )
        .orderBy(
                downAuction.minimumPrice.asc(),
                downAuction.id.desc()
        )
        .limit(limit)
        .setHint(
                HibernateHints.HINT_QUERY_DATABASE,
                "idx_down_auction_minimum_price_id"
        )
        .fetch();
```

Hibernate의 MySQL Dialect는 이 힌트를 다음 SQL로 변환했다.

```sql
FROM down_auction da1_0
    USE INDEX (idx_down_auction_minimum_price_id)
JOIN auction da1_1
    ON da1_0.auction_id = da1_1.id
```

이 구현은 Hibernate와 MySQL Dialect에 의존한다. DB 또는 JPA 구현체가 바뀌면 생성 SQL과 실행계획을 다시 확인해야 한다.

## 개선 결과

동일한 20 RPS 부하테스트의 변경 전후 결과다.

| 지표 | 개선 전 | 후보 조회 개선 후 |
| :--- | ---: | ---: |
| 평균 | 11.53s | 163.42ms |
| p95 | 18.10s | 235.64ms |
| p99 | 18.22s | 338.83ms |
| 처리량 | 5.84 req/s | 19.93 req/s |
| HTTP 실패율 | 0% | 0% |

HTTP p99는 약 98% 감소했고, 처리량은 목표인 20 req/s에 근접한 19.93 req/s까지 증가했다. 다만 `dropped_iterations` 1건이 남았으므로 “20 RPS를 완전히 처리했다”고 단정하지 않는다. 개선 후 최대 사용 VU는 5개로 여유가 있었지만, 동일 조건을 반복해 재현 여부를 확인해야 한다.

## 후속 개선: 활성 경매 COUNT

후보 ID 조회가 약 1ms까지 줄어든 뒤에는 매 요청마다 정확한 전체 개수를 구하는 COUNT가 가장 큰 DB 비용으로 남았다.

```sql
SELECT COUNT(a.id)
FROM auction AS a
WHERE a.started_at <= :asOf
  AND (
      a.completed_at IS NULL
      OR a.completed_at > :asOf
  )
  AND a.ended_at > :asOf;
```

당시 실행계획은 `auction` 100만 건을 전체 스캔하고 진행 중인 30만 건을 필터링했으며, 별도 `EXPLAIN ANALYZE`에서 약 356ms가 측정됐다.

PR #180에서는 V5에 다음 활성 경매 COUNT용 인덱스를 추가하고 쿼리에 인덱스 힌트를 적용했다.

```sql
CREATE INDEX idx_auction_count
    ON auction (completed_at, auction_type, started_at, ended_at);
```

PR 설명에 기록된 최신 재측정은 별도의 실행이므로 앞 표와 하나의 연속 측정처럼 직접 합치지 않는다.

| 최신 재측정 단계 | p99 |
| :--- | ---: |
| 기존 실행계획 | 약 21초 |
| 하향 후보 조회 인덱스 적용 | 약 71ms |
| COUNT 인덱스 적용 | 약 33ms |

## 재현 및 해석 시 주의사항

- 이 문서의 18.22초 → 338.83ms 결과는 정확한 repository COUNT를 수행하던 버전 기준이다.
- 로컬 Docker에서 Spring·MySQL·k6가 같은 장비를 공유했으므로 절대 성능보다 변경 전후의 상대 차이에 의미가 있다.
- `USE INDEX`의 효과는 활성 경매 비율과 `minimum_price` 분포에 영향을 받는다. 데이터 분포나 MySQL 버전이 바뀌면 `EXPLAIN ANALYZE`와 부하테스트를 다시 실행해야 한다.
- 동일 `minimum_price`에 후보가 집중되면 정확한 ID 동률 정렬을 위해 해당 경계를 모두 확인하므로 조회량이 증가할 수 있다.
- 2026-08-17 기준 열린 [PR #217](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/217)은 정확한 COUNT를 제거하고 조회 범위를 최대 100페이지로 제한한다. 병합 후 측정과 비교할 때는 API 계약과 실행 쿼리가 달라졌다는 점을 고려해야 한다.

## 결론

문제의 핵심은 Top-K 계산량이 아니라 후보 조회에서 옵티마이저가 선택한 조인 순서와 정렬 방식이었다. 이미 존재하던 복합 인덱스를 후보 ID 조회에 연결해, `auction` 전체 스캔과 15만 건 정렬을 정렬 인덱스 1,000건 스캔으로 바꿨다.

그 결과 Top-K의 정렬 정확성을 유지하면서 후보 SQL은 약 473ms에서 1.09ms로, 동일 부하의 HTTP p99는 18.22초에서 338.83ms로 감소했다. 이후 V5에서 정확한 COUNT 쿼리도 최적화했다.

이 사례의 핵심은 “인덱스가 존재한다”와 “실제 실행계획이 그 인덱스를 사용한다”는 전혀 다른 사실이라는 점이다. 쿼리 최적화의 완료 조건은 인덱스 생성이 아니라 운영과 유사한 데이터 분포에서 실행계획과 부하 결과를 확인하는 것이다.

## 출처

- [원본 Notion — 가격 오름차순 Top-K 조회 최적화](https://app.notion.com/p/Top-K-p99-18-22s-338-83ms-3b8641ef608480e791cde163fd1b9f8c?source=copy_link)
- [Issue #176 — 가격순 Top-K 조회](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/issues/176)
- [PR #178 — 경매 목록 가격순 조회를 Top-K 방식으로 최적화](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/178)
- [Issue #179 — 하향 최저가 Top-K 쿼리 성능 개선](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/issues/179)
- [PR #180 — 경매 목록 카운트 및 하향 최저가 Top-K 조회 최적화](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/180)
- [PR #217 — 경매 목록 페이지 상한 및 가격순 상태 쿼리 최적화](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/217)
