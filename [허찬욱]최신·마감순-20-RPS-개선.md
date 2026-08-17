
| 항목 | 내용 |
| :--- | :--- |
| 작업일 | 2026-08-13 |
| 상태 | 확정 · 배포 완료 |
| 관련 | #187, [PR #189](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/189), 마이그레이션 V7 |
| 측정 | k6 20 RPS · 최신순 / 마감임박순 |

### 무엇이 문제였나

목록에서 최신순·마감임박순을 고르면 화면이 사실상 열리지 않았다. 목표 부하를 걸었을 때 실제로 처리되는 요청은 목표의 10분의 1 수준이었고, 나머지는 대기하다 버려졌다.

문서 1에서 DB 페이지네이션으로 바꾼 직후였기 때문에, **"DB로 내렸는데도 왜 느린가"**를 설명해야 했다.

### 병목을 어떻게 특정했나

**1단계 — 애플리케이션이 아니라 DB 대기임을 먼저 확인**

| 도구 | 관측 결과 |
| :--- | :--- |
| k6 | 목표 20 RPS → 실제 **1.9 RPS**, p99 **27,993.1ms**, dropped 224, Active VU 323 |
| Actuator (Hikari) | Active **5/5** (사용률 100%), **Pending 96**, Acquire **23,502ms** |
| Actuator (Tomcat) | Busy **100** |
| Actuator (JVM) | App CPU **0.3%**, Heap 20.1%, GC Pause 12ms |

**CPU 0.3%인데 Tomcat 스레드 100개가 전부 바쁘다.** 즉 연산이 아니라 대기다. Acquire 23.5초는 커넥션을 얻는 데만 23초를 썼다는 뜻이므로, 병목은 커넥션을 오래 쥐고 있는 쿼리 쪽으로 좁혀졌다.

**2단계 — 일반 `EXPLAIN`은 정상이라고 말했다**

문제 쿼리의 실행계획을 봤다.

```sql
SET @as_of = CURRENT_TIMESTAMP(6);

EXPLAIN
SELECT a.id FROM auction a
WHERE a.started_at <= @as_of
  AND (a.completed_at IS NULL OR a.completed_at > @as_of)
  AND a.ended_at > @as_of
  AND a.auction_type = 'UP'
ORDER BY a.created_at DESC, a.id DESC
LIMIT 16 OFFSET 0;
```

```text
key      = idx_auction_created_at_id
key_len  = 16
rows     = 32
Extra    = Using where; Backward index scan
```

**의도한 인덱스가 선택돼 있고 예상 행 수는 32행이다.** 여기서 멈췄다면 "인덱스는 잘 타고 있으니 다른 원인"이라고 결론 냈을 것이다.

**3단계 — `EXPLAIN ANALYZE`로 실제 읽은 행 수 확인**

추정치가 아니라 실측이 필요하다고 판단해 `ANALYZE`로 다시 돌렸다.

```text
-> Limit: 16 row(s)  (cost=0.438 rows=1.07) (actual time=351..351 rows=16 loops=1)
    -> Filter: ((a.auction_type = 'UP') and (a.started_at <= @as_of)
               and ((a.completed_at is null) or (a.completed_at > @as_of))
               and (a.ended_at > @as_of))
        -> Index scan on a using idx_auction_created_at_id (reverse)
           (cost=0.438 rows=32) (actual time=0.0253..296 rows=700032 loops=1)
```

추정 `rows=32`, **실제 `rows=700032`.** 2만 배 차이다.

### 왜 그랬나

**`idx_auction_created_at_id`는 정렬에만 기여하고 필터에는 전혀 기여하지 못했다.**

인덱스를 `created_at` 역순으로 훑으면서 `auction_type`·상태·시간 조건을 **행마다 하나씩** 검사해 조건에 맞는 16건을 찾을 때까지 진행한다. 필터 선택도가 낮으면 이 스캔은 사실상 풀스캔이 된다. 그 행 전부를 읽는 동안 DB 커넥션이 붙잡혀 있고, 그게 Hikari pending 96과 acquire 23초로 증폭된 것이다.

> "인덱스가 있고 실행계획에도 잡힌다"가 "인덱스가 일하고 있다"를 뜻하지 않는다.

### 해결 방향 — 왜 인덱스 하나로 안 되는가

필터 컬럼을 앞에 둔 인덱스가 아예 없었던 것은 아니다. 직전 작업(V6)에서 만든 `idx_auction_snapshot_price`가 `(auction_type, completed_at, start_price DESC, id DESC, ...)` 순서를 갖고 있었고, `EXPLAIN`의 `possible_keys`에도 잡혔다.

