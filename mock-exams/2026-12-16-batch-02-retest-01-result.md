# 2차 모의고사 2세트 재시험 1회 결과 — 2026-12-16 KST

- 원본: [2026-12-16-set.json](2026-12-16-set.json) batch 2. 원문·순서·선택지·정답 동일.
- [최초 성적](2026-12-16-batch-02-result.md) 10/20 (50%) → 재시험 **10/20 (50%)**, 0문항 변화.
- 동일 20문항의 순차 13/20 (65%)와 최초 모의 10/20 및 재시험 10/20은 별도 기록. 최초 모의 2차 누적 23/40 (57.5%) 유지.
- 정답 유지 5, 개선 5, 최초 정답→재오답 5, 반복 오답 5. 원본 106/160은 동일 문구의 별도 번호로 유지.
- 재시험은 정규 60문항 점수 및 응시 진도에 중복 반영하지 않음.

## 비교 채점표

| Q | 원본 | 최초 답 | 재시험 답 | 정답 | 결과 | 순차 O/X | 주제 |
|---:|---:|---|---|---|---|---|---|
| 1 | 83 | A | C | C | 개선 | O | Tool Description |
| 2 | 63 | C | A | C | 재오답 | O | Strict Tool Use |
| 3 | 106 | B | B | B | 정답 유지 | X | Subagent Invocation Permission |
| 4 | 21 | D | D | A | 반복 오답 | O | Independent Review / Context Bias |
| 5 | 79 | A | C | A | 재오답 | O | Structured Provenance |
| 6 | 58 | D | D | D | 정답 유지 | O | Few-shot Normalization |
| 7 | 145 | D | D | B | 반복 오답 | X | Ownership Boundaries / Shared Contract |
| 8 | 91 | C | D | D | 개선 | O | Project-scoped Skills |
| 9 | 76 | A | C | B | 반복 오답 | X | Explicit Context Passing |
| 10 | 131 | D | D | D | 정답 유지 | O | Uncertainty Preservation |
| 11 | 140 | D | D | D | 정답 유지 | O | Incremental Exploration |
| 12 | 112 | C | D | B | 반복 오답 | X | Stateless Messages API |
| 13 | 74 | C | A | C | 재오답 | X | Source Precedence |
| 14 | 104 | B | B | D | 반복 오답 | X | Stratified Random Sampling |
| 15 | 38 | B | D | B | 재오답 | O | Adaptive Task Decomposition |
| 16 | 34 | A | C | C | 개선 | O | Batch Adoption / Latency Tolerance |
| 17 | 87 | D | A | A | 개선 | X | Validation Feedback Loop |
| 18 | 160 | B | B | B | 정답 유지 | O | Subagent Invocation Permission |
| 19 | 50 | C | D | D | 개선 | O | Precise Edit / Unique Anchor |
| 20 | 72 | B | D | B | 재오답 | O | Schema + Normalization Instructions |

## 반복 오답과 새 오답 해설

GitHub 원본 ko.explanation을 기반으로 요약 및 선택지 비교 추가. 학습자의 실제 생각은 단정하지 않음.

### Q04 · 원본 21 (반복 오답): D→D, 정답 A

**Independent Review / Context Bias** — D는 컨텍스트 윈도우가 가득 찼다고 가정하지만 근거 없다. A는 기존 구현 추론과 가정에 편향되어 자기 결정을 덜 의심하는 현상을 직접 설명. B/C는 제시되지 않은 프롬프트·접근 범위 차이를 가정.

- 영어 단서: same Claude session / separate CI catches bugs / prior reasoning
- 암기: same session 자기검토 문제는 capacity가 아니라 context bias를 우선.

### Q07 · 원본 145 (반복 오답): D→D, 정답 B

**Ownership Boundaries + Shared Contract** — D는 사후 더 완성된 패치 선택으로 양쪽의 필요한 작업이 누락될 수 있음. B는 위임 전 파일/작업 책임, 이벤트 및 인터페이스 계약, 산출물 정의. A 주석·전체 접근은 충돌 방지 부족, C 순차만으로 계약 부재 해결 못함.

- 영어 단서: both modify same middleware / incompatible assumptions / before delegating
- 암기: 겹치는 작업/명명 충돌→사전 책임과 계약 정의.

### Q09 · 원본 76 (반복 오답): A→C, 정답 B

**Explicit Context Passing** — C의 자동 상속은 없다. B는 코디네이터가 실제 조사 결과를 프롬프트에 포함. A 콜백을 추가하면 불필요한 복잡성, D 저장소는 별도 구성과 자료 크기 조건이 필요하며 이 지문은 직접 전달을 묻는다.

- 영어 단서: spawn synthesis subagent / complete findings / context inheritance
- 암기: Agent SDK subagent는 독립 context. 결과를 명시적으로 전달.

