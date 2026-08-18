항목 | 내용
-- | --
작업일 | 2026-08-17
상태 | 확정 · 배포 완료
관련 | Issue #176, PR #178 · merge SHA 57bc397
측정 | bidwin-load-test/k6/auction-search.js
대상 | GET /api/v1/auctions?auctionType=DOWN&sort=priceLow&page=100&size=16

> 본 문서는 문제 해결, 구현, 테스트 과정 도중 기록한 내용을 바탕으로 AI를 활용하여 초고를 작성 한 뒤 직접 검수, 첨삭을 한 문서입니다.
마지막 첨삭일 : 8월 18일
> 

## 1. 문제 상황

### 1.1 시간에 따라 변하는 하향 경매 현재가

현재 서비스는 낮은 가격순·높은 가격순 정렬을 제공한다. 상향 경매의 현재가는 저장된 최고 입찰가를 사용할 수 있지만, 하향 경매의 현재가는 시간에 따라 계속 변한다.

```
현재가 = max(
  최저가,
  시작가 - floor(max(조회 기준 시각 - 시작 시각, 0) / 가격 하락 주기)
           × 1회 하락 금액
)
```

DB에는 `시작가`, `최저가`, `가격 하락 주기`, `1회 하락 금액`, `시작 시각`을 저장하고, 조회 기준 시각 `asOf`에서 현재가를 계산한다. 경매마다 시작 시각과 하락 규칙이 다르므로 **시작가나 최저가 하나만 정렬해서는 조회 시점의 실제 현재가 순서를 만들 수 없다.**

### 1.2 데이터 증가 후 전체 계산·정렬 병목

이를 해결하기위해 기존 쿼리는 요청 시점에 활성인 모든 하향 경매를 불러와 다음 작업을 한 번에 수행했다.

1. 현재가 계산
2. 입찰 테이블 조인과 입찰 수 집계
3. 계산된 현재가 기준 전체 정렬
4. 마지막에 `LIMIT/OFFSET` 적용

데이터가 적을 때는 문제가 드러나지 않았지만, 테스트 데이터를 늘리자 요청이 수십 초까지 밀리고 DB 커넥션 획득 타임아웃이 발생했다. 

---

## 2. 병목 특정

### 2.1 Count 쿼리 영향 분리

목록 요청에는 정확한 전체 건수를 구하는 count 쿼리가 먼저 실행된다. 이 count는 당시 단일 실행 약 **845ms**였고, 검색 알고리즘과 별개의 병목이었다. 그대로 두면 Top-K 변경의 효과가 count에 가려질 수 있어 두 조건을 함께 측정했다.

- **actual count:** 운영과 동일하게 실제 count 실행
- **constant count:** `150,000`을 반환해 검색 본체만 비교하는 진단용 대조군

### 2.2 테스트 데이터 구성

| 데이터 | 건수·분포 | 목적 |
| --- | --- | --- |
| auction | 1,000,000건 | 낮은 선택도에서 대량 스캔 재현 |
| down_auction | 500,000건 | DOWN 타입 범위 확대 |
| 활성 DOWN | 150,000건 | 현재가 계산·정렬 대상 |
| bid | 3,208,317건 | 입찰 조인·집계 증폭 재현 |
| minimum_price | 1,000~50,000원, 1,000원 단위 50개 버킷 | 가격 경계 탐색 |
| 동률 hot spot | 1,000원·5,000원·10,000원 각 6,000건 | 배치 경계를 넘는 동률 처리 stress |
| 일반 버킷 | 각 2,808~2,809건 | 동률 집중 구간과 일반 구간 비교 |

`start_price`, `started_at`, `drop_price`, `price_drop_interval`은 서로 다른 고정 CRC32 salt로 재현 가능한 의사 난수 분포를 만들었다. 이는 실제 트래픽 분포가 아닌 **Top-K 종료 조건과 동률 경계 로직을 의도적으로 자극하는 합성 데이터**다.

### 2.3 관측 범위와 판단 기준

