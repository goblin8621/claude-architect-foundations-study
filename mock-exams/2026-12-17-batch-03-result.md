# 3차 모의고사 3세트 — 채점·오답 상세 해설·영어 단서 쪽집게

- 2026-12-17 KST. 고정 [출제 목록](2026-12-17-set.json), 원본 169문항 JSON의 answer 기준.
- 제출 답안: 1.A 2.A 3.A 4.C 5.B 6.B 7.C 8.B 9.A 10.C 11.A 12.C 13.C 14.A 15.C 16.A 17.C 18.B 19.B 20.A
- **14/20 (70%), 오답 6개.** Q10~Q20 11문항 연속 정답. 3차 정규 최종 **36/60 (60%)**. 재시험과 이전 정규 성적 유지.

## 채점표

| Q | 원본 No. | 제출 | 정답 | 결과 | 순차 | 1차 | 2차 |
|---|---:|---|---|---|---|---|---|
| 01 | 87 | A | A | O | X | — | X |
| 02 | 100 | A | A | O | O | — | — |
| 03 | 57 | A | A | O | O | — | O |
| 04 | 141 | C | A | X | O | X | — |
| 05 | 157 | B | D | X | O | O | — |
| 06 | 74 | B | C | X | X | — | O |
| 07 | 97 | C | B | X | X | — | X |
| 08 | 139 | B | C | X | O | — | — |
| 09 | 127 | A | C | X | X | — | — |
| 10 | 108 | C | C | O | O | — | — |
| 11 | 60 | A | A | O | X | O | — |
| 12 | 93 | C | C | O | O | — | — |
| 13 | 5 | C | C | O | O | — | — |
| 14 | 10 | A | A | O | O | — | X |
| 15 | 167 | C | C | O | X | — | X |
| 16 | 105 | A | A | O | O | O | — |
| 17 | 45 | C | C | O | O | — | — |
| 18 | 155 | B | B | O | X | — | — |
| 19 | 135 | B | B | O | O | O | — |
| 20 | 3 | A | A | O | O | — | O |

## 오답 원문 및 상세 해설

### Q04 · Original No. 141

내 답: **C** / 정답: **A**

**English Original Question**

You are using Claude Code to accelerate software development. Your team uses it for code generation, refactoring, debugging, and documentation. You need to integrate it into your development workflow with custom slash commands, CLAUDE.md configurations, and understand when to use plan mode vs direct execution.

You need to add a date validation check ensuring event dates are in the future. This requires adding a conditional statement to one existing function in a single file.

What is the most appropriate approach?

**English Options**

A. Use direct execution to make the change.

B. Start with extended thinking mode enabled to ensure thorough reasoning about the validation logic.

C. Enter plan mode first to create a detailed implementation strategy before making the change.

D. Enter plan mode to analyze how the validation might impact other parts of the reservation flow.

**한국어 상세 해설 (원본 ko.explanation 및 보충 선택지 비교)**

- 실제 요구: 하나의 파일, 기존 함수 하나에 날짜 조건을 넣는 명확하고 국소적인 작업이다. 별도 설계 검토가 필요한 상황이 명시되지 않았다.
- A (정답): 직접 기존 함수를 확인하고 미래 날짜만 허용하는 조건을 추가한다. 현재·과거 날짜를 거부하는 집중 테스트까지 수행하면 범위와 위험에 맞게 효율적으로 검증할 수 있다.
- C (사용자 선택 · 오답): 별도 계획 단계는 불필요한 오버헤드다. 직접 실행도 기존 코드 확인 및 테스트를 포함할 수 있다.
- B (오답): 확장 추론은 복잡한 추론에 유용하지만 명확한 조건 하나를 수정하는 경우에는 부가 비용이다.
- D (오답): 다른 예약 흐름으로 영향 범위가 넓다는 근거가 없다. 명시된 단일 함수 변경을 과도한 설계 과제로 해석한다.
- 핵심 기술: Direct execution vs Plan Mode

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판별 역할 |
|---|---|---|
| a conditional statement | 조건문 하나 | 구현 방식이 명확 |
| one existing function | 기존 함수 하나 | 국소 변경 |
| in a single file | 한 파일에서 | 교차 파일 조정 필요 없음 |

