# 06강 예상문제 및 해설 | Context Management & Reliability

- 최초 14/15 (93.3%), 단일 10/10, 복수 4/5. 재시험 4문항 미응시, 정답 미공개.
- 학습용 창작 예상문제, 실제 기출 아님. 영문 원문 및 한국어 번역·해설 재구성. 복수 선택 완전 일치 채점.
- [강의 및 보충 설명](../lessons/06-context-reliability.md)

## 최초 시험

### Q01

A long-running equipment rental assistant periodically summarizes its conversation history. After several summarization cycles, it begins confusing exact rental dates, deposit amounts, and customer-agreed conditions. Which architectural change BEST addresses the underlying problem?

장시간 실행되는 장비 대여 상담 에이전트가 주기적으로 대화 이력을 요약합니다. 여러 차례 요약 후 정확한 대여 날짜, 보증금 및 고객과 합의한 조건을 혼동합니다. 근본 문제를 가장 잘 해결하는 아키텍처 변경은?

- A. Increase the length of every generated conversation summary without changing how facts are stored.
  - 사실 저장 방식 변경 없이 요약 길이를 늘린다.
- B. Ask the model to reconstruct missing numerical values from the remaining narrative.
  - 남은 자연어에서 누락 수치를 복원하도록 요청한다.
- C. Maintain structured case facts separately from summarized history and include the relevant exact values in subsequent requests.
  - 요약 이력과 별도로 구조화된 핵심 사실을 유지하고 후속 요청에 관련 정확값을 포함한다.
- D. Clear the entire conversation whenever a customer introduces a new issue.
  - 새 문제가 등장할 때마다 전체 대화를 초기화한다.

제출: C / 정답: C / **정답**

- A (오답): 반복 요약 손실 문제 남음
- B (오답): 추측 위험
- C (정답): 정확한 값과 조건 별도 보존
- D (오답): 업무 연속성 손실

### Q02

A synthesis agent receives large research outputs from several subagents. It frequently omits important findings located in the middle of the aggregated input. Which TWO modifications are MOST appropriate? (Select TWO.)

종합 분석 에이전트가 여러 서브에이전트의 큰 연구 결과를 받고 통합 입력 중간의 중요 발견을 자주 누락합니다. 가장 적절한 두 변경은? (두 개 선택)

- A. Place a concise summary of key findings near the beginning and organize detailed evidence under explicit section headings.
  - 핵심 발견 요약을 앞부분에 배치하고 상세 근거를 명시적 섹션으로 구성한다.
- B. Remove all source metadata to maximize the number of raw findings included.
  - 원시 발견 수를 늘리기 위해 모든 출처 메타데이터를 제거한다.
- C. Require upstream agents to return complete exploration logs and every intermediate reasoning step.
  - 전체 탐색 로그와 모든 중간 추론을 반환하도록 한다.
- D. Have upstream agents return focused structured findings with source references and relevant methodological context.
  - 출처와 관련 방법론적 문맥을 포함한 집중적인 구조화 발견을 반환한다.

제출: AD / 정답: AD / **정답**

- A (정답): 중요 정보 접근성 및 구조 개선
- B (오답): 검증 가능성 손실
- C (오답): 주의 분산 증가
- D (정답): 문맥 축소와 근거 유지

### Q03

An inventory lookup tool returns 60 fields for each item, but the current workflow uses only six of those fields. After many tool calls, irrelevant results consume most of the available context. Which solution reduces context usage while preserving information needed for the current workflow?

재고 도구가 항목당 60개 필드를 반환하나 현재 업무는 6개만 사용합니다. 반복 호출 후 무관한 결과가 문맥 대부분을 차지합니다. 필요한 정보를 보존하며 문맥 사용을 줄이는 방법은?

- A. Require the model to generate a longer explanation after every inventory lookup.
  - 조회마다 더 긴 설명을 요구한다.
- B. Filter tool responses to the relevant fields before adding them to the model context.
  - 모델 문맥에 추가하기 전 관련 필드로 필터링한다.
- C. Discard all inventory lookup results immediately after each call.
  - 호출 직후 모든 결과를 폐기한다.
