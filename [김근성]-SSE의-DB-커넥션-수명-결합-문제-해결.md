## 1. 문제 상황

첫 서버 배포 후 팀원들과 기능을 점검하던 중, 정상 처리되던 API 요청이 갑자기 응답하지 않았다. 약 5분 뒤 별다른 조치 없이 다시 동작했지만, 몇 번 사용하면 같은 현상이 반복됐다.

처음에는 일시적인 서버 불안정이나 네트워크 문제처럼 보였다. 그러나 어떠한 화면은 반복해서 새로고침해도 정상인 반면, 다른 화면은 새로고침하거나 탭을 다시 열 때마다 점차 응답하지 않았고 대략 8–10회의 재연결 뒤 멈췄다. 

### 1.1 화면 단위 대조 실험
<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/dac75009-7448-49ef-9a0b-a5a6d2b5f23a.png" />

**일반 화면** — 여러 번 새로고침해도 계속 정상 동작했다.

<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/db30e66a-3a85-4261-b17b-bd15fda1b319.png" />

**문제 화면** — 8–10회 재연결하면 응답이 멈췄다.

이 비교로 프론트 렌더링, 전체 서버 과부하, 모든 API에 공통인 네트워크 문제보다 **특정** **경로에서만 추가되는 자원**을 우선 의심할 수 있었다.

## 2. 문제 파악

### 2.1 EC2 CPU·스레드 포화 배제

찬욱님께서 DB EC2에 접속해 `top -H -p 1949`로 프로세스와 스레드 상태를 확인했다. 스레드들은 대부분 대기 상태였고 CPU가 지속적으로 포화되거나 특정 스레드가 코어를 독점하는 모습은 없었다. 

<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/301805e0-9d3a-4656-abf1-801ada034889.png" />

*증거 1 — DB EC2의 스레드·CPU 상태를 직접 확인해 인프라 포화 가능성을 낮췄다.*

### 2.2 DB 데드락 배제

이어서 찬욱님께서 MySQL에서 아래 명령을 실행해 최근 InnoDB 데드락 정보를 확인했다.

```sql
SHOW ENGINE INNODB STATUS\G
```

`LATEST DETECTED DEADLOCK` 항목이 없었고, 데드락 피해 트랜잭션이 반복 롤백되는 흔적도 확인되지 않았다. 장애가 반복 재현되는 동안 데드락 기록이 없었기 때문에 원인 후보에서 제외했다.

<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/cc132875-d489-452d-b5ee-742d73c77668.png" />

*증거 2 — InnoDB 상태에서 데드락 기록이 없음을 확인했다.*

### 2.3 Hikari 커넥션 풀 포화 확인

애플리케이션 예외에서 Hikari 풀로 인한 지연이란 사실을 확인할 수 있었다.

```
Caused by: java.sql.SQLTransientConnectionException:
HikariPool-1 - Connection is not available,
request timed out after 30002ms
(total=10, active=10, idle=0, waiting=1)
```

### 2.4 SSE 요청 경로로 범위 축소

여러 화면을 동일한 방식으로 반복 새로고침했다. 그 결과 **문제가 항상 SSE가 연결되는 화면에서만 발생한다는 사실**을 확인한 뒤, SSE 연결 수·Hikari 상태·SQL·로그를 같은 시간축에서 볼 수 있도록 관측 환경을 확장했다.

## 3. 분석

풀 포화와 SSE 요청의 연관성을 확인한 뒤, 메트릭으로 **언제·얼마나 점유되는지**, 구조화 로그와 스택 트레이스로 **어디서·왜 획득됐는지**를 같은 시간축에서 추적했다.

### 3.1 관측 환경 구성