**한 줄 정답 판단 공식:** 명확한 단일 파일·함수 수정 → direct execution + 집중 테스트.

**오답 함정:** Plan Mode는 안전한 만능 답이 아니다. 복잡하고 모호하며 의존성이 넓을 때 선택.

---

### Q05 · Original No. 157

내 답: **B** / 정답: **D**

**English Original Question**

You are using Claude Code to accelerate software development. Your team uses it for code generation, refactoring, debugging, and documentation. You need to integrate it into your development workflow with custom slash commands, CLAUDE.md configurations, and understand when to use plan mode vs direct execution.

Your team has three requirements for Claude Code's behavior in your project:

Claude must never modify files in the `db/migrations/` directory.

Claude should prefer your custom logging module over `console.log`.

All TypeScript files must be auto-formatted with Prettier after every edit.

All three are currently written as instructions in your project's CLAUDE.md. During a complex refactoring session, a developer discovers that Claude edited a migration file, violating requirement #1.

How should you restructure these requirements across Claude Code's configuration mechanisms?

**English Options**

A. Move all three requirements into `.claude/rules/` as path-scoped rules: one targeting `db/migrations/**` that forbids editing those files, and others targeting `**/*.ts` for the logging convention and formatting instruction.

B. Configure hooks for all three: a PreToolUse hook script that blocks Edit calls targeting `db/migrations/`, a PreToolUse hook script that adds logging convention context before edits, and a PostToolUse hook that runs Prettier after TypeScript edits.

C. Rewrite all three requirements in CLAUDE.md using stronger directive language and add few-shot examples that demonstrate Claude refusing to edit migration files and running Prettier after edits.

D. Add `Edit(./db/migrations/**)` to `permissions.deny` in the project settings, keep the logging preference in CLAUDE.md, and add a PostToolUse hook to run Prettier after TypeScript edits.

**한국어 상세 해설 (원본 ko.explanation 및 보충 선택지 비교)**

- 실제 요구: 세 가지 조건의 강제 수준이 다르다. 마이그레이션 수정 금지, 로깅 선호, 편집 후 포맷 자동화를 각각 적절한 메커니즘에 배정해야 한다.
- D (정답): 원본 정답의 조합: Edit 경로를 permissions.deny로 금지, 로깅 선호는 CLAUDE.md, 편집 후 포맷은 PostToolUse로 실행. 실제 절대 쓰기 금지라면 다른 Write/Bash 등 변경 경로와 파일시스템 권한도 검토한다.
- B (사용자 선택 · 오답): PreToolUse로 차단하고 PostToolUse로 포맷하는 것은 일부 요구를 만족하지만 로깅 선호까지 훅으로 주입하고 단순 권한 규칙 대신 차단 스크립트를 작성하는 것은 불필요하게 복잡하다.
- A (오답): 경로별 rules는 관련 지시를 제공하지만 모델의 지시 준수에 의존한다. 금지 경계나 자동 포맷 실행을 자체적으로 보장하지 않는다.
- C (오답): 강한 표현과 예시는 지시 준수를 향상시킬 수 있어도 실행 수준 금지 또는 포맷 실행의 보장은 아니다.
- 핵심 기술: Hard boundary vs preference vs deterministic hook

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판별 역할 |
|---|---|---|
| must never modify | 절대 수정해서는 안 됨 | 실행 권한 경계 |
| should prefer | 선호해야 함 | 프로젝트 지침 |
| auto-formatted with Prettier after every edit | 편집마다 자동 포맷 | 결정적 후처리 |

**한 줄 정답 판단 공식:** must never → permissions.deny; should prefer → CLAUDE.md; after every edit → PostToolUse.

