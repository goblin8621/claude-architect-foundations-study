# 4차 실전 모의고사 · 3세트 결과 — 2026-12-17 KST

- [4차 고정 세트](2026-12-17-mock-04-set.json) batch_number=3, 실제 제출 20/20, 원본 번호·정답 검증.
- **13/20 (65.0%)**; 오답 7개: 36/53/15/82/117/122/165. 4차 최종 41/60 (68.3%), 역대 최고. 실제 정규 누적 149/240 (62.1%), 재시험 및 순차 성적 제외.
- 제출: 1.B 2.A 3.B 4.B 5.A 6.B 7.A 8.B 9.A 10.D 11.A 12.A 13.C 14.B 15.C 16.C 17.A 18.C 19.A 20.C
- 원본 순서: 36, 3, 53, 78, 118, 8, 15, 156, 79, 153, 82, 107, 117, 64, 44, 122, 124, 166, 10, 165

## 1. 전체 정오표

| Q | 원본 | 제출 | 정답 | 정오 |
|---|---:|---|---|---|
| 01 | 36 | B | D | X |
| 02 | 3 | A | A | O |
| 03 | 53 | B | C | X |
| 04 | 78 | B | B | O |
| 05 | 118 | A | A | O |
| 06 | 8 | B | B | O |
| 07 | 15 | A | B | X |
| 08 | 156 | B | B | O |
| 09 | 79 | A | A | O |
| 10 | 153 | D | D | O |
| 11 | 82 | A | D | X |
| 12 | 107 | A | A | O |
| 13 | 117 | C | B | X |
| 14 | 64 | B | B | O |
| 15 | 44 | C | C | O |
| 16 | 122 | C | B | X |
| 17 | 124 | A | A | O |
| 18 | 166 | C | C | O |
| 19 | 10 | A | A | O |
| 20 | 165 | C | D | X |

## 2. 오답 상세 해설

### Q01 · Original No. 036

내 답: **B** / 정답: **D** — 기본 시스템 지침 보존 (Append System Prompt)

**English Original Question**

You are integrating Claude Code into your Continuous Integration/Continuous Deployment (CI/CD) pipeline. The system runs automated code reviews, generates test cases, and provides feedback on pull requests. You need to design prompts that provide actionable feedback and minimize false positives.

Your pipeline runs:

```bash
PROMPT='You are a code reviewer. Analyze the provided diff for bugs, security issues, and style violations.'
claude -p \
  --dangerously-skip-permissions \
  --system-prompt "$PROMPT" \
  < diff.txt
```

The reviews complete and return feedback, but Claude only comments on the piped diff text—it never reads surrounding files in the checked-out repository to understand broader context, even when the diff modifies a function called by many other modules.

Which change to the invocation will cause Claude to inspect related repository files while still applying your custom review instructions?

**English Options**

A. Remove `--system-prompt` entirely and place the review instructions in a CLAUDE.md file, because `--system-prompt` is incompatible with tool use under `-p`.

B. Keep `--system-prompt` and add `--allowedTools "Read,Glob,Grep"`, because non-interactive `-p` mode otherwise disables filesystem tools.

C. Stop piping the diff through standard input and embed it inside the prompt, so Claude Code treats the invocation as an agentic session.

D. Replace `--system-prompt` with `--append-system-prompt` and explicitly instruct Claude to inspect related repository files whenever broader context is needed.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: CI에서 diff는 전달되지만 주변 파일을 읽는 일반적인 코딩 에이전트 동작을 하지 않는다. 현재 호출은 --system-prompt로 기본 시스템 지침 전체를 대체한다.
- 정답: D: --append-system-prompt로 기본 시스템 프롬프트를 유지하면서 조직의 리뷰 요구를 덧붙인다. diff만으로 판단할 수 없으면 관련 파일의 정의, 호출자, 테스트를 확인하도록 명시한다.
- 제출 오답: B(제출): Read/Glob/Grep 사용 허용은 권한 측면의 설정이다. -p가 기본적으로 파일시스템 도구를 모두 비활성화한다는 설명은 원본 근거에 어긋난다. 기본 에이전트 지침을 대체한 문제를 직접 해결하지 않는다.
- 나머지 선택지: A: --system-prompt가 -p와 도구 사용을 양립할 수 없게 한다는 전제가 틀리며 CLAUDE.md로 옮기는 것은 최선의 직접 해결책이 아니다. C: 표준입력은 headless 호출의 정상적인 입력 방식이며 저장소 탐색 차단의 근거가 아니다.
- 혼동 방지: --system-prompt는 기본 프롬프트 대체, --append-system-prompt는 기본 프롬프트 보존 후 추가, --allowedTools는 도구 승인 범위와 관계된다. 실제 동작에는 권한 및 작업 디렉터리도 중요하다. 원문에 등장하는 권한 우회 플래그는 그대로 인용한 것이며 운영 권장 설정이 아니다.

