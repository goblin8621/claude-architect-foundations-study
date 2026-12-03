# 01강 전체 예상문제 및 평가 기록

- 학습일 2026-12-03, 종료 2026-12-04 KST
- 창작 예상문제, 실제 기출 아님. 복수 선택형은 완전 일치만 정답.
- 영어 질문과 선택지는 출제 내용을 보존하고, 한영 병기 시험의 번역 및 선택지별 해설은 Markdown에 맞춰 재구성했다.
- [이론 및 보충 강의](../lessons/01-agent-architecture-i.md)

## 최초 영어 예상문제 — 7/15 (46.7%)

### Q01

A museum is building an assistant that investigates visitor requests involving exhibition schedules, ticket availability, and accessibility. The required sequence of tool calls varies depending on intermediate results. Which architecture is MOST appropriate?

- A. A fixed sequential pipeline that invokes every available tool
- B. A single LLM call without access to external systems
- C. An agentic loop that dynamically selects actions based on observations
- D. A routing system that always selects the same predefined handler

제출: **C** / 정답: **C** / 정답

- A (오답): 고정 전체 도구 호출은 적응성이 부족.
- B (오답): 외부 정보 확인 불가.
- C (정답): 중간 관찰에 따른 동적 선택.
- D (오답): 항상 동일 경로는 부적합.

### Q02

An application receives a Claude response containing both a text block and a tool_use block. The stop_reason is tool_use. What should the application do NEXT?

- A. Return the text block as the final answer
- B. Execute the requested tool and return its result to Claude
- C. Call Claude again without adding any tool results
- D. Terminate because the response already contains natural language

제출: **B** / 정답: **B** / 정답

- A (오답): 도구 미실행.
- B (정답): 도구 처리 후 결과 전달.
- C (오답): 관찰 결과 누락.
- D (오답): 텍스트는 종료 기준 아님.

### Q03

A publishing company processes manuscripts using three required stages: extract metadata, validate formatting, and generate a submission report. Each stage depends on the previous stage. Which pattern is MOST suitable?

- A. Voting
- B. Dynamic task delegation
- C. Parallel sectioning
- D. Prompt chaining

제출: **A** / 정답: **D** / 오답

- A (오답): 동일 업무 반복 판단.
- B (오답): 단계는 이미 확정.
- C (오답): 단계 간 의존성 존재.
- D (정답): 순차 선행 결과 활용.

### Q04

A university assistant handles admission, tuition, and course-registration inquiries. Each category requires different instructions and tools. Which design BEST addresses this requirement?

- A. Classify requests and route them to specialized handlers
- B. Provide all tools to every request and use an identical prompt
- C. Run every specialized handler sequentially
- D. Use repeated evaluation until a category emerges

제출: **D** / 정답: **A** / 오답

- A (정답): 유형별 특화 경로.
- B (오답): 불필요한 도구 노출.
- C (오답): 불필요한 비용.
- D (오답): 평가는 분류 문제 해결 아님.

### Q05

An agent repeatedly calls the same search tool because its previous execution results are not included in subsequent API requests. What is the MOST appropriate fix?

- A. Increase the model's maximum output tokens
- B. Force termination after the first tool call
- C. Append the assistant tool requests and corresponding tool results to the conversation history
- D. Replace structured tool responses with a natural language completion signal

제출: **C** / 정답: **C** / 정답

- A (오답): 출력 한도와 무관.
- B (오답): 필수 후속 작업 중단.
- C (정답): 문맥 누락 해결.
- D (오답): 구조화 결과 대체 불가.

### Q06

An airline assistant must verify a passenger's identity before changing a reservation. A system prompt already specifies this requirement, but occasional violations still occur. Which solution provides the strongest enforcement?

- A. Repeat the verification instruction in every prompt
- B. Implement a programmatic prerequisite gate before reservation changes
- C. Use a larger language model
- D. Ask the model to explain why verification is important

제출: **C** / 정답: **B** / 오답

- A (오답): 실행 차단 보장 못함.
- B (정답): 실제 본인 확인 선행조건 강제.
- C (오답): 큰 모델도 준수 보장 못함.
- D (오답): 설명과 정책 준수 다름.

### Q07

A game localization system independently evaluates terminology consistency, cultural suitability, and translation accuracy. All three checks use the same original text. Which approach BEST reduces latency while preserving the checks?

- A. Execute all evaluations sequentially
- B. Perform only the terminology evaluation
- C. Use a single randomly selected evaluation
- D. Execute independent evaluations concurrently and aggregate their results

제출: **B** / 정답: **D** / 오답

- A (오답): 순차 지연.
- B (오답): 두 검사 누락.
- C (오답): 전체 검사 미보장.
- D (정답): 필수 검사 유지 및 병렬화.

### Q08

A translation agent generates a passage, receives feedback against explicit quality criteria, and revises the passage until it meets those criteria. Which pattern does this describe?

- A. Evaluator-optimizer
- B. Routing
- C. Sectioning
- D. Fixed tool selection

