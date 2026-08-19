> ⭐️ 핵심 결론
> - k6에서 snapshot 서비스 경로를 수천 RPS까지 개선했지만, 실제 EventSource를 한 번에 연결하자 4,000명 최초 snapshot p95가 **25.831초**까지 증가했다.
> - Caffeine `AsyncLoadingCache`로 동일 DB 조회를 single-flight로 합치고, 50개 초기 상태를 하나의 집계 이벤트로 보내 **25.831초 → 4.727초(-81.7%)**로 줄였다.
> - 초기 SSE frame은 **200,000개 → 4,000개(50분의 1)**로 감소했고, 500–4,000 연결에서 HTTP 연결 오류와 Hikari pending은 0이었다.
> - Caffeine은 범용 장기 cache가 아니라 **500ms 접속 폭주 동안 동일 DB load를 하나로 합치는 로컬 single-flight**로 사용했다. 전역 공유를 포기하는 대신 네트워크 hop과 분산 조정 복잡도를 초기 연결 hot path에서 제거했다.
> - 그 결과 DB·Hikari 병목은 제거했지만, single-flight 범위는 인스턴스 내부에 한정되고 500ms freshness·연결당 메모리·접속 admission 비용은 남는다. 이 경계를 트레이드오프로 명시하고 관측될 때만 다음 구조를 검토하기로 했다.

# 1. 문제 상황

앞선 개선으로 SSE 연결 직후 실행되는 DB snapshot 조회 자체는 크게 빨라졌다. k6에서는 실제 SSE socket을 오래 유지하지 않고 snapshot 서비스 경로만 반복 호출해, 경로별로 2,000–5,000 RPS까지 예약된 요청을 손실 없이 처리하는 것을 확인했다. 특히 경매 목록 50개 경로도 3,000 RPS까지 처리됐다.

그러나 이 결과만으로 “실제 SSE 연결도 충분히 빠르다”고 결론 내릴 수는 없었다. 실제 연결에는 snapshot 조회 외에도 연결 permit 확보, `SseEmitter` 생성, 채널 색인 등록, 연결별 writer 활성화, SSE frame 직렬화와 socket write, 클라이언트의 첫 이벤트 수신이 포함된다.

| 도구 | 확인한 범위 | 확인하지 못한 범위 |
| --- | --- | --- |
| k6 | snapshot 서비스·DB·트랜잭션 경로의 처리량과 지연 | 지속 EventSource 연결, emitter/writer, 채널 등록, frame fan-out, 실제 수신 |
| Gatling | 실제 SSE endpoint 연결부터 첫 snapshot 수신, 지속 연결, 이벤트 fan-out | 서버 지연과 부하 발생기 자체 socket scheduling을 별도 계측하기 전에는 둘의 완전한 분리 |

따라서 이번에는 “DB 메서드를 얼마나 빨리 호출하는가”가 아니라 **동시에 접속한 사용자가 실제로 첫 SSE 이벤트를 언제 받는가**를 기준으로 다시 측정했다.

# 2. 실제 EventSource 동시 연결 테스트

## 2.1 테스트 환경

| 항목 | 조건 |
| --- | --- |
| 애플리케이션 | Docker 컨테이너 1개 · 메모리 1GiB |
| JVM | `MaxRAMPercentage=60` · 최대 heap 약 614MiB |
| Tomcat | max threads 100 · accept/pending 100 |
| HikariCP | maximum pool size 10 |
| SSE | 설정 상한 10,000 · 연결당 event buffer 200 |
| 구독 대상 | OPEN 상향 경매 50개(`1000400–1000449`) |
| 부하 방식 | `rampUp=0s` · 500 → 1,000 → 2,000 → 3,000 → 4,000 → 4,500 · 단계별 1분 유지 |
| 입찰 부하 | 초기 연결만 분리하기 위해 입찰 주기를 10분으로 설정 |
| 격리 | 단계마다 애플리케이션을 재시작해 JVM·연결·histogram·cache 상태 초기화 |