- D. Increase the maximum output token limit without modifying the tool responses.
  - 도구 응답 변경 없이 최대 출력 토큰 한도를 늘린다.

제출: B / 정답: B / **정답**

- A (오답): 문맥 증가
- B (정답): 입력 전 불필요한 필드 제거
- C (오답): 필수 정보 손실
- D (오답): 입력 문제 해결 불가

### Q04

A customer explicitly states, 'I want to speak with a human representative.' The agent has sufficient tools to investigate the customer's underlying issue and believes it could resolve the case quickly. What should the agent do?

고객이 명시적으로 사람 상담원을 요청합니다. 에이전트는 충분한 도구로 빠르게 해결할 수 있다고 판단합니다. 어떻게 해야 합니까?

- A. Investigate the issue fully before honoring the request for a human representative.
  - 상담원 요청 수용 전에 완전히 조사한다.
- B. Attempt several autonomous resolutions before offering escalation.
  - 전달 전 여러 자동 해결을 시도한다.
- C. Determine whether escalation is justified using the customer's sentiment score.
  - 감정 점수로 전달 타당성을 판단한다.
- D. Honor the explicit request and initiate the human handoff without first investigating the issue.
  - 먼저 조사하지 않고 명시 요청을 수용하여 사람에게 전달한다.

제출: D / 정답: D / **정답**

- A (오답): 불필요한 지연
- B (오답): 자동 해결을 강제
- C (오답): 명확한 요청에 추가 판단 불필요
- D (정답): 사용자 선택 존중

### Q05

A service assistant encounters two situations. In the first, a customer lookup returns multiple records with the same name. In the second, a requested exception is not addressed by the applicable business policy. Which TWO actions are appropriate? (Select TWO.)

고객 조회에서 동명이인 기록이 여러 개 나오고, 다른 상황에서는 요청 예외가 업무 정책에 정의되지 않았습니다. 적절한 두 조치는? (두 개 선택)

- A. Select the most recently updated customer record as the presumed match.
  - 최근 갱신 기록을 일치 대상으로 추정한다.
- B. Request additional identifying information and verify the correct customer before proceeding.
  - 추가 식별 정보를 요청하고 올바른 고객을 확인한다.
- C. Route the undefined policy exception to an authorized human decision-maker.
  - 미정의 예외를 권한 있는 사람에게 전달한다.
- D. Automatically approve the exception if the model reports high confidence.
  - 모델 신뢰도가 높으면 예외를 자동 승인한다.

제출: BC / 정답: BC / **정답**

- A (오답): 신원 근거 아님
- B (정답): 정확 대상 확인
- C (정답): 정책 공백의 적법한 처리
- D (오답): 확신은 인가 아님

### Q06

A research subagent successfully retrieves some documents but encounters repeated timeouts when querying another archive. Its local retry budget is exhausted. Which response would BEST enable the coordinator to recover?

연구 서브에이전트가 일부 문서를 확보했지만 다른 보관소 조회에서 반복 timeout, 자체 재시도 한도 소진. 코디네이터 복구를 가장 잘 돕는 응답은?

- A. Return a structured error containing the failure type, attempted queries, partial results, and potential alternative sources.
  - 실패 유형, 시도한 조회, 부분 결과, 대체 출처를 포함한 구조화 오류를 반환한다.
- B. Return an empty successful result to avoid interrupting the coordinator.
  - 빈 성공 결과를 반환한다.
- C. Return only the generic message 'Unavailable'.
  - 일반적인 사용 불가 메시지만 반환한다.
- D. Terminate the entire research workflow and discard all retrieved documents.
  - 전체 종료 및 확보 문서 폐기.

제출: A / 정답: A / **정답**

- A (정답): 복구에 필요한 구체 정보와 성공 보존
- B (오답): 실패 은폐
- C (오답): 구체 복구 정보 부족
- D (오답): 성공 결과 손실

### Q07

An agent submits an external manufacturing job but receives a timeout after sending the request. The application cannot determine whether the external service has already created the job. Which TWO practices are MOST appropriate before or during recovery? (Select TWO.)

