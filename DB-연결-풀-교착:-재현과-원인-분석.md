

> **한 줄 요약.** 기존 `db` 모드 입찰 API가 부하에서 멈추는 문제를 재현했다. 입찰 스레드 5개가 풀의 연결 5개를 모두 쥔 채, 롤백 후 리스너의 `REQUIRES_NEW`로 두 번째 연결을 기다려 풀 전체가 멈추는 것을 지표, 스레드 덤프, 코드 순서로 확인했다. 재동기화를 연결 반납 뒤로 옮기고 상태 스냅샷을 이벤트에 담도록 고쳤다.

> **관련 페이지**
>
> - [DB 연결 풀 교착: 기존 db 모드 입찰 경로](DB-연결-풀-교착:-기존-db-모드-입찰-경로): 후보 비교, 운영 스펙 측정까지 담은 상세 기록
> - [MySQL 1213 Deadlock: 시드 NULL과 gap 락](MySQL-1213-Deadlock-시드-NULL과-gap-락): 수정 후 `spread`에 남은 500의 원인 분석

## 메타 정보

| 항목 | 내용 |
|---|---|
| 측정 일자 | 2026-11-05 (수정 후 `spread 200`도 같은 날) |
| 측정 대상 | 수정 전 `46fae43`, 수정 후 `dev` |
| 공통 환경 | 로컬 Mac 한 대. k6는 호스트에서 실행, MySQL 8.4.10과 Redis 7.4 두 개는 제한 없는 Docker 컨테이너 |
| 앱 실행 (2~3절 원인 분석) | Mac 호스트에서 직접 실행(힙 512MB, CPU 제한 없음). `jstack`으로 덤프를 뜨기 위해서다 |
| 앱 실행 (6.2절 수정 전후 비교) | 운영 스펙 컨테이너(`--cpus=2 --memory=1g --memory-swap=3g`, 힙 `MaxRAMPercentage=60`). 운영과 같은 CPU와 메모리 제한에서 보기 위해서다 |
| 앱 설정 | Hikari 풀 5, Tomcat 스레드 100 |
| 부하 | k6 `constant-arrival-rate`, `db` 모드, `hot`(경매 1개), `spread`(경매 100개), 60초, 회원 300명, 입찰 타임아웃 15초 |
| 데이터 조건 | 2~3절 원인 분석은 `current_price`가 `NULL`인 시드, 6.2절 수정 전후 비교는 시작가 시드 |
| 측정 횟수 | 원인 분석: `RATE=50` 3회(1회는 중단), `RATE=200` 1회, 스크립트 점검 실행 각 1회. 수정 전후 비교: 조건당 1회, 수정 후 `spread 200`만 3회 |
| 원자료 | 로컬 보관 (저장소에 올리지 않음) |

### 표기 규칙

| 표기 | 뜻 |
|---|---|
| **[확인]** | 이 페이지의 측정값이나 코드로 확인했다 |
| **[추론]** | 확인한 사실로 이끌어 냈지만 직접 관찰하지는 못했다 |
| **[시험하지 않음]** | 판단은 했지만 실행해 보지 않았다 |
| **[수정 작업 기록]** | 수정 작업 때 남긴 측정이나 보고다. 이 페이지의 측정에서 다시 재지 않았다 |

---

## 1. 배경

경매 서비스 `bidwin`의 기존 `db` 모드는 DB 트랜잭션에서 입찰을 판정한다. 공개 입찰은 Redis 가격 캐시로 낮은 입찰을 먼저 거르고, DB를 갱신한 뒤 커밋한다.

부하를 걸자 입찰 API가 응답하지 않았다. 느려진 것인지 멈춘 것인지부터 구분해야 했고, 다음 순서로 좁혀 갔다.

1. **문제 인식:** 응답, 풀 지표, CPU, DB 세션, 스레드 상태로 과부하와 DB 락 경합을 배제한다.
2. **원인 분석:** 스레드 덤프와 Spring 코드로 누가 무엇을 기다리는지 밝힌다.
3. **해결 판단:** 후보를 교착 조건으로 평가해 방향을 정한다.

---

## 2. 문제 인식: 느린 것인가, 멈춘 것인가

### 2.1 증상

| 실행 | RATE | 입찰 성공(201) | 응답 없음 | 저장된 입찰 | `hikari_pending` 최대 | 상태 |
|---|---|---|---|---|---|---|
| `r50_n1` | 50 | **0** | 2,390 | 10 | 101 | **멈춤** |
| `r50_n2` | 50 | 1,127 | 0 | 1,128 | 1 | 정상, 중간에 중단 |
| `r50_n3` | 50 | 3,001 | 0 | 3,001 | 1 | 정상 |
| `r200_n1` | 200 | **0** | 9,558 | 13 | 101 | **멈춤** |
| 스크립트 점검 | 50 | 2,999 | 0 | 2,999 | 1 | 정상 |
| 스크립트 점검 | 200 | **0** | 9,561 | - | 101 | **멈춤** |