| 구성 | 적용·설정 | 이 장애에서 답하려 한 질문 |
| --- | --- | --- |
| Spring Actuator | 관리 포트 `8081`에 `health`, `metrics`, `prometheus`, `threaddump` 노출 | 애플리케이션이 살아 있는가? JVM·웹·DB 지표를 정상적으로 노출하는가? |
| Micrometer | JVM, Tomcat, Hikari binder와 커스텀 SSE gauge를 동일한 registry에 등록 | SSE 연결 수 증가와 Hikari active·pending 증가가 함께 움직이는가? |
| Prometheus | `/actuator/prometheus`를 5초 간격으로 scrape, 7일 보관 | 어느 시점에 active가 max에 닿고 pending이 생기는가? |
| Structured logging | Logstash JSON 파일에 SSE lifecycle, Hibernate SQL·bind, Hikari leak stack 기록 | 어떤 요청과 코드 경로가 커넥션을 획득·반환했는가? |
| Grafana Alloy | 약 2초 간격으로 파일을 읽고 JSON의 timestamp·event·level을 정규화해 Loki로 전송 | 애플리케이션 파일 로그를 검색 가능한 중앙 로그로 어떻게 연결할 것인가? |
| Loki | SSE lifecycle·SQL·leak 로그를 라벨 기반으로 검색 | 커넥션 지표가 튄 시점에 어떤 이벤트와 스택이 있었는가? |
| Grafana | Prometheus와 Loki datasource를 provisioning하고 메트릭·로그를 동일 시간축에 배치 | 수치 변화와 코드 이벤트 사이에 시간적 인과가 있는가? |
| Hikari leak detection | 관측용 profile에서 `10,000ms` 임계값 설정 | 10초 이상 반환되지 않는 커넥션을 최초 획득한 스택은 어디인가? |

<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/fc602566-7ccb-4342-8259-2115e45dabd5.png" />

*증거 3 — 장애 분석을 위해 구성한 Grafana 관측 화면. SSE·Hikari·Tomcat·JVM 지표와 로그를 한 시간축에서 비교했다.*

### 3.2 SSE 연결 수와 DB 커넥션의 1:1 증가

SSE 화면을 하나 열 때마다 Hikari active connection이 하나씩 증가했고, 초기 데이터 조회가 끝난 뒤에도 내려오지 않았다. 

<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/a71e7459-1325-41a4-9a86-c9a3a49d3d02.png" />

**SSE 연결 증가와 Hikari 사용량의 동행** — 연결을 추가할수록 active가 계단식으로 증가했다.

<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/ad0587bc-5a9f-4b71-b5e3-579723dc217b.png" />

**풀 상태 확인** — 반환되지 않은 연결이 누적돼 idle이 사라지고 풀 한도에 도달했다.

### 3.3 느린 SQL 가설 배제

`AuctionLiveStateService.getState()`가 실행한 초기 스냅샷 SQL과 bind 로그를 확인했다. SQL은 빠르게 완료됐지만, 같은 요청에서 획득한 커넥션은 SQL 직후가 아니라 **SSE의 5분 타임아웃 직후** 반환됐다.

이 시간 차이가 가장 중요한 증거였다.

```
SQL 시작 ─ SQL 종료
           └──────────── 약 5분 동안 커넥션 active ─ SSE timeout ─ 커넥션 반환
```

느린 쿼리라면 SQL 실행시간과 커넥션 점유시간이 함께 길어야 한다. 하지만 여기서는 SQL은 짧고 반환만 늦었으므로, 쿼리 최적화가 아니라 **요청·영속성 컨텍스트·커넥션의 생명주기**를 조사해야 했다.

### 3.4 leak detection으로 획득 코드 경로 확인

Hikari leak detection으로 10초 이상 점유된 커넥션의 최초 획득 스택을 남기도록 하였다. 그 결과 스택은 SSE 구독 중 초기 상태를 조회하는 경로를 가리켰다.

```
SseHub.subscribe(...)
→ AuctionSseController.initialAuctionMessages(...)
→ AuctionLiveStateService.getState(...)
→ JPA/Hibernate가 JDBC connection 획득
```

원문 스택에 나온 내역을 바탕으로 어느 사용자 흐름에서 어떤 조회가 커넥션을 빌린 뒤 장기 보유했는지 코드 수준으로 좁힐 수 있었다.

### 3.5 5분 타임아웃과 반환 시점 일치

SSE 타임아웃인 5분이 지나면 먼저 한 연결이 종료되며 커넥션 하나가 반환됐다. 이후 테스트 환경에서는 하나의 SSE가 연결종료되면 DB에 접근해 시간을 내려주는 하트비트가 전송될 수 있게 되고, 남아 있던 emitter들이 연쇄 종료되어 **N개 중 N-1개의 커넥션이 함께 반환되는 현상**도 관측했다.


## 4. 문제 원인과 근거

**이번 SSE 초기 스냅샷 조회 경로에서는 획득한 JDBC 커넥션이 OSIV가 관리하는 EntityManager와 함께 장기 비동기 요청의 종료 시점까지 유지되어, 활성 SSE 연결 수만큼 Hikari 풀 슬롯이 약 5분간 점유됐다.**

