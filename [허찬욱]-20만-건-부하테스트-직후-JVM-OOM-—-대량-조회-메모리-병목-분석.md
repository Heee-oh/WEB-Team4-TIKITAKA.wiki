## TL;DR

- **병목:** 16건을 응답하기 위해 활성 경매 전체를 조회하면서 JDBC 결과와 엔티티가 JVM 힙을 점유했다.
- **확인한 원인:** 힙 덤프에서 요청 스레드가 참조하는 JDBC 결과 버퍼를 확인했고, 호출 경로를 `AuctionRepository.findAllForList()`까지 연결했다.
- **개선:** 필터링·정렬·페이지네이션을 DB로 이동하고 목록 전용 DTO Projection을 적용했다. 당시 개선 후 측정에서는 OOM이 관찰되지 않았다.
- **남은 병목:** 추천순은 20 RPS 부하에서 실제 처리량 6.35 req/s로, DB 집계·정렬 최적화가 별도로 필요했다.
- **추가 확인:** 2026-10-28 개선 전 코드를 OOM 진단·종료 옵션 없이 재현했을 때도 OOM과 응답 불가가 발생했다. 관찰 기간 동안 JVM 종료·자동 재시작·컨테이너 OOM Kill은 발생하지 않았다.
- **응답 불가의 원인:** 2026-10-29 시점별 스레드 덤프로, OOM이 Tomcat의 `Poller`·`Acceptor` 스레드에서도 발생해 두 스레드가 종료된 것을 확인했다. 힙 사용량이 줄어든 뒤에도 두 스레드는 다시 생기지 않았고, 앱을 재시작해야 응답이 돌아왔다.

> **2026-10-28 정정**
>
> 기존 글은 OOM 발생, 서비스 응답 실패, JVM 종료를 명확히 구분하지 않았다. 특히 `-XX:+ExitOnOutOfMemoryError`가 포함된 진단 실행의 종료 로그를 설명하면서, 옵션 없는 실행에서도 OOM이 곧 JVM 종료를 뜻하는 것처럼 서술했다.
>
> 이번 재현에서는 OOM 이후에도 JVM이 살아 있었지만 요청에 응답하지 못했다. 당시 원본 시드·k6 스크립트·실행 설정을 확보하지 못했으므로, 당시 옵션 없는 실행의 종료 여부까지 확정할 수는 없다. 전체 조회로 인한 힙 고갈 분석과 DB 페이징 개선 내용은 유지하고, 종료 원인에 대한 단정을 정정한다.

---

| 항목 | 내용 |
| :--- | :--- |
| 작업일 | 2026-08-09 ~ 2026-08-10 |
| 추가 검증·정정 | 2026-10-28 |
| 상태 | 확정 · 배포 완료 |
| 관련 | #166, [PR #171](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/171), 커밋 `2fdb07e`, 마이그레이션 V3 |
| 측정 | k6 20 RPS · 1분 · `GET /api/v1/auctions?page=1&size=16` |
| 데이터 | 경매 20만 건 (상향 10만 · 하향 10만) |


### 무엇이 문제였나

경매 20만 건을 넣고 목록 API에 부하를 주는 과정에서 요청 실패와 `OutOfMemoryError: Java heap space`가 관찰됐다. 목록은 한 페이지에 16건만 응답했지만, 요청을 처리하기 위해 힙에 올리는 데이터는 훨씬 많았다.

여기서 구분해야 하는 것은 **힙 메모리 부족**, **서비스의 정상 응답 실패**, **JVM 프로세스 종료**다. 앞의 두 현상은 프로세스가 살아 있는 상태에서도 발생할 수 있다. 이 글에서는 당시 덤프 분석·개선 기록과 이후 옵션 없는 재현 결과를 나누어 설명한다.

### 병목을 어떻게 특정했나

**1단계 — 연결 실패와 힙 고갈의 증거**

기존 기록에는 다음 연결 실패가 남아 있다.

```text
dial tcp 127.0.0.1:8080: connect: connection refused
```