**[확인]** `r50_n2`와 `RATE=50` 스크립트 점검에는 가격 경쟁에서 진 422가 1건씩 있다.

회차별 입찰 응답 수:

```text
r50_n1   {'res_neterr': 2390}
r50_n2   {'res_422': 1, 'res_201': 1127}
r50_n3   {'res_201': 3001}
r200_n1  {'res_neterr': 9558}
```

`summary.json`을 읽을 때 함정이 있었다. `http_req_failed`가 88.8%로 나오지만 분모에 `setup()`의 로그인 300건이 섞여 있다. 입찰만 보면 응답을 못 받은 비율이 100%다. `http_req_duration`의 약 15초도 서버 처리 시간이 아니라 k6 타임아웃 값이다.

### 2.2 같은 조건인데 결과가 갈렸다

**같은 코드, 같은 `RATE=50`인데 어떤 회차는 전부 성공하고 어떤 회차는 전부 실패했다 [확인].** 수정 작업 때의 1회 측정에서는 호스트 `hot 50`이 100%였다 **[수정 작업 기록]**. 1회 측정으로는 이 간헐성이 보이지 않았던 것으로 본다 **[추론]**.

### 2.3 시간에 따른 지표

| 시점 | `r50_n3` (정상) | `r50_n1` (멈춤) | `r200_n1` (멈춤) |
|---|---|---|---|
| 약 0~4초 | `active` 5, `pending` 1이 잠깐 나온 뒤 0 | `active` 0~4 | `active` 5, `pending` 1이 잠깐 나온 뒤 0 |
| 약 4~6초 | `active` 0~1 | `pending` 56 → **101** | `pending` **101** |
| 그 뒤 | `active` 0~1 유지 | `pending` 101 유지 | `pending` 101, **+34.1초에 95** → +35.4초에 다시 101 |

정상 회차 `r50_n3` (`sec`은 부하 시작 후 경과 초):

```text
     sec  active  pending  tomcat
     0.3       0        0       6
     1.0       0        0       4
     1.6       5        1       6
     2.2       5        1       6
     2.8       0        0       6
     3.5       0        0       4
     4.1       0        0       4
     4.7       0        0       1
     5.3       1        0       1
     5.9       1        0       1
     6.5       1        0       1
     7.1       1        0       1
```

멈춘 회차 `r200_n1`, `pending`이 바뀐 시점만:

```text
     sec  active  pending  tomcat
     0.1       5        1       6
     1.4       0        0       4
     5.1       5      101     100
    34.1       5       95     100
    35.4       5      101     100
```

정상 회차도 `active=5, pending=1`을 찍었지만 곧 0으로 돌아왔다. **풀이 꽉 찬 것과 교착은 다르다.** 처음 약 4초는 `setup()`의 로그인 구간으로 보인다 **[추론]**.

### 2.4 다른 원인 배제

| 항목 | `r50_n3` (정상) | `r200_n1` (멈춤) | 의미 |
|---|---|---|---|
| `active` / `pending` / `tomcat_busy` | 최대 5 / 1 / 6 | 3번 모두 5 / 101 / 100 | 풀과 요청 스레드가 묶임 |
| 앱 CPU (코어 1개 = 100%) | 32.2 → 23.0 → 14.7 | **8.3 → 2.1 → 1.2** | 일하는 중이 아님 |
| DB 세션 5개의 `Command` | `Sleep` | `Sleep` | 실행 중인 쿼리 없음 |
| DB 세션 5개의 `Time` | 0 → 0 → 0 | **2 → 14 → 25** | 앱이 명령을 보내지 않음 |
| `TIMED_WAITING (parking)` | 10 | **110** | 제한 시간을 두고 기다리는 스레드 급증 |
| `BLOCKED` | 0 | 0 | `synchronized` 경합 아님 |
| `exec-1`의 `cpu=` | 1966 → 2132 → 2295ms | **1679.17ms 고정** | 약 24초 동안 실행되지 않음 |
| `exec` 100개의 `cpu=` 변화 없음 (1장↔3장) | 측정 안 함 | **100개** | 전부 실행되지 않음 |

멈춘 회차의 풀 상태와 앱 CPU:

```text
16:04:12 active,pending,tomcat_busy 5.0,101.0,100.0
16:04:24 active,pending,tomcat_busy 5.0,101.0,100.0
16:04:36 active,pending,tomcat_busy 5.0,101.0,100.0

시각      CPU%
16:04:11 8.3 
16:04:23 2.1 
16:04:34 1.2
```

정상 회차의 앱 CPU:

```text
15:52:55 32.2
15:53:07 23.0
15:53:19 14.7
```

DB 세션, 정상 회차의 세 번째 수집 (세 번 모두 `Time` 0):