### 4.1 OSIV와 장기 비동기 요청의 자원 수명 결합

```
1. 클라이언트가 SSE 구독 요청
2. OSIV가 EntityManager를 웹 요청에 바인딩
3. 초기 스냅샷을 위해 AuctionLiveStateService.getState() 호출
4. Hibernate가 Hikari에서 JDBC connection 획득
5. SQL은 빠르게 종료
6. 컨트롤러는 SseEmitter를 반환하고 비동기 요청은 계속 열림
7. OSIV의 EntityManager close가 마지막 async dispatch까지 지연
8. 이 코드 경로에서 JDBC connection도 active 상태로 남음
9. 재연결마다 1개씩 누적되어 Hikari 10/10 고갈
10. 일반 API가 connection을 30,002ms 기다린 뒤 실패
```

Spring Boot는 웹 애플리케이션에서 기본적으로 `OpenEntityManagerInViewInterceptor`를 등록한다. 이 인터셉터는 EntityManager를 요청 범위에 열어 두며, 비동기 처리가 시작되면 현재 스레드와의 바인딩을 해제하되 후속 async dispatch에서 다시 바인딩하고 최종 완료 시 닫는다. 즉 SSE처럼 요청이 오래 열려 있으면 EntityManager의 수명도 길어질 수 있다. 


### 4.3 OSIV라고 판단한 이유

### SQL은 끝났는데 커넥션은 끝나지 않았다

Hibernate SQL·bind 로그에서 `AuctionLiveStateService.getState()`의 초기 스냅샷 쿼리는 빠르게 종료됐다. 그런데 Grafana의 Hikari 지표에서는 해당 커넥션이 계속 `active`로 남았다.

느린 SQL이 원인이었다면 SQL 실행이 끝나는 시점에 커넥션 점유도 함께 끝나야 한다. 하지만 실제로는 **SQL 실행시간과 커넥션 보유시간이 분리**되어 있었다.

### 반환 시점이 SSE의 5분 타임아웃과 정확히 일치했다

장기 점유된 커넥션은 임의의 시점이 아니라 SSE 타임아웃 직후 반환됐다. 또한 타임아웃 이후 하트비트 쓰기 실패와 emitter 정리 과정에서 N-1개의 커넥션이 함께 반환되는 현상도 확인했다.

이 패턴은 영구적인 `close()` 누락과 달랐다. 완전히 누수됐다면 요청 종료와 무관하게 계속 남아야 하지만, 실제 커넥션 수명은 **DB 조회나 트랜잭션이 아니라 장기 HTTP 응답의 종료 시점**을 따라갔다. 

### leak detection의 획득 스택이 SSE 초기 조회 경로를 가리켰다

Hikari leak detection의 획득 스택은 다음 호출 경로를 가리켰다.

```
SseHub.subscribe()
→ AuctionSseController.initialAuctionMessages()
→ AuctionLiveStateService.getState()
→ JPA 초기 스냅샷 조회
```

즉, 커넥션은 하트비트나 이벤트 fan-out 단계가 아니라 **SSE 구독 직후 초기 데이터를 조회하는 JPA 경로에서 획득**됐다. 조회는 이미 끝났는데 SSE 응답은 계속 열려 있었고, 커넥션도 그 요청과 함께 남았다. 이로써 “어디서 획득했는가”와 “언제 반환됐는가”가 하나의 요청 생명주기로 연결됐다.

| OSIV 가설이 예측하는 현상 | 실제 관측 | 판단 |
| --- | --- | --- |
| SSE 연결마다 초기 조회에서 커넥션을 하나 획득한다. | SSE 화면을 열 때마다 Hikari active connection이 하나씩 증가했다. | 일치 |
| SQL이 끝나도 장기 요청이 열려 있으면 커넥션이 남는다. | Hibernate SQL은 빠르게 끝났지만 커넥션은 계속 active였다. | 일치 |
| 커넥션 반환 시점이 SSE 요청 종료 시점과 맞아야 한다. | 커넥션이 SSE의 5분 타임아웃 직후 반환됐다. | 일치 |
| 활성 SSE 수가 풀 크기에 도달하면 일반 API도 막힌다. | `total=10, active=10, idle=0, waiting=1`에서 일반 요청이 30,002ms 후 실패했다. | 일치 |
| OSIV만 끄면 SSE 수와 DB 커넥션 수의 장기 비례 관계가 사라져야 한다. | 동일 화면 반복 재연결과 12개 탭 연결에서도 풀의 장기 누적 점유가 재현되지 않았다. | 일치 |

