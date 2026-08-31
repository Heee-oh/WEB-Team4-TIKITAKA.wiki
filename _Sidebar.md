### 🏠 [Home](Home)

**1. 프로젝트**
- [프로젝트 개요와 MVP](프로젝트-개요와-MVP)
- [기능 소개 및 사용자 흐름](기능-소개-및-사용자-흐름)
- [의사결정과 정책](의사결정과-정책)
- [디자인 시트](디자인-시트)
- [이슈 관계도](이슈-관계도)

**2. 설계**
- [시스템 아키텍처](시스템-아키텍처)
- [백엔드 아키텍처](백엔드-아키텍처)
- [프론트엔드 아키텍처](프론트엔드-아키텍처)
- [데이터 모델과 ERD](데이터-모델과-ERD)
- [상태 전이도](상태-전이도)
- [상태 전이표](상태-전이표)
- [행위표](행위표)
- [API 가이드](API-가이드)

**3. 인프라**
- [CI, CD, 배포환경, 인프라](CI,-CD,-배포환경,-인프라)

**4. 기술적 도전**
- [[김근성] 세션 고정·자격 변경·탈취 지속성까지 고려한 세션 인증 설계](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-세션-고정·자격-변경·탈취-지속성까지-고려한-세션-인증-설계)
- [[전원] presignedURL orphan 정책](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B전원%5D-presignedURL-orphan-정책)
- [[허찬욱] MySQL n‐gram FULLTEXT 검색 검토 및 미도입 결정](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-MySQL-n‐gram-FULLTEXT-검색-검토-및-미도입-결정)
- [[허찬욱] 목록 조회 트랜잭션 제거 검토 — 측정 후 미채택 (Hikari Acquire 686.9ms → 95.5ms)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-목록-조회-트랜잭션-제거-검토-—-측정-후-미채택-(Hikari-Acquire-686.9ms-→-95.5ms))
- [[허찬욱] 목록 COUNT 병목 개선 — 캐시 반려](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-목록-COUNT-병목-개선-—-캐시-반려)
- [[허찬욱] presingedURL put 과정 학습](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-presingedURL-put-과정-학습)
- [[노승억]  장애 처리 구현에 대해 ‐ 세션 스토리지 Redis 이관](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B%EB%85%B8%EC%8A%B9%EC%96%B5%5D-%EC%9E%A5%EC%95%A0-%EC%B2%98%EB%A6%AC-%EA%B5%AC%ED%98%84%EC%97%90-%EB%8C%80%ED%95%B4-%E2%80%90-%EC%84%B8%EC%85%98-%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80-Redis-%EC%9D%B4%EA%B4%80)

**5. 성능개선, 트러블 슈팅**
<details>
<summary>📋 경매 목록 조회(접기/펼치기)</summary>

- [[허찬욱] 20만 건 부하테스트 직후 JVM OOM — 대량 조회 메모리 병목 분석](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-20만-건-부하테스트-직후-JVM-OOM-—-대량-조회-메모리-병목-분석)
- [[김근성] Top‐K 알고리즘 도입을 통한 가격순 정렬 개선 (45s → 20s)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-Top‐K-알고리즘-도입을-통한-가격순-정렬-개선-(45s-→-20s))
- [[허찬욱] 하향경매 낮은 가격순 Top‐K 조회 최적화 (p99 약 21s → 33ms)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-하향경매-낮은-가격순-Top%E2%80%90K-조회-최적화-(p99-약-21s-→-33ms))
- [[허찬욱] 최신·마감임박순 정렬 병목 개선 — 필터 미기여 인덱스 교체 (p95 27.7s → 26.7ms)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-최신·마감임박순-정렬-병목-개선-—-필터-미기여-인덱스-교체-(p95-27.7s-→-26.7ms))
- [[허찬욱] 추천순 JOIN·GROUP BY 병목 개선 — bid_count 반정규화 (403ms → 0.4ms)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-추천순-JOIN·GROUP-BY-병목-개선-—-bid_count-반정규화-(403ms-→-0.4ms))
- [[허찬욱] 하향 가격 정렬 1,000 RPS 병목 개선 — 30초 세대 스냅샷 (16.5s → 2.74ms)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B허찬욱%5D-하향-가격-정렬-1,000-RPS-병목-개선-—-30초-세대-스냅샷-(16.5s-→-2.74ms))


</details>


<details>
<summary>📡 실시간 SSE(접기/펼치기)</summary>

- [[김근성] SSE의 DB 커넥션 수명 결합 문제 해결](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-SSE의-DB-커넥션-수명-결합-문제-해결)
- [[김근성] Caffeine Single‐flight로 SSE 연결 폭주 개선 (25.83s → 4.73s)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-Caffeine-Single‐flight로-SSE-연결-폭주-개선-(25.83s-→-4.73s))
- [[김근성] 반정규화, 커버링 인덱스로 SSE 초기 스냅샷 개선 (p95 5.508s → 2.931ms - Drop 2,454 → 0)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-반정규화,-커버링-인덱스로-SSE-초기-스냅샷-개선-(p95-5.508s-→-2.931ms---Drop-2,454-→-0))
- [[김근성] 27회의 부하 테스트를 통한 SSE 병목 분리와 안정성 검증](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-27회의-부하-테스트를-통한-SSE-병목-분리와-안정성-검증)

</details>


<details>
<summary>⚡ 입찰·즉시구매 동시성(접기/펼치기)</summary>

- [[노승억] 동시성 1. 입찰 처리량은 왜 240 RPS에서 멈추는가](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B노승억%5D-동시성-1.-입찰-처리량은-왜-240-RPS에서-멈추는가)
- [[노승억]  동시성 2. Redis 원자적 필터, 무엇이 풀리고 무엇이 안 풀렸나](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B노승억%5D--동시성-2.-Redis-원자적-필터,-무엇이-풀리고-무엇이-안-풀렸나)
- [[노승억] 동시성 3. 입찰의 성공 실패 판정을 Redis로 이관하게 된다면 응답속도는 얼마나 개선이 될까?](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B노승억%5D-동시성-3.-입찰의-성공-실패-판정을-Redis로-이관하게-된다면-응답속도는-얼마나-개선이-될까%3F)
- [[노승억]  잠금 순서 정렬로 통제할 수 있는 락과 그렇지 않은 락](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B노승억%5D--잠금-순서-정렬로-통제할-수-있는-락과-그렇지-않은-락)
- [[전원] 즉시구매 동시성 선택과 AI 코드 개선](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B전원%5D-즉시구매-동시성-선택과-AI-코드-개선)

</details>


<details>
<summary>🏁 경매 마감·정산(접기/펼치기)</summary>

- [[김근성] 실행계획·인덱스·데이터 분포로 경매 마감 SQL 병목 추적 (5,001만 행 → 1만 행)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-실행계획·인덱스·데이터-분포로-경매-마감-SQL-병목-추적-(5,001만-행-→-1만-행))
- [[김근성] 단건 정산에서 Native Set‐based 정산까지 (21.15s → 1.05s)](https://github.com/softeerbootcamp-8th/WEB-Team4-TIKITAKA/wiki/%5B김근성%5D-단건-정산에서-Native-Set‐based-정산까지-(21.15s-→-1.05s))

</details>