```text
Id	User	Host	db	Command	Time	State	Info
192	root	172.19.0.1:62904	bidwin_load	Sleep	0		NULL
193	root	172.19.0.1:62906	bidwin_load	Sleep	0		NULL
194	root	172.19.0.1:62908	bidwin_load	Sleep	0		NULL
195	root	172.19.0.1:62914	bidwin_load	Sleep	0		NULL
196	root	172.19.0.1:62928	bidwin_load	Sleep	0		NULL
```

DB 세션, 멈춘 회차의 약 12초 간격 세 번:

```text
Id	User	Host	db	Command	Time	State	Info
376	root	172.19.0.1:64356	bidwin_load	Sleep	2		NULL
378	root	172.19.0.1:64362	bidwin_load	Sleep	2		NULL
379	root	172.19.0.1:64378	bidwin_load	Sleep	2		NULL
380	root	172.19.0.1:64388	bidwin_load	Sleep	2		NULL
381	root	172.19.0.1:64394	bidwin_load	Sleep	2		NULL

Id	User	Host	db	Command	Time	State	Info
376	root	172.19.0.1:64356	bidwin_load	Sleep	14		NULL
378	root	172.19.0.1:64362	bidwin_load	Sleep	14		NULL
379	root	172.19.0.1:64378	bidwin_load	Sleep	14		NULL
380	root	172.19.0.1:64388	bidwin_load	Sleep	14		NULL
381	root	172.19.0.1:64394	bidwin_load	Sleep	14		NULL

Id	User	Host	db	Command	Time	State	Info
376	root	172.19.0.1:64356	bidwin_load	Sleep	25		NULL
378	root	172.19.0.1:64362	bidwin_load	Sleep	25		NULL
379	root	172.19.0.1:64378	bidwin_load	Sleep	25		NULL
380	root	172.19.0.1:64388	bidwin_load	Sleep	25		NULL
381	root	172.19.0.1:64394	bidwin_load	Sleep	25		NULL
```

스레드 상태 분포, 정상 회차:

```text
  16 RUNNABLE
   5 TIMED_WAITING (on object monitor)
  10 TIMED_WAITING (parking)
   4 TIMED_WAITING (sleeping)
   1 WAITING (on object monitor)
  23 WAITING (parking)
```

스레드 상태 분포, 멈춘 회차:

```text
  19 RUNNABLE
   5 TIMED_WAITING (on object monitor)
 110 TIMED_WAITING (parking)
   4 TIMED_WAITING (sleeping)
   1 WAITING (on object monitor)
  14 WAITING (parking)
```

정상 회차 `exec-1`:

```text
http-nio-8080-exec-1  cpu=1966.67ms  elapsed=22.38s
http-nio-8080-exec-1  cpu=2132.28ms  elapsed=34.29s
http-nio-8080-exec-1  cpu=2295.21ms  elapsed=46.22s
```

멈춘 회차 `exec-1`:

```text
http-nio-8080-exec-1  cpu=1679.17ms  elapsed=7.35s
http-nio-8080-exec-1  cpu=1679.17ms  elapsed=19.23s
http-nio-8080-exec-1  cpu=1679.17ms  elapsed=31.10s
```

멈춘 회차 `exec` 스레드 전체(1장과 3장 비교):

```text
변화 없음: 100 변화 있음: 0
```

위 결과로 판정했다.

- **단순 과부하가 아니다.** 일부라도 처리되어야 하는데 성공이 0건이고, CPU가 1%대로 떨어졌다.
- **DB 락 경합이 아니다.** 락을 기다리면 세션이 `Query` 상태이고 `Info`에 SQL이 보여야 한다. 5개 모두 `Sleep`에 `Info`가 `NULL`이다.
- **교착이 가장 유력하다.** 풀은 전부 사용 중인데 DB에는 명령이 오지 않고, 요청 스레드 100개는 실행되지 않는다.

`Sleep`만 보고 멈췄다고 판단하면 안 된다. 정상 회차도 `Sleep`이다. 차이는 `Time`이 쌓이는지다.

> **1단계 결론.** `hot` 부하에서 입찰 성공이 0건이 되었고, `active=5`, `pending=101`이 고정된 채 CPU는 1%대, DB 세션은 25초째 명령이 없으며, 요청 스레드 100개의 CPU 시간이 늘지 않았다. 과부하나 DB 락 경합이 아니라 앱 안에서 멈춘 교착으로 판단한다.

---

## 3. 원인 분석: 누가 무엇을 기다리나

### 3.1 스택 읽기

스택은 아래에서 위로 읽으면 시간 순서가 된다. `getConnection`이 연달아 나오는 것은 커넥션을 여러 번 요청한 게 아니라, 한 번의 호출이 계층을 내려간 흔적이다.