**주목할 영어 표현**

- never reads surrounding files → 주변 파일을 절대 읽지 않음
- while still applying your custom review instructions → 사용자 정의 리뷰 지침을 계속 적용하면서
- --append-system-prompt → 기본 프롬프트에 지침 추가

**한 줄 정답 판단 공식:** 기본 코딩 동작 유지 + 사용자 지침 추가 → --append-system-prompt + 명시적 저장소 탐색 지시

### Q03 · Original No. 053

내 답: **B** / 정답: **C** — 명시적 승인 전 변경 금지 (Explicit Confirmation / Action Gate)

**English Original Question**

Your application uses a tool schema to collect shipping-address changes. The schema requires a customer ID, a new address, and a confirmation flag. During testing, Claude occasionally calls the tool after the user says, “Please ship future orders to my new office,” even though the user has not provided the complete address or explicitly confirmed the change.

What is the most effective design to prevent an incomplete or unintended address update?

**English Options**

A. Add more detailed field descriptions to the tool schema and allow Claude to infer any address components the customer did not mention.

B. Update the address immediately, then send the customer a message explaining how to request a correction if the change was not intended.

C. Design the workflow so the agent gathers the missing address details, presents the proposed change for explicit confirmation, and only then enables or instructs use of the address-update tool.

D. Remove the confirmation flag from the schema because the customer's initial request already establishes sufficient intent to change future shipping.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 주소가 불완전하며 구체적인 변경 내용에 대해 고객의 명시적 승인도 없다. 스키마의 필수 confirmation flag는 승인 사실을 독립적으로 검증하지 않는다.
- 정답: C: 부족한 주소를 먼저 수집한 다음 변경 예정 내용을 제시해 명시적 확인을 얻고, 그 뒤에만 변경 도구를 활성화하거나 호출한다. 실무에서는 워크플로/서버에서 승인 여부와 승인된 정확한 변경 내용을 검증하는 실행 게이트가 적합하다.
- 제출 오답: B(제출): 먼저 실행하고 나중에 취소하게 하면 승인 경계가 역전된다. 불완전하거나 원하지 않은 주소 변경이 이미 발생한다.
- 나머지 선택지: A: 누락된 주소를 임의로 추론하면 원본 정확성과 승인 요구를 침해한다. D: 변경 의사는 특정 주소 변경에 대한 최종 승인을 의미하지 않는다.
- 혼동 방지: 의도(intent), 필수값/schema, 실행 승인(confirmation)은 별개이며 중요한 상태 변경에는 명시적 승인 단계가 필요하다.

**주목할 영어 표현**

- not provided the complete address → 완전한 주소를 제공하지 않음
- explicitly confirmed the change → 변경을 명시적으로 승인
- only then enables → 그 후에만 활성화

**한 줄 정답 판단 공식:** 정보 누락 + 승인 미확인 + 상태 변경 → 정보 수집 → 변경 내용 표시 → 명시 승인 → 실행

### Q07 · Original No. 015

내 답: **A** / 정답: **B** — 독립 평가 데이터 (Labeled Holdout Set)

**English Original Question**

Your team changes an extraction prompt to improve recognition of handwritten delivery addresses. On the same 80 documents used to develop the prompt, address accuracy rises from 76% to 94%. However, the team also repeatedly inspected incorrect outputs from those documents while refining the instructions and examples.

What is the most reliable next step before deploying the change?

**English Options**

A. Deploy the revised prompt because the measured increase on the development documents is large enough to demonstrate reliability.

