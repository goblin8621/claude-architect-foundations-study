# 2차 모의고사 2세트 결과 — 2026-12-16 KST

- 출제 기준: [2026-12-16-set.json](2026-12-16-set.json) batch 2 및 [원본 169문항](../question-bank/README.md).
- 실제 제출 20/20, **10/20 (50%)**, 오답 10. 2차 누적 **23/40 (57.5%)**, 전체 점수 미확정.
- 동일 20문항 순차 13/20→10/20 (-3문항/-15%p). 정답 유지 8, 개선 2, 재오답 5, 반복 오답 5.
- 1차 37/60 (61.7%)와 순차 97/169는 별도 유지. 3세트 만점 시 최대 43/60 (71.7%), 학습 목표 80%는 이번 회차 달성 불가. 1차 점수 37/60 동률에는 14/20, 초과에는 15/20 필요.
- 원본 106과 160은 동일 문구의 별도 번호; 고정 출제/점수 기준에 따라 둘 다 집계. 독립 평가 표본으로 해석 시 중복 유의.

## 답안 및 채점표

| Q | 原No. | 사용자 | 정답 | 결과 | 순차 | 대표 개념 |
|---:|---:|---|---|---|---|---|
| 1 | 83 | A | C | X | O | Tool Description |
| 2 | 63 | C | C | O | O | Strict Tool Use |
| 3 | 106 | B | B | O | X | Subagent Invocation Permission |
| 4 | 21 | D | A | X | O | Independent Review / Context Bias |
| 5 | 79 | A | A | O | O | Structured Provenance |
| 6 | 58 | D | D | O | O | Few-shot Normalization |
| 7 | 145 | D | B | X | X | Ownership Boundaries / Shared Contract |
| 8 | 91 | C | D | X | O | Project-scoped Skills |
| 9 | 76 | A | B | X | X | Explicit Context Passing |
| 10 | 131 | D | D | O | O | Uncertainty Preservation |
| 11 | 140 | D | D | O | O | Incremental Exploration |
| 12 | 112 | C | B | X | X | Stateless Messages API |
| 13 | 74 | C | C | O | X | Source Precedence |
| 14 | 104 | B | D | X | X | Stratified Random Sampling |
| 15 | 38 | B | B | O | O | Adaptive Task Decomposition |
| 16 | 34 | A | C | X | O | Batch Adoption / Latency Tolerance |
| 17 | 87 | D | A | X | X | Validation Feedback Loop |
| 18 | 160 | B | B | O | O | Subagent Invocation Permission |
| 19 | 50 | C | D | X | O | Precise Edit / Unique Anchor |
| 20 | 72 | B | B | O | O | Schema + Normalization Instructions |

## 문항별 해설 및 중요 영어 표현

원본 ko.explanation 기반 요약 및 선택지별 추가 비교. 학습자 실제 의도 단정하지 않음.

### Q01 · 원본 83 — A→C (오답)

**Tool Description** — C: 언제 범용 조작보다 전문 도구가 적절한지, 예상 입력/출력과 사용 조건을 명확히 설명. A: 분류기 추가는 직접적 원인 해결보다 복잡. B: specialized tool 미사용을 방치. D: Write 제거는 필요 기능 제한, 설명 문제 미해결.

- 주요 영어: connected and healthy, minimal description, adoption, preferable to
- 복습: 서버 연결 정상이며 설명 미흡이라는 근본 원인보다 별도 라우팅을 선택.

### Q02 · 원본 63 — C→C (정답)

**Strict Tool Use** — C: input_schema + strict tool use로 도구 입력을 스키마에 맞도록 제약. A: 자연어 지침은 보장 부족. B: regex는 구조/타입 보장 못함. D: 사후 재시도 비용/실패 가능.

- 주요 영어: cannot be parsed, valid JSON, schema-compliant, strict tool use

### Q03 · 원본 106 — B→B (정답)

**Subagent Invocation Permission** — B: AgentDefinition은 역할 설정, allowedTools에 Agent(구 Task) 필요. A: 정의가 이미 있어 설명 부족이 직접 원인 아님. C: 컨텍스트 격리는 호출 자체 부재 원인 아님. D: max_tokens 잘림 증거 없음.

- 주요 영어: configured, no subagent execution, invoke, spawn, allowedTools

### Q04 · 원본 21 — D→A (오답)

**Independent Review / Context Bias** — A: 동일 세션 구현자의 기존 추론과 가정이 자기 검토에 편향을 만들 수 있음. B: CI 프롬프트 더 구체적이라는 근거 없음. C: 접근 범위 차이 근거 없음. D: 컨텍스트 가득 찼다는 근거 없음.

- 주요 영어: same session, separate review, prior reasoning, question its own decisions
- 복습: 컨텍스트 보존으로 인한 자기검토 편향과 용량 부족을 구분.

### Q05 · 원본 79 — A→A (정답)