| 순서 | 스택 속 단서 | 뜻 |
|---|---|---|
| 1 | `AuctionBidController.bid` → `BidService.place` | 입찰 트랜잭션 실행 |
| 2 | `processRollback` | `place`에서 예외가 나서 롤백 처리 |
| 3 | `triggerAfterCompletion` → `PlatformSynchronization.afterCompletion` → `revertOnRollback` | 롤백 처리 **도중** 리스너 실행 |
| 4 | `handleExistingTransaction` → `startTransaction` | 리스너가 새 트랜잭션 시작 |
| 5 | `HikariPool.getConnection` → `ConcurrentBag.borrow` | 새 트랜잭션용 커넥션을 **기다리는 중** |

`exec-1`의 핵심 프레임 (패키지 일부 생략):

```text
java.lang.Thread.State: TIMED_WAITING (parking)
at com.zaxxer.hikari.util.ConcurrentBag.borrow(ConcurrentBag.java:163)
at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:160)
at AbstractPlatformTransactionManager.startTransaction(AbstractPlatformTransactionManager.java:532)
at AbstractPlatformTransactionManager.handleExistingTransaction(AbstractPlatformTransactionManager.java:452)
at BidPriceCacheRevertListener$$SpringCGLIB$$0.revertOnRollback(<generated>)
at TransactionalApplicationListenerSynchronization$PlatformSynchronization.afterCompletion(TransactionalApplicationListenerSynchronization.java:121)
at AbstractPlatformTransactionManager.processRollback(AbstractPlatformTransactionManager.java:930)
at BidService$$SpringCGLIB$$0.place(<generated>)
at AuctionBidController.bid(AuctionBidController.java:54)
```

### 3.2 스레드 분류

| 무리 | 수 | 기다리는 위치 | 커넥션 보유 |
|---|---|---|---|
| `afterCompletion` 안 | **5** | 리스너의 두 번째 커넥션 | 첫 번째를 쥐고 있음 **[추론]** |
| 그 외 `exec` | 95 | 첫 트랜잭션 시작 | 없음 |
| `down-price-snapshot-scheduler` | 1 | 커넥션 획득 | 없음 |

- 덤프 3장 모두 5 / 95로 같았다 **[확인]**.
- `pending` 101은 `exec` 100개와 스케줄러 1개를 더한 값이다. 커넥션을 쥔 5개까지 또 기다리고 있어서 95가 아니라 101이다 **[확인]**.
- 두 무리는 `handleExistingTransaction` 유무로 갈린다. 5개 쪽에만 있다. 이미 진행 중인 트랜잭션이 있다는 뜻이다 **[확인]**.

```text
exec 전체: 100  커넥션 대기: 100  afterCompletion 안: 5  afterCommit 안: 0  그 외: 95

   1 down-price-snapshot-scheduler
 100 http-nio-8080-exec
```

### 3.3 첫 번째 커넥션은 반납됐나

리스너 코드에는 이렇게 적혀 있다.

```java
// AFTER_ROLLBACK 시점엔 원래 트랜잭션이 이미 끝나있어 참여할 트랜잭션이 없으므로
// REQUIRES_NEW로 새 트랜잭션을 열어야 한다
@TransactionalEventListener(phase = TransactionPhase.AFTER_ROLLBACK)
@Transactional(propagation = Propagation.REQUIRES_NEW, readOnly = true)
```

**트랜잭션이 끝난 것과 커넥션을 반납한 것은 같은 뜻이 아니다.** Spring 코드를 직접 읽어 순서를 확인했다 **[확인]**.

```text
processRollback
  ├ triggerAfterCompletion       ← 리스너가 여기서 실행됨
  └ finally: cleanupAfterCompletion
       └ doCleanupAfterCompletion → EntityManager closeAll()   ← 정리는 여기서
```

5개 스레드는 `triggerAfterCompletion` 안에서 멈춰 있으니 `finally`에 도달하지 못했다. 스레드 덤프는 Hikari 커넥션의 소유자를 직접 보여 주지 않지만, 이 순서와 `active=5`, 5개 무리의 수가 맞아떨어진다 **[추론]**. `closeAll()` 안쪽에서 커넥션이 풀로 돌아가는 줄까지 따라가지는 않았다.

실제 `JpaTransactionManager.doCleanupAfterCompletion`의 마지막 부분이다.

```java
// Remove the entity manager holder from the thread.
if (txObject.isNewEntityManagerHolder()) {
    logger.debug("Closing JPA EntityManager after transaction");
    txObject.getEntityManagerHolder().closeAll();
}
```

### 3.4 원인 문장

> **스레드 5개가 풀의 커넥션 5개를 모두 쥔 채 두 번째 커넥션을 기다린다. 커넥션을 반납할 수 있는 건 이 5개 자신뿐이라 아무도 진행할 수 없다.**

이런 상태를 **hold-and-wait**라고 한다.

```text
커넥션 5칸: T1 T2 T3 T4 T5 가 모두 점유
T1~T5 → 리스너 REQUIRES_NEW → 커넥션 1개 더 요구 → 빈 칸 없음
반납은 리스너가 끝난 뒤 finally에서 → 리스너가 안 끝남 → 반납 안 됨
나머지 exec 95개와 스케줄러 1개 → 첫 커넥션부터 대기
```