B. Evaluate the revised prompt on a separate, labeled holdout set that was not used to inspect failures or choose examples.

C. Add the remaining incorrect development documents as few-shot examples until the accuracy reaches 100%.

D. Compare the old and new prompts by measuring average response latency and input-token usage on the development documents.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 프롬프트를 개선할 때 같은 80개 문서의 실패 결과를 계속 분석했으므로 76→94% 상승은 개발 데이터 성능일 뿐 일반화 성능을 입증하지 못한다.
- 정답: B: 오류 검토 및 예시 선택에 사용하지 않은 별도의 레이블링된 holdout 데이터셋에서 평가한다. 다양한 필체와 레이아웃을 대표하도록 구성하고 배포 기준을 독립적으로 검증한다.
- 제출 오답: A(제출): 개발 데이터에서 개선 폭이 큰 것은 과적합이나 선택 편향의 영향을 배제하지 못하기 때문에 바로 배포할 근거가 아니다.
- 나머지 선택지: C: 동일 개발 문서를 계속 예시로 추가하면 과적합 위험이 커진다. D: 지연 시간과 입력 토큰 수는 정확도 일반화를 입증하지 않는다.
- 혼동 방지: Development set은 개선에 사용하고 holdout set은 개선 과정에서 격리해 배포 전 일반화 검증에 사용한다.

**주목할 영어 표현**

- same 80 documents used to develop the prompt → 프롬프트 개발에 사용한 동일 80개 문서
- repeatedly inspected incorrect outputs → 오류 출력을 반복적으로 확인
- separate, labeled holdout set → 별도의 정답 레이블 홀드아웃 세트

**한 줄 정답 판단 공식:** 동일 개발 데이터 반복 개선 + 배포 전 검증 → 별도 labeled holdout set

### Q11 · Original No. 082

내 답: **A** / 정답: **D** — 캐시 수명 (Prompt Cache TTL)

**English Original Question**

Your pipeline reviews approximately 200 database-migration scripts daily using the Message Batches API. Each request includes a shared 8,000-token system prompt containing migration-review guidelines and schema documentation, followed by an individual migration script. You added `cache_control` breakpoints to the shared system prompt in every request, but monitoring shows cache-hit rates of only 32%, with misses concentrated among requests processed later in the batch window. Which change addresses the root cause without adding sequential-processing latency?

**English Options**

A. Split the 200 requests into ten sequential batches of 20, submitting each batch only after the previous batch completes.

B. Add cache-prewarming requests with `max_tokens: 0` at the beginning of every batch.

C. Move the `cache_control` breakpoint from the shared system prompt to each migration script so similar code patterns can be reused.

D. Configure the cache breakpoints to use the extended one-hour TTL instead of the default five-minute TTL.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 8,000토큰 공유 프롬프트와 캐시 브레이크포인트는 이미 존재하지만 배치 후반 요청에 캐시 미스가 집중된다. 순차 처리 지연을 추가하지 않아야 한다.
- 정답: D: 원본 문제의 기본 5분 캐시 TTL 대신 확장 1시간 TTL을 적용한다. 공유 프롬프트 끝의 breakpoint를 유지하고 개별 스크립트를 뒤에 둔다. 실제 운영에서 처리 시간·읽기 토큰·추가 캐시 비용을 비교하여 검증한다.
- 제출 오답: A(제출): 200개를 순차 배치로 나누고 앞 배치 완료를 기다리면 문제에서 금지한 순차적 지연이 발생하며 TTL 만료 원인을 직접 해결하지 못한다.
- 나머지 선택지: B: 초기 prewarm은 시간이 지난 후 발생하는 TTL 만료를 해결하지 못한다. C: 개별 스크립트까지 prefix에 포함하면 공유 접두부 재사용성이 낮아진다.
- 혼동 방지: 공유 prefix가 서로 다르면 위치/순서 문제, 동일 prefix에서 후반부 miss가 집중되면 TTL 문제를 의심한다. 시험 원본 기준이며 실제 API 옵션은 사용 시 확인한다.

**주목할 영어 표현**

- misses concentrated among requests processed later in the batch window → 배치 시간대 후반 요청에 캐시 미스 집중
- without adding sequential-processing latency → 순차 처리 지연을 추가하지 않고
- extended one-hour TTL → 확장 1시간 TTL

