
## 1. 요약

경매 제목 검색은 기존에 `LIKE '%keyword%'` 방식으로 구현되어 있었다. 결과가
없거나 희귀한 검색어에서는 많은 후보를 검사할 수 있어 MySQL n-gram
FULLTEXT를 대안으로 검토했다.

여러 검색 기술을 비교한 결과, 별도 인프라 없이 역색인을 사용할 수 있는
MySQL n-gram을 1차 실험 대상으로 선택했다. 희귀 검색어에서는 성능이
개선됐지만 고빈도 검색에서는 오히려 느려졌고, 측정 과정에서 MySQL OOM도
관찰됐다.

따라서 실험 커밋은 `dev/main`에 병합하지 않고 기존 LIKE 검색을 유지하기로
했다.

## 2. 기존 검색의 문제

기존 제목 검색은 QueryDSL에서 양쪽 와일드카드를 붙여 처리한다.

```java
String pattern = "%" + AuctionListKeywordEscaper.escape(keyword) + "%";
return title.like(pattern, AuctionListKeywordEscaper.LIKE_ESCAPE);
```

```sql
WHERE title LIKE '%검색어%'
```

제목 검색은 다음 조건들과 하나의 predicate로 결합된다.

- 경매 시작 시각
- 활성·종료 상태
- UP/DOWN 경매 유형
- 카테고리
- 추천·최신·마감임박 등의 정렬 조건

경매 유형이 지정되지 않으면 UP/DOWN을 나누고, 상태 조건도 여러 분기로
나누어 후보를 조회한다. 따라서 하나의 검색 요청에서 동일한 제목 조건이 여러
후보 쿼리에 포함될 수 있다.

최초 LIKE 구현:

```text
2ad0a08951b797e18e18ac5071c85d0a1c230dfa
feat: QueryDSL 경매 목록 조회 구현 (#166)
```

## 3. 검색 기술 대안 검토

당시 요구사항은 30자 이내 경매 제목의 부분 문자열 검색이었다.

오타 교정, 형태소 분석, 자동완성, 동의어, 복합 랭킹은 범위에 포함되지
않았다. 이 조건을 기준으로 다음 방식을 비교했다.

| 방식 | 장점 | 한계 | 판단 |
| --- | --- | --- | --- |
| 기존 `LIKE '%keyword%'` | 구현이 단순하고 기존 검색 의미 유지 | 결과가 적을수록 많은 후보를 검사할 수 있음 | 기준선 |
| B-Tree prefix 검색 | `LIKE 'keyword%'`에서 인덱스 활용 가능 | 제목 중간 단어 검색 불가 | 제외 |
| 한글 자모 분해 | 초성·자모 검색 지원 가능 | 정규화 방식일 뿐 인덱싱 문제를 해결하지 않음 | 요구사항 밖 |
| 별도 n-gram 매핑 테이블 | 토큰과 경매 ID를 직접 제어 가능 | 토큰 동기화, 교집합, 삭제, backfill을 직접 구현해야 함 | 제외 |
| 검색 결과 캐시 | 반복되는 인기 검색어에 효과적 | 희귀어·0건 검색의 첫 요청을 개선하지 못함 | 보조 수단 |
| Elasticsearch/OpenSearch | 오타, 자동완성, 형태소 분석, 다중 필드 검색에 유리 | 별도 클러스터와 데이터 동기화 체계 필요 | 보류 |
| MySQL n-gram FULLTEXT | 기존 MySQL 안에서 역색인 사용, 별도 동기화 불필요 | 인덱스 저장·쓰기 비용, 고빈도 후보 정렬 비용 | 1차 실험 선택 |

### Elasticsearch를 바로 선택하지 않은 이유

Elasticsearch를 도입하려면 검색 기능 외에도 다음 운영 요소가 필요하다.