### 3.5 완전한 영구 교착은 아니다

대기에는 제한 시간이 있다(`TIMED_WAITING`). 앱 로그에 이런 메시지가 남았다 **[확인]**.

```text
HikariPool-1 - Connection is not available, request timed out after 30001ms (total=5, active=5, idle=0, waiting=100)
```

`r200_n1`에서 `pending`은 +34.1초에 95로 잠깐 떨어졌다가 +35.4초에 다시 101로 돌아갔다 **[확인]**. 멈춘 시점(약 5초)에서 약 30초 뒤다. 프로젝트 설정에 `connection-timeout`이 없어 기본값을 쓰는 것으로 본다.

즉 타임아웃으로 풀려도 요청이 계속 들어오니 **다시 같은 상태로 돌아간다**.

### 3.6 왜 어떤 회차만 멈추나

교착하려면 스레드 5개가 **모두 첫 커넥션을 쥔 상태에서 동시에** 두 번째를 요구해야 한다.

- 정상 회차는 입찰 중 `active`가 대부분 0~1이라, 5개가 겹치기 어렵다 **[확인]**.
- 한 번 겹치면 빠져나오지 못해, 결과가 전부 성공이나 전부 실패로 갈린다 **[추론]**.
- 멈춘 회차는 모두 입찰이 시작되자마자 멈췄다. JVM 웜업 전이라 초반 처리가 느려 겹치기 쉬웠을 수 있다 **[시험하지 않음]**.

### 3.7 저장은 됐는데 성공 응답이 0건인 이유

`r50_n1`은 입찰 10건이 저장됐는데 k6가 받은 성공은 0건이었다. 경로가 하나 더 있었다.

| 경로 | 이벤트 | 두 번째 커넥션 요구 |
|---|---|---|
| 실패 | `BidPriceCachePreempted` | `BidPriceCacheRevertListener` (`AFTER_ROLLBACK`) |
| 성공 | `AuctionStateChanged` | `AuctionSseStateChangeListener` → `getState` (`AFTER_COMMIT`) |

```java
// 겉보기엔 발행 한 줄이지만, 인자 안의 getState가 먼저 실행된다
eventBus.publish(AuctionSseMessages.state(stateService.getState(auctionId)));

@Transactional(readOnly = true, propagation = Propagation.REQUIRES_NEW)
public AuctionLiveState getState(long auctionId) {
```

`processCommit`도 `triggerAfterCommit`이 `finally`의 정리보다 먼저다 **[확인]**. 커밋이 끝나도 리스너가 커넥션을 기다리는 동안 응답이 나가지 못하고, 30초 대기 전에 k6가 15초에서 포기한다. 그래서 **저장은 성공했는데 k6는 실패로 본다** **[추론]**. 사용자에게 실패로 보인 입찰이 실제로는 저장될 수 있다는 뜻이라 단순 지연보다 심각하다.

근거 수준은 이 정도다.

- `auction_sse_publish_failed` 로그가 `r50_n1`에 4건, `r200_n1`에 5건 있다 **[확인]**. 이 경로에서도 커넥션을 못 받았다는 증거다.
- 4건으로 저장된 10건 전체를 설명하지는 못한다. 나머지는 확인하지 못했다.
- `r200_n1` 덤프 3장에는 `afterCommit` 대기가 0개였다 **[확인]**. 이 덤프로는 이 경로의 대기 스택을 보지 못했고, 로그와 코드로 판단했다. 수정 작업 때의 덤프에는 스택이 남아 있다 **[수정 작업 기록]**.

`auction_sse_publish_failed` 로그 건수:

```text
r50_n1: 4
r200_n1: 5
```

`AuctionBidSseListener.publishRevealedHistory`의 `getBidHistory`도 트랜잭션이 있지만 기본 전파 `REQUIRED`라 두 번째 커넥션을 요구하지 않는 것으로 판단했고, 호출 경로도 마감이다 **[시험하지 않음]**.

---

## 4. 해결 방향 판단

교착 조건은 **커넥션을 쥔 채로, 또 커넥션을 기다린다**이다. 후보를 이 조건으로 평가했다.

| 후보 | 조건을 없애나? | 판단 |
|---|---|---|
| 풀 늘리기 | 충분히 크면 없애지만 보통은 확률만 낮춤 | 스레드 100개, 스레드당 커넥션 2개면 101개 이상 필요 **[추론]**. 부하 스택의 `max-connections`도 100 |
| 트래픽 분산 | 없애지 못함 | 서버마다 풀이 따로라 동시 요청이 몰리면 재발 |
| 일정 시간 뒤 포기 | 없애지 못함 | 이미 30초 타임아웃이 있는데도 멈춤. 줄이면 빠르게 실패하지만 교착 구조는 남고 정상 요청도 실패할 수 있음. 안전장치로만 검토 |
| **두 번째 커넥션 대기 없애기** | **없앰** | 채택. 어떻게 할지가 다음 문제 |

