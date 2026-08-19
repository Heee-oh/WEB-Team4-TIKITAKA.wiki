
## TL;DR

- **병목:** 하향 가격순 Top-K 후보 조회와 COUNT 쿼리가 대량 데이터를 읽으며 20 RPS에서 p99가 약 21초까지 증가
- **원인:** Top-K 알고리즘은 적용되어 있었지만, 후보 조회에서 의도한 `minimum_price` 정렬 인덱스를 안정적으로 활용하지 못했고 COUNT 역시 조회 조건에 맞는 인덱스가 부족했음
- **개선:** `idx_down_auction_minimum_price_id`를 이용해 후보 ID를 먼저 LIMIT 조회한 뒤 상세 데이터만 조회하도록 분리하고 인덱스 힌트를 적용. COUNT에는 조회 조건을 포함하는 복합 인덱스 `idx_auction_count`를 추가
- **결과:** 하향 후보 조회 개선 후 **p99 약 21s → 71ms**, COUNT 인덱스 적용 후 **71ms → 33ms**
---

| 항목 | 내용 |
| :--- | :--- |
| 작업일 | 2026-08-09 ~ 2026-08-10 |
| 상태 | 확정 · 배포 완료 |
| 관련 | #166, [PR #171](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/171), 커밋 `2fdb07e`, 마이그레이션 V3 |
| 측정 | k6 20 RPS · 1분 · `GET /api/v1/auctions?page=1&size=16` |
| 데이터 | 경매 20만 건 (상향 10만 · 하향 10만) |


### 무엇이 문제였나
--- 
경매 목록 화면에 부하를 주자 응답이 느려지는 정도가 아니라 **JVM이 종료됐다.** 이후 요청은 서버가 없으므로 전부 실패했다.

운영에 근접한 데이터 규모(20만 건)를 넣고 부하를 준 시점에 드러났다. 서비스 전체가 내려가는 종류의 실패라, 다른 작업보다 먼저 원인을 특정해야 했다.

### 병목을 어떻게 특정했나

**1단계 — 오류 메시지가 애플리케이션 오류가 아니었다**

k6가 받은 것은 HTTP 5xx가 아니었다.

```text
dial tcp 127.0.0.1:8080: connect: connection refused
```

`connection refused`는 서버가 반환한 응답이 아니다. **8080 포트에서 요청을 받을 프로세스 자체가 없다**는 뜻이다. 즉 애플리케이션 예외가 아니라 프로세스 종료를 의심해야 했고, Spring 로그에서 확인됐다.

```text
java.lang.OutOfMemoryError: Java heap space
Terminating due to java.lang.OutOfMemoryError: Java heap space
```

**2단계 — 대시보드에 아무것도 안 남은 이유부터 설명해야 했다**

Grafana에는 Heap 증가가 전혀 보이지 않았다. `Spring UP = 0`과 시계열 단절만 있었고, JVM Heap 패널은 `18.9%`를 가리키고 있었다.

이것이 "메모리 문제가 아니다"라는 뜻인지부터 확인했다. Prometheus는 **5초 주기 Pull** 방식인데, OOM 직전에는 GC와 메모리 부족으로 Actuator가 응답하지 못했고 곧바로 JVM이 종료됐다. 그래서 OOM 순간의 값은 **수집 자체가 되지 않았고**, 패널의 `18.9%`도 현재값이 아니라 마지막으로 정상 수집된 값이었다.

> 대시보드에 이상 징후가 없다는 것이 원인 부재를 뜻하지 않는다. 이 판단을 못 했다면 "메모리는 여유 있으니 다른 원인"으로 잘못 갔을 것이다.

**3단계 — 관측 수단이 없으면 만든다**

관측이 안 되는 구간이므로, 추측하는 대신 종료 시점의 힙을 통째로 확보하기로 했다.

```text
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/heap-dumps
-XX:+ExitOnOutOfMemoryError
```

동일 부하를 재실행하자 OOM이 재현됐고 약 635MiB의 덤프가 생성됐다.

```text
Heap dump file created [666350016 bytes in 1.078 secs]
```

**4단계 — Eclipse MAT으로 점유 주체 특정**

| 관측 | 결과 |
| :--- | :--- |
| 분석된 Heap | 547.6MiB |
| Problem Suspect | 6개가 전체 Heap의 **92.17%** 점유 |
| Suspect 2~6의 정체 | 각각 `http-nio-8080-exec-*` 요청 스레드 (개별 59~77MiB) |