**오답 함정:** 모든 요구를 CLAUDE.md 또는 hooks 한 가지로 통일하지 않는다.

---

### Q06 · Original No. 074

내 답: **B** / 정답: **C**

**English Original Question**

You are building a structured data-extraction system using Claude. The system extracts information from unstructured documents, validates output against JSON schemas, and integrates the results with downstream systems.

Monitoring reveals that specifications sometimes appear inconsistently within source documents. For example, a summary section might state “Battery: 4000 mAh,” while the detailed specifications table states “Battery: 4200 mAh.” Your current schema contains a single `battery_capacity` field.

This inconsistency occurs in approximately 15% of documents, and historical analysis confirms that the detailed specifications table is accurate 90% of the time.

What is the most effective approach?

**English Options**

A. Change the field to an array that captures every discovered value and its source location, leaving downstream systems to apply precedence rules.

B. Reject every extraction containing conflicting values and require the source document to be corrected before processing continues.

C. Add extraction instructions specifying that values from the detailed specifications table take precedence when conflicting values exist, while retaining the single-value schema.

D. Add a `conflict_detected` Boolean field and route every affected document for manual review.

**한국어 상세 해설 (원본 ko.explanation 및 보충 선택지 비교)**

- 실제 요구: 같은 배터리 속성의 충돌이 반복되지만 상세 표가 과거 90% 정확하며 다운스트림은 단일 값을 기대한다.
- C (정답): 상세 사양 표를 우선한다는 추출 규칙을 명시하면서 기존 단일값 스키마를 유지한다. 90%는 절대 보장이 아니므로 충돌 사례를 별도로 평가하고 필요시 예외 처리한다.
- B (사용자 선택 · 오답): 충돌 문서를 전부 거부하면 처리량을 떨어뜨리고 이미 확보한 신뢰도 근거를 사용하지 않는다. 사용자가 선택한 답은 지나치게 보수적이다.
- A (오답): 모든 값을 배열로 보존하는 것은 계약 변경 이력처럼 각각의 효력이 필요한 경우에 적합하지만 여기서는 입증된 우선순위와 단일값 계약이 있다.
- D (오답): 모든 충돌 사례를 수동 검토하는 것은 우선순위 규칙으로 자동 해결 가능한 경우에도 비용과 지연을 증가시킨다.
- 핵심 기술: Evidence-based source precedence

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판별 역할 |
|---|---|---|
| a single `battery_capacity` field | 배터리 용량 단일 필드 | 기존 출력 계약 |
| accurate 90% of the time | 90%의 경우 정확 | 근거가 있는 출처 우선순위 |
| detailed specifications table | 상세 사양 표 | 우선 선택할 출처 |

**한 줄 정답 판단 공식:** 같은 속성 충돌 + 신뢰도 높은 출처 입증 + 단일 필드 → 명시적 출처 우선순위.

**오답 함정:** 상충하는 값마다 무조건 전체 거부, 수동 검토 또는 배열 변경을 선택하지 않는다. Q35는 계약의 발효일·이력 보존이 필요해 다르다.

---

### Q07 · Original No. 097

내 답: **C** / 정답: **B**

**English Original Question**

A support agent calls `process_refund`. The backend times out after receiving the request, so the agent cannot determine whether the refund was created before the timeout occurred. A naive retry could issue a duplicate refund, but immediately escalating every timeout would unnecessarily reduce first-contact resolution.

What design change most safely enables recovery from this ambiguous outcome?

**English Options**

A. Retry the refund once after a short delay because a timeout is normally a transient infrastructure failure.

B. Use an idempotency key for the refund request and retrieve the status associated with that key before retrying.

C. Tell the customer that the refund has been submitted, then allow the backend reconciliation process to identify duplicate transactions later.

D. Escalate every refund timeout to a human agent before communicating any eligibility findings to the customer.

**한국어 상세 해설 (원본 ko.explanation 및 보충 선택지 비교)**

