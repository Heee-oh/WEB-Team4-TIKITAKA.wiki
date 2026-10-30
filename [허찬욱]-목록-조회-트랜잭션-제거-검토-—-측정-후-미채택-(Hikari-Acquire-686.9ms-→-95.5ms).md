## TL;DR

* **병목:** 작은 커넥션 풀 환경에서 목록 조회 부하가 증가하자 Hikari Connection Acquire 대기가 커지며 응답 지연이 전파됨
* **원인:** 목록 조회 전체를 하나의 `@Transactional(readOnly = true)`로 묶어 여러 SELECT와 애플리케이션 연산이 끝날 때까지 동일 커넥션을 점유
* **개선:** 목록 조회의 읽기 트랜잭션을 제거해 각 DB 작업이 끝난 뒤 커넥션을 더 빠르게 반환하도록 실험
* **결과:** 처리량 **+24.7%**, p95 **-25.5%**, Hikari Acquire **686.9ms → 95.5ms(-86.1%)**, Dropped **-64.1%**

---
📌이 문서는 **성과가 아니라 방향을 정한 기록**이다. 성능은 실제로 개선됐지만, 그 대가가 "응답 내 데이터 일관성"이었기 때문에 도입하지 않았다.


| 작업일 | 2026-08-13 |
| --- | --- |
| 상태 | **미채택** — 측정 후 기각. 코드 변경 없음 |
| 관련 | 전용 PR·브랜치 없음. **측정 기록만 존재** |
| 측정 조건 | k6 200 RPS · 동일 데이터 · 3개 variant · Hikari pool size 5 |

## 무엇을 확인하려 했나

목록 조회 한 요청은 COUNT, 가격 후보, 입찰 집계, 상세 정보 등 **여러 SQL을 실행한다.** 앞선 문서들에서 개별 쿼리를 계속 깎아왔는데, 여기서는 질문을 한 단계 올렸다.

**쿼리가 아니라,그것들을 감싸고 있는 트랜잭션 자체가 비용은 아닌가?**

구체적으로 `@Transactional(readOnly = true)`가 매 요청 발생시키는 `SET SESSION TRANSACTION READ ONLY`를 의심했다.

## 어떻게 쟀나

같은 데이터·같은 200 RPS로 세 가지를 비교하고, **MySQL 명령 종류별 ops/s를 함께** 봤다. 응답 시간만 보면 *무엇이* 줄었는지 알 수 없기 때문이다.

| 조건 | SELECT | SET_OPTION | COMMIT | 총 Queries | 실제 RPS | p95 | Hikari Acquire |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ① `@Transactional(readOnly=true)` (기준) | 504/s | 336/s | 83.8/s | 925/s | 134.5 | 4,422.8ms | 686.9ms |
| ② readOnly 제거 (일반 `@Transactional`) | 502/s | 167/s | 83.6/s | 755/s | 134.5 | 4,434.3ms | 694.9ms |
| ③ **트랜잭션 완전 제거** | 596/s | **0.2/s** | **0/s** | 598/s | **167.7** | **3,296.3ms** | **95.5ms** |

## 무엇을 알아냈나

### ① readOnly만 빼는 건 의미가 없었다 — 통설이 기각됐다

`SET_OPTION`이 336 → 167로 **정확히 절반**이 됐다. 세션 제어문이 실제로 줄어든 것은 맞다. 그런데 **처리량은 134.5로 동일**했고, **p95는 4,422.8 → 4,434.3ms로 오히려 미세하게 늘었다.**

<aside>


"`readOnly`가 세션 제어문을 추가해서 느리다"는 흔한 이야기가 **이 환경에서는 성립하지 않는다.** 여기서 멈췄다면 근거 없는 변경을 하나 넣었을 것이다.

</aside>

### ② 트랜잭션 자체를 없애면 실제로 빨라졌다

| 지표 | 기준(①) | 트랜잭션 제거(③) | 변화 |
| --- | --- | --- | --- |
| 처리량 (RPS) | 134.5 | 167.7 | **+24.7%** |
| p95 | 4,422.8ms | 3,296.3ms | **-25.5%** |
| Hikari Acquire | 686.9ms | 95.5ms | **-86.1%** |
| Dropped | 1,389 | 498 | **-64.1%** |

원인은 분명하다. 트랜잭션이 있으면 요청이 **여러 SQL을 실행하는 동안 내내 커넥션을 점유**한다. 풀 크기가 5인 환경에서는 그 점유 시간이 그대로 대기열로 전파된다. `Acquire`가 686.9ms → 95.5ms로 떨어진 것이 그 증거다.

## 그런데 채택하지 않았다

트랜잭션을 제거하면 **COUNT, 가격 후보, 입찰 집계, 상세 조회가 서로 다른 DB 시점을 볼 수 있다.**