풀 크기별 `hot 200` 수락률은 풀 5, 20에서 0%, 50에서 0.6%, 110에서 99.9%였다 **[수정 작업 기록]**.

### 4.1 실패 경로: 재동기화를 어디로 옮길까

`REQUIRES_NEW`만 지우면 끝나지 않는다. Redis 가격을 DB 현재가로 맞추는 기능은 여전히 필요하기 때문이다. 질문을 "지울까?"에서 **"언제 읽으면 쥔 채 기다리지 않을까?"** 로 바꿨다.

답은 리스너가 아니라 `finally` 뒤, 즉 트랜잭션이 끝나고 `place` 호출이 돌아온 다음이다.

```text
트랜잭션 없는 중간 클래스
  가격 검증
  tryWinRace (졌으면 커넥션 없이 바로 거절)
  try: BidService.place (@Transactional) → 끝나면 커넥션 반납
  catch: DB 현재가 읽기 → Redis 재동기화 (실패해도 삼킴) → 원래 예외 다시 던짐
```

- **컨트롤러가 아니라 중간 클래스:** 컨트롤러에 복구 규칙을 넣지 않으려고.
- **중간 클래스에 `@Transactional`을 두면 안 된다:** `place`가 바깥 트랜잭션에 참여해, 돌아와도 커넥션이 반납되지 않는다.
- **`tryWinRace`를 밖으로:** Redis 경쟁에 진 요청은 커넥션이 필요 없다.
- **커스텀 예외는 쓰지 않음:** `tryWinRace`를 밖으로 옮기면 `catch`에 온 것 자체가 경쟁을 통과했다는 뜻이라 구분이 필요 없고, 예상 못 한 DB 오류까지 잡으려면 `RuntimeException`을 잡아야 한다.

### 4.2 성공 경로: 스냅샷을 이벤트로

| 후보 | 판단 |
|---|---|
| `REQUIRES_NEW`를 `REQUIRED`로 | 변경은 가장 작다. 두 번째 커넥션 요구는 사라지지만 1차 캐시를 공유한다. 즉시구매는 `findWithSellerById`로 엔티티를 읽은 뒤 네이티브 쿼리로 상태를 바꾸므로, `findById`가 갱신 전 값을 돌려줄 수 있다 **[시험하지 않음]** |
| **트랜잭션 안에서 만든 상태를 이벤트로 전달** | 채택. `TradeSseStateChangeListener`가 이미 `event.state()`를 쓰는 방식이다. 리스너가 DB를 읽지 않으니 두 번째 커넥션이 필요 없다 |

입찰과 마감은 엔티티를 미리 읽지 않지만, 즉시구매는 `BuyNowTransactionService.java:86`에서 읽는다. 이 리스너는 세 경로가 함께 쓰므로 `REQUIRED`는 고르지 않았다.

**주의점:** 스냅샷은 갱신 쿼리 **뒤에**, 엔티티를 거치지 않는 조회(projection)로 읽어야 한다.

---

## 5. 수정 내용

PR #6으로 `dev`에 머지했다(머지 커밋 `22e99c9`). 측정 스크립트와 수정 구현은 Claude와 함께 진행했다.

| 방향 | 수정 | 커밋 |
|---|---|---|
| 트랜잭션 없는 진입점 | `BidService`를 트랜잭션 없는 진입점으로 바꾸고, 트랜잭션은 `BidTransactionService`로 분리 | `69b8327` |
| Redis 경쟁을 트랜잭션 밖으로 | `tryWinRace`를 `BidService`로 이동. 진 요청은 커넥션을 쓰지 않음 | `69b8327` |
| 실패 후 재동기화 | 커넥션 반납 뒤 `catch`에서 재동기화. 재동기화 실패는 격리하고 원래 예외 유지 | `69b8327` |
| 리스너 삭제 | `BidPriceCacheRevertListener`, `BidPriceCachePreempted` 삭제 | `69b8327` |
| 이벤트에 상태 담기 | `AuctionStateChanged(AuctionLiveState state)`, 리스너는 `event.state()` 발행 | `d73b1e0` |
| 엔티티 없는 조회 | `findLiveStateRows` projection | `f0bbfa3` |

4.1의 중간 클래스 역할은 `BidService`가 맡고, 기존 트랜잭션 로직은 `BidTransactionService`로 옮겼다. 교착 조건을 깨는 방식은 같다. 수정 후 `BidService`의 진입 흐름이다.