- 실제 요구: 서버가 요청을 받은 후 타임아웃됐으므로 환불 생성의 성공·실패를 알 수 없다. 중복 환불을 방지하면서 자동 복구를 가능하게 해야 한다.
- B (정답): 같은 환불 의도를 식별하는 멱등성 키를 백엔드가 일관되게 처리하게 하고, 그 키의 상태를 먼저 조회한다. 필요시 같은 키로 안전하게 재시도한다.
- C (사용자 선택 · 오답): 사용자에게 제출되었다고 단정하면 검증되지 않은 상태를 전달한다. 사후 reconciliation은 중복 환불 자체를 예방하지 못한다.
- A (오답): 지연 후 단순 재시도는 최초 요청이 성공했을 경우 동일 환불을 중복 생성할 수 있다.
- D (오답): 모든 타임아웃을 무조건 인계하면 안전한 자동 복구 가능성을 버리므로 first-contact resolution 목표에 불리하다.
- 핵심 기술: Idempotency and status lookup

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판별 역할 |
|---|---|---|
| after receiving the request | 요청을 수신한 후 | 서버 처리 여부 불명확 |
| cannot determine whether the refund was created | 환불 생성 여부 알 수 없음 | 불확실한 부작용 |
| duplicate refund | 중복 환불 | 멱등성 보장 필요 |
| ambiguous outcome | 불명확한 결과 | 재시도 전 상태 확인 |

**한 줄 정답 판단 공식:** 부작용 있는 요청 + 처리 결과 불명확 → idempotency key + 상태 조회 → 같은 키로 필요시 재시도.

**오답 함정:** timeout ≠ 실패 확정; 성공 안내나 단순 백오프가 중복 실행을 막지는 않는다.

---

### Q08 · Original No. 139

내 답: **B** / 정답: **C**

**English Original Question**

Production monitoring shows that follow-up queries such as “summarize what we learned about market trends” consistently take more than 40 seconds. Investigation reveals that the coordinator spawns the synthesis subagent for every summarization request, passing more than 80,000 tokens of accumulated findings. The coordinator already has these findings in its context from orchestrating the research. What is the most effective way to improve response time for these follow-up summaries?

**English Options**

A. Pregenerate and cache summaries at multiple levels of detail whenever new findings accumulate.

B. Enable prompt caching for the synthesis subagent to reduce the overhead of repeatedly transferring the same research findings.

C. Have the coordinator answer straightforward summarization requests directly from its existing context, reserving subagent invocation for complex analysis.

D. Spawn the synthesis subagent with reduced context and allow it to request specific findings from the coordinator on demand.

**한국어 상세 해설 (원본 ko.explanation 및 보충 선택지 비교)**

- 실제 요구: 단순 후속 요약에 40초 이상 걸리며 코디네이터가 이미 누적 연구 결과를 가지고 있다. 추가 하위 호출이 병목이다.
- C (정답): 기존 문맥을 이용해 코디네이터가 직접 단순 요약하고 복잡한 분석에만 하위 에이전트를 호출하면 불필요한 전체 호출이 제거된다.
- B (사용자 선택 · 오답): Prompt caching은 반복되는 공통 입력 처리 비용을 완화할 수 있지만 새 하위 호출·인계·생성 및 반환 지연 자체를 제거하지는 못한다.
- A (오답): 미리 모든 상세도의 요약을 만들어 캐시하면 요청되지 않을 결과도 생성하는 오버헤드가 생겨 현재 단순 요청에 과도하다.
- D (오답): 축약된 입력과 추가 요청으로도 하위 호출 및 왕복이 남고 필요한 정보가 누락될 수 있다.
- 핵심 기술: Selective delegation / avoid unnecessary invocation

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판별 역할 |
|---|---|---|
| for every summarization request | 모든 요약 요청마다 | 불필요한 일률적 위임 |
| 80,000 tokens of accumulated findings | 8만 토큰 누적 발견 | 대량 컨텍스트 전달 비용 |
| already has these findings in its context | 이미 결과를 컨텍스트에 보유 | 직접 작업 가능 |