| 계층 | 도구·방법 | 확인한 것 |
| --- | --- | --- |
| End-to-end | k6 constant-arrival-rate | 평균, p50, p95, p99, 실패율, dropped |
| SQL | `EXPLAIN ANALYZE` | actual rows, loops, 임시 테이블, 정렬, 실제 시간 |
| DB 격리 | 샘플 사이 active query·transaction 0 확인 | 이전 실행의 잔여 쿼리 영향 |
| 커넥션 풀 | 애플리케이션 로그·Hikari | 실패 원인 |
| 정확성 | k6 ID·가격 oracle | 빠르지만 틀린 결과 방지 |
| 프로세스 | 컨테이너 상태·로그 | OOM, restart, 통신 오류 여부 |

### 2.4 비교 버전 고정

| 버전 | 기준 SHA | 설명 |
| --- | --- | --- |
| A | [f940d17](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/commit/f940d17c2981def654ec292d8286b58be5627e56) | 기존 전체 집계·정렬 |
| B1 | [9f2e280](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/commit/9f2e280cb8b18c148d923772b501bb1ce40db0a1) | Top-K 서비스 연결 |
| B2 | [57bc397](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/commit/57bc3977c4a9ea949a1b37ca164ac1d59d10851b) | 동률 경계 일괄 조회 포함 |

브랜치명은 후속 커밋을 포함할 수 있으므로 재현 기준은 브랜치가 아니라 SHA로 고정했다. 각 SHA마다 actual count와 constant count 이미지를 따로 만들어 총 6개 실행 이미지를 사용했다.

---

## 3. 원인 분석

### 3.1 기존 가격 오름차순 쿼리

```sql
SELECT
    a.id,
    GREATEST(
        d.minimum_price,
        a.start_price
        - FLOOR(
            GREATEST(TIMESTAMPDIFF(MINUTE, a.started_at, :asOf), 0)
            / GREATEST(d.price_drop_interval, 1)
          ) * d.drop_price
    ) AS current_price,
    COUNT(b.id) AS bid_count
FROM auction a
JOIN down_auction d
  ON d.auction_id = a.id
LEFT JOIN bid b
  ON b.auction_id = a.id
 AND b.created_at <= :asOf
WHERE a.started_at <= :asOf
  AND (a.completed_at IS NULL OR a.completed_at > :asOf)
  AND a.ended_at > :asOf
  AND a.auction_type = 'DOWN'
GROUP BY
    a.id,
    a.start_price,
    a.started_at,
    d.minimum_price,
    d.drop_price,
    d.price_drop_interval
ORDER BY current_price ASC, a.id DESC
LIMIT 16 OFFSET 1584;
```

### 3.2 `EXPLAIN ANALYZE` 결과

```
-> Limit/Offset: 16/1584 row(s)  (actual time=7723..7723 rows=16 loops=1)
    -> Sort: current_price, a.id DESC, limit input to 1600 row(s) per chunk
       (actual time=7723..7723 rows=1600 loops=1)
        -> Table scan on <temporary>
           (actual time=7688..7711 rows=150000 loops=1)
            -> Aggregate using temporary table
               (actual time=7688..7688 rows=149999 loops=1)
                -> Nested loop left join
                   (actual time=385..6979 rows=791318 loops=1)
                    -> Nested loop inner join
                       (actual time=384..3158 rows=150000 loops=1)
                        -> Filter: lifecycle predicates
                           (actual time=384..2824 rows=150000 loops=1)
                            -> Index lookup on a using idx_auction_start_price_id
                               (auction_type='DOWN')
                               (actual time=0.958..2782 rows=500000 loops=1)
                        -> Single-row index lookup on d using PRIMARY
                           (actual time=0.00209..0.00212 rows=1 loops=150000)
                    -> Filter: b.created_at <= :asOf
                       (actual time=0.0241..0.0251 rows=5.28 loops=150000)
                        -> Covering index lookup on b using
                           idx_bid_auction_id_created_at_price
                           (actual time=0.0238..0.0246 rows=5.28 loops=150000)
```

| 단계 | 실제 작업량 | 문제 |
| --- | --- | --- |
| auction 타입 범위 조회 | DOWN 500,000행 | `auction_type` 선택도가 낮아 대량 범위 접근 |
| 활성 조건 필터 | 150,000행 잔존 | 정렬 후보가 줄기 전에 lifecycle 조건 평가 |
| down_auction 조인 | PK lookup 150,000회 | 후보 선별 전 상세 가격 컬럼 접근 |
| bid 조인 | 791,318행 | 페이지 후보를 고르기 전에 입찰을 전부 확장 |
| 집계 | 임시 테이블 약 150,000행 | `COUNT`와 `GROUP BY` 비용 |
| 정렬 | 계산된 현재가 150,000행 | 표현식 결과라 현재가 순서의 인덱스 사용 불가 |
| LIMIT/OFFSET | 마지막에 16행 반환 | 상위 1,600건만 필요해도 앞 단계 작업은 그대로 수행 |