**한 줄 정답 판단 공식:** 동일 prefix + 배치 후반 miss + 순차 지연 금지 → extended cache TTL

### Q13 · Original No. 117

내 답: **C** / 정답: **B** — 의미 기반 에스컬레이션 (Outcome-based Escalation)

**English Original Question**

You are building a customer support resolution agent using the Claude Agent SDK. The agent handles high-ambiguity requests like returns, billing disputes, and account issues. It has access to your backend systems through custom Model Context Protocol (MCP) tools (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`). Your target is 80%+ first-contact resolution while knowing when to escalate.

You're implementing the escalation logic for when the agent should call `escalate_to_human`. Your team proposes four different approaches for triggering escalation.

Which approach will most reliably identify cases that genuinely require human intervention?

**English Options**

A. Build a rules engine that maps specific issue types, customer segments, and product categories to escalation decisions, removing the need for model judgment calls.

B. Instruct the agent to escalate when the customer requests a human, when the issue requires policy exceptions, or when the agent cannot make meaningful progress.

C. Configure the agent to escalate after three consecutive tool calls that fail to resolve the customer's stated issue, ensuring a reasonable attempt before involving a human.

D. Implement sentiment analysis that monitors for frustration indicators (negative language, repeated questions, exclamation marks) and triggers escalation when the frustration score exceeds a configured threshold.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 복잡한 고객 문의에서 실제로 사람 개입이 필요한 경우를 안정적으로 찾으려 한다. 고정된 호출 횟수나 감정 지표 자체가 아니라 해결 권한 및 진척 상태를 평가해야 한다.
- 정답: B: 고객이 사람을 요청하거나 정책 예외가 필요하거나 의미 있는 진전을 이루지 못할 때 인계한다. 이는 고객의 통제권, 권한 범위, 현재 해결 가능성이라는 세 조건을 다룬다.
- 제출 오답: C(제출): 3회 도구 실패를 기다리면 즉시 상담원 요청 및 정책 예외를 놓칠 수 있고, 단순 일시 실패 때문에 너무 일찍 인계할 수도 있다.
- 나머지 선택지: A: 고정 분류 기반 룰 엔진은 다양한 모호한 사례를 모두 포착하기 어렵다. 규정으로 반드시 강제해야 하는 경계에는 별도로 결정론적 제어가 적합하다. D: 감정만으로 실제 사람 개입 필요성을 판단할 수 없다.
- 혼동 방지: 일반적 맥락 판단은 의미 기반 조건, 반드시 지켜야 하는 규정은 결정론적 강제, 루프 종료 후 미해결 보장은 호스트 측 검사로 구분한다.

**주목할 영어 표현**

- genuinely require human intervention → 실제로 사람 개입이 필요한
- policy exceptions → 정책 예외
- cannot make meaningful progress → 의미 있는 진전을 이루지 못함

**한 줄 정답 판단 공식:** 일반 상담 인계 판단 → 사용자 요청 OR 정책 예외 OR 의미 있는 진전 불가

### Q16 · Original No. 122

내 답: **C** / 정답: **B** — 조치 가능한 오류 피드백 (Instructive Tool Errors)

**English Original Question**

You are building a customer support resolution agent using the Claude Agent SDK. The agent handles high-ambiguity requests like returns, billing disputes, and account issues. It has access to your backend systems through custom Model Context Protocol (MCP) tools (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`). Your target is 80%+ first-contact resolution while knowing when to escalate.

Anthropic's tool use documentation states: “Write instructive error messages. Instead of generic errors like ‘failed’, include what went wrong and what Claude should try next.” A billing dispute agent uses `lookup_order`, which catches all exceptions and returns a `tool_result` with `is_error: true` and the message “Tool execution failed”. Monitoring shows two failure modes: the agent retries the identical call until hitting the turn limit, or it immediately calls `escalate_to_human` without trying alternative tools.

Which change follows the documented recommendation and gives Claude the information it needs to select the correct recovery action for each error type?

**English Options**

A. Implement retry logic with exponential backoff inside each tool implementation so transient errors are resolved transparently within the tool before any failure result is surfaced to Claude in the agentic loop.