제출: **A** / 정답: **A** / 정답

- A (정답): 평가 피드백 반복 개선.
- B (오답): 경로 선택.
- C (오답): 독립 작업 분할.
- D (오답): 고정 선택은 평가 개선 아님.

### Q09

A climate research assistant investigates unexpected temperature changes. The required research tasks cannot be determined until preliminary evidence is available. Which decomposition strategy is MOST appropriate?

- A. Require the same investigation steps for every case
- B. Generate the final report before retrieving observations
- C. Dynamically decompose the investigation based on intermediate findings
- D. Select all possible research tasks before examining any evidence

제출: **C** / 정답: **C** / 정답

- A (오답): 고정 단계 부적합.
- B (오답): 근거 부족.
- C (정답): 초기 증거 기반 동적 분해.
- D (오답): 증거에 따른 조정 어려움.

### Q10

Which TWO mechanisms should be used to manage a client-side agentic loop's termination and resource consumption? (Select TWO.)

- A. Terminate whenever the assistant generates any text
- B. Use end_turn to identify normal model-turn completion
- C. Treat every non-tool_use response as successful business completion
- D. Apply iteration or execution budgets as protective limits

제출: **B, D** / 정답: **B, D** / 정답

- A (오답): 텍스트와 도구 동시 존재.
- B (정답): 정상 턴 종료.
- C (오답): 업무 성공과 다름.
- D (정답): 자원 보호.

### Q11

A book review system analyzes each chapter independently. It identifies local issues but repeatedly misses contradictions between chapters. Which improvement is MOST appropriate?

- A. Remove all individual chapter reviews
- B. Increase the temperature of each model call
- C. Add a cross-chapter integration pass after the local reviews
- D. Run each chapter review three additional times without sharing results

제출: **D** / 정답: **C** / 오답

- A (오답): 세부 검토 능력 손실.
- B (오답): 누락 문맥 미해결.
- C (정답): 장 간 비교.
- D (오답): 정보 공유 없는 반복은 미해결.

### Q12

An art auction assistant must obtain explicit human approval before placing a bid. Which component should enforce this rule?

- A. A reminder in the generated final answer
- B. A model-generated confidence score
- C. A post-execution notification to the user
- D. A programmatic pre-execution approval check

제출: **A** / 정답: **D** / 오답

- A (오답): 사후 안내 차단 불가.
- B (오답): 확신도는 승인 아님.
- C (오답): 사후 통지.
- D (정답): 실행 전 승인 강제.

### Q13

An application receives stop_reason=end_turn, but the assistant states that the requested inventory information could not be retrieved. How should the application interpret this response?

- A. The business task succeeded because the model returned end_turn
- B. The model turn completed, but the business task may have failed or remain incomplete
- C. The application must immediately execute every available tool
- D. The response is necessarily invalid because an agent cannot finish without success

제출: **A** / 정답: **B** / 오답

- A (오답): 턴 종료와 성공 혼동.
- B (정답): 모델 완료와 업무 실패 분리.
- C (오답): 불필요한 실행.
- D (오답): 실패 안내도 정상 턴 가능.

### Q14

An agent receives two independent tool requests in a single Claude response. Which TWO actions are appropriate? (Select TWO.)

- A. Process each requested tool call
- B. Discard the second tool request to keep the loop simple
- C. Associate each result with its corresponding tool_use_id
- D. Return the first tool result as the final user response

제출: **C, D** / 정답: **A, C** / 오답

- A (정답): 모든 요청 처리.
- B (오답): 정보 누락.
- C (정답): 정확한 호출 결과 연결.
- D (오답): 조기 종료.

### Q15

A document processing service has a stable input format, a fixed validation procedure, and a clearly defined output. Its current workflow meets quality requirements. A team proposes replacing it with a fully autonomous agent. What is the BEST architectural recommendation?

- A. Adopt the autonomous agent because agents are always more accurate
- B. Introduce multiple agents and allow each to redefine the output format
- C. Use autonomous planning for every document regardless of its complexity
- D. Retain the simpler workflow unless additional autonomy addresses a demonstrated requirement

제출: **D** / 정답: **D** / 정답

- A (오답): 항상 정확하다는 근거 없음.
- B (오답): 출력 규격 훼손.
- C (오답): 불필요 비용.
- D (정답): 충족하는 가장 단순한 구조.

## 1차 오답 확인 재시험 — 4/8 (50.0%)

### Q01

A scholarship application system first extracts applicant information, then validates eligibility using the extracted information, and finally generates a decision report. Which architecture is MOST appropriate?

- A. Parallel voting across identical requests
- B. Prompt chaining with validation between stages
- C. An autonomous agent that ignores predefined stages
- D. Random routing to different processors

제출: **B** / 정답: **B** / 정답

- A (오답): 동일 업무 복수 판단 불필요.
- B (정답): 순차 의존 및 검증.
- C (오답): 필수 단계 무시.
- D (오답): 순서 미보장.