```java
        boolean preemptable = bidType == BidType.OPEN;
        Long previousPrice = preemptable
                ? bidPriceCache.tryWinRace(auctionId, price)
                : null;
        if (bidPriceCache.isLost(previousPrice)) {
            throw new BidException(BID_PRICE_TOO_LOW);
        }

        try {
            return transactionService.place(memberId, auctionId, price, bidType);
        } catch (RuntimeException exception) {
            // previousPrice가 null이어도(키가 없었거나, Redis 예외로 결과를 모르는 경우) 되돌린다.
            // 특히 예외 케이스는 Redis가 SET을 실제로 실행한 뒤 응답만 못 받았을 수도 있어
            // "안 건드렸다"고 확신할 수 없다. 되돌리기는 "내가 세팅한 값이 아직 그대로일 때만"
            // 작동하므로, 실제로는 안 건드렸던 경우엔 그냥 안전하게 아무 일도 안 일어난다.
            // 이 시점엔 트랜잭션이 롤백되어 연결이 반납된 상태다.
            if (preemptable) {
                resyncPriceCache(auctionId, price);
            }
            throw exception;
        }
```

---

## 6. 결과와 한계

### 6.1 확인한 것

- 수정 전 코드에서 풀 교착을 재현했고, 지표와 덤프, 코드 순서로 구조를 입증했다 **[확인]**.
- 같은 `RATE=50`에서 멈춤과 정상이 갈린다 **[확인]**.
- 타임아웃으로 잠깐 풀려도 부하가 이어지면 다시 멈춘다 **[확인]**.

### 6.2 수정 전후 비교

수정 전(`46fae43`, jar `1ce59e5f`)과 수정 후(`dev`, jar `a5961082`)를 같은 조건으로 측정했다. 앱은 운영 스펙 컨테이너로 제한했고, 경매의 `current_price`는 실제 생성 경로처럼 시작가로 넣었다. 앱 환경과 데이터 조건이 다르니 이 표를 2절의 수치와 직접 비교하지 않는다 **[확인, 원자료]**.

| 시나리오 | 코드 | 입찰 성공(201) | 응답 없음 | 수락률 | p99 | `Connection is not available` |
|---|---|---|---|---|---|---|
| `hot 200` | 수정 전 | **0** | 9,559 | 0% | - | 562 |
| `hot 200` | 수정 후 | 11,172 / 12,001 | 0 | 93.1% | 117.8ms | 0 |
| `spread 200` | 수정 전 | **0** | 9,557 | 0% | - | 431 |
| `spread 200` | 수정 후 (3회) | 11,989~11,999 / 12,001 | 0 | 99.9% 이상 | 1,230~1,713ms | 0 |

- 수정 전은 두 조건 모두 `hikari_pending`이 101~102까지 차고 입찰 성공이 0건이었다. 수정 후에는 응답을 받지 못한 요청이 없다.
- 수정 후의 나머지는 가격 경쟁에서 진 422다(`hot` 829건, `spread` 2~12건).
- 수정 후 `hot`은 `hikari_pending`이 최대 94까지 찼지만 응답이 계속 나갔다. 풀이 꽉 찬 것과 교착은 다르다.
- 수정 후 `spread`의 p99는 입찰 시작 직후 약 15초의 대기 구간이 좌우한다. 그 뒤로 대기는 0이었고 p50은 약 17ms다. JVM 웜업의 영향으로 보지만 확인하지 않았다 **[추론]**.
- MySQL `1213 Deadlock`은 별도 문제이며 [별도 페이지](MySQL-1213-Deadlock-시드-NULL과-gap-락)에서 분석했다. 이 표의 조건에서는 나지 않았다.

### 6.3 재발 방지 테스트 확인

수정을 일부러 되돌렸을 때 테스트가 실패하는지 확인했다. 대상은 트랜잭션 경계 테스트 2개, 리스너 테스트 3개, 입찰, 즉시구매, 마감 통합 테스트 40개다. 수정하지 않은 코드에서는 45개 모두 통과했다 **[확인]**.

| 되돌린 내용 | 잡은 테스트 | 결과 |
|---|---|---|
| `BidService.place`에 `@Transactional` 추가 | `BidServiceTransactionBoundaryTest` 2개 실패 | **잡음** |
| 재동기화 조회를 트랜잭션 완료 콜백으로 이동 | `BidServiceTransactionBoundaryTest` 1개 실패 | **잡음** |
| `AFTER_COMMIT` 리스너가 다시 `getState`(`REQUIRES_NEW`)로 DB 조회 | 없음. 45개 모두 통과 | **못 잡음** |

실패 경로는 테스트로 보호되지만, **성공 경로에는 "리스너가 DB를 읽지 않는다"를 검증하는 테스트가 없었다.** 통합 테스트는 요청이 적어 풀이 고갈되지 않으니, 두 번째 커넥션을 요구해도 통과한다.

그래서 풀 크기를 1로 줄인 실제 Spring 컨텍스트에서 트랜잭션을 연 채 `AuctionStateChanged`를 발행하고, 커밋 후 상태가 발행되는지 검증하는 `AuctionSseStateChangeListenerConnectionPoolIntegrationTest`를 추가했다. 풀이 1개면 두 번째 커넥션 요구가 부하 없이도 바로 실패한다 **[확인]**.