외부 제조 작업 요청 전송 후 timeout이 발생했고 실제 생성 여부를 모릅니다. 복구 전 또는 중 가장 적절한 두 방법은? (두 개 선택)

- A. Assume that the timeout proves the job was never created.
  - timeout이 작업 미생성을 입증한다고 가정한다.
- B. Generate a new logical job identifier for every retry to prevent identifier conflicts.
  - 충돌 방지를 위해 재시도마다 새로운 논리적 작업 식별자를 생성한다.
- C. Check authoritative execution status when possible before repeating the side-effecting operation.
  - 상태 변경 작업 반복 전 가능한 경우 실제 실행 상태를 확인한다.
- D. Use the same logical idempotency key for retries with backend-enforced duplicate prevention.
  - 백엔드 중복 방지와 함께 재시도에 동일 논리적 멱등성 키를 사용한다.

제출: BD / 정답: CD / **오답**

- A (오답): 응답 실패와 실행 실패 혼동
- B (오답): 새 논리 업무로 중복 가능, attempt ID와 구분
- C (정답): 기존 성공 여부 확인
- D (정답): 동일 업무 중복 효과 방지

### Q08

A multi-agent codebase investigation crashes after two subagents have completed their work. Their findings and task states were persisted in durable storage. Which recovery strategy BEST preserves previous work while ensuring that subsequent analysis uses valid information?

두 서브에이전트 완료 후 코드 조사 중 장애가 발생했습니다. 발견 및 상태는 지속 저장소에 기록됐습니다. 이전 업무 보존 및 유효한 후속 분석을 위한 복구는?

- A. Restart every subagent from the beginning regardless of previously completed work.
  - 완료 작업과 무관하게 모두 재시작한다.
- B. Resume using only a natural language statement that the earlier investigation was completed.
  - 완료되었다는 자연어 설명만으로 재개한다.
- C. Load the persisted manifest, validate saved artifacts against the current source version, and resume incomplete tasks with relevant findings.
  - 매니페스트를 로드하고 현재 원본 버전과 결과를 검증한 후 관련 발견과 함께 미완료 업무를 재개한다.
- D. Assume that all saved results remain valid even if the source code has changed.
  - 소스 변경 후에도 저장 결과가 유효하다고 가정한다.

제출: C / 정답: C / **정답**

- A (오답): 불필요 반복
- B (오답): 실제 저장/유효성 미검증
- C (정답): 유효한 결과 재사용 및 선택 복구
- D (오답): 오래된 결과 위험

### Q09

An extraction pipeline achieves 97% aggregate accuracy. Most evaluated records are simple electronic documents, while handwritten forms represent only a small fraction of the dataset. The team plans to remove human review for all document types. Which assessment should be performed first?

전체 정확도 97%, 대부분 단순 전자 문서이며 수기 양식은 소수입니다. 모든 유형의 사람 검토 제거 전 어떤 평가를 먼저 해야 합니까?

- A. Evaluate accuracy separately by document type and relevant fields before expanding automated acceptance.
  - 자동 수용 확대 전 문서 유형 및 관련 필드별 정확도를 평가한다.
- B. Treat the aggregate accuracy as sufficient evidence that every document type performs equally well.
  - 전체 정확도를 모든 유형의 동일 성능 근거로 간주한다.
- C. Evaluate only the most common electronic document type because it contributes the most records.
  - 가장 흔한 전자 문서만 평가한다.
- D. Replace labeled validation with the model's average self-reported confidence.
  - 라벨 검증을 모델 자체 평균 신뢰도로 대체한다.

제출: A / 정답: A / **정답**

- A (정답): 평균에 가려진 취약 구간 발견
- B (오답): 개별 성능 보장 아님
- C (오답): 소수 유형 누락
- D (오답): 자체 확신은 실측 아님

### Q10

A document extraction service must reduce manual review volume without overlooking new errors in high-confidence outputs. Which TWO practices BEST support this objective? (Select TWO.)

높은 신뢰도 출력의 신규 오류를 놓치지 않으면서 수동 검토량을 줄여야 합니다. 가장 적절한 두 방법은? (두 개 선택)