> MAT Overview / Problem Suspects 요약
<imo alt="덤프1" src="https://github.com/user-attachments/assets/91e55d91-35cf-450c-b898-40e77764876a" />
<img  alt="덤프2" src="https://github.com/user-attachments/assets/a74a53b9-ac9b-4fd6-a505-1d9002d7a39d" />


여기서 한 번 더 구분이 필요했다. **스레드 자체가 수십 MiB를 쓰는 게 아니다.** 실행 중인 스택 프레임의 로컬 변수가 MySQL 조회 결과를 참조하고 있어 GC가 회수하지 못한 상태였다.

**5단계 — Dominator Tree로 객체 사슬 추적**

```text
HTTP TaskThread
└─ MySQL TextResultsetReader
   └─ ArrayList
      └─ Object[]
         └─ TextBufferRow
            └─ byte[]
```
<img  alt="덤프3" src="https://github.com/user-attachments/assets/7429fc16-8c94-466a-8af1-7cee70c3263c" />
<img  alt="덤프4" src="https://github.com/user-attachments/assets/59c6177e-2b58-4520-8822-c7d3ff133003" />

> — 단일 스레드 하위 객체 사슬 상세

`http-nio-8080-exec-1` 스레드 하나에서 확인된 수치다.

| 항목 | 값 |
| :--- | ---: |
| ArrayList Retained Heap | 80,542,120 bytes |
| `TextBufferRow` 개수 | 121,721개 |
| `byte[]` 개수 / 크기 | 121,839개 / 64,329,744 bytes |
| 전체 Heap 점유율 | 14.03% |

**요청 하나가 조회 결과 약 12만 행을 통째로 메모리에 들고 있었다.**

**6단계 — Thread Stack으로 애플리케이션 코드까지 연결**

여기까지는 "JDBC가 많이 쓴다"까지만 안 상태다. 실제로 어느 코드가 부른 것인지 확인했다.

```text
MySQL TextResultsetReader.read(TextResultsetReader.java:77)
→ Hibernate JDBC Select
→ AuctionRepository.findAllForList(...)
→ AuctionListService.getList(AuctionListService.java:55)
→ AuctionController.getList(AuctionController.java:83)
```

> — Thread Stack and Involved Local Variables
<img width="597" height="38" alt="덤프5" src="https://github.com/user-attachments/assets/7cdc96f0-16b6-4cbc-b42e-88369b75c15d" />



OOM은 **MySQL Connector/J가 결과를 읽어 들이는 도중** 발생했다. 결과가 아직 Repository로 반환되기 전이었기 때문에 `AuctionListService` 프레임의 로컬 메모리는 크지 않았고, JDBC 내부 `ArrayList`가 대부분을 점유하고 있었다. 이 구분을 해두지 않으면 서비스 코드에서 원인을 찾다가 헤맨다.

### 왜 그랬나

**목록 API는 16건만 응답하면서, `findAllForList()`로 조건에 맞는 활성 경매 전체를 조회한 뒤 애플리케이션 메모리에서 정렬·페이징하고 있었다.**

문제의 메서드는 이것이다.

```java
// 개선 전 — AuctionRepository
@EntityGraph(attributePaths = "seller")
@Query("""
        select auction from Auction auction
        where (:keyword is null or lower(auction.title) like lower(concat('%', :keyword, '%')))
          and auction.startedAt <= :asOf
          and (auction.completedAt is null or auction.completedAt > :asOf)
          and auction.endedAt > :asOf
        """)
List<Auction> findAllForList(
        @Param("keyword") String keyword,
        @Param("asOf") LocalDateTime asOf
);
```

**반환 타입이 `List<Auction>`이다.** `LIMIT`도 `Pageable`도 없고, `@EntityGraph`로 판매자까지 함께 조인해 온다. 시그니처만 봐도 *"조건에 맞는 전부를 엔티티로 가져온다"*가 드러난다.

```text
활성 경매 전체 조회
→ MySQL 결과 전체를 JVM Heap에 버퍼링
→ 애플리케이션에서 정렬
→ 마지막에 16건으로 자름
```

동시 요청이 각각 수십 MiB를 들고 있으면 614MiB 힙은 금방 소진된다.