| 코드 상태 | 새 테스트 결과 |
|---|---|
| 수정 코드 그대로 (5회 실행) | 5회 모두 통과 |
| 리스너 진입 직후 `getState` 호출 | 실패 |
| 기존 코드처럼 `try` 안에서 `getState` 호출 | 실패 |

이 테스트는 `AuctionSseStateChangeListener` 하나만 검증한다. 새 `AFTER_COMMIT` 리스너가 DB를 읽는 것까지 자동으로 막지는 못한다.

### 6.4 한계

| 한계 | 영향 |
|---|---|
| 로컬 한 대. 원인 분석은 앱 제한 없이, 전후 비교는 앱만 제한해 측정 | 운영 성능이 아니다. 임계 RATE는 환경마다 다르다 |
| 측정 횟수가 적음 | 수정 전 `RATE=50` 멈춤 비율은 확률로 말할 수 없다. 수정 전후 표도 조건당 1회다(수정 후 `spread 200`만 3회). 멈춤이 없었다는 관찰이지 불가능을 증명한 것은 아니다 |
| 회귀 테스트 범위 | `AuctionSseStateChangeListener`만 검증한다. 다른 리스너의 같은 실수는 막지 못한다 |
| 스레드 덤프 분석은 `hot`만 수행 | `spread`, 즉시구매, 마감 경로의 대기 스택은 이 페이지에서 보지 못했다 |
| 커넥션 소유자를 직접 관찰하지 못함 | 5개 스레드가 쥐고 있다는 건 강한 추론이다 |
| `afterCommit` 대기 스택을 이 덤프로 못 봄 | 성공 경로는 로그와 코드 근거다 |

---

## 7. 시행착오

### 잘못 판단한 것

| 처음 판단 | 실제 | 배운 점 |
|---|---|---|
| 과부하가 아니면 DB 락 경합일 수 있음 | 세션이 `Sleep`, `Info` `NULL`이라 락 대기가 아님 | DB 세션 상태로 배제할 수 있다 |
| `getConnection`이 연달아 있어 헷갈림 | 한 호출이 계층을 내려간 흔적 | 스택은 아래에서 위로, 우리 코드를 기둥으로 읽는다 |
| 정상 회차의 `active=5`를 웜업 탓으로 추측 | 입찰 전 로그인 구간으로 보이고, 금방 풀림 | 풀이 꽉 찬 것과 교착은 다르다 |
| 성공 경로도 이벤트 발행뿐이라 DB를 안 읽음 | 인자 안의 `getState`가 `REQUIRES_NEW` | 발행 코드의 인자까지 따라가야 한다 |
| `REQUIRED`로 바꾸면 해결 | 즉시구매에서 오래된 값을 읽을 위험 | 공유 리스너는 모든 호출 경로를 봐야 한다 |
| 즉시구매도 엔티티를 안 읽음 | `findWithSellerById`로 읽음 | 호출 경로별로 코드를 확인한다 |
| 커스텀 예외로 재동기화 대상 구분 | `tryWinRace`를 옮기면 필요 없고, 예상 못 한 오류를 놓침 | 구조를 바꾸면 분기 자체가 사라질 수 있다 |

### 측정 과정에서 생긴 문제

| 상황 | 내용 | 배운 점 |
|---|---|---|
| 수집 시점 | 부하를 `Ctrl+C`로 끊은 뒤 덤프를 떠서 앱이 이미 꺼져 있었음 | 명령 하나로 묶은 `capture.sh`로 바꿈 |
| 정상 회차를 멈춘 것으로 오해 | `r50_n3`을 멈춘 줄 알고 해석하다가 `pending`이 0임을 확인 | 해석 전에 그 회차가 어떤 상태인지 먼저 본다. 이 회차는 정상 기준선으로 썼다 |
| 고정 시간 수집 | 멈춤 신호와 무관하게 수집해 정상 상태만 찍힘 | `hikari_pending`이 20 이상일 때 수집하도록 변경 |
| "스택이 같으면 멈춘 것" | 정상 회차의 유휴 스레드도 3장 모두 `getTask`로 같았음 | 스택, 위치, `cpu=`를 함께 본다 |

---

## 8. 남은 일

| 할 일 | 상태 |
|---|---|
| 성공 경로 회귀 테스트를 `dev`에 머지 | 브랜치 `test/#5-sse-listener-regression`에 작성, 커밋 전 |
| 수정 전후 비교 반복 측정 | 선택. 현재 조건당 1회 |
| 수정 후 `spread` 초반 대기 구간 분석 | 선택 |
| `RATE` 5, 10, 20으로 멈춤 시작 지점 탐색 | 선택 |
| 저장된 입찰과 `auction_sse_publish_failed` 건수 차이 분석 | 선택 |