### Q02

A travel assistance platform receives requests related to hotel policies, railway schedules, and museum tickets. Each request category requires a different set of tools. Which pattern should be applied?

- A. Evaluator-optimizer
- B. Sequential execution of all available tools
- C. Repeated generation using the same prompt
- D. Routing to specialized handlers

제출: **D** / 정답: **D** / 정답

- A (오답): 품질 개선 패턴.
- B (오답): 관련 없는 도구 실행.
- C (오답): 유형 선택 미해결.
- D (정답): 분류 및 특화 경로.

### Q03

A marketplace assistant occasionally initiates refunds above a mandatory transaction limit despite clear system instructions. What is the MOST reliable corrective action?

- A. Enforce the transaction limit programmatically before executing the refund
- B. Increase the model's reasoning capability
- C. Ask the model to explain the refund policy
- D. Add another natural language reminder

제출: **B** / 정답: **A** / 오답

- A (정답): 코드로 한도 강제.
- B (오답): 준수 보장 불가.
- C (오답): 설명과 강제 다름.
- D (오답): 기존 지시 반복.

### Q04

A scientific report must undergo three independent checks for statistical accuracy, citation formatting, and terminology consistency. How can latency be reduced without removing any required checks?

- A. Skip citation formatting when the report is long
- B. Perform all checks sequentially using a larger model
- C. Execute the independent checks concurrently and aggregate the results
- D. Randomly select two of the three checks

제출: **D** / 정답: **C** / 오답

- A (오답): 필수 누락.
- B (오답): 지연 감소 미보장.
- C (정답): 전체 유지 및 병렬.
- D (오답): 필수 누락.

### Q05

A historical research system independently summarizes documents from different archives but fails to identify conflicting dates across sources. Which improvement BEST addresses the root cause?

- A. Increase the number of independent summaries
- B. Add an integration stage that compares dates and supporting evidence across documents
- C. Increase the creativity of each summary
- D. Remove source references from the summaries

제출: **B** / 정답: **B** / 정답

- A (오답): 문맥 공유 없음.
- B (정답): 출처 간 비교.
- C (오답): 정보 부족 미해결.
- D (오답): 검증 가능성 감소.

### Q06

An assistant may submit a publishing contract only after an authorized editor approves the exact contract version. Which mechanism BEST enforces this requirement?

- A. Notify the editor after submission
- B. Ask the model to estimate the probability of approval
- C. Include an approval reminder in the final response
- D. Verify the editor's approval and contract version before allowing submission

제출: **C** / 정답: **D** / 오답

- A (오답): 사후 통지.
- B (오답): 가능성은 실제 승인 아님.
- C (오답): 실행 차단 불가.
- D (정답): 승인 권한 및 버전 사전 검증.

### Q07

Claude returns end_turn after explaining that a requested weather observation could not be obtained because the data service was unavailable. Which interpretation is correct?

- A. The observation was successfully retrieved
- B. All tools must now be invoked automatically
- C. The model turn completed, but the requested business task did not succeed
- D. The API response is invalid

제출: **C** / 정답: **C** / 정답

- A (오답): 실제 조회 실패.
- B (오답): 불필요 동작.
- C (정답): 턴 완료와 업무 실패 분리.
- D (오답): 실패 안내도 유효.

### Q08

A Claude response contains three client-side tool-use blocks. Which TWO actions should the application perform? (Select TWO.)

- A. Handle all requested tool calls and their errors
- B. Return the first available result as the final answer
- C. Match each tool result to its corresponding tool-use ID
- D. Discard tool calls that appear after the first text block

제출: **B, C** / 정답: **A, C** / 오답

- A (정답): 모든 호출 및 오류 처리.
- B (오답): 조기 종료.
- C (정답): ID 연결.
- D (오답): 텍스트 이후 호출도 유효.

## 2차 최종 취약 개념 확인 — 4/8 (50.0%)

### Q01

A warehouse assistant is allowed to dispatch no more than 100 units per order. Despite clear system instructions, the model occasionally requests dispatches of 150 units. Which architectural change provides a reliable guarantee that the limit is enforced?

- A. Use a more capable model for large orders.
- B. Ask the model to repeat the dispatch policy before acting.
- C. Validate the requested quantity in the dispatch service and reject requests above the limit.
- D. Generate a warning after the dispatch has completed.

제출: **C** / 정답: **C** / 정답

- A (오답): 모델 성능은 보장 아님.
- B (오답): 정책 반복은 강제 아님.
- C (정답): 실행 계층 수량 검증.
- D (오답): 사후 경고.

### Q02

An event management agent may cancel a conference booking only if the booking belongs to the authenticated organizer. Where should this authorization requirement be enforced?

- A. In the execution layer, using trusted authentication and booking ownership records.
- B. In a natural language explanation generated by the model.
- C. In the model's confidence assessment.
- D. In the notification sent after cancellation.

제출: **C** / 정답: **A** / 오답