- A. Permanently exempt every high-confidence extraction from any quality review.
  - 높은 신뢰도 결과를 모든 품질 검토에서 영구 제외한다.
- B. Calibrate field-level confidence thresholds against labeled validation data.
  - 라벨 검증 데이터로 필드별 신뢰도 임계값을 보정한다.
- C. Use one unvalidated document-level confidence threshold for every field and document type.
  - 모든 필드와 유형에 검증되지 않은 하나의 문서 임계값을 사용한다.
- D. Perform ongoing stratified random sampling of high-confidence outputs across relevant document types and field segments.
  - 관련 문서 유형과 필드 구간에 걸쳐 높은 신뢰도 결과를 지속적으로 층화 무작위 표본 검사한다.

제출: BD / 정답: BD / **정답**

- A (오답): 높은 확신 오류 미탐
- B (정답): 실측 기반 routing
- C (오답): 구간 성능 차이 무시
- D (정답): 새로운 오류 및 저하 탐지

### Q11

Two credible sources report different measurements for the same research topic. They use different collection periods and measurement methodologies. Which synthesis strategy BEST preserves the reliability of the final report?

신뢰할 수 있는 두 출처가 동일 연구 주제에 다른 측정값을 보고하며 수집 기간과 방법이 다릅니다. 최종 신뢰성을 보존하는 종합 전략은?

- A. Average the two values and present the result as a verified measurement.
  - 평균을 검증된 측정값으로 제시한다.
- B. Preserve both values with claim-level attribution, collection dates, methodological context, and an explanation of any unresolved differences.
  - 두 값을 주장별 출처, 수집일, 방법론적 문맥, 미해결 차이 설명과 함께 유지한다.
- C. Select the larger value because it is likely to represent more comprehensive data.
  - 더 포괄적일 것이라 가정하여 큰 값을 선택한다.
- D. Remove both findings and state that no credible evidence exists.
  - 두 결과를 제거하고 신뢰 근거 없음이라고 한다.

제출: B / 정답: B / **정답**

- A (오답): 비교 가능성 미검증
- B (정답): 정확한 해석 및 검증 가능
- C (오답): 큰 값의 우월 근거 없음
- D (오답): 유효한 근거 폐기

### Q12

A custom agent repeatedly calls the same search tool even though the tool executes successfully. Inspection reveals that every subsequent Messages API request contains only the original user request. Which modification directly addresses the root cause?

검색 도구가 성공해도 반복 호출하며 이후 Messages API 요청에 최초 사용자 요청만 포함됩니다. 근본 해결 변경은?

- A. Terminate the agent after its first successful tool execution, regardless of remaining work.
  - 남은 작업과 무관하게 첫 성공 후 종료한다.
- B. Increase the model's reasoning budget without changing the messages.
  - 메시지 변경 없이 추론 예산 증가.
- C. Replace the original user request with a generic statement that a search has succeeded.
  - 최초 요청을 검색 성공이라는 일반 설명으로 대체한다.
- D. Preserve the relevant conversation history, including the assistant's tool-use response and its corresponding user tool-result blocks, in subsequent requests.
  - 이후 요청에 assistant 도구 호출과 대응 user 결과를 포함한 관련 이력을 보존한다.

제출: D / 정답: D / **정답**

- A (오답): 증상만 막고 업무 중단
- B (오답): 누락 정보 해결 불가
- C (오답): 실제 결과 부족
- D (정답): 이전 실행에 근거한 다음 판단

### Q13

In a standard synchronous client-tool workflow, Claude returns three independent tool_use blocks in one assistant response. Two tools succeed and the third fails. Which TWO actions correctly preserve the API conversation contract? (Select TWO.)

표준 동기식 클라이언트 도구 워크플로에서 하나의 assistant 응답에 독립적인 tool_use 세 개가 반환되고 두 개 성공, 세 번째 실패. API 규약을 보존하는 두 조치는? (두 개 선택)

- A. Preserve the assistant response containing all three tool_use blocks in the conversation history.
  - 세 tool_use를 포함한 assistant 응답을 이력에 보존한다.
