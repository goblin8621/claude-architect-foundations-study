# 1차 모의고사 · 2세트 결과

- 예정일 2026-12-15 / 실제 응시·채점일 2026-12-16 (KST)
- 원본: [고정 출제 세트](2026-12-15-set.json), question-bank 원본 answer 필드
- 12/20 (60%), 오답 8. 1세트 11/20 (55%), 2세트 +1문항/+5%p.
- 회차 누적 23/40 (57.5%), 미응시 20개 제외; 60문항 총점 미확정. 3세트 만점 시 43/60 (71.7%). 기존 80% 목표는 이번 회차에서 달성 불가능하나 학습은 지속.
- 제출 답안: 1.B 2.D 3.C 4.A 5.C 6.A 7.D 8.A 9.B 10.C 11.A 12.B 13.C 14.A 15.D 16.C 17.A 18.B 19.C 20.A
- 다음: 1차 모의고사 3세트 (0/20 제출), 취약 개념 복습 후 진행.

| 세트 번호 | 원본 번호 | 제출 | 정답 | 정오 | 순차 풀이 정오 | 핵심 개념 |
|---|---:|:---:|:---:|:---:|:---:|---|
| Q01 | 9 | B | A | X | X | Segmented Evaluation / Release Gates |
| Q02 | 153 | D | D | O | O | Selective Batch Recovery / Chunking |
| Q03 | 136 | C | C | O | O | Content-aware Synthesis |
| Q04 | 2 | A | A | O | O | Parallel Tool Calls |
| Q05 | 82 | C | D | X | X | Prompt Caching / TTL |
| Q06 | 17 | A | A | O | O | Path-scoped Rules |
| Q07 | 8 | D | B | X | O | Tool Consolidation / Semantic Overlap |
| Q08 | 43 | A | B | X | O | Message Batches / Per-token Discount |
| Q09 | 37 | B | B | O | O | Structured Human Handoff |
| Q10 | 4 | C | A | X | O | Structured Error Metadata |
| Q11 | 118 | A | A | O | X | Targeted File References |
| Q12 | 35 | B | B | O | X | Temporal Provenance / Amendment Modeling |
| Q13 | 141 | C | A | X | O | Direct Execution vs Plan Mode |
| Q14 | 130 | A | A | O | X | Structured Ambiguity Resolution |
| Q15 | 134 | D | C | X | X | Structured Output / Tool Input Schema |
| Q16 | 52 | C | C | O | O | Dependency-aware Iteration |
| Q17 | 39 | A | A | O | X | Managed Code Review / REVIEW.md |
| Q18 | 114 | B | D | X | X | MCP Prompts / Slash Commands |
| Q19 | 41 | C | C | O | O | Plan Mode / Cross-cutting Migration |
| Q20 | 124 | A | A | O | O | Managed Review / Evidence Criteria |

## 원본 해설 중심 요약 및 추가 선택지 분석

### Q01 · 원본 9 — 오답 (B → A)
- **핵심:** Segmented Evaluation / Release Gates
- **해설:** A: 자동화 전 문서 유형·필드별 정확도와 신뢰도 보정을 평가해 전체 평균이 취약 구간을 숨기지 않도록 함. B: 임계값 조정만으로 세그먼트별 오류 발견 불가. C: 전체 97%만으로 민감한 데이터 품질 보장 불가. D: 검증 없이 실제 downstream으로 보내면 피해 발생 가능.
- **영어 표현:** in aggregate(전체적으로), across all segments(모든 구간에 걸쳐), threshold(임계값), before deploying(배포 전), cutoff(기준점)
- **가능한 오답 원인:** B는 신뢰도 임계값 최적화보다 우선하는 세그먼트 검증을 놓쳤을 가능성.

### Q02 · 원본 153 — 정답 (D → D)
- **핵심:** Selective Batch Recovery / Chunking
- **해설:** D: custom_id로 실패한 300건만 찾아 의미 단위로 분할 후 재배치·검증·병합. A/B: 성공한 9700건까지 중복 처리. C: max_tokens는 출력 한도이고 입력 컨텍스트 초과 해결 아님.
- **영어 표현:** resubmit(재제출), context_length_exceeded(컨텍스트 길이 초과), partial extraction(부분 추출), chunking(분할), cost-effective(비용 효율적)

### Q03 · 원본 136 — 정답 (C → C)
- **핵심:** Content-aware Synthesis
- **해설:** C: 재무는 표, 뉴스는 산문, 기술 분야는 목록으로 출력하고 근거·출처 관계 유지. A: 표 비교 능력 상실. B: 공통 스키마는 중간 데이터 모델이지 표현 문제를 직접 해결하지 않음. D: 중간 변환만으로 최종 적절한 표현 보장 불가.
- **영어 표현:** tabular clarity(표의 명료성), narrative flow(서술 흐름), render(표현하다), prose(산문), executive briefing(경영진 브리핑)