- A (정답): 신뢰 인증 및 소유권 검증.
- B (오답): 설명은 인가 아님.
- C (오답): 확신은 권한 아님.
- D (오답): 이미 취소됨.

### Q03

An educational platform performs four mandatory and mutually independent checks on examination papers. The checks take 3, 5, 7, and 9 seconds. Assuming negligible aggregation overhead, which design completes all required checks in the shortest time?

- A. Perform only the fastest two checks.
- B. Perform all four sequentially.
- C. Remove the slowest check.
- D. Execute all four concurrently and combine the results.

제출: **A** / 정답: **D** / 오답

- A (오답): 두 필수 검사 누락.
- B (오답): 24초.
- C (오답): 필수 검사 제거.
- D (정답): 9초로 전체 완료.

### Q04

A photo archive must independently verify file integrity, licensing information, image dimensions, and metadata completeness. Which optimization preserves all functional requirements?

- A. Skip licensing verification for large archives.
- B. Run all independent checks in parallel and aggregate their outcomes.
- C. Randomly choose three checks per image.
- D. Return the first successful check as the complete verification result.

제출: **B** / 정답: **B** / 정답

- A (오답): 필수 누락.
- B (정답): 모든 독립 검사 병렬.
- C (오답): 하나 누락.
- D (오답): 조기 완료.

### Q05

A university assistant prepares a scholarship payment of $500. An authorized reviewer approves that amount, but the agent subsequently changes the payment to $800. What should the application do?

- A. Execute the payment because the reviewer has already approved the transaction.
- B. Execute the payment if the model is highly confident.
- C. Block the payment and require approval for the modified amount.
- D. Execute the payment and notify the reviewer afterward.

제출: **A** / 정답: **C** / 오답

- A (오답): 500달러 승인 범위 초과.
- B (오답): 확신도는 승인 아님.
- C (정답): 변경 금액 재승인.
- D (오답): 사후 통지.

### Q06

A theater management agent requires explicit approval before publishing a new performance schedule. Which design ensures that unauthorized publication cannot occur?

- A. Check a trusted approval record before allowing the publication tool to execute.
- B. Remind the agent that approval is important.
- C. Ask the model whether the schedule is likely to be approved.
- D. Publish the schedule and request retrospective approval.

제출: **A** / 정답: **A** / 정답

- A (정답): 실행 전 실제 승인 검사.
- B (오답): 프롬프트 의존.
- C (오답): 가능성은 승인 아님.
- D (오답): 사후 승인.

### Q07

A Claude response requests three independent tools. Two succeed, but the third returns an execution error. Which action is MOST appropriate?

- A. Return the first successful result as the final answer.
- B. Discard the failed request without reporting it.
- C. Restart the entire agent session and remove the previous tool history.
- D. Return all three corresponding tool results, including the error, and allow Claude to determine the next action.

제출: **D** / 정답: **D** / 정답

- A (오답): 결과 누락.
- B (오답): 오류 은폐.
- C (오답): 성공 이력 손실.
- D (정답): 오류 포함 전체 전달.

### Q08

An assistant response contains a text explanation followed by two tool-use blocks, with stop_reason set to tool_use. Which TWO actions should the client application perform? (Select TWO.)

- A. Return the text explanation immediately and terminate the loop.
- B. Process both requested tool calls.
- C. Associate each tool result with its matching tool-use ID and return the results to Claude.
- D. Ignore the second tool call if the first one succeeds.

제출: **A, D** / 정답: **B, C** / 오답

- A (오답): 텍스트는 종료 기준 아님.
- B (정답): 모든 호출 처리.
- C (정답): ID 연결 후 반환.
- D (오답): 두 번째 호출 누락.

## 전체 범위 한영 병기 종합 재시험 — 18/20 (90.0%)

### Q01

An insurance company processes standardized claim forms. Every claim follows the same validation procedure, and the existing process meets all quality requirements. Which architecture is MOST appropriate?

한국어: 보험회사가 표준화된 보험금 청구서를 동일 검증 절차로 처리하고 기존 품질 요구를 충족한다. 가장 적합한 구조는?

- A. A fully autonomous agent that determines a new execution plan for every claim. — 매번 새 계획을 결정하는 자율 에이전트
- B. A predefined workflow with explicit validation steps. — 명시적 검증 단계의 사전 정의 워크플로
- C. Multiple agents that independently redefine the validation rules. — 검증 규칙을 각자 재정의하는 여러 에이전트
- D. An evaluator-optimizer loop that continues indefinitely. — 무기한 평가 최적화 루프

제출: **B** / 정답: **B** / 정답

- A (오답): 불필요 계획.
- B (정답): 고정 검증에 적합.
- C (오답): 일관성 저하.
- D (오답): 무한 반복.

### Q02

An agricultural research assistant investigates unexpected crop failures. Depending on soil analysis results, it may need to retrieve rainfall records, inspect disease reports, or investigate fertilizer usage. Which architecture BEST supports this requirement?