- B. Return a result for each call, including an error result for the failed tool, using matching tool_use_id values in the next user message.
  - 다음 user 메시지에 일치 tool_use_id로 오류 포함 각 호출 결과를 반환한다.
- C. Return only the first successful result and discard the remaining tool calls.
  - 첫 성공만 반환하고 나머지 호출 폐기.
- D. Replace the tool-use response with a single natural language summary and omit all tool identifiers.
  - 자연어 요약으로 대체하고 모든 식별자를 생략한다.

제출: AB / 정답: AB / **정답**

- A (정답): 호출 및 식별자 보존
- B (정답): 모든 실제 결과 연결
- C (오답): 규약 위반 및 결과 누락
- D (오답): 구조적 연결 손실

### Q14

An agentic loop has a maximum model-call budget of 20. On its fourth call, Claude returns stop_reason: end_turn, but the application has not independently verified whether the requested external operation completed successfully. What is the MOST appropriate action?

최대 모델 호출 20회, 네 번째에 end_turn 반환, 외부 업무 성공 여부는 독립 검증하지 않았습니다. 가장 적절한 조치는?

- A. Continue calling the model until exactly 20 calls have been made.
  - 정확히 20회까지 계속 호출한다.
- B. Immediately mark the external operation successful because end_turn proves business completion.
  - end_turn이 업무 완료를 증명하므로 성공 표시한다.
- C. End the normal model loop and separately determine the business outcome from authoritative execution state.
  - 정상 루프 종료 및 실제 실행 상태로 업무 결과 별도 판단한다.
- D. Ignore stop_reason and inspect the generated text for a word such as 'complete'.
  - stop_reason 무시하고 자연어 완료 단어를 확인한다.

제출: C / 정답: C / **정답**

- A (오답): 보호 한도는 목표 횟수 아님
- B (오답): 모델 턴과 업무 성공 혼동
- C (정답): 종료와 실제 검증 분리
- D (오답): 구조적 상태 무시

### Q15

A media archive submits metadata extraction batches every seven hours. Successfully processed batches may require up to 24 hours, and downstream verification and storage require three additional hours. Under these planning assumptions, what is the worst-case end-to-end processing time for a record arriving immediately after a batch submission?

7시간마다 메타데이터 배치를 제출합니다. 성공 처리 최대 24시간, 후속 검증·저장 추가 3시간. 계획 가정상 제출 직후 도착한 기록의 최대 전체 시간은?

- A. 27 hours.
  - 27시간.
- B. 34 hours.
  - 34시간.
- C. 31 hours.
  - 31시간.
- D. 24 hours.
  - 24시간.

제출: B / 정답: B / **정답**

- A (오답): 24+3 대기 누락
- B (정답): 7+24+3=34h
- C (오답): 7+24 후처리 누락
- D (오답): 대기와 후처리 누락

## 오답 확인 재시험 (미응시 4문항)

종료 요청에 따라 미응시 처리. 정답 및 해설 미공개.

### R01

An automated laboratory system submits a request to reserve a testing instrument. The request times out after transmission. The application does not know whether the reservation already exists, and duplicate reservations are costly. What should the application do FIRST?

자동화 실험실 시스템이 시험 장비 예약을 요청한 후 timeout 발생. 예약 존재 여부 불확실, 중복 비용이 큽니다. 가장 먼저 무엇을 해야 합니까?

- A. Create another reservation using a new logical reservation identifier.
  - 새 논리적 예약 식별자로 다른 예약 생성.
- B. Assume the original request failed and permanently discard its state.
  - 최초 실패로 가정하고 상태 영구 폐기.
- C. Query the authoritative reservation service to determine the original operation's status.
  - 실제 예약 서비스에서 최초 업무 상태 조회.
- D. Ask the model whether it believes the reservation was successful.
  - 모델에게 예약 성공 여부를 판단하도록 요청.

### R02

A document dispatch service retries an external delivery request after a network failure. The service must prevent duplicate deliveries while retaining an audit record of every execution attempt. Which TWO identifier practices satisfy these requirements? (Select TWO.)