### Q04 · 원본 2 — 정답 (A → A)
- **핵심:** Parallel Tool Calls
- **해설:** A: 하나의 응답에서 독립 Agent tool_use를 함께 발행하고 실행기에서 동시 수행, tool_result를 대응시켜 모아 종합. B: 모델 변경은 개별 속도 개선이지 병렬화 아님. C: 설명만으로 호출 구조를 명시하지 않음. D: 별도 코디네이터 중복 및 복잡도 증가.
- **영어 표현:** independent(독립적인), neither(어느 쪽도 아님), concurrently(동시에), emit(발행하다), aggregate(집계하다)

### Q05 · 원본 82 — 오답 (C → D)
- **핵심:** Prompt Caching / TTL
- **해설:** D: 배치 후반 캐시 미스는 공유 접두부 만료를 시사하므로 원본 기준 TTL 5분→1시간 확장, 공유 breakpoint 유지. A: 순차 지연 추가. B: 사전 워밍만으로 후반 만료 방지 불가. C: 요청별 스크립트는 가변 내용이라 공유 캐시 재사용을 악화할 수 있음. 실제 적용 시 비용·캐시 적중을 측정하고 1시간 TTL도 전체 배치 완료 보장 아님.
- **영어 표현:** cache-hit rate(캐시 적중률), misses concentrated(미스 집중), shared prefix(공유 접두부), extended TTL(확장 TTL), sequential-processing latency(순차 처리 지연)
- **가능한 오답 원인:** C는 캐시 위치와 캐시 수명 원인을 혼동했을 가능성.

### Q06 · 원본 17 — 정답 (A → A)
- **핵심:** Path-scoped Rules
- **해설:** A: .claude/rules/에 YAML paths glob을 명시해 해당 파일에 관련된 규칙만 로드. B: 섹션 분리는 로딩 범위 변경 아님. C: 디렉터리별 CLAUDE.md도 유용하나 특정 파일 유형에 맞춘 glob 범위 지정보다 덜 직접적. D: import는 모듈화이지 조건부 경로 필터가 아님.
- **영어 표현:** path-scoping(경로 범위 지정), matching files(일치 파일), unnecessarily(불필요하게), conventions(관례), relevant guidance(관련 지침)

### Q07 · 원본 8 — 오답 (D → B)
- **핵심:** Tool Consolidation / Semantic Overlap
- **해설:** B: 보상 도구를 action으로 통합하고 중복 조회를 optional include_tracking으로 합쳐 선택지의 의미 중복 제거. A: 같은 재무 하위 에이전트 안에 중복 도구 여전. C: deferred loading은 노출 제어이지 의미 중복 제거 아님. D: 예시는 선택을 유도하나 인터페이스 그대로 유지. 실무에서는 action별 권한·검증 유지.
- **영어 표현:** semantically overlapping(의미가 중복된), structurally eliminates(구조적으로 제거), consolidate(통합), fold into(흡수 통합), optional flag(선택 플래그)
- **가능한 오답 원인:** D는 프롬프트에 의한 완화와 인터페이스 구조 개선을 혼동했을 가능성.

### Q08 · 원본 43 — 오답 (A → B)
- **핵심:** Message Batches / Per-token Discount
- **해설:** B: 동일 모델·프롬프트를 유지한 독립 요청을 배치에 넣고 custom_id로 결과 대응, 원본 기준 입출력 단가 50% 할인. A: 동시성은 단가 할인 아님. C: 요청 통합도 단가 할인 보장 없음. D: 모델 유지 위반. 실제 12시간이 엄격한 마감이면 최대 24시간 처리 창 고려.
- **영어 표현:** per-token price(토큰당 가격), concurrently(동시에), retaining(유지하면서), constraints(제약), acceptable latency(허용 지연)
- **가능한 오답 원인:** A는 이미 1세트 원본 75에서 확인한 처리 속도와 가격 단가 혼동을 반복.

### Q09 · 원본 37 — 정답 (B → B)
- **핵심:** Structured Human Handoff
- **해설:** B: 확인된 고객·주문 정보, 문제, 승인 필요 사항, 조사 이력을 정형화하여 즉시 인계. A: 원 요청만 보내면 조사 반복. C: 권한 초과 실행 시도. D: 기록용 DB 참조는 보조 수단으로 유용하나 바로 결정 가능한 인계 자료를 제공하지 않음.
- **영어 표현:** mid-process(진행 도중), beyond authorization(권한 초과), handoff(인계), approval(승인), compile(정리하다)