단일 SQL은 약 **7.723초**였다. 쿼리에 `LIMIT` 가 적용되어있지만, 이는 모든 정렬, 처리가 끝나야 상위 16개를 선택할 수 있단 것이기에 큰 의미를 지니지 못했다.

---

## 4. 대안 검토

| 안 | 방식 | 장점 | 문제 | 판단 |
| --- | --- | --- | --- | --- |
| 대체 정렬 기준 | 할인율·최저가 등 저장·인덱싱 가능한 기준으로 정책 변경 | 일반적인 인덱스 정렬 가능 | 사용자가 기대하는 “현재가 순”과 의미가 달라짐 | 기각 |
| 가격순 제거 | 추천순·최신순 등 정적 정렬만 제공 | 구현과 운영이 가장 단순하고 병목이 즉시 사라짐 | 핵심 탐색 기능을 포기하는 제품 정책 변경 | 최후의 대안 |
| 현재가 물리 저장 | 주기적으로 모든 활성 경매의 `current_price` 갱신 | 현재가 인덱스 정렬 가능 | 대규모 반복 UPDATE, 갱신 주기만큼의 가격 오차와 인덱스 유지 비용 | 기각 |
| **경계 기반 Top-K** | 필요한 K개만 우선순위 큐에 유지하고 가격 범위로 조기 종료 | 현재가 순 의미와 동률 규칙을 그대로 유지 | 구현 복잡도, 여러 번의 후보 조회, 최악에는 전체 순회 | **채택** |

팀 내에서 가격순 기능을 제거하는 안이 확정될 정도로 계산 컬럼의 정확한 전체 정렬을 인덱스만으로 해결하기 어려운 주제였다.

해결의 전환점은 문제를 “15만 건을 완전히 정렬해야 한다”가 아니라 **“요청 페이지까지 필요한 상위 K개를 정확히 찾으면 된다”**로 다시 정의한 것이었다. 과거 알고리즘 문제에서 사용했던 Top-K 패턴을 활용해보기로 하였다.

---

## 5. 개선

### 5.1 조회 기준 시각 고정

여러 후보 배치를 조회하는 동안 실제 시간이 흐르면 같은 경매의 현재가가 바뀌어 비교 결과가 흔들릴 수 있다. 따라서 활성 조건, 현재가 계산, 입찰 기준을 모두 동일한 `asOf`로 고정했다. 같은 검색의 다음 페이지에서도 응답의 기준 시각을 다시 전달해, 페이지 이동 중 가격 변화로 인한 중복·누락을 막는 스냅샷 정책을 유지했다. 

### 5.2 요청 페이지에 필요한 K개 유지

```
K = min(totalCount, page × size)

page = 100, size = 16
K = min(150,000, 1,600) = 1,600
```

낮은 가격순에서는 `minimum_price ASC, auction_id DESC`로 후보를 1,000건씩 keyset 조회한다. 최저가를 기준으로 찾는 이유는 5.3에서 후술한다. 각 후보의 현재가를 `asOf`로 계산하고, 크기 K의 우선순위 큐에는 현재까지 가장 좋은 K개만 남긴다.

- 큐의 루트는 Top-K 중 가장 나쁜 후보
- 새 후보가 루트보다 좋으면 루트를 제거하고 삽입
- 현재가가 같으면 API 정렬 계약과 동일하게 `auctionId DESC` 적용
- 후보 반영 비용 `O(log K)`, 큐 메모리 `O(K)`
- 탐색 종료 후 K개를 최종 comparator로 정렬하고 요청 페이지 16건만 추출

### 5.3 가격 범위를 이용한 조기 종료

하향 경매는 시작가에서 가격이 점점 저렴해지기에 항상 다음 범위를 만족한다.

```
최저가 m ≤ 현재가 p ≤ 시작가 s
```