문서 발송 서비스가 네트워크 장애 후 배송 재시도. 모든 실행 시도의 감사 기록을 유지하면서 중복 배송 방지. 두 식별자 관리 방법은? (두 개 선택)

- A. Reuse the same logical operation's idempotency key across retries, with backend-enforced deduplication.
  - 백엔드 중복 방지와 동일 논리 업무의 멱등성 키 재사용.
- B. Assign a new logical delivery identifier to every retry.
  - 재시도마다 새 논리 배송 식별자 부여.
- C. Remove all attempt identifiers so that individual retries cannot be distinguished.
  - 모든 시도 식별자를 제거하여 개별 재시도 구분 불가.
- D. Record a distinct attempt identifier for each execution attempt while preserving the logical operation identity.
  - 논리 업무 식별자를 보존하면서 각 시도별 별도 식별자 기록.

### R03

An external service does not provide an authoritative operation-status query or an idempotency mechanism. An agent receives a timeout after submitting an irreversible operation. Which recovery approach is MOST appropriate?

외부 서비스에 실제 상태 조회 및 멱등성 기능이 없습니다. 되돌릴 수 없는 업무 제출 후 timeout. 가장 적절한 복구는?

- A. Automatically retry the operation until a successful response is received.
  - 성공 응답까지 자동 재시도.
- B. Treat the outcome as uncertain and escalate for reconciliation before repeating the operation.
  - 결과 불확실 처리 및 반복 전 실제 상태 확인을 위해 담당자 전달.
- C. Mark the operation completed because the request was transmitted.
  - 전송했으므로 완료 표시.
- D. Create a new request identity and retry immediately.
  - 새 요청 식별자 생성 후 즉시 재시도.

### R04

A workflow persists an idempotency key before submitting an external production order. After a process crash, the coordinator finds that the order's final status is unknown. The external service supports reliable idempotent retries and status queries. Which TWO actions BEST support safe recovery? (Select TWO.)

외부 생산 주문 제출 전 멱등성 키를 저장합니다. 프로세스 장애 후 최종 상태 불명, 외부 서비스가 신뢰 가능한 멱등성 재시도와 상태 조회 지원. 안전 복구를 돕는 두 조치는? (두 개 선택)

- A. Discard the persisted key and generate a new operation identity.
  - 저장 키 폐기 후 새 업무 식별자 생성.
- B. Reconcile the recorded task with the external service's authoritative execution status.
  - 기록된 업무와 외부 실제 실행 상태 대조.
- C. Reuse the persisted idempotency key if the original logical operation requires retrying.
  - 기존 논리 업무 재시도 필요 시 저장 멱등성 키 재사용.
- D. Mark the task as successful solely because an idempotency key was saved.
  - 키가 저장되었다는 이유만으로 성공 표시.

## 최종 평가 및 시험 표현

Q07 BD→CD: timeout은 실행 실패 확정 아님. authoritative status 확인, same logical idempotency key와 backend dedup. logical operation ID는 동일 업무 재시도에 유지, attempt ID는 개별 시도마다 변경 가능. 상태 조회/안전한 멱등성 미지원 시 불확실 상태로 담당자에게 전달. 새 업무 ID로 재시도하면 중복 효과 가능. Q12 대화 이력 보존, Q13 모든 호출 및 실패 결과 반환, Q14 end_turn 정상 종료와 업무 검증 분리, Q15 7+24+3=34h 모두 정답. 기존 핵심 취약 4/4 직접 개선 확인. 전체 누적 106/136 (77.9%), 한영 91/105 (86.7%), 영어 15/31 (48.4%). 02~06 최초 단일49/53, 복수16/22. 실제 합격 점수와 별개.

Important Keywords: Persistent Case Facts, Lost in the Middle, Tool Result Filtering, Explicit Human Request, Policy Gap, Structured Error Propagation, Uncertain Execution, Idempotency Key, Logical Operation ID, Attempt ID, Authoritative State, Reconciliation, Durable Manifest, Segmented Evaluation, Confidence Calibration, Stratified Random Sampling, Provenance, Conversation History, tool_use_id, end_turn, Worst-case End-to-end Time.