### Q10 · 원본 4 — 오답 (C → A)
- **핵심:** Structured Error Metadata
- **해설:** A: 오류를 아는 도구가 error_category, isRetryable, 안전한 원인 설명을 직접 제공하여 transient/validation/permission 구분. B: 모든 오류 재시도는 영구 오류에 낭비. C: 획일적 오류에서 다른 모델/도구가 원인을 알아낼 증거 부족, 추가 호출·지연. D: 구분할 메시지가 없으므로 예시만으로 해결 불가.
- **영어 표현:** transient(일시적), permission(권한), retryable(재시도 가능), uniform(획일적), premature(성급한), exhausted(소진된)
- **가능한 오답 원인:** C는 권위 있는 원천이 구조화된 오류를 반환하는 것과 사후 오류 분석 호출을 혼동했을 가능성.

### Q11 · 원본 118 — 정답 (A → A)
- **핵심:** Targeted File References
- **해설:** A: 이미 식별한 권위 있는 3개 파일을 @로 프롬프트에 포함해 일회성 작업의 정확한 패턴 제공. B: 영구 지침 불필요. C: 자연어 요약은 세부 구현 누락. D: 필요한 파일을 아는데 탐색 비용 증가.
- **영어 표현:** one-off(일회성), exemplify(모범을 보여주다), established patterns(확립된 패턴), directly(직접), additional documentation(추가 문서화)

### Q12 · 원본 35 — 정답 (B → B)
- **핵심:** Temporal Provenance / Amendment Modeling
- **해설:** B: 원래 조건과 수정 조건 각각의 값·출처 위치·발효일 보존, 날짜 기준 적용값 결정 가능. A: 역사적 증거 삭제 위험. C: 최신 조건만으로는 적용일·원본 추적 문제 해결 불가. D: 사람 검토 플래그는 보조이지 모델링 해결 아님.
- **영어 표현:** amendment(수정 계약), superseded(대체된), source location(출처 위치), effective date(발효일), which applies(무엇이 적용되는지)

### Q13 · 원본 141 — 오답 (C → A)
- **핵심:** Direct Execution vs Plan Mode
- **해설:** A: 단일 파일 기존 함수에 명확한 조건문 하나를 추가하는 국소 작업에 직접 실행, 미래/현재/과거 날짜 테스트. B: extended thinking 불필요. C: 상세 계획 비용 과다. D: 광범위한 영향이 있다는 단서 없음.
- **영어 표현:** one existing function(기존 함수 하나), single file(단일 파일), conditional statement(조건문), appropriate(적절한), direct execution(직접 실행)
- **가능한 오답 원인:** C는 Plan Mode를 작업 규모·불확실성과 무관하게 우선 적용했을 가능성.

### Q14 · 원본 130 — 정답 (A → A)
- **핵심:** Structured Ambiguity Resolution
- **해설:** A: 0/1/복수 후보 상태와 후보 구분 필드 반환, 모호하면 확인 질문. B: 과다한 이력으로 추론하게 함. C: 최신 구독 임의 선정 비즈니스 전제 없음. D: 동일 재검색은 후보 모호성 해소 못함.
- **영어 표현:** distinguishes(구분한다), disambiguating(모호성을 해소하는), plausible(그럴듯한), matching record(일치 레코드), concise(간결한)

### Q15 · 원본 134 — 오답 (D → C)
- **핵심:** Structured Output / Tool Input Schema
- **해설:** C: target JSON Schema를 tool input_schema로 정의하고 tool_use.input을 추출·검증. 지원 환경의 strict tool use는 추가 강제. A: 여는 중괄호만으로 스키마 보장 불가. B: 지시와 파싱 재시도는 구조적 강제보다 약함. D: 텍스트 JSON 형식 요청은 타입·필수 속성 준수 보장 아님. 구조 유효성과 원본 의미 유효성은 별도.
- **영어 표현:** strictly conforms(엄격 준수), malformed(형식이 잘못된), schema compliance(스키마 준수), pre-fill(미리 채움), parse(파싱)
- **가능한 오답 원인:** D는 프롬프트 기반 형식 지시와 구조화된 도구 입력 계약을 혼동했을 가능성.

### Q16 · 원본 52 — 정답 (C → C)
- **핵심:** Dependency-aware Iteration
- **해설:** C: 열 너비→날짜 형식→페이지 나누기 순으로 영향 관계에 따라 수정·검증. A: 처음부터 재시작 불필요. B: 서로 영향 주는 변수 동시 변경은 문제 분리 어려움. D: 예시만으로 레이아웃 의존성 구체 해결 불가.
- **영어 표현:** interact(상호 작용), truncation(잘림), page break(페이지 나누기), verify(검증), measurements(측정값)