`connection refused`는 HTTP 오류 응답이 아니라 TCP 연결이 거절됐다는 뜻이다. 해당 시점의 리스닝 상태, 컨테이너 상태, 프로세스 종료 여부를 확인할 단서지만, 이 메시지만으로 JVM 종료나 OS의 OOM Kill을 확정할 수는 없다.

애플리케이션 측 힙 고갈을 보여 주는 로그는 다음과 같다.

```text
java.lang.OutOfMemoryError: Java heap space
```

별도로 기록된 `Terminating due to java.lang.OutOfMemoryError: Java heap space`는 아래의 OOM 종료 옵션을 함께 고려해 해석해야 한다. 이 로그를 옵션 없는 JVM의 기본 동작을 증명하는 근거로 사용하지 않는다.

**2단계 — 대시보드의 수집 실패를 해석할 때의 한계**

Grafana에는 Heap 증가가 전혀 보이지 않았다. `Spring UP = 0`과 시계열 단절만 있었고, JVM Heap 패널은 `18.9%`를 가리키고 있었다.

Prometheus는 **5초 주기 Pull** 방식이었다. 수집 대상이 응답하지 않으면 장애 순간의 힙 사용량을 확보하지 못할 수 있다. 따라서 패널에 남은 `18.9%`만으로 OOM 순간에도 힙에 여유가 있었다고 판단할 수 없다.