현재 요구사항은 제목 한 필드의 부분 검색이었다. 따라서 당시에는 프로젝트 규모와 남은 개발 기간에 비해 Elasticsearch를 안정적으로 도입하고
운영하기 위한 학습 비용이 컸다. 짧은 기간 안에 검색엔진의 색인 구조,매핑·분석기, 데이터 동기화, 장애 복구까지 새로 학습하고 검증하면 제목 검색
한 기능에 과도한 시간을 사용하고 다른 핵심 기능의 완성도를 떨어뜨릴 위험이 있었다.

따라서 오타 교정이나 형태소 분석 같은 전문 검색 기능이 아직 필요하지 않은 단계에서는 Elasticsearch를 도입하지 않고, 팀이 이미 운영하고 있는 MySQL안에서 역색인을 제공하는 n-gram FULLTEXT를 먼저 검증하기로 했다. 이는 Elasticsearch의 성능이나 기능이 부족해서가 아니라, 당시 프로젝트의 범위·일정과 팀의 학습·운영 여력을 고려한 선택이었다.

## 4. MySQL n-gram 실험

다음 커밋에서 n-gram 검색을 구현했다.

```text
a439469b35aa6a609a9544368270c4216c09d421
2026-08-18
feat: 경매 제목 n-gram 검색 실험 및 결과 기록 (#999998)
```

### FULLTEXT 인덱스

Flyway V18 migration으로 제목에 n-gram FULLTEXT 인덱스를 추가했다.

```sql
SET SESSION innodb_ft_enable_stopword = OFF; --불용어제외 중지

CREATE FULLTEXT INDEX idx_auction_title_ngram
    ON auction (title)
    WITH PARSER ngram;
```

MySQL 실행 설정에는 다음 값을 사용했다.

```yaml
command:
  - --ngram-token-size=2
  - --innodb-buffer-pool-size=256M
```

### QueryDSL에서 MATCH 사용

Hibernate `FunctionContributor`를 통해 `MATCH ... AGAINST`를 등록했다.

```java
registerPattern(
        "match_against_boolean",
        "match (?1) against (?2 in boolean mode)",
        ...
);
```

검색 정확성을 기존 LIKE와 최대한 동일하게 유지하기 위해 `MATCH + LIKE`를
함께 사용했다.

```java
BooleanExpression exactContains =
        title.like(pattern, AuctionListKeywordEscaper.LIKE_ESCAPE);

NumberExpression<Double> fullTextScore = Expressions.numberTemplate(
        Double.class,
        "function('match_against_boolean', {0}, {1})",
        title,
        AuctionListFullTextQuery.from(keyword).value()
);

return fullTextScore.gt(0.0).and(exactContains);
```

`MATCH`가 역색인으로 후보를 찾고, LIKE가 기존 부분 문자열 의미를 최종
확인하는 구조다.

### 실험 범위 제한

변경 원인을 분리하고 최악의 검색 경로가 다시 나타나는 것을 방지하기 위해
다음 제약을 적용했다.

- 검색어 길이: 2~30자
- 한 글자 검색: HTTP 400
- 지원 정렬: 추천, 최신, 마감임박
- 검색 중 가격순 정렬: 제외
- FULLTEXT feature flag: 기본값 OFF

```yaml
fulltext-enabled: ${AUCTION_SEARCH_FULLTEXT_ENABLED:false}
```

## 5. 성능 측정

### 데이터 조건

로컬 합성 데이터는 다음과 같이 생성되도록 작성되어 있었다.

- 전체 경매 1,000,000건
- 활성 경매 300,000건
- UP/DOWN 각 500,000건
- 활성 UP/DOWN 각 150,000건
- 제목: `load-auction-000000`부터 `load-auction-999999`

성능 측정 당시 빈도 조회에서도 활성 UP/DOWN 각 150,000건이 확인됐다.

다만 seed 전체가 성공했다는 최종 실행 로그는 보존되지 않았다. 또한 합성
제목은 실제 서비스의 한글 단어 분포를 대표하지 않는다.

### 결과

아래 값은 최신순 검색에서 UP/DOWN 분기를 순차 실행한 시간을 합산한 값이다.