## 2.2 개선 전 결과

| 동시 연결 | 연결 결과 | 최초 snapshot p95 / p99 | RSS / heap peak | Hikari acquire p95 / p99 |
| --- | --- | --- | --- | --- |
| 500 | 500 / 500 | 2.40s / 2.48s | 562MiB / 206MiB | 592ms / 793ms |
| 1,000 | 1,000 / 1,000 | 4.58s / 4.92s | 664MiB / 302MiB | 691ms / 971ms |
| 2,000 | 2,000 / 2,000 | 8.93s / 9.79s | 819MiB / 392MiB | 789ms / 1.34s |
| 3,000 | 3,000 / 3,000 | 25.25s / 29.05s | 956MiB / 581MiB | 1.05s / 1.69s |
| 4,000 | 4,000 / 4,000 | 25.83s / 29.17s | 937MiB / 595MiB | 1.85s / 2.71s |
| 4,500 | 4,015 성공 후 OOM | 측정 제외 | 958MiB / 588MiB | 측정 제외 |

물리적으로는 4,000 연결을 1분 동안 유지했지만, 최초 snapshot SLO인 p95 1초·p99 2초는 500명부터 실패했다. 3,000명부터는 첫 화면이 뜨기까지 p95 25초가 걸렸고, 4,500명에서는 heap OOM과 재연결 폭주가 발생했다.

**k6에서 DB 경로가 빨라졌는데도 실제 연결은 25초였다.** 이제 병목은 개별 SQL 한 번의 속도가 아니라, 같은 순간에 들어온 연결들이 동일한 snapshot 조회와 초기 전송 작업을 반복하는 구조에 있었다.

# 3. 같은 50개 상태를 수천 번 만들고 있었다

목록 화면의 모든 연결은 동일한 50개 경매를 구독했다. 그럼에도 각 연결은 독립적으로 `getStates(50개 ID)`를 호출하고, 반환된 상태를 50개의 `auction-state` 프레임으로 전송했다.

```mermaid
flowchart LR
    C["4,000개 EventSource 연결"] --> Q["동일한 50개 snapshot 조회 4,000회"]
    Q --> T["각 요청의 DB transaction·connection 획득"]
    Q --> F["연결당 auction-state 50개"]
    F --> W["총 200,000개 SSE frame"]
```

이 구조에는 서로 다른 두 문제가 섞여 있었다.

1. **조회 중복:** 같은 순간, 같은 ID 목록, 같은 결과를 수천 연결이 각각 DB에서 읽었다.
2. **전송 증폭:** 조회를 한 번으로 줄여도 각 연결에 50개 frame을 따로 만들고 writer queue에 넣어야 했다.

따라서 하나의 기술로 두 문제를 뭉뚱그리지 않고, 먼저 Caffeine으로 **동일 조회를 합친 뒤**, 남은 frame fan-out을 별도 개선하기로 했다.

# 4. 왜 Redis cache가 아니라 Caffeine인가

## 4.1 이 캐시는 장기 공유 상태가 아니었다

이번 cache의 목적은 여러 서버가 오랫동안 공유할 값을 저장하는 것이 아니었다. **재연결·동시 접속이 몰린 수백 ms 동안 동일한 DB load를 하나로 합치는 것**이었다. `maximumSize=256`, `expireAfterWrite=500ms`라는 설정도 일반적인 장기 cache보다 접속 burst를 흡수하는 single-flight 장치에 가깝다.

팀에서 이미 Redis를 사용하고 있었지만, “운영 중인 기술이니 cache도 Redis로 통일한다”는 이유만으로 선택할 순 없었다.