문제는 **그 인덱스의 정렬 컬럼이 `start_price`**라는 점이다. 최신순은 `created_at` 정렬이 필요하므로 이 인덱스를 쓰면 정렬을 별도로 해야 한다. 반대로 `idx_auction_created_at_id`를 쓰면 정렬은 되지만 필터가 안 된다.

> **필터를 앞쪽 동등 조건으로 두면서 동시에 `created_at` 정렬까지 만족하는 인덱스**가 없었다는 것이 정확한 상태다. 그래서 기존 인덱스 사이에서 힌트만 바꾸는 것으로는 해결되지 않았다.

여기에 제약이 하나 더 있었다. 상태 조건이 `completed_at IS NULL OR completed_at > asOf`라는 **OR**이라는 점이다.

```text
A: completed_at IS NULL       → 동등 조건으로 고정할 수 있음
B: completed_at > asOf        → 범위 조건이라 뒤 컬럼의 정렬이 깨짐
```

하나의 실행계획으로는 두 집합에 각각 맞는 접근 경로를 쓸 수 없다. 그래서 **상호 배타적인 두 branch로 나눈 뒤 각각에 맞는 인덱스를 태우고, 결과를 병합**하는 구조를 택했다.

### 무엇을 바꿨나

**정렬 전용 covering index 추가 (V7)**

```sql
CREATE INDEX idx_auction_snapshot_latest
    ON auction (
        auction_type,      -- 동등 조건으로 범위를 먼저 제한
        completed_at,      -- 상태를 동등 조건으로 고정
        created_at DESC,   -- API 정렬과 동일
        id DESC,           -- 동일 시각 tie-break
        started_at,        -- 시간 필터를 인덱스 안에서 확인
        ended_at
    );
```

마감임박순용 `idx_auction_snapshot_deadline`도 같은 원리로 함께 추가했다.