### Q12 · 원본 112 (반복 오답): C→D, 정답 B

**Stateless Messages API** — D의 기본 2턴 제한은 근거 없다. B는 후속 요청에 대화 이력이 없는 상황. A 기억 프롬프트로 누락 데이터 복원 불가, C 툴의 상태 삭제 증거 없음.

- 영어 단서: asks name again / earlier exchange never happened / subsequent API requests
- 암기: API 기억 부재→messages 대화 기록과 필요한 tool results 전달.

### Q14 · 원본 104 (반복 오답): B→B, 정답 D

**Stratified Random Sampling** — B는 알려진 비교표·부록만 잡아 새로운 오류 및 모집단 비율 추정에 취약. D는 높은 확신도 결과의 유형별 무작위 표본을 주기적으로 검토. A는 동일 오류 반복 가능, C는 임계값을 낮춰 검토 대상이 오히려 줄어들고 고확신 품질 검증도 안 됨.

- 영어 단서: high-confidence errors / sustainable / measure error rate over time / novel patterns
- 암기: 오류율 추적+새 패턴→대표 표본 검토, 알려진 오류 룰과 구분.

### Q02 · 원본 63 (재오답): C→A, 정답 C

**Strict Tool Use** — 프롬프트에 JSON 예시를 넣는 A는 확률적 지침에 불과하다. C는 input_schema와 strict tool use로 도구 입력의 구조·타입을 직접 제한한다. B 정규식은 추출만 수행, D 재시도는 사후 복구.

- 영어 단서: cannot be parsed / schema-compliant / most reliable
- 암기: 형식 강제 vs 의미 지침 구분.

### Q05 · 원본 79 (재오답): A→C, 정답 A

**Structured Provenance** — C의 텍스트 내 인용도 도움이 되지만 A는 주장·원본 URL/문서/페이지 매핑을 구조화해 에이전트 간 전달 계약을 보존. B는 전체 원시 데이터 전달로 비용 증가, D는 사후 출처 재검색.

- 영어 단서: source attribution / metadata lost / summarization
- 암기: 출처 유실→구조화된 metadata 및 주장별 매핑.

### Q13 · 원본 74 (재오답): C→A, 정답 C

**Source Precedence** — A는 단일값 계약을 배열로 변경하고 선택 책임을 downstream으로 옮긴다. C는 신뢰성이 확인된 상세 표 우선 지시로 단일값 유지. B 거절 및 D 일괄 수동 검토는 과도.

- 영어 단서: conflicting values / single field / detailed table accurate 90%
- 암기: known authoritative source + retain schema→precedence rule.

### Q15 · 원본 38 (재오답): B→D, 정답 B

**Adaptive Task Decomposition** — D는 알파벳순으로 시작해 중요도/위험을 고려 못함. B는 Glob/Grep 탐색 후 고결합·고영향 모듈 우선 계획과 동적 수정. A 동일 배분, C 전체 읽기는 비효율.

- 영어 단서: open-ended / unspecified priority / high-impact / revise dependencies
- 암기: 미정의 우선순위→explore, prioritize, adapt.

### Q20 · 원본 72 (재오답): B→D, 정답 B

**Schema + Normalization Instructions** — D는 원문 그대로 추출한 뒤 형식 정규화만 적용하여 추출 단계의 구조·타입 계약과 의미 처리 규칙을 함께 보장하지 못한다. B는 스키마와 명시적 정규화 지시 결합. A 필드별 호출은 불필요, C 다수결은 품질 보장 아님.

- 영어 단서: structured JSON / inconsistent formatting / strict schema
- 암기: 구조와 의미 표준화 동시 요구→schema + prompt normalization; 결정론적 후처리 자체는 유용한 보완.

## 개선 사항
- 83 Tool Description
- 91 Project Skill + Git
- 34 Batch Latency Tolerance
- 87 Validation Feedback Loop
- 50 Unique Edit Anchor
- 유지: 106, 58, 131, 140, 160.
- 순차부터 최초·재시험까지 3회 연속 오답: 145, 76, 112, 104. 21은 순차 정답 후 모의 두 번 모두 오답.
- 다시 틀린 63·79·74·38·72의 공통 취약점: 구체적 요구와 제약을 놓치고 일반적으로 가능한 다른 해결책 선택.
- 핵심: 가장 직접적인 해결책 선택; 불필요한 인프라를 우선하지 않기. 근거가 없는 환경/기능 제한을 가정하지 않기. 스키마 구조 강제와 의미 규칙 구분, 세션 컨텍스트와 API history, 명시적 위임 컨텍스트 구분.

## 다음
2차 모의고사 3세트 (0/20 제출). 최초 2차 누적 23/40 그대로 유지하고 재시험은 독립 복습 기록으로 보존.