| 판단 기준 | Caffeine `AsyncLoadingCache` | Redis cache | 현재 판단 |
| --- | --- | --- | --- |
| 동일 key 동시 miss | 같은 JVM에서 진행 중인 하나의 `CompletableFuture`를 공유해 loader 1회로 합침 | 단순 GET/SET만 사용하면 여러 요청이 동시에 miss한 뒤 각각 DB로 갈 수 있음 | Caffeine이 문제에 직접 대응 |
| 전역 single-flight | 인스턴스 내부까지만 보장 | `SET NX` lease·대기·통지 등을 직접 설계하면 전 인스턴스로 확장 가능 | 현재 환경에선 분산 조정이 과함 |
| 초기 연결 hot path | 프로세스 내부 객체와 future를 그대로 공유 | 네트워크 왕복과 직렬화·역직렬화가 추가됨 | 로컬 경로가 단순하고 실패 지점이 적음 |
| Redis 장애 영향 | cache miss 시 MySQL에서 다시 읽으면 됨 | 초기 snapshot 경로가 Redis 가용성에도 의존 | 초기 연결은 Redis와 분리 |
| 공유 범위 | 같은 서버의 요청만 공유 | 모든 서버가 결과를 공유 가능 | 현재는 서버당 최대 1회 중복 load를 수용 |
| 구현 복잡도 | library가 in-flight 공유·만료·통계를 제공 | 전역 1회 load까지 원하면 lock owner 장애, lock TTL, 대기 방식, late write를 직접 다뤄야 함 | 문제 크기에 비해 Caffeine이 적합 |

## 4.2 Redis에 값을 넣는 것과 single-flight는 다르다

중앙 Redis cache가 비어 있는 순간 1,000개 연결이 동시에 들어오면, 1,000개 요청 모두 `GET miss`를 확인한 뒤 DB를 조회할 수 있다. (캐시 스탬피드)이를 전역 1회로 만들려면 다음 문제를 해결해야한다 생긴다.

- 누가 load owner가 되는지 결정하는 lock
- owner가 중간에 죽었을 때의 lock 만료와 재시도
- 나머지 요청이 polling할지, 별도 채널에서 완료를 기다릴지
- 오래 걸린 이전 loader가 최신 값을 뒤늦게 덮는 late write 방어
- Redis 장애 시 초기 SSE 연결을 어떻게 복구할지

500ms 접속 burst를 줄이기 위해 분산 락 프로토콜까지 추가하는 것은 현재 문제보다 해결책이 더 커지는 선택이었다.

반면 Caffeine을 사용하면 같은 서버로 들어온 N개 연결은 하나의 in-flight load를 공유한다. 여러 서버에서는 최악에도 **연결 수만큼이 아니라 서버 수 정도의 중복 load**가 남는다. 현재 인스턴스 수와 개선된 DB 여유를 고려해 이 비용을 받아들이고 구조를 단순하게 유지했다.

# 5. Caffeine single-flight 적용

## 5.1 화면 구독 단위를 그대로 key로 사용

처음에는 경매별 캐시를 생각하였지만, 실제 접속 패턴은 “1~N개 경매 목록 전체를 동시에 구독”하는 형태였기 때문에 **정렬된 전체 ID 목록**을 하나의 key로 삼았다.

`[1, 2, 3]`과 `[3, 1, 2]`는 화면의 요청 순서만 다를 뿐 같은 DB snapshot이다. `SnapshotKey`는 ID를 정렬해 두 요청을 같은 cache entry로 합친다. value는 `Map<auctionId, state>`로 저장하고, 반환할 때 원래 요청 순서대로 다시 조립해 **cache identity와 응답 순서**를 분리했다.

## 5.2 입찰 이력은 revision을 세대 경계로 사용

입찰 이력은 같은 경매라도 revision·상태·입찰 수가 달라지면 같은 결과를 공유하면 안 된다. 그래서 `HistoryKey(auctionId, revision, status, bidCount)`를 사용했다.

상태 snapshot을 먼저 읽으면 현재 revision과 공개 상태를 이미 알고 있다. TTL이 남아 있어도 revision이나 입찰 수가 바뀌면 key 자체가 달라져 새로운 history를 읽는다. 공개 전 밀봉 입찰 수가 결과에 섞이거나, 이전 세대의 이력이 재사용되는 것을 key 수준에서 방지했다.