경매는 가격과 상태가 실시간으로 변하는 도메인이다. 한 응답 안에서 전체 건수와 목록과 상세가 서로 모순되는 상태 — 목록에 보이는 현재가와 상세의 현재가가 다른 상태 — 를 허용할 수 없었다.

<aside>

`Acquire -86.1%`는 매력적인 숫자다. 하지만 그 대가로 치르는 것이 **"응답 내 데이터 일관성"**이라면 경매 도메인에서는 감당할 수 없다.

</aside>

## 그래서 이 실험이 남긴 것 — 이게 핵심이다

버리는 실험이 아니라 **다음 수를 정하기 위한 측정**이었다.

```
확인된 것 : 커넥션 점유 시간이 병목이다
채택 불가 : 트랜잭션 제거 (정합성)
    ↓
그렇다면 트랜잭션은 두고, 그 안에서 하는 일을 줄인다
    ↓
① 요청당 SQL 개수 감축 → 2단계 조회, 페이지 대상 ID 먼저 확정
② COUNT 자체를 제거
```

따라서 현재는 `@Transactional(readOnly = true)`를 유지하고, **COUNT 쿼리와 요청당 SQL 수를 줄이는 방향**으로 추가 개선한다.

---

# 부록 — 원본 측정 기록
| 테스트 조건 | GC Pause Total | GC Pause Maximum | GC Overhead |
|---|---:|---:|---:|
| `readOnly` 트랜잭션 | 505ms | 97ms | 1.7% |
| 일반 트랜잭션 | 494ms | 89ms | 1.6% |
| 트랜잭션 제거 | 958ms | 92ms | 3.2% |

## ① readOnly = true (기준)
<img width="250" height="250" alt="img_readonly" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/4e7191db-1a20-400b-ae64-ce2e611eaa29.png" />

MySQL Command Ops (Grafana, 2026-08-13 11:44:00) — total 925 / client 924 / **select 504** / **set_option 336** / **commit 83.8** ops/s

### Step 비교 및 자동 분석

| Target | Actual | p50 | p95 | p99 | Error | Active VUs | Dropped | App CPU | Heap | GC Pause | Hikari Active/Max | Pending | Acquire | Tomcat Busy | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 200 | 134.5 | 3399.6 ms | 4422.8 ms | 4468.4 ms | 0.0% | 600.0 | 1389.0 | 5.0% | 20.5% | 505.0 ms | 5.0/5.0 | 96.0 | 686.9 ms | 100.0 | REVIEW |

### Hikari Pool

| Step | Pool | Active Avg | Active Max | Configured Min | Configured Max | Pending Max | Utilization Max |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 001_200rps | HikariPool-1 | 5.0 | 5.0 | 5.0 | 5.0 | 96.0 | 100.0% |

## ② readOnly 제거

<img width="250" height="250" alt="img_noreadonly" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/72a98341-fb0f-44e1-a4d0-71d4397e74c9.png" />

MySQL Command Ops (Grafana, 2026-08-13 11:47:00) — total 755 / client 754 / **select 502** / **set_option 167** / **commit 83.6** ops/s

### Step 비교 및 자동 분석

| Target | Actual | p50 | p95 | p99 | Error | Active VUs | Dropped | App CPU | Heap | GC Pause | Hikari Active/Max | Pending | Acquire | Tomcat Busy | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 200 | 134.5 | 3505.9 ms | 4434.3 ms | 4470.8 ms | 0.0% | 600.0 | 1404.0 | 13.1% | 21.9% | 494.0 ms | 5.0/5.0 | 96.0 | 694.9 ms | 100.0 | REVIEW |

### Hikari Pool

| Step | Pool | Active Avg | Active Max | Configured Min | Configured Max | Pending Max | Utilization Max |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 001_200rps | HikariPool-1 | 4.7 | 5.0 | 5.0 | 5.0 | 96.0 | 100.0% |

## ③ 트랜잭션 완전 제거

<img width="250" height="250" alt="img_notx" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/300fc468-6d34-49a2-b6b9-ed0993ba6379.png" />


MySQL Command Ops (Grafana, 2026-08-13 12:08:45) — total 598 / client 597 / **select 596** / **set_option 0.2** / **commit 0** ops/s

### Step 비교 및 자동 분석

| Target | Actual | p50 | p95 | p99 | Error | Active VUs | Dropped | App CPU | Heap | GC Pause | Hikari Active/Max | Pending | Acquire | Tomcat Busy | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 200 | 167.7 | 2141.3 ms | 3296.3 ms | 3431.8 ms | 0.0% | 600.0 | 498.0 | 16.8% | 28.3% | 958.0 ms | 5.0/5.0 | 96.0 | 95.5 ms | 100.0 | REVIEW |

### Hikari Pool

| Step | Pool | Active Avg | Active Max | Configured Min | Configured Max | Pending Max | Utilization Max |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 001_200rps | HikariPool-1 | 4.7 | 5.0 | 5.0 | 5.0 | 96.0 | 100.0% |