### Q17 · 원본 39 — 정답 (A → A)
- **핵심:** Managed Code Review / REVIEW.md
- **해설:** A: 관리형 리뷰 전용 REVIEW.md에 CI 중복 검사·생성 파일 제외 및 구체적 오류 근거 요구. B: GitHub Actions용 prompt 설정은 별도 워크플로, 관리형 리뷰 구성 아님. C: CLAUDE.md는 일반 프로젝트 컨벤션으로 리뷰 전용 요구사항보다 덜 직접적. 원본 선택지 3개만 평가.
- **영어 표현:** managed(관리형), genuine issues(실제 문제), generated code(생성 코드), noise(불필요한 지적), cite(인용)

### Q18 · 원본 114 — 오답 (B → D)
- **핵심:** MCP Prompts / Slash Commands
- **해설:** D: MCP prompts는 사용자 호출 가능한 /mcp__servername__promptname 형식 슬래시 명령으로 노출, 인자 뒤에 전달. A: 모든 대화에 자동 삽입 아님. B: 모델 자동 호출 도구는 MCP Tools. C: @ 참조 리소스는 MCP Resources와 구분.
- **영어 표현:** exposes(제공한다), invoked(호출되는), slash command(슬래시 명령), arguments(인자), tool registry(도구 등록소)
- **가능한 오답 원인:** B는 MCP Prompt의 사용자 제어와 MCP Tool의 모델 제어를 혼동했을 가능성.

### Q19 · 원본 41 — 정답 (C → C)
- **핵심:** Plan Mode / Cross-cutting Migration
- **해설:** C: 45개 파일 여러 모듈의 Promise, 타입, 삭제 메서드 변화 및 간접 의존성을 탐색, 마이그레이션 계획 수립 후 검증. A: 탐색 없는 일괄 명령 위험. B: 실패 테스트만 사후 수정하면 숨은 영향 미포착. D: 사전 계획 없는 광범위 수정 위험.
- **영어 표현:** breaking changes(호환성 파괴 변경), prior exploration(사전 탐색), affected code paths(영향 경로), migration strategy(마이그레이션 전략), deprecated(사용 중단 예정)

### Q20 · 원본 124 — 정답 (A → A)
- **핵심:** Managed Review / Evidence Criteria
- **해설:** A: REVIEW.md로 관리형 리뷰에서 린터 중복·생성 코드 제외, 렌더링 문제에 구체적 코드 근거 요구. B/C: 별도 GitHub Actions 설정은 이 관리형 리뷰의 직접 구성 아님. D: 일반 CLAUDE.md 지시보다 리뷰 전용 설정 적합. 원본 39와 유사한 문항, 독립 개념 확장으로 과대평가하지 않음.
- **영어 표현:** preserving(보존하면서), real issues(실제 문제), intentional(의도된), anti-patterns(안티패턴), verification requirement(검증 요건)

## 종합 취약점 분석

- 동일 20문항 순차 풀이 12/20 → 이번 12/20. 개선(순차 X→모의 O): 35, 39, 118, 130. 반복 오답: 9, 82, 114, 134. 순차 O→모의 X: 4, 8, 43, 141. 정답 유지 8개. 원본 39/124는 유사 문항. 전후 성적 차이는 문제 구성 차이가 있어 복습 효과로 단정하지 않음.
- 1세트 Q05 원본 75 및 2세트 Q08 원본 43은 동일 핵심 개념: Message Batches API 비용 할인 vs 동시성. 1세트 Q12 원본 6도 배치 선택 기준 오답. 최우선 복습.
- Prompt Caching: 안정적 prefix/공유 breakpoint + 적중 기간 원인 구분(원본 82 재오답), 배치 selective recovery는 원본 153 정답 유지.
- Segmented Evaluation: 높은 aggregate accuracy와 임계값 검증은 세그먼트별 배포 안전 검증과 별개(원본 9, 과거 156 관련).
- Tool design: role/permission alignment(1세트 25) vs semantic overlap consolidation(2세트 8) vs source-generated structured errors(2세트 4). 도구 자체 원인 해결 우선, few-shot/사후 새 도구는 보조.
- Structured Output: tool input_schema vs JSON-only prompt (원본 134 재오답, 152 관련), 형식 유효성 vs 원본 근거(1세트 48/65). MCP Prompts vs Tools vs Resources 구분(114 재오답).
- Plan Mode: 복잡한 migration(41) 정답, 단순 단일 파일 변경(141) 오답. 위험·불확실성·변경 범위 기반 모드 선택.
- 중요 영어: before deploying, across all segments, structurally eliminates, without adding, per-token price, strictly conforms, most appropriate, one-off, transient, permission, invoked, arguments. 정답을 정하기 전 조건별 충족 여부와 관측된 직접 원인 확인.
- 기존 순차 풀이 97/169 별도 유지. 실제 학습자의 생각·영어 독해 문제를 단정하지 않음. 공식 시험 점수 환산 불가.