B. Return error-type-specific messages with `is_error: true`, e.g., “Order not found—try get_customer to search by phone” for data errors and “Database timeout (transient)—retry should succeed” for infrastructure errors.

C. Remove `is_error: true` and return the error details as normal tool content, so Claude reasons about the response as data rather than treating it as a flagged failure condition that biases retry behavior.

D. Add an error classification step in the agentic loop that intercepts tool errors before Claude sees them, then routes to hardcoded retry or escalation logic.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 모든 예외가 동일한 Tool execution failed로 반환되어 에이전트가 데이터 없음, 일시적 DB 장애 등을 구별하지 못한다.
- 정답: B: is_error:true를 유지하고 오류 유형별 메시지와 가능한 다음 행동을 전달한다. 주문 없음에는 대체 조회, 일시적 타임아웃에는 제한된 재시도 등 상황에 맞는 조치를 가능하게 한다.
- 제출 오답: C(제출): 오류 세부 정보를 반환하는 일부 방향은 맞지만 is_error:true를 제거하면 호출 실패라는 기계 판독 신호가 사라진다. 오류 표시와 구체적인 원인/다음 행동을 모두 보존해야 한다.
- 나머지 선택지: A: 도구 내부 재시도는 일시 오류 완화에 도움될 수 있지만 영구적인 업무 데이터 오류나 대체 검색 선택을 직접 해결하지 않는다. D: 하드코딩 분류 경로는 문제에서 요구하는 모델의 상황별 복구 판단에 필요한 메시지 전달을 해결하지 않는다.
- 혼동 방지: is_error는 성공/실패 상태, error-type-specific message는 원인/복구 선택을 위한 의미 정보다.

**주목할 영어 표현**

- Write instructive error messages → 조치 방법이 담긴 오류 메시지 작성
- what Claude should try next → Claude가 다음에 무엇을 시도해야 하는지
- error-type-specific messages → 오류 유형별 메시지

**한 줄 정답 판단 공식:** generic error + 반복/과도한 인계 → 오류 플래그 유지 + 유형 + 원인 + 다음 행동

### Q20 · Original No. 165

내 답: **C** / 정답: **D** — 동적 서브에이전트 선택 (Dynamic Orchestration)

**English Original Question**

You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports.

In production, you observe that simple fact-checking queries, such as “In what year was the Paris Climate Agreement signed?”, traverse all four subagents sequentially, consuming more than 40 seconds and significant tokens per query. Complex comparative research benefits from the complete pipeline. Your query distribution is diverse and continues to evolve as users discover new applications.

What is the most effective approach to optimize for varying query complexity?

**English Options**

A. Create a fast path for factual questions that bypasses subagents entirely, routing every other query through the complete pipeline.

B. Train a query-complexity classifier using labeled historical data to predict the optimal subagent combination, retraining it periodically.

C. Implement pattern-based routing that classifies queries as single-fact, comparative, or analytical and maps each category to a predefined subagent combination.

D. Have the coordinator analyze each query and dynamically determine which subagents are required.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 단순 질의에도 전체 서브에이전트를 호출해 불필요한 지연과 토큰 사용이 발생한다. 복잡한 연구에는 전체 파이프라인이 유용하지만 질의 유형은 다양하고 계속 변한다.
- 정답: D: 코디네이터가 매 질의의 목표·근거·범위·복잡성을 분석해 필요한 서브에이전트만 동적으로 선택한다. 단순 검증에는 필요한 검색/검증만 쓰고, 복잡한 조사에는 추가 분석·종합을 호출할 수 있다.
- 제출 오답: C(제출): 단일 사실/비교/분석 분류를 고정 조합에 매핑하면 계속 변화하는 질의의 다양한 중간 복잡도와 필요한 도구 조합을 세밀하게 반영하기 어렵다.
- 나머지 선택지: A: 사실 질의라 해도 검증이 필요할 수 있고 나머지를 무조건 전체 처리하는 것은 과도하다. B: 학습 분류기는 학습·재학습 비용 및 분포 변화의 영향을 받으며 문제 요구의 유연한 조정에 덜 직접적이다.
- 혼동 방지: 고정 분류/라우팅은 사전 정의 가능한 작업에 적합하고 dynamic orchestration은 필요한 작업 조합을 미리 확정하기 힘든 다양하고 변화하는 질의에 적합하다.