낮은 가격순에서 다음 후보들의 최저가 경계를 `m`, 현재 우선순위큐(Top-K)의 최악 현재가를 `W`라고 하자.

```
W < m ≤ 앞으로 확인할 모든 후보의 현재가 p
```

이 관계가 성립하면 남은 어떤 후보도 Top-K에 들어올 수 없으므로 탐색을 종료해도 결과가 바뀌지 않는다. 높은 가격순은 대칭적으로 `start_price`를 상한으로 사용한다.

```mermaid
flowchart TD
    A["1. 가격순 목록 요청"] --> B["2. 요청 기준 시각 asOf 고정"]
    B --> C["3. K = min(totalCount, page × size)"]
    C --> D["4. 가격 경계 순으로 후보 1,000건 keyset 조회"]
    D --> E["5. 동일 asOf로 현재가 계산"]
    E --> F["6. 최악 후보가 루트인 크기 K 우선순위 큐 갱신"]
    F --> G{"7. 큐가 K개로 채워졌는가?"}
    G -- "아니오" --> D
    G -- "예" --> H{"8. W와 다음 가격 경계 비교"}
    H -- "W가 경계보다 앞섬" --> L["11. 탐색 종료"]
    H -- "W와 경계가 같음" --> I["9. 동일 경계 잔여 후보 일괄 조회(동률)"]
    I --> J{"10. 경계를 소진한 뒤에도 결과가 바뀔 수 있는가?"}
    J -- "아니오" --> L
    J -- "예" --> D
    H -- "W가 경계보다 뒤임" --> D
    L --> M["12. K개 최종 정렬 후 요청 페이지 slice"]
```

### 5.4 동률 가격 경계 처리

Top-K 까지만 도입하였을때 문제점은 현재 우선순위큐(Top-K)의 최악 가격 w가 최저가 경계 m과 같다면 계속 반복해서 1000건씩 데이터를 가져와야했다.

이를 개선하기위해 동률 경계에서 모든 데이터를 한번에 가져오도록 쿼리를 구성하였다.

```sql
SELECT
    d.auction_id,
    a.start_price,
    d.minimum_price,
    a.started_at,
    d.drop_price,
    d.price_drop_interval
FROM down_auction d
JOIN auction a ON a.id = d.auction_id
WHERE /* 동일한 활성 조건 */
  AND d.minimum_price = :boundaryMinimumPrice
  AND d.auction_id < :cursorAuctionId
ORDER BY d.auction_id DESC;
```

동률 1,000원 후보 6,000건인 합성 데이터에서 경로는 다음처럼 바뀌었다.

- B1 Top-K: 1,000건 배치 6회 + 다음 2,000원 배치 1회 = **7회, 7,000행**
- B2 Top-K + 동률 일괄 처리: 첫 1,000건 + 잔여 5,000건 일괄 조회 = **2회, 6,000행**

후보 SQL 왕복은 **71.43%**, 반환 후보 행은 **14.29%** 줄었다.

---

## 6. 검증

### 6.1 부하 환경과 실행 순서

- k6 2.1.0, constant-arrival-rate 20 RPS × 30초
- `preAllocatedVUs=10`, `maxVUs=100`, timeout 60초, gracefulStop 60초
- Java 21.0.11, Spring Boot 4.1.0, 앱 memory/swap 1GiB, Hikari pool 10
- MySQL 8.4.10, 전용 memory/swap 3GiB, buffer pool 256MiB
- Linux/arm64, 11 vCPU, 약 8.32GB RAM
- 고정 `asOf`: 2026-08-12 16:14:33.271 KST

각 샘플은 `이전 앱 제거 → DB idle 5초 확인 → 새 SHA 앱 1개 시작 → 1 VU 워밍업 3회 → DB idle → k6 → graceful stop → 로그 저장 → 앱 제거 → DB idle` 순서로 foreground에서 완전 직렬 실행했다.

### 6.2 실제 Count 포함 결과

조건별 3회 중 전체 HTTP p99가 가장 느린 1회를 워밍업성 이상치로 제외하고, 남은 2회의 요약값을 산술평균했다. 