한국어: 작물 피해 조사에서 토양 분석 결과에 따라 강수량, 질병, 비료 사용을 조사한다. 가장 적합한 구조는?

- A. A fixed pipeline that always executes the same investigation steps. — 동일 단계 고정 파이프라인
- B. A single model call without external tools. — 외부 도구 없는 단일 호출
- C. A workflow that terminates immediately after soil analysis. — 토양 분석 후 즉시 종료
- D. An agentic architecture that dynamically selects subsequent actions based on observations. — 관찰 결과 기반 동적 후속 행동

제출: **D** / 정답: **D** / 정답

- A (오답): 고정 조사 부적합.
- B (오답): 외부 조회 불가.
- C (오답): 후속 조사 누락.
- D (정답): 관찰 기반 동적 행동.

### Q03

A developer adds retrieval and database lookup tools to an LLM application. However, the application code still determines the complete execution sequence. Which statement is MOST accurate?

한국어: 검색과 DB 도구를 추가했지만 전체 순서는 코드가 결정한다. 정확한 설명은?

- A. It is an augmented LLM operating within a predefined workflow. — 사전 정의 워크플로 내 확장 LLM
- B. It is necessarily a fully autonomous agent because it has tools. — 도구가 있으므로 완전 자율
- C. It is a multi-agent architecture because multiple tools are available. — 도구가 여러 개이므로 멀티 에이전트
- D. It cannot use retrieval unless the model controls the entire execution flow. — 모델이 전체를 제어해야 검색 가능

제출: **A** / 정답: **A** / 정답

- A (정답): 확장 LLM과 코드 제어.
- B (오답): 도구는 자율성 아님.
- C (오답): 복수 도구는 멀티 에이전트 아님.
- D (오답): 코드 검색 가능.

### Q04

Claude returns a response containing explanatory text and a request to call an inventory tool. The stop_reason is tool_use. What should the client application do NEXT?

한국어: 설명 텍스트와 재고 도구 요청, stop_reason=tool_use. 다음 행동은?

- A. Display the explanatory text and terminate the session. — 텍스트 표시 후 종료
- B. Ignore the tool request because a text response already exists. — 텍스트 있으므로 도구 무시
- C. Execute the requested tool and provide its result in the next model request. — 도구 실행 후 다음 요청에 결과 제공
- D. Generate a new user request without preserving the assistant response. — 이전 응답 없이 새 사용자 요청

제출: **C** / 정답: **C** / 정답

- A (오답): 조기 종료.
- B (오답): 텍스트와 도구 공존.
- C (정답): 실행 후 결과 전달.
- D (오답): 호출 연결 누락.

### Q05

A Claude response contains three independent client-side tool calls. Which TWO actions should the application perform?

한국어: 독립적인 클라이언트 도구 요청 3개. 두 가지 올바른 동작은?

- A. Process all three requested tool calls, including any execution failures. — 실패 포함 모두 처리
- B. Return the first successful tool result as the final answer. — 첫 성공 결과를 최종 답변으로 반환
- C. Discard tool requests that take longer than the first successful request without reporting their status. — 느린 요청을 보고 없이 폐기
- D. Associate each tool result with its corresponding tool_use_id and return the results to Claude. — 각 결과를 tool_use_id에 연결해 Claude에 반환

제출: **A, D** / 정답: **A, D** / 정답

- A (정답): 모든 호출 및 오류.
- B (오답): 조기 종료.
- C (오답): 상태 누락.
- D (정답): ID 연결 후 반환.

### Q06

A research agent repeatedly requests the same document even though the document retrieval tool has already succeeded. Investigation reveals that only the original user message is sent with each new API request. What is the BEST corrective action?

한국어: 문서 검색 성공에도 반복 요청한다. 매번 최초 사용자 메시지만 전송한다. 개선책은?

- A. Increase the maximum output token limit. — 출력 토큰 한도 증가
- B. Preserve assistant tool-use messages and corresponding tool results in the conversation history. — 도구 호출 및 결과를 대화 이력에 보존
- C. Replace the retrieval tool with a more expensive model. — 더 비싼 모델로 대체
- D. Force the agent to stop after every retrieval operation. — 검색 후 강제 종료

제출: **D** / 정답: **B** / 오답

- A (오답): 출력 한도와 무관.
- B (정답): 문맥 누락 근본 해결.
- C (오답): 모델 교체로 누락 해결 불가.
- D (오답): 후속 분석 중단.

### Q07

An agent requests two external data sources. The first tool succeeds, but the second returns a temporary service error. Which response-handling strategy is MOST appropriate?

한국어: 두 외부 도구 중 첫 성공, 둘째 일시 오류. 적절한 처리?

- A. Discard the successful result and restart the entire session. — 성공 결과 폐기 후 세션 재시작
- B. Return only the successful result and mark the entire task as successful. — 성공 결과만 반환하고 전체 성공 표시
- C. Hide the failed tool call from the model. — 오류 숨기기
- D. Return both corresponding tool results, marking the failed result as an error, and allow the model to determine the next action. — 오류 표시 후 두 결과 반환 및 다음 판단