### OSIV만 수정해보기

원인 검증 단계에서는 Hikari 최대 풀 크기, SSE 5분 타임아웃, 하트비트, emitter 정리 로직, 클라이언트의 구독 방식은 그대로 두고 `spring.jpa.open-in-view=false`만 적용했다.

그 결과 같은 SSE 화면을 반복 새로고침해도 기존의 8–10회 이후 정지가 발생하지 않았고, 12개 탭을 연결해도 SSE 연결 수만큼 DB 커넥션이 장시간 누적되지 않았다. 이는 “OSIV가 원인일 수 있다”는 상관관계를 넘어, **원인 후보 하나만 제거했을 때 결과가 바뀐 개입 실험**이었다.


## 5. 왜 느렸나

OSIV가 SQL 연산 자체를 느리게 만든 것은 아니다. 문제는 초기 조회가 끝난 뒤에도 커넥션 반환이 SSE 요청 종료 시점까지 늦어지면서, 후속 요청이 사용할 풀 슬롯이 사라졌다는 점이다.

```
SSE 연결 증가
→ 초기 조회에서 획득한 커넥션이 약 5분간 active
→ Hikari 10개 슬롯 소진
→ 일반 API가 커넥션을 빌리기 위해 최대 30,002ms 대기
→ 커넥션 획득 실패
→ SQL을 실행하지도 못하고 API 오류
```

따라서 사용자가 체감한 “느림”은 느린 SQL이 아니라 **고갈된 커넥션 풀 앞에서 발생한 대기 시간**이었다. 인덱스나 쿼리 튜닝으로는 이 대기열을 없앨 수 없고, 장기 SSE 요청과 DB 자원의 수명을 분리해야 했다.

### 5.1 개선 — OSIV 비활성화

핵심 수정은 JPA Open Session/EntityManager in View를 비활성화한 한 줄이다.

```diff
 spring:
   jpa:
+    open-in-view: false
```


## 6. 개선 검증

| 지표·현상 | Before · OSIV ON | After · OSIV OFF | 판정 |
| --- | --- | --- | --- |
| SSE 화면 반복 재연결 | 8–10회 뒤 화면 정지 | 동일 방식 반복 새로고침 정상 | 장애 재현 안 됨 |
| 동시 탭 | 풀 10개가 먼저 고갈 | 12개 탭 연결 후에도 커넥션 반환 | HTTP 연결 수와 DB 풀 슬롯 분리 확인 |
| Hikari 상태 | `total=10`, `active=10`, `idle=0`, `waiting=1` | SSE 연결 수에 따라 active가 장기 누적되지 않음 | 풀 고갈 제거 |
| 일반 API | 커넥션을 30,002ms 기다린 뒤 실패 | 대기·타임아웃 재현 안 됨 | 장애 전파 차단 |
| 커넥션 반환 시점 | SQL 직후가 아니라 SSE 5분 timeout 직후 | 초기 DB 조회 범위 종료 후 반환 | 약 5분의 불필요한 장기 점유 제거 |
| Hikari leak detection | 10초 임계값 초과 스택 기록 | 같은 초기 조회 경로의 장기 점유 재현 안 됨 | 자원 수명 정상화 |

### 6.1 수정 후 반복 새로고침

<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/3bbac330-ce38-4472-9ea1-1422b1dc5acc.png" />

*증거 4 — OSIV를 끈 뒤 동일 SSE 화면을 반복 새로고침해도 이전의 풀 고갈이 발생하지 않았다.*

### 6.2 수정 후 12개 탭 동시 연결

<img alt="image" src="https://raw.githubusercontent.com/wiki/Heee-oh/WEB-Team4-TIKITAKA/images/696294ce-4444-4a09-ac74-117b3ac1e014.png" />

*증거 5 — Hikari max가 10인 환경에서도 12개 SSE 탭을 연결할 수 있었고, 초기 조회에 사용된 커넥션은 풀로 반환됐다.*

> 본 문서는 문제 해결, 구현, 테스트 과정 도중 기록한 내용을 바탕으로 AI를 활용하여 초고를 작성 한 뒤 직접 검수, 첨삭을 한 문서입니다.
마지막 첨삭일 : 8월 18일