## 5.3 무효화

무효화 대상 검색에는 별도의 `auctionId → SnapshotKey` 역색인을 두지 않고 cache key를 선형 탐색했다. 일반적인 대규모 cache라면 역색인이 유리하지만, 이 cache는 최대 256개·TTL 500ms로 강하게 bounded되어 있다. 최대 256개를 찾기 위해 insert·evict·expire 시 함께 맞춰야 하는 또 하나의 동시 자료구조를 유지하는 것보다, 작은 collection을 순회하는 편이 단순하고 안전했다.

# 6. 1차 재시험

Caffeine 적용 후 같은 조건으로 실제 SSE 연결을 다시 열었다.

| 동시 연결 | 개선 전 p95 | Caffeine 적용 p95 | 감소율 |
| --- | --- | --- | --- |
| 500 | 2.398s | 2.312s | 3.6% |
| 1,000 | 4.583s | 2.392s | 47.8% |
| 2,000 | 8.927s | 4.621s | 48.2% |
| 3,000 | 25.246s | 4.763s | 81.1% |
| 4,000 | 25.831s | 9.080s | 64.8% |

500–4,000명에서 cache hit는 99.6% 이상이었고 Hikari pending은 0이었다. Hikari acquire p95도 500명 약 2ms, 4,000명 약 4ms로 내려가 **초기 snapshot의 주 병목이 DB connection 대기에서 벗어났음**을 확인했다.

그러나 4,000명 p95는 여전히 9.080초였다. DB 조회를 하나로 합쳤는데도 연결마다 다음 작업은 그대로 남아 있었다.

- 50개 채널 Set 등록
- 연결별 emitter·writer·bounded queue·revision map 생성
- 50개 상태를 50개의 SSE frame으로 직렬화
- 50개 frame을 연결별 queue와 socket에 기록

4,000명이라면 snapshot은 거의 한 번만 load해도 초기 frame은 여전히 200,000개였다. 이제 병목을 더 줄이려면 cache가 아니라 **전송 단위**를 바꿔야 했다.

# 7. 집계 이벤트로 전송

목록 구독의 초기 상태는 경매별 독립 이벤트 50개가 아니라, 같은 시점에 화면을 초기화하기 위한 하나의 snapshot이다. 따라서 초기 연결에서만 50개 `auction-state`를 한 개의 `auction-state-snapshot`으로 묶었다.

```mermaid
flowchart LR
    subgraph BEFORE["개선 전"]
        A["연결 1개"] --> B["auction-state × 50"]
    end
    subgraph AFTER["개선 후"]
        C["연결 1개"] --> D["auction-state-snapshot × 1"]
        D --> E["프론트에서 50개 상태로 분해"]
    end
```

프론트는 집계 이벤트의 배열을 경매별 상태로 분해하고, `latestRevisionByAuctionId`를 기준으로 이미 적용한 revision 이하의 상태를 버린다. 이후 실시간 변경은 기존처럼 경매별 `auction-state`로 전달하므로, 초기 payload만 합치고 증분 이벤트의 의미는 바꾸지 않았다.

이 변경으로 4,000명 기준 초기 frame 수는 다음과 같이 줄었다.

```
개선 전: 4,000 connections × 50 frames = 200,000 frames
개선 후: 4,000 connections × 1 frame  =   4,000 frames
```

# 8. 2차 재시험

| 동시 연결 | 개선 전 p95 | Caffeine 후 p95 | 집계 이벤트 후 최종 p95 | 총 감소율 | 초기 frame |
| --- | --- | --- | --- | --- | --- |
| 500 | 2.398s | 2.312s | 2.307s | 3.8% | 25,000 → 500 |
| 1,000 | 4.583s | 2.392s | 2.226s | 51.4% | 50,000 → 1,000 |
| 2,000 | 8.927s | 4.621s | 2.427s | 72.8% | 100,000 → 2,000 |
| 3,000 | 25.246s | 4.763s | 4.497s | 82.2% | 150,000 → 3,000 |
| 4,000 | 25.831s | 9.080s | 4.727s | 81.7% | 200,000 → 4,000 |