각각 한 번의 warm `EXPLAIN ANALYZE` 결과이며 평균이나 p95/p99가 아니다.

| 검색어 | 활성 매칭 | 기존 LIKE | MATCH + LIKE |
| --- | ---: | ---: | ---: |
| `zzzz` | 0건 | 1,045ms | 0.030ms |
| 단일 제목 숫자 | 2건 | 1,097ms | 5.26ms |
| `9999` | 57건 | 1,148ms | 6.83ms |
| `99` | 11,073건 | 826ms | 384ms |
| `load` | 300,000건 | 803ms | 2,491ms |

후보 빈도에 따라 결과가 명확하게 갈렸다.

- 결과 없음·희귀 검색: FULLTEXT가 크게 개선
- 약 1만 건 규모의 중빈도 검색: FULLTEXT가 개선
- 활성 경매 전체와 일치하는 고빈도 검색: FULLTEXT가 더 느림

`load` 검색에서는 FULLTEXT posting 후보가 매우 많고, 이를 상태·유형
조건으로 필터링한 뒤 `created_at`, `id` 같은 기존 정렬 기준으로 정렬해야
했다. `LIMIT 16`이 있어도 FULLTEXT 후보 생성과 정렬 비용이 충분히 줄어들지
않았다.

## 6. 안정성 문제

UP/DOWN·상태 분기를 하나의 FULLTEXT 쿼리로 통합할 수 있는지 확인하기 위해
여러 `EXPLAIN ANALYZE`를 순차 실행했다.

해당 실행 시간대에 Docker Desktop VM에서 global OOM이 발생했다.

Docker VM kernel 로그:

```text
global_oom
task=mysqld
Out of memory: Killed process 1152 (mysqld)
anon-rss:7060880kB
exitCode:137
```

확인된 내용:

- Docker VM RAM: 8GiB
- OOM 당시 `mysqld` 익명 RSS: 약 6.73GiB
- 남은 swap: 128kB
- Docker 수동 재시작 아님
- `unless-stopped` 정책에 따라 MySQL 컨테이너 자동 재시작

재시작 후 고빈도 FULLTEXT `EXPLAIN FORMAT=TREE`를 한 번 확인했을 때도 다음
메모리 증가가 기록됐다.

```text
docker stats:
877.4MiB → 2.956GiB

cgroup memory.current:
1,577,627,648 → 3,844,329,472 bytes
증가량 약 2.11GiB
```

다만 general/slow query log가 남아 있지 않아 다음은 확정할 수 없다.

- OOM 순간 실행 중이던 단일 SQL
- 특정 SQL 하나가 사용한 정확한 메모리
- MySQL 내부 메모리 항목별 기여도

따라서 결론은 다음 범위로 제한한다.

> 고빈도 FULLTEXT 실행 계획을 연속으로 측정하던 중 MySQL 프로세스가 Docker
> VM global OOM으로 종료됐다. 정확히 어떤 단일 SQL이 OOM 임계점을 넘겼는지는
> 확인하지 못했다.

## 7. 최종 결정

MySQL n-gram FULLTEXT는 희귀 검색에서는 효과가 있었지만 다음 문제가
확인됐다.

- 검색어 빈도에 따른 성능 편차가 큼
- 고빈도 검색에서 기존 LIKE보다 느림
- FULLTEXT 후보와 기존 정렬 조건의 결합 비용
- 고빈도 실행 계획 측정 중 DB 안정성 위험
- feature flag를 꺼도 FULLTEXT 인덱스의 저장 및 쓰기 비용은 남음

이에 따라 실험 커밋을 `dev`와 `main`에 병합하지 않고 기존 LIKE 검색을
유지하기로 했다.

```text
실험 commit:
a439469b35aa6a609a9544368270c4216c09d421

현재 origin/dev:
412190dc72c6651e2eaec8ec12d9d55927b65227

현재 origin/main:
ae655ec2c3529f2519b233dfdd931f2ac9cf11a5
```