### 해결 방향 — 무엇을 바꾸기로 했나

"요청 하나가 12만 행을 들고 있다"가 확인됐으므로, 방향은 **읽는 행 수 자체를 줄이는 것**으로 정해졌다. 코드 리뷰 때 이미 나왔던 방향이기도 하다. 당시 세운 계획은 다음과 같다.

- 필터링과 정렬을 DB에서 수행
- `LIMIT`/`OFFSET` 또는 커서 기반 페이지네이션 적용
- 전체 건수는 별도 `COUNT` 쿼리로 분리 조회
- 현재 페이지에 필요한 경매 ID에 대해서만 이미지·입찰 요약 조회
- 동일한 20만 건 · 20 RPS 조건으로 개선 전후 비교

<details>
<summary>메모리를 늘리거나 스트리밍으로 우회하지 않은 이유 (당시 정식 검토 항목은 아니지만, 자주 나오는 질문이라 정리해 둔다)</summary>

- **JVM 힙 증설** — 데이터가 늘면 같은 지점에서 다시 터진다. 원인이 아니라 임계값만 미루는 선택이다.
- **JDBC 스트리밍** (`setFetchSize`로 행 단위 페치 또는 `useCursorFetch`) — 드라이버가 결과 전체를 버퍼링하지 않으므로 **힙 점유는 막을 수 있다.** 하지만 여전히 20만 행을 DB에서 읽어 전송하고 애플리케이션에서 정렬한 뒤 16건만 남긴다. OOM이라는 증상은 사라져도 낭비는 그대로이고, 결과셋을 오래 붙들어 커넥션 점유가 길어진다.

즉 스트리밍은 **"메모리에 다 못 올린다"는 문제**의 해법이지, **"애초에 다 읽을 필요가 없다"는 문제**의 해법이 아니다.
</details>

### 무엇을 바꿨나

`AuctionListQueryRepository`를 목록 조회용 포트로 정의하고 QueryDSL 구현체로 교체했다.

- 필터·정렬·페이징을 DB에서 수행하고, 페이지 대상 ID를 먼저 확정
- 엔티티 전체가 아니라 목록 응답에 필요한 컬럼만 projection (`AuctionListDetails`, `AuctionListMetrics`)
- 대표 이미지는 경매별 최소 `image.id`의 `objectKey`만 조회
- 요청 페이지 **크기**(`size`)를 최대 100건으로 제한 (`MAX_PAGE_SIZE`) — 요청 하나가 한 번에 퍼갈 수 있는 양의 상한.
- 제목 검색의 `%`, `_`, `!` 이스케이프 처리
- V3 마이그레이션으로 `auction(ended_at, id)`, `auction(created_at, id)`, `bid(auction_id, created_at, price)` 인덱스 추가

### 검증 — 같은 조건에서 재측정

동일한 20만 건 · 20 RPS 조건으로 재실행했다.

| 정렬 | 완료 요청 | 실제 처리량 | 평균 | p99 | Dropped | 서버 종료 |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| latest / 20 RPS | 1,201 | 20.01 req/s | 23.59ms | 25.91ms | 0 | **없음** |
| recommended / 20 RPS | 478 | 6.35 req/s | 12.70s | 16.49s | 722 | **없음** |
| recommended / 40 RPS | 585 | 6.50 req/s | 23.71s | 31.01s | 1,811 | **없음** |

세 케이스 모두 서버가 종료되지 않았고, 로그에서 `OutOfMemoryError`·HikariCP connection timeout·애플리케이션 예외가 확인되지 않았다.

### 무엇이 나빠졌나 / 무엇을 해결하지 못했나

**`recommended` 정렬은 여전히 목표 처리량을 못 냈다.** 6.35 req/s에 머물렀고 dropped가 722건이었다.

이건 성격이 다른 문제다. OOM은 "전체 결과를 JVM에 올린다"는 **애플리케이션 구조** 문제였고, `recommended`는 약 20만 건을 입찰 테이블과 조인해 `GROUP BY`로 집계·정렬하는 **DB 연산량** 문제다. 병목이 JVM에서 MySQL로 이동한 것이라, 같은 PR에서 함께 해결하지 않고 별도 과제로 분리했다.

### 회고

페이징을 하려면 애플리케이션 단이 아닌 db단에서 후보를 좁히고 페이징을 해야한다.