**한 줄 정답 판단 공식:** 이미 필요한 근거 보유 + 간단한 작업 → 직접 응답; 복잡한 분석만 위임.

**오답 함정:** 캐싱이나 컨텍스트 축소보다 먼저 불필요한 호출 자체를 제거할 수 있는지 판단.

---

### Q09 · Original No. 127

내 답: **A** / 정답: **C**

**English Original Question**

You are building developer productivity tools using the Claude Agent SDK. The agent helps engineers explore unfamiliar codebases, understand legacy systems, generate boilerplate code, and automate repetitive tasks. It uses the built-in tools (Read, Write, Bash, Grep, Glob) and integrates with Model Context Protocol (MCP) servers.

Your agent has spent 25 minutes exploring a game engine's rendering subsystem—reading shader code, buffer management, and frame synchronization logic. An engineer now asks it to understand how the physics engine integrates with rendering for collision debug overlays. You notice recent responses reference “typical rendering patterns” rather than the specific `VulkanPipeline` and `FrameGraph` classes it discovered earlier.

What's the most effective approach?

**English Options**

A. Spawn a sub-agent to explore physics independently, then manually synthesize its findings with the rendering knowledge accumulated in the main conversation.

B. Use `/clear` to reset context completely, then start fresh with physics exploration using file paths from the project's CLAUDE.md.

C. Summarize key rendering findings, then spawn a sub-agent for physics exploration with that summary in its initial context.

D. Continue in the current context with more targeted prompts referencing the specific classes by name.

**한국어 상세 해설 (원본 ko.explanation 및 보충 선택지 비교)**

- 실제 요구: 오랜 렌더링 탐색 후 구체 클래스명 대신 일반 패턴을 말하는 증상이 나타난다. 새로운 물리 엔진 탐색은 기존 렌더링 제약을 필요로 한다.
- C (정답): 관련 클래스 위치·책임·오버레이 경로 및 동기화 제약 등을 요약해 새 물리 전용 하위 에이전트의 초기 문맥으로 전달한다. 새 컨텍스트에서 집중 조사하면서 필요한 연결 정보를 유지한다.
- A (사용자 선택 · 오답): 물리만 독립적으로 탐색시키면 연결 지점과 렌더링 제약을 알지 못한 채 조사할 수 있고 나중에 수동 통합 부담이 커진다.
- B (오답): /clear로 모든 기존 컨텍스트를 지우면 25분간 확보한 구체 파일·클래스·경계 정보도 잃는다.
- D (오답): 클래스명을 명시하는 추가 프롬프트가 잠시 도움이 되더라도 과밀 문맥의 원인을 충분히 해소하지 못한다.
- 핵심 기술: Context management / explicit summary handoff

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판별 역할 |
|---|---|---|
| spent 25 minutes exploring | 25분 동안 탐색 | 많은 문맥 축적 |
| typical rendering patterns | 일반적인 렌더링 패턴 | 구체 근거의 현저성 저하 |
| specific `VulkanPipeline` and `FrameGraph` classes | 기존에 확인한 특정 클래스 | 새 조사에 보존할 핵심 정보 |
| integrates with rendering | 렌더링과 연동 | 독립 조사만으로 부족 |

**한 줄 정답 판단 공식:** 문맥 과밀 + 이전 조사 필요 → 핵심 근거 요약 → 새 하위 에이전트 초기 입력에 명시 전달.

**오답 함정:** 완전 초기화는 지식을 잃고, 아무 근거 없이 위임하면 연동 제약을 놓친다.

## 3세트 영어 단서 쪽집게