**Structured Provenance** — A: 각 단계의 구조화된 요약과 source metadata, claim-source mapping 유지. B: 전체 원시 결과 비효율. C: 인라인 산문 인용보다 구조화 매핑이 신뢰성 높음. D: 사후 재검색은 오류/비용 위험.

- 주요 영어: source attribution, metadata lost, structured data, citations

### Q06 · 원본 58 — D→D (정답)

**Few-shot Normalization** — D: 표준화된 완전한 input-output 예시로 의미적 추출 정책 제시. A: temperature 0도 의미 정책 보장 못함. B: 모델 업그레이드는 원인 미해결. C: required만으로 정확한 표준값 추출 보장 못함.

- 주요 영어: inconsistently, standardized, complete input-output pairs

### Q07 · 원본 145 — D→B (오답)

**Ownership Boundaries / Shared Contract** — B: 위임 전 책임·파일 소유권 경계와 공통 이벤트 계약 및 산출물 정의. A: 전체 접근+주석은 충돌을 예방하지 못함. C: 순차 실행만으로 공유 계약 부재 해결 못함. D: 사후 더 완전한 패치 선택은 양쪽 필수 작업을 잃을 수 있음.

- 주요 영어: same middleware, incompatible assumptions, broad instruction, ownership boundaries, deliverables
- 복습: 충돌 원인을 사전 분해/인터페이스 정의로 해결해야 함.

### Q08 · 원본 91 — C→D (오답)

**Project-scoped Skills** — D: 프로젝트 .claude/skills/migrate-component/SKILL.md를 Git에 커밋. A: 사용자별 스킬은 팀 동기화 어려움. B: 공통 CLAUDE.md는 온디맨드 스킬과 다름. C: skillOverrides는 원본 문제에서 적절한 등록 방법 아님.

- 주요 영어: every developer, stay in sync, project root, version control
- 복습: 공유 범위/재사용 목적을 먼저 확인.

### Q09 · 원본 76 — A→B (오답)

**Explicit Context Passing** — B: 앞선 두 에이전트의 발견을 synthesis 호출 프롬프트에 명시적 전달. A: 콜백을 통한 요청은 불필요한 추가 구조. C: 자동 상속 없음. D: 공유 저장소는 대규모 자료 등에서 가능하나 별도 저장/조회 구성이 없는 문제에서는 직접 전달이 정답.

- 주요 영어: complete findings, directly in prompt, spawn, context inheritance
- 복습: 컨텍스트 전달은 코디네이터 책임; 도구 정의만 전달해서는 데이터가 전달되지 않음.

### Q10 · 원본 131 — D→D (정답)

**Uncertainty Preservation** — D: 확립/상충 결과 분리, 각 출처의 불확실성·방법론·근거 보존. A: 다른 방법론을 확신도 가중 평균하는 것은 근거 부족. B: 불확실성 필터 제거는 중요 발견 누락. C: 두 출처 확인 필수는 고유 근거 배제 가능.

- 주요 영어: conflicting, contested, confidence interval, methodology, supporting evidence

### Q11 · 원본 140 — D→D (정답)

**Incremental Exploration** — D: Grep 진입점 → Read → import/call 따라 점진 탐색. A: 모든 서비스 병렬 탐색은 불필요한 범위/토큰. B: 모든 키워드 파일 읽기는 관련도 낮은 자료 포함. C: 사용자에게 핵심 파일 선정 부담.

- 주요 영어: entry points, follow imports, incrementally, context limits

### Q12 · 원본 112 — C→B (오답)

**Stateless Messages API** — B: 후속 API 요청에 대화 기록 미전달. A: 기억 지시만으로 없는 데이터 복원 불가. C: 툴 내부 상태 초기화 증거 없음. D: 기본 2턴 기억 제한이라는 근거 없음.

- 주요 영어: conversation history, subsequent API requests, earlier exchange, stateless
- 복습: 이전 대화가 없는 것처럼 행동하면 요청 메시지 상태 확인.

### Q13 · 원본 74 — C→C (정답)

**Source Precedence** — C: 검증된 상세 표를 우선하는 지시와 단일값 스키마 유지. A: 배열로 바꾸면 기존 downstream 계약 변경. B: 모든 충돌 거절은 과도. D: 모든 충돌 사람 검토는 비용 증가 및 알려진 우선순위 활용 못함.

- 주요 영어: conflicting values, detailed specifications, take precedence, retaining

### Q14 · 원본 104 — B→D (오답)

**Stratified Random Sampling** — D: 높은 확신도 결과도 층화 무작위 표본 검토, 주기적 오류율·신규 패턴 추적. A: 재추출이 동일하게 틀릴 수 있어 정확성 추정 부족. B: 알려진 휴리스틱은 미지 패턴과 대표 오류율 파악 부족. C: threshold를 낮추면 일반적으로 검토 대상 감소, 고확신 오류 측정도 못함.

- 주요 영어: high-confidence errors, sustainable, over time, stratified sampling, novel pattern
- 복습: 기존 오류 패턴만 찾는 것과 모집단 오류율을 측정하는 것을 구분.