| 버전 | 평균 | p50 | p95 | p99 | 성공 응답/s | HTTP 실패율 | dropped/회 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A: 전체 집계·정렬 | 30.783초 | 30.009초 | 47.098초 | **47.532초** | 0.569 | 72.73% | 491 |
| B1: Top-K | 24.213초 | 29.686초 | 33.184초 | **34.356초** | 2.178 | 18.63% | 440 |
| B2: 동률 경계 처리 | 23.633초 | 28.288초 | 33.710초 | **34.112초** | 2.405 | 14.07% | 433 |
- A → B1 p99 **27.72% 감소**
- A → B2 p99 **28.23% 감소**
- A → B2 성공 응답/s **0.569 → 2.405, 322.85% 증가**
- A → B2 HTTP 실패율 **72.73% → 14.07%, 58.66%p 감소**

### 6.3 Count 분리 결과

| 버전 | 평균 | p50 | p95 | p99 | 성공 응답/s | HTTP 실패율 | dropped/회 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A: 전체 집계·정렬 | 29.881초 | 30.005초 | 45.064초 | **45.517초** | 0.621 | 69.57% | 485.5 |
| B1: Top-K | 13.822초 | 15.933초 | 20.777초 | **20.922초** | 4.985 | 0.20% | 355.5 |
| B2: 동률 경계 처리 | 13.827초 | 15.723초 | 20.360초 | **20.427초** | 4.986 | 0% | 355.5 |
- A → B1 p99 **54.03% 감소**
- B1 → B2 p99 **2.37% 감소**
- A → B2 p99 **55.12% 감소**

### 6.5 결과 해석

18/18회 모두 max VU 100에 도달했고 dropped iteration threshold를 통과하지 못했다. 

따라서 위 수치는 “20 RPS를 안정적으로 달성한 latency”가 아니라, **20 RPS를 주입하려 한 포화 상태에서 완료된 요청의 상대 성능 차이**다. 

---

## 7. 트레이드오프

### 7.1 데이터 분포의 영향

만약 데이터가 최저가가 커질수록, 현재가가 작아지는 구조로 되어있다면 기존과 동일하게 모든 데이터를 탐새갛게 된다. Top-K는 **현재가의 안전한 상·하한을 이용해 평균적인 불필요 작업을 조기에 중단하는 알고리즘**이다. 정확성을 위해 동률 경계를 끝까지 보는 비용은 의도적으로 받아들였다.

운영 환경의 고르게 분포된 데이터일 경우 기존 로직보다 빠른시기에 중단 할 수 있어 더욱 효율을 높일 수 있다.

---

## 8. 남은 과제

현재 로직은 옵티마이저의 잘못된 인덱스 선택으로 인덱스를 사용하지 못하는 문제가 있다.

이와 관련된 개선은 검색 로직을 최적화하기위해 같이 동시에 작업한 팀원의 문서 [[[[허찬욱]-가격-오름차순-Top‐K-조회-최적화](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B%ED%97%88%EC%B0%AC%EC%9A%B1%5D-%EA%B0%80%EA%B2%A9-%EC%98%A4%EB%A6%84%EC%B0%A8%EC%88%9C-Top%E2%80%90K-%EC%A1%B0%ED%9A%8C-%EC%B5%9C%EC%A0%81%ED%99%94)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B%ED%97%88%EC%B0%AC%EC%9A%B1%5D-%EA%B0%80%EA%B2%A9-%EC%98%A4%EB%A6%84%EC%B0%A8%EC%88%9C-Top%E2%80%90K-%EC%A1%B0%ED%9A%8C-%EC%B5%9C%EC%A0%81%ED%99%94)]([[https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/[허찬욱]-가격-오름차순-Top‐K-조회-최적화](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B%ED%97%88%EC%B0%AC%EC%9A%B1%5D-%EA%B0%80%EA%B2%A9-%EC%98%A4%EB%A6%84%EC%B0%A8%EC%88%9C-Top%E2%80%90K-%EC%A1%B0%ED%9A%8C-%EC%B5%9C%EC%A0%81%ED%99%94)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B%ED%97%88%EC%B0%AC%EC%9A%B1%5D-%EA%B0%80%EA%B2%A9-%EC%98%A4%EB%A6%84%EC%B0%A8%EC%88%9C-Top%E2%80%90K-%EC%A1%B0%ED%9A%8C-%EC%B5%9C%EC%A0%81%ED%99%94)) 에서 기록되어 있다.