**그 전에 — 선두 컬럼 자체를 먼저 좁혔다 (V6, [PR #186](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/186))**

이 인덱스들은 전부 `auction_type`을 선두 컬럼으로 갖는다. 그런데 이 컬럼의 원래 정의는 이랬다.

```sql
auction_type VARCHAR(31) NOT NULL   -- 기본 문자셋 utf8mb4
```

**왜 하필 31자인가** — 이 값을 직접 정한 적이 없다. `Auction` 엔티티에 JOINED 상속을 적용하면서 **JPA discriminator 컬럼의 기본 길이(31)가 그대로 스키마에 반영된** 것이다. 실제 값은 `UP`, `DOWN` 둘뿐이다.

**증상 — 복합 인덱스 `key_len`이 135바이트까지 늘어났다.**

인덱스가 커지면 페이지 하나에 들어가는 엔트리 수가 줄고, 선두 컬럼이므로 **이 컬럼을 쓰는 모든 인덱스에 동시에 영향을 준다.** 그래서 인덱스를 더 만들기 전에 컬럼부터 좁혔다.

```sql
ALTER TABLE auction
    MODIFY COLUMN auction_type VARCHAR(4)
        CHARACTER SET ascii
        COLLATE ascii_bin
        NOT NULL;
```

| 항목 | before | after |
| :--- | :--- | :--- |
| 선언 | `VARCHAR(31)` utf8mb4 (JPA discriminator 기본값) | `VARCHAR(4)` ascii |
| **복합 인덱스 `key_len` (실측)** | **135바이트** | **15바이트** |
| 비교 방식 | `utf8mb4_0900_ai_ci` — 대소문자·악센트 규칙을 적용하는 복합 collation | `ascii_bin` — 단순 바이트 비교 |

`key_len` 15는 [문서 4](#4-추천순-19만-건-집계-병목--캐시가-아니라-반정규화로)의 `idx_auction_recommended` 실행계획에서도 그대로 확인된다(`auction_type` + `completed_at` 두 컬럼이 탐색 키).

> **인덱스를 "추가"하는 것과, 인덱스가 올라탈 컬럼 자체를 손보는 것은 다른 작업이다.** 컬럼 순서는 신경 쓰면서 타입·문자셋은 프레임워크 기본값을 그대로 두기 쉬운데, **선두 컬럼에서는 그 기본값이 모든 인덱스 크기에 곱해져 들어간다.**

**한계** — 이 변경만 따로 A/B 부하테스트를 하지는 않았다. V6에서 인덱스 추가와 함께 적용됐으므로 두 효과가 분리돼 있지 않다. 위의 `135 → 15`는 실행계획에서 읽은 `key_len` 실측값이지, 응답 시간 개선폭이 아니다.

**상태 OR를 상호 배타적 branch로 분리**

실제 구현은 **QueryDSL로 두 분기를 각각 조회한 뒤 애플리케이션에서 병합**한다. QueryDSL JPA가 `UNION ALL`을 지원하지 않기 때문이다. 아래는 실행계획을 확인할 때 쓴 `UNION ALL` 형태다.

```sql
SELECT candidate.id
FROM ((SELECT a.id, a.created_at
       FROM auction a
       WHERE a.auction_type = 'DOWN'
         AND a.completed_at IS NULL
         AND a.started_at <= @as_of
         AND a.ended_at > @as_of
       ORDER BY a.created_at DESC, a.id DESC
       LIMIT 16)
      UNION ALL
      (SELECT a.id, a.created_at
       FROM auction a
       WHERE a.auction_type = 'UP'
         AND a.completed_at > @as_of
         AND a.started_at <= @as_of
         AND a.ended_at > @as_of
       ORDER BY a.created_at DESC, a.id DESC
       LIMIT 16)) candidate
ORDER BY candidate.created_at DESC, candidate.id DESC
LIMIT 16;
```

> **이 쿼리를 그대로 읽을 때 주의** — 작업 노트에 남아 있는 검증용 쿼리라 두 분기가 `auction_type`까지 다르게(`DOWN` / `UP`) 적혀 있다. 실제 프로덕션 경로는 **경매 유형을 고정한 상태에서 상태 조건만 두 분기로 나눈다.** 유형까지 섞는 ALL 조회는 이번 범위가 아니었다(아래 "남은 것" 참고).

**DB 정렬과 애플리케이션 병합 정렬이 같은 키·같은 방향을 쓰도록 정렬 명세를 하나로 묶어** 두 경로가 어긋나지 않게 했다.

**깊은 페이지는 keyset 커서로**

offset이 깊어질수록 읽는 행이 선형으로 늘어나므로, 다음 페이지는 커서로 읽도록 했다.

```sql
WHERE a.created_at < @cursor_created_at
   OR (a.created_at = @cursor_created_at AND a.id < @cursor_id)
```

이 방식의 타당성은 별도로 확인했다. `auction_type = 'UP'` + 커서 조건만 건 쿼리를 `EXPLAIN ANALYZE`로 돌리니 **index range scan으로 34행을 읽어 17행을 반환하고 0.171ms**에 끝났다.

> 이 측정은 **커서 접근 자체가 range scan으로 끝나는지**를 본 것이다. 상태 필터가 빠져 있고 기존 `idx_auction_created_at_id`를 사용했으므로, 위 covering index를 적용한 최종 구현의 실행계획과는 다르다.

### 검증 — 같은 조건에서 재측정

| 지표 | before | after | 변화 |
| :--- | ---: | ---: | ---: |
| 실제 처리량 (목표 20 RPS) | 1.9 RPS | **20.0 RPS** | 목표 달성 |
| p50 | 22,585.5ms | 24.4ms | -99.9% |
| p95 | 27,735.1ms | 26.7ms | -99.9% |
| p99 | 27,993.1ms | **28.8ms** | -99.9% |
| Dropped | 224 | **0** | — |
| Active VU | 323 | 0 | — |
| Hikari Active Avg / Max | 5.0 / 5.0 | 0.6 / 2.0 | 사용률 100% → 40% |
| Hikari Pending Max | 96 | **0** | — |
| Hikari Acquire | 23,502ms | **0.0ms** | — |
| Tomcat Busy | 100 | 1 | — |
| HTTP 오류율 | 0.0% | 0.0% | 동일 |

### 무엇이 나빠졌나 (트레이드오프)

- **인덱스 2개 추가.** 쓰기 시 인덱스 유지 비용과 저장 공간이 늘어난다. 경매는 읽기가 압도적으로 많아 감수 가능하다고 판단했다.
- **GC Pause가 12ms → 146ms로 늘었다.** 처리량이 10배 늘어 단위 시간당 할당량이 증가한 결과로 **추정**하지만, 이 인과는 별도로 측정하지 않았다. 확인된 사실은 p99가 28.8ms이고 dropped가 0이라 응답에 드러난 영향은 없었다는 것까지다.
- **애플리케이션 병합 로직이 생겼다.** DB가 한 번에 정렬해주지 않으므로, 두 분기의 정렬 키가 어긋나면 순서가 깨진다. 이 위험은 정렬 명세를 공통화하고 통합 테스트로 고정해 막았다.

### 남은 것

**경매 유형 전체(ALL) 조회는 이번에 해결하지 못했다.** 위 인덱스들이 전부 `auction_type`을 선두 컬럼으로 갖기 때문에, 타입을 고정하지 않는 ALL 조회는 이 인덱스를 쓸 수 없다. 이번에는 기존 OFFSET 조회를 그대로 뒀다.

→ [PR #209](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/pull/209)에서 타입별 후보 쿼리로 분리해 해결했다.