제출: **D** / 정답: **D** / 정답

- A (오답): 성공 이력 낭비.
- B (오답): 부분 실패를 성공 처리.
- C (오답): 실패 은폐.
- D (정답): 전체 결과 오류 표시.

### Q08

An application receives stop_reason=end_turn after Claude explains that a required document could not be retrieved. Which interpretation is correct?

한국어: 필수 문서 조회 실패를 설명하고 end_turn. 올바른 해석?

- A. The document retrieval succeeded because the model completed its turn. — 턴 완료이므로 검색 성공
- B. The API response is necessarily invalid. — API 응답 무효
- C. The model turn completed normally, but the requested business task remains incomplete or failed. — 턴 정상 완료, 업무 실패 또는 미완료
- D. Every available tool must be executed immediately. — 모든 도구 즉시 실행

제출: **C** / 정답: **C** / 정답

- A (오답): 업무 실패.
- B (오답): 유효 응답 가능.
- C (정답): 턴 완료와 업무 실패 분리.
- D (오답): 불필요 호출.

### Q09

A food distribution company first extracts shipment details, then checks storage requirements using those details, and finally generates a transportation plan. Which workflow pattern is MOST suitable?

한국어: 배송 정보 추출→보관 요건 검증→운송 계획. 적합한 패턴?

- A. Prompt chaining with intermediate validation. — 중간 검증 포함 체이닝
- B. Voting across identical shipment requests. — 동일 요청 투표
- C. Parallel execution of all dependent stages. — 의존 단계 병렬
- D. Random routing to different transportation handlers. — 무작위 라우팅

제출: **A** / 정답: **A** / 정답

- A (정답): 순차 의존.
- B (오답): 동일 업무 반복 불필요.
- C (오답): 선행 결과 누락.
- D (오답): 순서 미보장.

### Q10

A city information assistant handles public transportation, waste collection, and building permit inquiries. Each category has distinct instructions, data sources, and tools. Which design BEST reduces irrelevant context and unnecessary tool exposure?

한국어: 교통·쓰레기·건축 허가마다 지시·자료·도구가 다르다. 불필요 문맥과 도구 노출 감소 방법?

- A. Provide every tool and every instruction to every request. — 모든 도구 및 지시 제공
- B. Run all specialized handlers for every request. — 모든 처리기 실행
- C. Repeatedly evaluate the final response without classifying the request. — 분류 없이 최종 응답 반복 평가
- D. Classify the request and route it to the appropriate specialized handler. — 분류 후 특화 처리기 전달

제출: **D** / 정답: **D** / 정답

- A (오답): 불필요 노출.
- B (오답): 불필요 비용.
- C (오답): 경로 선택 미해결.
- D (정답): 관련 처리기로 분류.

### Q11

A digital preservation system performs four mandatory and mutually independent checks. Their execution times are 4, 8, 12, and 16 seconds. Assuming sufficient concurrency and negligible aggregation overhead, which design completes ALL required checks in the shortest time?

한국어: 독립 필수 검사 4/8/12/16초. 충분한 동시성, 취합 무시 시 전체 최단 시간?

- A. Execute only the two fastest checks in 12 seconds. — 빠른 둘만 12초
- B. Execute all four checks concurrently, completing them in 16 seconds. — 넷 모두 동시 16초
- C. Execute all four checks sequentially in 40 seconds. — 넷 순차 40초
- D. Remove the slowest check and execute the remaining checks. — 느린 검사 제거

제출: **B** / 정답: **B** / 정답

- A (오답): 필수 누락.
- B (정답): 16초 전체 완료.
- C (오답): 40초.
- D (오답): 필수 누락.

### Q12

An advertisement generation system creates product descriptions. A separate model evaluates each description against factual accuracy, brand style, and readability criteria. Failed descriptions are revised using evaluation feedback. Which pattern does this describe?

한국어: 상품 설명 생성 후 정확성/문체/가독성 평가 및 수정. 패턴은?

- A. Routing. — 라우팅
- B. Parallel sectioning. — 병렬 분할
- C. Evaluator-optimizer. — 평가 및 최적화
- D. Fixed task delegation without feedback. — 피드백 없는 고정 위임

제출: **C** / 정답: **C** / 정답

- A (오답): 경로 선택 아님.
- B (오답): 독립 분할 아님.
- C (정답): 평가 개선 반복.
- D (오답): 피드백 누락.

### Q13

A disaster recovery planning system must investigate unfamiliar facilities. The number and nature of required assessments depend on findings collected during the investigation. Which approach BEST supports dynamic task decomposition?

한국어: 미확인 시설 조사 결과에 따라 평가 종류와 수가 달라진다. 동적 분해 방식?

