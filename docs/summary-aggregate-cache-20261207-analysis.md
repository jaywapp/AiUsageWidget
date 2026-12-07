# 요약 집계 캐시 분석

orchestrator: Claude

요청: 허브 성능 점검 과업(2026-12-07)에서 동작을 바꾸지 않는 확실한 성능 개선만 적용한다. 질문 없이 진행하라는 지시를 적용한다.

현재 상태와 근거: `server.js`의 `/api/summary`는 요청마다 `UsageStore.buildSummary()`를 호출한다. `buildSummary()`는 매번 모든 레코드를 순회하며 중복 제거 Set과 시간×소스×모델 버킷을 새로 만든다(`lib/store.js`). 레코드는 `refresh()`가 파일을 다시 읽을 때만 바뀌는데, 위젯의 주기 조회와 생존 확인(`IsServerAliveAsync`), 대시보드, SSE 갱신이 모두 같은 엔드포인트를 부른다. 레코드 순회 결과는 `now`와 무관하다.

범위: `lib/store.js`의 레코드 순회 결과를 파일이 바뀔 때까지 재사용한다. 비범위: 파일 증분 파싱, 응답 형식, UI, 의존성, 배포.

완료 기준: `buildSummary()` 반환값이 변경 전과 같고 기존 테스트가 통과한다.

가정: `fileCache`는 `refresh()`로만 갱신한다. `refresh()` 밖에서 `fileCache`를 직접 바꾸는 코드는 첫 `buildSummary()` 호출 이전에만 있다(`test/store-resilience.test.js`).