또한 Prometheus의 `up = 0`은 수집 실패를 뜻한다. 프로세스 종료뿐 아니라 응답 지연·타임아웃 등에서도 발생할 수 있으므로, JVM 생존 여부는 프로세스·컨테이너 상태로 따로 확인해야 한다. [Prometheus 공식 문서](https://prometheus.io/docs/concepts/jobs_instances/)도 `up`을 수집 성공 여부로 정의한다. 당시 지표만으로 GC, Actuator 응답 실패, JVM 종료의 세부 순서를 확정하지 않는다.

**3단계 — 힙 덤프 수집과 OOM 종료 설정**

힙 고갈 시점의 객체 점유를 확인하기 위해 진단 실행에 다음 옵션을 적용했다.

```text
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/heap-dumps
-XX:+ExitOnOutOfMemoryError
```

세 옵션의 역할은 서로 다르다.

| 옵션 | 역할 |
| :--- | :--- |
| `-XX:+HeapDumpOnOutOfMemoryError` | OOM 발생 시 힙 덤프 생성 |
| `-XX:HeapDumpPath=/heap-dumps` | 덤프 저장 경로 지정 |
| `-XX:+ExitOnOutOfMemoryError` | OOM 발생 시 JVM 종료 |

앞의 두 옵션은 덤프 수집 설정이고, 마지막 옵션은 **프로세스의 종료 동작을 바꾼다**. 따라서 이 진단 실행에서 OOM 이후 종료된 사실을 옵션 없는 실행의 동작으로 일반화할 수 없다. 옵션의 의미는 [Java 21 실행 옵션 문서](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html#advanced-serviceability-options-for-java)와 [Oracle의 ExitOnOutOfMemoryError 설명](https://www.oracle.com/java/technologies/javase/8u92-relnotes.html)을 참고했다.

당시 기록에 따르면 같은 부하를 다시 주었을 때 OOM이 재현됐고 약 635MiB의 덤프가 생성됐다.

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
<img alt="덤프1" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/91e55d91-35cf-450c-b898-40e77764876a.png" />
<img  alt="덤프2" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/a74a53b9-ac9b-4fd6-a505-1d9002d7a39d.png" />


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
<img  alt="덤프3" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/7429fc16-8c94-466a-8af1-7cee70c3263c.png" />
<img  alt="덤프4" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/59c6177e-2b58-4520-8822-c7d3ff133003.png" />

> — 단일 스레드 하위 객체 사슬 상세

> elementData : ArrayList가 내부적으로 데이터를 저장하기 위해 사용하는 Object[] 배열이다. 현재 원소 수보다 여유 있는 capacity를 확보해 두며, 공간이 부족해지면 더 큰 배열로 확장된다.
`http-nio-8080-exec-1` 스레드 하나에서 확인된 수치다.

| 항목 | 값 |
| :--- | ---: |
| ArrayList Retained Heap | 80,542,120 bytes |
| `TextBufferRow` 개수 | 121,721개 |
| `byte[]` 개수 / 크기 | 121,839개 / 64,329,744 bytes |
| 전체 Heap 점유율 | 14.03% |

**조회 도중 요청 하나의 JDBC 결과 버퍼에 이미 약 12만 행이 쌓여 있었다.** 이 수치를 전체 조회 대상 행 수와 동일시하지는 않는다. 결과를 읽던 도중 OOM이 발생했기 때문이다.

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
<img width="597" height="38" alt="덤프5" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/7cdc96f0-16b6-4cbc-b42e-88369b75c15d.png" />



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

"조회 도중 요청 하나에 이미 약 12만 행이 쌓였다"는 사실을 확인했으므로, 방향은 **읽는 행 수 자체를 줄이는 것**으로 정해졌다. 코드 리뷰 때 이미 나왔던 방향이기도 하다. 당시 세운 계획은 다음과 같다.

- 필터링과 정렬을 DB에서 수행
- `LIMIT`/`OFFSET` 또는 커서 기반 페이지네이션 적용
- 전체 건수는 별도 `COUNT` 쿼리로 분리 조회
- 현재 페이지에 필요한 경매 ID에 대해서만 이미지·입찰 요약 조회
- 동일한 20만 건 · 20 RPS 조건으로 개선 전후 비교


### 무엇을 바꿨나

`AuctionListQueryRepository`를 목록 조회용 포트로 정의하고 QueryDSL 구현체로 교체했다.

- 필터·정렬·페이징을 DB에서 수행하고, 페이지 대상 ID를 먼저 확정
- 엔티티 전체가 아니라 목록 응답에 필요한 컬럼만 projection (`AuctionListDetails`, `AuctionListMetrics`)
- 대표 이미지는 경매별 최소 `image.id`의 `objectKey`만 조회
- 요청 페이지 **크기**(`size`)를 최대 100건으로 제한 (`MAX_PAGE_SIZE`) — 요청 하나가 한 번에 퍼갈 수 있는 양의 상한.
- 제목 검색의 `%`, `_`, `!` 이스케이프 처리
- V3 마이그레이션으로 `auction(ended_at, id)`, `auction(created_at, id)`, `bid(auction_id, created_at, price)` 인덱스 추가

### 검증 — 당시 개선 후 측정 기록

당시 기록에 따르면 개선 후 같은 20만 건 데이터와 20 RPS 부하로 재측정했고, 추천순은 40 RPS에서도 추가 측정했다. 아래 수치는 당시 기록을 유지한 것이며, 2026-10-28 재현에서 다시 측정한 수치가 아니다.

| 정렬 | 완료 요청 | 실제 처리량 | 평균 | p99 | Dropped | 서버 종료 |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| latest / 20 RPS | 1,201 | 20.01 req/s | 23.59ms | 25.91ms | 0 | **없음** |
| recommended / 20 RPS | 478 | 6.35 req/s | 12.70s | 16.49s | 722 | **없음** |
| recommended / 40 RPS | 585 | 6.50 req/s | 23.71s | 31.01s | 1,811 | **없음** |

당시 기록상 세 케이스 모두 서버가 종료되지 않았고, 로그에서 `OutOfMemoryError`·HikariCP connection timeout·애플리케이션 예외가 확인되지 않았다. 이 측정은 개선 후 OOM이 관찰되지 않았다는 근거이며, 개선 전 옵션 없는 JVM이 반드시 종료됐다는 근거는 아니다.

### 무엇이 나빠졌나 / 무엇을 해결하지 못했나

**`recommended` 정렬은 여전히 목표 처리량을 못 냈다.** 6.35 req/s에 머물렀고 dropped가 722건이었다.

이건 성격이 다른 문제다. OOM은 "전체 결과를 JVM에 올린다"는 **애플리케이션 구조** 문제였고, `recommended`는 약 20만 건을 입찰 테이블과 조인해 `GROUP BY`로 집계·정렬하는 **DB 연산량** 문제다. 병목이 JVM에서 MySQL로 이동한 것이라, 같은 PR에서 함께 해결하지 않고 별도 과제로 분리했다.

### 추가 검증 — OOM 진단·종료 옵션 없는 개선 전 코드 재현

2026-10-28에는 OOM 발생과 JVM 종료를 분리해 확인하기 위해 개선 전 코드를 다시 실행했다. 당시 원본 k6 스크립트와 시드는 남아 있지 않았다. 추천순을 사용했을 것으로 기억하고 있어, 개선 전 버전에서 기본값이 추천순인 목록 API를 사용했다.

**원본 환경의 완전한 복원이 아니라, 확인 가능한 데이터 규모·부하·힙 크기를 맞춘 별도 재현이다.**

| 항목 | 재현 조건 |
| :--- | :--- |
| 개선 전 소스 | [`93e23f4`](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/commit/93e23f469b73fd94d940b82750bda9bea2892a15) — 전체 조회 후 Java 정렬·페이징 |
| 스키마 | 해당 커밋의 V1·V2 마이그레이션, 별도 DB·볼륨 |
| 경매 데이터 | 합성 데이터 20만 건, UP 10만·DOWN 10만, 모두 활성 |
| 부가 데이터 | 테스트 회원 2명, 이미지 20만 건, 공개 입찰 10만 건 |
| 요청 | `GET /api/v1/auctions?page=1&size=16`, 정렬 생략 시 `RECOMMENDED` |
| 부하 | k6 constant-arrival-rate, 목표 20 RPS·60초 |
| VU·타임아웃 | 100 VUs, 요청 타임아웃 30초, graceful stop 30초 |
| 런타임 | Temurin 21.0.11+10, Linux ARM64, Serial GC |
| 힙 | `-Xmx614m` — 실제 최대 힙 643,825,664 bytes |
| 컨테이너 | CPU 2개, 메모리 1GiB, 메모리+swap 한도 3GiB |
| DB | MySQL 8.4.10 |
| 자동 재시작 | 비활성화, 종료 여부를 직접 관찰 |

실행 명령은 다음과 같다. 위의 세 OOM 옵션은 모두 제외했으며, `JAVA_TOOL_OPTIONS`, `JDK_JAVA_OPTIONS`, `_JAVA_OPTIONS`도 비웠다.

```bash
java -Xmx614m -jar /app/app.jar
```

#### 관찰 결과

| 항목 | 결과 |
| :--- | :--- |
| 부하 전 단일 요청 | HTTP 200, 약 4.205초, 16건 응답·전체 건수 20만 건 |
| 첫 OOM 로그 | 부하 시작 약 10.8초 후 `OutOfMemoryError: Java heap space` |
| 실행된 요청 | 205건 — HTTP 500 5건, 30초 타임아웃 200건, 성공 0건 |
| 시작되지 못한 반복 | `dropped_iterations = 996`, VU 한도 도달 |
| JVM 생존 | 부하 중부터 관찰 종료까지 동일 PID 유지 |
| 컨테이너 상태 | `Running=true`, `OOMKilled=false`, 자동 재시작 0회 |
| 부하 후 헬스 요청 | k6 종료 후 0·15·30·60초 시점 모두 3초 타임아웃 |
| 부하 후 목록 요청 | 헬스 관찰 종료 후 다시 요청했으나 15초 타임아웃 |
| 종료 로그 | `Terminating due to` 없음 |

**이번 실행에서는 OOM이 발생했지만 JVM은 자동 종료되지 않았고, 관찰 기간 동안 서비스가 정상 응답을 회복하지 못했다.** 프로세스 생존과 서비스 가용성은 별개였다.

205건은 실제 실행된 요청 수다. 시작되지 못한 996회 반복은 서버가 오류를 반환한 요청으로 세지 않는다. k6에 표시된 약 2.354 req/s는 graceful stop까지 포함한 요청 완료율이며, 성공 처리량은 0이었다.

관찰 후 테스트 컨테이너를 명시적으로 정지했다. 정리 과정에서 앱의 Exit 137이 기록됐지만, Docker 이벤트에서 정지 요청의 SIGTERM 이후 SIGKILL을 확인했다. 이는 **부하 중 발생한 OOM Kill이 아니며**, 정지 직전까지는 `Running=true`, `OOMKilled=false`였다.

#### 이 재현으로 확인한 것과 확인하지 못한 것

- 개선 전 전체 조회 경로에서, 세 OOM 옵션 없이도 힙 고갈과 응답 실패가 재현됐다.
- 이번 실행에서는 JVM 종료·자동 재시작·컨테이너 OOM Kill이 관찰되지 않았다. 따라서 OOM이 발생하면 JVM이 반드시 종료된다고 설명할 수 없다.
- 당시 원본 데이터의 활성 비율·행 크기·입찰 분포, k6의 VU·타임아웃, GC와 컨테이너 설정을 완전히 복원하지 못했다. CPU·메모리·swap은 이후 구성 커밋 `d1d79d4`를 참고했고, Prometheus/Grafana는 이번에 실행하지 않았다.
- 과거 소스를 다시 빌드했으며, 당시 실행 바이너리를 복구한 것은 아니다. 원래 실행의 종료 여부를 이번 결과로 확정하거나, 두 실험의 지연·처리량을 직접 비교하지 않는다.
- 관찰 기간을 넘어선 자연 복구 가능성이나, 종료 옵션 하나만 바꿨을 때의 차이는 이번 실험에서 별도로 측정하지 않았다.

### 추가 검증 2 — 프로세스는 살아 있는데 왜 응답하지 못했나

2026-10-29, 위와 같은 개선 전 코드·데이터·부하로 다시 재현하면서 시점마다 `jcmd Thread.print -l`, `jcmd GC.heap_info`, 헬스 요청(3초 제한)을 함께 남겼다. JVM 옵션은 `ExitOnOutOfMemoryError=false`, `HeapDumpOnOutOfMemoryError=false`, 최대 힙 643,825,664 bytes(약 614MiB)다. GC는 지정하지 않아 JVM이 Serial GC를 골랐다. 관찰 중 앱 재시작·강제 GC·힙 덤프는 하지 않았다.

| 시점 | Acceptor | Poller | 힙 사용량 | 헬스 |
| :--- | :---: | :---: | ---: | :--- |
| 부하 전 | 있음 | 있음 | 61.46MiB | 200 |
| 첫 OOM 직후 | 있음 | 있음 | 580.56MiB | 200 |
| 부하 종료 직후 | 있음 | **없음** | 593.56MiB | 시간 초과 |
| 종료 60초 후 | **없음** | **없음** | 424.87MiB | 시간 초과 |
| 종료 300초 후 | **없음** | **없음** | 195.12MiB | 시간 초과 |

앱 로그에는 요청 처리 스레드의 OOM 뒤에 두 I/O 스레드의 처리되지 않은 OOM이 남았다.

```text
Exception in thread "http-nio-8080-Poller" java.lang.OutOfMemoryError: Java heap space
Exception in thread "http-nio-8080-Acceptor" java.lang.OutOfMemoryError: Java heap space
```

#### 해석

- **첫 OOM만으로는 멈추지 않았다.** 첫 OOM은 요청 처리 스레드에서 났고, 그 직후 헬스는 200이었다. 응답이 끊긴 것은 `Poller`가 OOM으로 종료된 뒤다.
- **연결을 받아 넘길 스레드가 없었다.** `Acceptor`는 새 연결을 받아들이고, `Poller`는 받은 연결의 이벤트를 작업 스레드에 넘긴다. 둘이 사라지자 리슨 소켓은 열려 있어도 연결이 처리되지 않았다. 그래서 헬스 요청이 연결 거부가 아니라 시간 초과로 끝났다.
- **메모리가 줄어도 회복되지 않았다.** 300초 뒤 힙 사용량은 최대 힙의 약 1/3까지 줄었지만 헬스는 계속 실패했다. 힙 수치는 강제 GC 이후의 live set이 아니므로 모든 참조가 정리됐다고 주장하지는 않는다. 다만 메모리 회수는 종료된 스레드를 다시 시작시키지 않는다.
- **Tomcat이 이 오류를 삼키지 않는 이유.** 사용한 Tomcat 버전의 소스에서 `Acceptor.run()`과 `Poller.run()`의 예외 처리는 `ExceptionUtils.handleThrowable()`을 호출하고, 이 메서드는 `OutOfMemoryError`를 포함한 `VirtualMachineError`를 다시 던진다. 종료된 두 스레드를 다시 만드는 경로는 확인되지 않았고, 300초 동안 재생성되지 않았다.
- **재시작하면 돌아왔다.** 10/28 재현에서 앱만 재시작하자 두 스레드가 다시 생성되고 헬스·목록 단일 요청이 정상화됐다. 같은 20 RPS를 다시 견뎠다는 뜻은 아니다.
- **GC를 바꿔도 같았다.** 같은 조건에 G1만 지정한 실행에서도 `Poller`·`Acceptor`가 OOM으로 종료되고 300초 뒤까지 응답하지 못했다. 두 실행 모두 1회씩이라 GC 성능 비교로 해석하지 않는다.

#### 확인하지 못한 것

- 두 I/O 스레드 안에서 정확히 어떤 할당이 실패했는지는 OOM 로그에 상세 스택이 없어 확정하지 않았다.
- 300초 시점에도 일부 요청 스레드(10/28 7개, 10/29 8개)가 롤백·연결 정리 중 JDBC 소켓 읽기에서 대기했다. JDBC URL과 드라이버 기본값은 `socketTimeout=0`(읽기 제한 없음)이었다. 대기의 내부 원인은 확인하지 않았고, DB를 쓰지 않는 헬스 요청의 실패는 이것으로 설명하지 않는다.

#### 운영에서의 의미

OOM 이후 프로세스가 살아 있어도 연결을 처리하는 스레드가 이미 죽었을 수 있다. 이런 상태는 헬스 체크로 걸러 재시작하거나, `ExitOnOutOfMemoryError`로 빨리 종료시키고 외부에서 재시작하는 편이 낫다. 종료 옵션은 메모리 병목을 해결하지 않으며, 근본 개선은 요청별 적재량을 줄인 위의 DB 페이지네이션이다. 종료 옵션 하나만 바꾼 대조 실험은 아직 하지 않았다.

### 회고

목록 API의 메모리 사용량은 응답으로 내보내는 16건만 보고 판단할 수 없었다. 그 16건을 만들기 위해 몇 행을 읽고, 어떤 객체를 만들고, 동시 요청이 무엇을 붙들고 있는지 확인해야 했다. 덤프의 객체 점유와 호출 스택을 연결한 뒤 DB에서 후보를 좁히고 페이징하도록 바꿨다.

장애 기록에서는 관측한 현상과 해석도 구분해야 한다. `OutOfMemoryError`는 힙 고갈의 근거이고, `up = 0`은 수집 실패의 근거이며, 프로세스 종료와 OS의 OOM Kill은 별도 상태·이벤트로 확인해야 한다. 진단 과정에서 종료 옵션을 추가했다면 그 설정도 결과에 함께 남겨야 한다.

기존 글은 이 구분이 부족했다. 이번 추가 검증으로 확인한 범위를 반영해 서술을 정정했고, 당시 환경을 복원하지 못한 부분은 확인 불가로 남긴다.

프로세스 생존과 서비스 가용성 사이를 이은 것은 시점별 스레드 덤프였다. 힙만 보면 “메모리가 줄었는데 왜 안 되지?”에서 멈췄을 것이다. 같은 시각의 스레드 목록과 로그를 함께 남겨야 원인이 보였다.