- A. An orchestrator that determines necessary subtasks dynamically and delegates them to workers. — 동적 하위 업무 결정 및 위임
- B. A fixed list of assessments that cannot change during execution. — 변경 불가 고정 목록
- C. A voting mechanism that repeats one identical assessment. — 동일 평가 투표
- D. A single predefined handler that ignores newly discovered information. — 새 정보 무시 고정 처리기

제출: **A** / 정답: **A** / 정답

- A (정답): 동적 분해 및 위임.
- B (오답): 변경 불가.
- C (오답): 동일 평가 반복.
- D (오답): 새 정보 무시.

### Q14

A manufacturing assistant must never approve a production batch when its measured defect rate exceeds a mandatory threshold. Despite clear system instructions, the model occasionally approves noncompliant batches. Which TWO changes directly strengthen enforcement?

한국어: 실측 불량률 초과 배치 승인 금지에도 위반 발생. 강제를 강화하는 두 변경?

- A. Increase the model's confidence threshold without checking actual inspection data. — 실제 자료 없이 확신도 상향
- B. Implement a programmatic gate that checks the defect rate before allowing approval. — 승인 전 불량률 검사 게이트
- C. Use trusted inspection records as the source of truth for the policy check. — 신뢰 검사 기록을 기준으로 사용
- D. Send a warning after a noncompliant batch has been approved. — 위반 승인 후 경고

제출: **B, C** / 정답: **B, C** / 정답

- A (오답): 실제 값 미검증.
- B (정답): 실행 전 정책 강제.
- C (정답): 신뢰 데이터 사용.
- D (오답): 사후 경고.

### Q15

A property management assistant receives a request to modify a rental contract. The user is authenticated, but the contract belongs to another property owner. The model reports high confidence that the request is legitimate. What should happen?

한국어: 인증된 사용자지만 타인 계약 변경 요청, 모델 높은 확신. 처리?

- A. Allow the modification because the user has been authenticated. — 인증됐으므로 허용
- B. Allow the modification because model confidence is high. — 확신 높으므로 허용
- C. Modify the contract and notify its owner afterward. — 변경 후 소유자 통지
- D. Reject the modification unless trusted authorization records establish permission. — 신뢰 인가 기록 없으면 거부

제출: **D** / 정답: **D** / 정답

- A (오답): 인증은 인가 아님.
- B (오답): 확신은 증명 아님.
- C (오답): 무권한 변경.
- D (정답): 실제 인가 확인.

### Q16

An authorized purchasing manager approves an order for 20 laboratory devices. Before execution, the agent changes the order quantity to 35 devices. The policy requires approval of the exact order parameters. What should the execution layer do?

한국어: 장비 20개 승인 후 35개 변경. 정확한 파라미터 승인 필수. 처리?

- A. Block execution and obtain approval for the modified order. — 차단 후 재승인
- B. Execute the modified order because the original order was approved. — 기존 승인으로 실행
- C. Execute the order if the model provides a reasonable explanation. — 모델 설명 합리적이면 실행
- D. Execute the order and request retrospective approval. — 실행 후 사후 승인

제출: **A** / 정답: **A** / 정답

- A (정답): 변경 파라미터 재승인.
- B (오답): 승인 범위 초과.
- C (오답): 설명은 승인 아님.
- D (오답): 사후 승인.

### Q17

A conservation agent encounters conflicting evidence about the authenticity of a historical artifact. Its available tools cannot resolve the conflict, and an expert judgment is required. Which action is MOST appropriate?

한국어: 유물 진위 증거 충돌을 도구로 해결 불가, 전문가 필요. 조치?

- A. Select the conclusion with the highest model confidence and treat it as verified. — 최고 확신 결론 검증 처리
- B. Escalate the case to a qualified expert with a structured summary of findings and unresolved issues. — 조사 결과와 미해결 문제를 전문가에게 구조화 이관
- C. Repeat the same tool calls indefinitely. — 같은 도구 무기한 반복
- D. Remove conflicting evidence from the final report. — 충돌 증거 제거

제출: **B** / 정답: **B** / 정답

- A (오답): 확신은 검증 아님.
- B (정답): 전문가 구조화 이관.
- C (오답): 무한 반복.
- D (오답): 증거 제거.

### Q18

An engineering review system separately analyzes electrical, mechanical, and thermal design documents. Each local review is accurate, but the system misses incompatible assumptions shared between documents. Which architectural change BEST addresses the issue?

한국어: 전기·기계·열 문서 개별 분석은 정확하나 문서 간 상충 가정 누락. 개선?

- A. Increase the number of isolated reviews without sharing their findings. — 공유 없이 반복
- B. Replace all document reviews with random sampling. — 무작위 표본으로 대체
- C. Add a cross-document integration pass that compares relevant assumptions and supporting evidence. — 가정과 근거 비교하는 통합 단계
- D. Remove source references to simplify individual review outputs. — 출처 제거

제출: **C** / 정답: **C** / 정답

- A (오답): 문맥 부족 미해결.
- B (오답): 완전성 감소.
- C (정답): 가정 및 근거 통합 비교.
- D (오답): 추적성 감소.

### Q19