### Q15 · 원본 38 — B→B (정답)

**Adaptive Task Decomposition** — B: Glob/Grep로 탐색→영향도 우선순위 계획→새 의존성에 맞춰 수정. A: 동일 노력 배분은 위험/영향 무시. C: 모든 파일 선행 읽기 비효율. D: 알파벳 순은 우선순위 근거 없음.

- 주요 영어: open-ended, heavily-coupled, high-impact, revise dependencies

### Q16 · 원본 34 — A→C (오답)

**Batch Adoption / Latency Tolerance** — C: 지연된 리뷰 피드백이 여전히 조치 가능한지 평가. A: 순서 바뀜은 custom_id로 해결하는 구현 사항. B: 단일 요청 구조는 부차적. D: 거의 즉시 응답 필요성보다 허용 가능한 실제 지연 후 가치가 핵심.

- 주요 영어: non-blocking, most determines, up to 24 hours, remains actionable
- 복습: 1차 원본 6번과 동일 핵심. Batch 도입 여부는 결과 매핑보다 지연 허용/업무 유효성.

### Q17 · 원본 87 — D→A (오답)

**Validation Feedback Loop** — A: 이전 JSON+구체적 validation error+수정 지시를 보내고 재검증. B: temperature 0은 특정 오류 해결 못함. C: 모든 원본 전처리는 구체적 오류 피드백보다 간접적. D: 큰 모델도 명시적 오류 해결을 보장 못함.

- 주요 영어: specific errors, identical failures, follow-up request, correct its output
- 복습: 동일 재시도 아닌 오류 정보 포함 재요청.

### Q18 · 원본 160 — B→B (정답)

**Subagent Invocation Permission** — B: coordinator allowedTools에 Agent(구 Task) 포함. A: 설명이 아닌 호출 권한 문제. C: 컨텍스트 전달과 실제 호출 부재는 별개. D: 출력 잘림 근거 없음.

- 주요 영어: AgentDefinition, no execution, allowedTools
- 복습: 원본 106과 동일 원문으로 고정 번호별 집계 유지.

### Q19 · 원본 50 — C→D (오답)

**Precise Edit / Unique Anchor** — D: 충분한 주변 코드 포함하여 정확히 한 곳에 매칭되는 old_string 사용. A: replace_all은 여러 위치를 변경할 위험. B: 끝에 append는 중간 삽입 요구 불충족. C: 전체 Write는 국소 수정에 불필요하고 동시 변경 손실 위험.

- 주요 영어: unique text, repetitive, intended insertion point, exactly once
- 복습: 고유 매칭 문제가 원인이므로 Edit anchor를 확장하는 것이 직접 해결.

### Q20 · 원본 72 — B→B (정답)

**Schema + Normalization Instructions** — B: strict output schema와 명시적 형식 정규화 규칙을 결합. A: 필드별 호출은 불필요한 비용 및 문맥 손실 가능. C: 다수결로 정규화 규칙 보장 못함. D: 후처리 정규화만으로 구조/의미 추출 계약 보장 부족.

- 주요 영어: inconsistent formatting, strict schema, format normalization

## 오답 분석
- 반복 오답: 145, 76, 112, 104, 87. 순차 정답→오답: 83, 21, 91, 34, 50. 개선: 106, 74.
- 도구 사용/변경 (83,50): healthy+minimal description→tool description 보강; repetitive+unique match→Edit old_string anchor 확장.
- 컨텍스트/에이전트 (21,145,76,112): 동일 세션 자기검토 편향→독립 검토; 구현 충돌→사전 소유권/공유 계약; context isolation→결과 명시 주입; Messages API 기억 부재→대화 이력 전달.
- 품질 관리 (104,87): high-confidence 오류율 및 새로운 패턴 추적→층화 무작위 표본 검토; validation failure의 구체적 오류→오류 피드백 재요청 후 검증.
- 팀 공유 스킬 (91): project repo + .claude/skills/<name>/SKILL.md.
- 비용/지연 (34): batch adoption의 핵심은 피드백 지연 후 조치 가능성. 1차 6번과 동일 계열 반복 오답.
- 다음: 2차 모의고사 3세트 (0/20 제출). 복습 후 고정 JSON 순서대로 출제.

## 쪽집게 영어
| 핵심 표현 | 정답 방향 |
|---|---|
| connected and healthy + minimal description | enhance tool descriptions |
| same session review / separate review catches bugs | independent review, context bias |
| both modify same file / incompatible assumptions | ownership boundaries + shared contract |
| every developer / stay in sync | project skill + version control |
| spawn synthesis / prior findings needed | explicitly pass findings |
| as if earlier exchange never happened | pass conversation history |
| high-confidence errors / over time | stratified random sampling |
| remains actionable / batch processing appropriate | latency tolerance |
| specific validation error / identical failures | retry with validator feedback |
| repetitive patterns / exact unique match | distinctive Edit old_string with surrounding context |
