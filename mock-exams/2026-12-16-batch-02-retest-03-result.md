# 2차 모의고사 2세트 재시험 3회 — 2026-12-16 KST

- [기존 고정 출제 세트](2026-12-16-set.json) batch 2 및 원본 169문항 JSON 정답.
- 순차 13/20 (65%)→[최초](2026-12-16-batch-02-result.md) 10/20 (50%)→[재시험 1](2026-12-16-batch-02-retest-01-result.md) 10/20 (50%)→[재시험 2](2026-12-16-batch-02-retest-02-result.md) 13/20 (65%)→**재시험 3: 13/20 (65%)**.
- 직전 대비 정답 유지 13, 오답 유지 7, 개선 0, 새 오답 0. 오답 4개 선택 변경 (140 A→B,112 D→C,74 B→D,104 B→C) 모두 오답. 최초 대비 개선 5, 유지 8, 재오답 2, 반복 오답 5.
- 정규 2차 누적 23/40 (57.5%) 불변, 재시험은 별도.

## 채점표

| Q | 원본 | 최초 | 재시험1 | 재시험2 | 재시험3 | 정답 | 결과 | 순차 |
|---:|---:|---|---|---|---|---|---|---|
| 1 | 83 | A | C | C | C | C | O | O |
| 2 | 63 | C | A | C | C | C | O | O |
| 3 | 106 | B | B | B | B | B | O | X |
| 4 | 21 | D | D | A | A | A | O | O |
| 5 | 79 | A | C | A | A | A | O | O |
| 6 | 58 | D | D | D | D | D | O | O |
| 7 | 145 | D | D | C | C | B | X | X |
| 8 | 91 | C | D | D | D | D | O | O |
| 9 | 76 | A | C | A | A | B | X | X |
| 10 | 131 | D | D | D | D | D | O | O |
| 11 | 140 | D | D | A | B | D | X | O |
| 12 | 112 | C | D | D | C | B | X | X |
| 13 | 74 | C | A | B | D | C | X | X |
| 14 | 104 | B | B | B | C | D | X | X |
| 15 | 38 | B | D | B | B | B | O | O |
| 16 | 34 | A | C | D | D | C | X | O |
| 17 | 87 | D | A | A | A | A | O | X |
| 18 | 160 | B | B | B | B | B | O | O |
| 19 | 50 | C | D | D | D | D | O | O |
| 20 | 72 | B | D | B | B | B | O | O |

## 오답 7문항
- Q7 원본 145 (C→B): Ownership Boundaries / Shared Contract — 사전 책임 및 인터페이스 정의. C 순차 실행은 동일 파일 및 불일치 계약의 문제 자체를 제거하지 못한다. A 주석/전체 접근과 D 사후 패치 선택도 예방 아님. B 위임 전 소유권·공유 이벤트 계약·산출물. Keywords: both modify, incompatible assumptions, before delegating.
- Q9 원본 76 (A→B): Explicit Context Passing — B 코디네이터가 실제 조사 결과를 synthesis prompt에 주입. A 콜백용 tool definitions는 정보 그 자체 아님, C context 자동 상속 없음, D 공유 저장소는 별도 구성 전제. Keywords: complete findings, directly in prompt, context isolation.
- Q11 원본 140 (B→D): Incremental Exploration — D Grep으로 인증 진입점 검색, Read 후 import/call을 점진적으로 추적. B 전체 auth/login/permission/token 파일 읽기는 과도하고 누락 가능, A 모든 서비스 병렬 탐색도 비효율, C 사용자에게 파일 우선순위 부담. Keywords: entry points, follow imports, incrementally, context limits.
- Q12 원본 112 (C→B): Stateless Messages API — B 후속 API 요청에 conversation history 미전달. C 검증 툴이 상태 초기화한다는 근거 없음, A 기억 지시는 없는 데이터 복원 못함, D 두 턴 제한은 존재 근거 없음. Keywords: earlier exchange never happened, subsequent API requests.
- Q13 원본 74 (D→C): Source Precedence — C 알려진 신뢰성 90%인 상세 표를 우선하도록 지시하면서 단일값 schema 유지. D 모든 충돌 수동검토는 불필요, A 배열로 계약 변경, B 전량 거절도 과도. Keywords: single field, historical analysis, take precedence.
- Q14 원본 104 (C→D): Stratified Random Sampling — D 고확신 결과를 층화 무작위 표본 검토하여 오류율과 새로운 패턴 추적. C threshold 하향은 검토 대상을 오히려 줄임, B 알려진 패턴 규칙만 적용, A 재추출이 함께 오류낼 수 있음. Keywords: high-confidence, sustainable, measure over time, novel pattern.
- Q16 원본 34 (D→C): Batch Adoption / Latency Tolerance — C 24시간 후에도 피드백이 실제 조치 가능한지가 핵심. D near-instant latency는 batch 도입의 실제 지연 조건과 다름. A 순서 문제는 custom_id, B 단일요청 구조는 부차적. Keywords: most determines, non-blocking, remains actionable.

## 반복 취약 및 복습 우선순위
- 4회 연속 모의 오답 + 순차 오답: 145,76,112,104. 74는 최초 모의 정답 후 재시험 세 번 연속 오답.
- 140,34는 재시험 2·3회 연속 오답. 원본 34는 1차 6번과 동일 계열.
- 먼저 구체적 요구조건을 읽고 기술적으로 가능한 일반론보다 가장 직접적인 해결책 선택. 같은 오답만 반복하기보다는 7개 개념의 대조 학습 권장.
- 다음: 2차 3세트 (미응시), 기존 고정 출제 순서 유지.