| 영어 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 No. |
|---|---|---|---|---:|
| a conditional statement; one existing function; in a single file | 조건문 하나; 기존 함수 하나; 한 파일에서 | 명확한 단일 파일·함수 수정 → direct execution + 집중 테스트. | Plan Mode는 안전한 만능 답이 아니다. 복잡하고 모호하며 의존성이 넓을 때 선택. | 141 |
| must never modify; should prefer; auto-formatted with Prettier after every edit | 절대 수정해서는 안 됨; 선호해야 함; 편집마다 자동 포맷 | must never → permissions.deny; should prefer → CLAUDE.md; after every edit → PostToolUse. | 모든 요구를 CLAUDE.md 또는 hooks 한 가지로 통일하지 않는다. | 157 |
| a single `battery_capacity` field; accurate 90% of the time; detailed specifications table | 배터리 용량 단일 필드; 90%의 경우 정확; 상세 사양 표 | 같은 속성 충돌 + 신뢰도 높은 출처 입증 + 단일 필드 → 명시적 출처 우선순위. | 상충하는 값마다 무조건 전체 거부, 수동 검토 또는 배열 변경을 선택하지 않는다. Q35는 계약의 발효일·이력 보존이 필요해 다르다. | 74 |
| after receiving the request; cannot determine whether the refund was created; duplicate refund; ambiguous outcome | 요청을 수신한 후; 환불 생성 여부 알 수 없음; 중복 환불; 불명확한 결과 | 부작용 있는 요청 + 처리 결과 불명확 → idempotency key + 상태 조회 → 같은 키로 필요시 재시도. | timeout ≠ 실패 확정; 성공 안내나 단순 백오프가 중복 실행을 막지는 않는다. | 97 |
| for every summarization request; 80,000 tokens of accumulated findings; already has these findings in its context | 모든 요약 요청마다; 8만 토큰 누적 발견; 이미 결과를 컨텍스트에 보유 | 이미 필요한 근거 보유 + 간단한 작업 → 직접 응답; 복잡한 분석만 위임. | 캐싱이나 컨텍스트 축소보다 먼저 불필요한 호출 자체를 제거할 수 있는지 판단. | 139 |
| spent 25 minutes exploring; typical rendering patterns; specific `VulkanPipeline` and `FrameGraph` classes; integrates with rendering | 25분 동안 탐색; 일반적인 렌더링 패턴; 기존에 확인한 특정 클래스; 렌더링과 연동 | 문맥 과밀 + 이전 조사 필요 → 핵심 근거 요약 → 새 하위 에이전트 초기 입력에 명시 전달. | 완전 초기화는 지식을 잃고, 아무 근거 없이 위임하면 연동 제약을 놓친다. | 127 |

### 비교·반복 오답

- 정규 반복 오답 141(1차 C→A, 이번 C→A), 97(2차 C→B, 이번 C→B). 74는 2차 최초 정답이지만 순차 오답·2차 재시험 1~3회 오답, 4회 정답 이후 이번 다시 오답. 127은 순차에서도 오답. 157은 1차 및 순차 정답→오답. 139도 순차 정답→오답.
- 개선(이전 모의 X→이번 O): 87(검증 오류 피드백), 10(업무별 슬래시 명령), 167(동적 위임). 155/60은 순차 오답→정답.
- 가장 혼동하기 쉬운 쌍: 74 vs 35(입증된 단일값 출처 우선순위 vs 계약 효력 이력), 139 vs 127(이미 근거 보유한 단순 요약은 직접 vs 과밀 문맥에서 연동 조사 필요 시 요약 전달), 157의 금지/선호/자동화.
- 암기: 한 파일 한 조건은 직접; 금지는 권한, 선호는 지침, 편집 후 자동은 훅; 출처 신뢰도는 우선순위; 환불 상태 불명은 멱등성+조회; 이미 아는 간단 요약은 직접; 새 조사에 이전 지식 필요하면 요약 인계.
- 답안만으로 영어 독해 실수인지 개념 혼동인지 단정할 수 없다.

[3차 종합 결과](2026-12-17-exam-result.md) · [1~3차 최종 쪽집게](../review/mock-exam-final-cram-2026-12-17.md)
