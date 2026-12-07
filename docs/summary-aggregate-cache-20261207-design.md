# 요약 집계 캐시 설계

`UsageStore`에 `aggregate` 필드와 `aggregateRecords()`를 둔다. `aggregateRecords()`는 기존 `buildSummary()` 앞부분의 레코드 순회(중복 제거, 시간×소스×모델 버킷, 모델별 합계)를 그대로 수행하고 결과를 `aggregate`에 보관한다. `refresh()`는 파일을 새로 파싱했거나 삭제된 파일을 정리했을 때만 `aggregate`를 비운다. `buildSummary(now)`의 나머지 계산(기간 버킷, KPI, 롤링 윈도우, 비용)은 `now`와 설정에 의존하므로 매번 그대로 계산한다.

최신성: 레코드는 `refresh()`에서만 바뀌므로 캐시 때문에 응답이 늦게 갱신되지 않는다. 캐시된 Map은 `buildSummary()`에서 읽기만 한다.

대안: 요약 JSON 전체를 캐시하는 방법은 `now`에 따라 KPI·롤링 값이 달라져 제외했다.

검증: `npm test`.