An agent sometimes solves requests in two iterations, while complex requests require more than fifteen. The team needs normal completion detection and protection against excessive resource consumption. Which TWO mechanisms are appropriate?

한국어: 일부 2회, 복잡 요청 15회 초과. 정상 종료 판단 및 자원 보호를 위한 두 방법?

- A. Use end_turn as the normal model-turn completion signal. — end_turn 정상 턴 종료 신호
- B. Treat the first generated text block as a mandatory completion signal. — 첫 텍스트 강제 종료
- C. Require exactly five iterations for every request regardless of complexity. — 모든 요청 정확히 5회
- D. Apply configurable iteration, time, or cost budgets as protective limits. — 설정 가능한 반복/시간/비용 보호 한도

제출: **C, D** / 정답: **A, D** / 오답

- A (정답): 정상 턴 종료.
- B (오답): 텍스트는 종료 아님.
- C (오답): 정확히 5회는 과소/과다.
- D (정답): 보호 예산.

### Q20

A report generation agent returns stop_reason=max_tokens before completing a required structured output. The application also has a maximum iteration budget. Which handling strategy is MOST appropriate?

한국어: 필수 구조화 출력 완료 전 max_tokens, 최대 반복 예산 존재. 처리?

- A. Mark the business task as successful because the API returned a response. — API 응답으로 업무 성공 표시
- B. Ignore all execution budgets and continue indefinitely. — 예산 무시 무한 실행
- C. Treat the partial structured output as complete without validation. — 부분 출력 검증 없이 완료
- D. Recognize the incomplete output, apply an appropriate recovery strategy within the remaining budget, and validate the final result before declaring success. — 미완료 인식, 남은 예산 내 복구 후 검증

제출: **D** / 정답: **D** / 정답

- A (오답): 응답은 업무 성공 아님.
- B (오답): 예산 위반.
- C (오답): 불완전 출력.
- D (정답): 예산 내 복구 및 검증.

## 마지막 오답 확인 — 미응시 2문항

정답은 학습자 요청에 따라 응답 후 공개. 점수에는 포함하지 않음.

### Q01

A legal research assistant retrieves a court document successfully, but it requests the same document again during every subsequent model call. The application does not retain prior tool-use messages or tool results. Which solution BEST addresses the root cause?

법률 연구 에이전트가 법원 문서를 성공적으로 검색했지만 이후 모델 호출마다 동일한 문서를 다시 요청합니다. 애플리케이션이 이전 도구 호출 메시지와 실행 결과를 보존하지 않습니다. 근본 원인을 가장 잘 해결하는 방법은 무엇입니까?

- A. Force the assistant to stop after its first tool call. — 첫 번째 도구 호출 이후 강제로 종료한다.
- B. Use a larger model with stronger reasoning capabilities. — 더 뛰어난 추론 능력을 가진 대형 모델을 사용한다.
- C. Preserve previous assistant tool-use messages and corresponding tool results in subsequent requests. — 후속 요청에 이전 Claude의 도구 호출 메시지와 대응하는 실행 결과를 보존한다.
- D. Remove the document retrieval tool. — 문서 검색 도구를 제거한다.

### Q02

A research agent has a maximum budget of 20 model calls. On its third call, Claude returns end_turn after completing all required work. What should the application do?

연구 에이전트에는 최대 20회의 모델 호출 예산이 설정되어 있습니다. 세 번째 호출에서 Claude가 모든 필수 작업을 완료한 뒤 end_turn을 반환했습니다. 애플리케이션은 어떻게 해야 합니까?

- A. Terminate normally after validating the completed business task. — 완료된 실제 업무를 검증한 뒤 정상 종료한다.
- B. Continue until exactly 20 model calls have been performed. — 정확히 20회의 모델 호출을 수행할 때까지 계속 실행한다.
- C. Reset the iteration counter and start another loop. — 반복 횟수를 초기화하고 새로운 루프를 시작한다.
- D. Invoke all remaining tools regardless of whether they are needed. — 필요 여부와 관계없이 남은 모든 도구를 실행한다.

## 최종 평가

영어 전용 15/31 (48.4%), 한영 병기 18/20 (90%), 합산 33/51 (64.7%). 기존 반복 오답 4영역은 종합 시험에서 정답 전환. Conversation History와 Stopping Conditions는 최종 오답. 영어 독해 영향 가능성이 있으나 반복 학습, 난이도 및 범위 차이로 인과 단정 불가. 이후 영어 전용 실전 평가 필요.

## Important Keywords

Conversation History — 대화 이력; Root Cause — 근본 원인; Natural Termination — 정상 종료; Fixed Iteration Count — 고정 반복 횟수; Maximum Iterations — 최대 반복 횟수; Protective Limit — 보호 한도; Mandatory Constraint — 필수 제약조건; Deterministic Enforcement — 결정론적 강제; Approval Scope — 승인 범위; Authorization — 인가; Parallelization — 병렬화; Tool Result Mapping — 도구 결과 매핑.