**주목할 영어 표현**

- traverse all four subagents sequentially → 네 서브에이전트를 순차적으로 모두 통과
- diverse and continues to evolve → 다양하고 계속 변화
- dynamically determine which subagents are required → 필요한 서브에이전트를 동적으로 결정

**한 줄 정답 판단 공식:** 고정 전체 파이프라인 낭비 + 다양하고 진화하는 질의 → Coordinator Dynamic Selective Delegation

## 3. 세트별 쪽집게 (오답 7문항만)

| 실제 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 |
|---|---|---|---|---:|
| never reads surrounding files / while still applying your custom review instructions | 주변 파일을 절대 읽지 않음 / 사용자 정의 리뷰 지침을 계속 적용하면서 | 기본 코딩 동작 유지 + 사용자 지침 추가 → --append-system-prompt + 명시적 저장소 탐색 지시 | -p 또는 stdin이 도구를 비활성화한다고 가정 / 허용 도구만 추가 | 36 |
| not provided the complete address / explicitly confirmed the change | 완전한 주소를 제공하지 않음 / 변경을 명시적으로 승인 | 정보 누락 + 승인 미확인 + 상태 변경 → 정보 수집 → 변경 내용 표시 → 명시 승인 → 실행 | 먼저 실행하고 사후 정정 / confirmation flag만 신뢰 | 53 |
| same 80 documents used to develop the prompt / repeatedly inspected incorrect outputs | 프롬프트 개발에 사용한 동일 80개 문서 / 오류 출력을 반복적으로 확인 | 동일 개발 데이터 반복 개선 + 배포 전 검증 → 별도 labeled holdout set | 개발 데이터 점수 향상만으로 배포 / 테스트 데이터를 예시로 사용 | 15 |
| misses concentrated among requests processed later in the batch window / without adding sequential-processing latency | 배치 시간대 후반 요청에 캐시 미스 집중 / 순차 처리 지연을 추가하지 않고 | 동일 prefix + 배치 후반 miss + 순차 지연 금지 → extended cache TTL | 배치를 순차 분할 / prewarm / 요청별 스크립트까지 캐싱 | 82 |
| genuinely require human intervention / policy exceptions | 실제로 사람 개입이 필요한 / 정책 예외 | 일반 상담 인계 판단 → 사용자 요청 OR 정책 예외 OR 의미 있는 진전 불가 | 도구 호출 3번 또는 감정 점수만을 고정 기준으로 사용 | 117 |
| Write instructive error messages / what Claude should try next | 조치 방법이 담긴 오류 메시지 작성 / Claude가 다음에 무엇을 시도해야 하는지 | generic error + 반복/과도한 인계 → 오류 플래그 유지 + 유형 + 원인 + 다음 행동 | 실패 플래그 삭제 / 모든 오류에 동일 복구 적용 | 122 |
| traverse all four subagents sequentially / diverse and continues to evolve | 네 서브에이전트를 순차적으로 모두 통과 / 다양하고 계속 변화 | 고정 전체 파이프라인 낭비 + 다양하고 진화하는 질의 → Coordinator Dynamic Selective Delegation | 질의 유형별 고정 조합 / 단순과 복잡의 이분법 | 165 |

## 4. 이전 정규 대비

- 이전 정규 오답→이번 정답: 8/156/153/44/166/10 (6개). 44는 1·3차 정규 반복 오답에서 개선; 153도 3차 재시험 교정 이후 정규 정답 유지.
- 정규 반복 오답: 53/82/122 (3개). 36은 3차 정규 정답→4차 오답. 15/117/165는 이번 첫 정규 오답(순차 이력은 별도).
- 3세트 취약: 시스템 프롬프트 36, 명시 승인 53, 독립 평가 15, 캐시 TTL 82, 결과 중심 에스컬레이션 117, 오류 유형 메시지 122, 동적 오케스트레이션 165.
- 4차 최종 [전체 성적 및 19개 오답 통합 쪽집게](2026-12-17-mock-04-exam-result.md). 1~3차 정규, 재시험, 순차 성적 및 원본 문제은행 변경하지 않음.