집계 이벤트는 Caffeine 이후에도 2,000명과 4,000명 p95를 각각 **47.5%, 47.9% 추가 개선**했다. 이는 조회 중복과 frame fan-out이 서로 다른 병목이었고, 두 단계를 따로 개선한 판단이 맞았음을 보여준다.

반대로 500명 p95는 2.312초에서 2.307초로 거의 변하지 않았다. frame을 50분의 1로 줄였는데도 지연이 남았다는 것은, 이 구간의 대부분이 DB나 payload 생성보다 Gatling의 at-once socket 생성, Tomcat connector admission, 클라이언트 scheduling 앞단에 있음을 의미한다.

추가 지표도 같은 결론을 지지했다.

- 성공한 모든 회차에서 서버 `auction-state-snapshot` delivery p95/p99는 62ms 이하
- Hikari pending 0, acquire p95 1.7–2.6ms·p99 3.4–5.2ms
- SSE pending high-water 0
- 1,000명 회차에서 Tomcat busy 100 도달
- 4,000명은 유지했지만 heap 592MiB로 JVM 상한에 근접
- 4,500명은 OOM과 재연결 폭주로 실패

# 9. 트레이드오프

Caffeine을 선택하면서 얻은 것은 **같은 인스턴스에 몰린 동일 snapshot 조회를 가장 작은 비용으로 합치는 것**이었다. 대신 범위를 의도적으로 로컬에 한정했기 때문에 다음 비용을 받아들였다.

- **전역 single-flight를 선택하지 않았다.** 같은 key의 동시 요청은 한 인스턴스 안에서는 loader 1회로 합쳐지지만, 서버가 여러 대라면 서버마다 최대 1회의 동일 DB load가 발생할 수 있다. 현재는 요청 수천 건이 DB로 향하는 것보다 **서버 대수 정도의 중복 조회를 허용하는 편이 단순성 측면에서 낫다**고 판단했다.
- **최신성을 최대 500ms 범위로 제한했다.** write 후 500ms TTL과 상태 변경 시 명시적 invalidation으로 오래된 값을 길게 보관하지 않도록 했지만, 시간 자체에 따라 값이 달라지는 하향 경매의 현재가는 cache hit 시 최대 500ms 이전 값을 사용할 수 있다. 이는 장기 상태 cache가 아니라 짧은 접속 burst를 흡수하기 위해 받아들인 트레이드오프이다.
- **무효화는 최대 256개 key를 선형 탐색한다.** `auctionId → SnapshotKey` 역색인을 유지하면 더 빠르게 찾을 수 있지만, 현재 cache는 `maximumSize=256`, TTL 500ms로 강하게 제한돼 있다. 작은 탐색 비용을 감수하고 별도 동시 자료구조의 삽입·만료·eviction 일관성 관리 비용을 없앴다.
- **loader 동시성도 의도적으로 제한했다.** 전용 executor를 4 threads로 제한해 서로 다른 cache miss가 Hikari 10개를 독점하지 못하게 했다. 그 대신 서로 다른 key의 miss가 한꺼번에 많이 발생하면 loader queue에서 대기할 수 있다. 이는 DB pool 고갈보다 **backpressure를 선택한 결과**다.
- **하나의 loader 실패가 같은 key의 대기 요청에 함께 전파된다.** 동일 `CompletableFuture`를 공유하는 것이 single-flight의 핵심인 만큼, load가 실패하면 그 순간 합쳐진 요청들도 같은 실패를 받는다. 반대로 실패한 load를 요청마다 독립적으로 재시도해 DB를 다시 폭주시킬 가능성은 줄였다.