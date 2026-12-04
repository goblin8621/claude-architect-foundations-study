# 02강 예상문제 및 해설 | Multi-Agent Architecture

- 2026-12-04, 한영 병기 최초 12/15 (80%). 복수 선택 완전 일치 기준.
- 창작 문제, 실제 기출 아님. 영어 원문과 한국어 번역을 보존하되 번역 및 해설은 Markdown용으로 재구성.
- [강의](../lessons/02-multi-agent-architecture.md)

## Q01

A multi-agent system investigates the long-term impact of urban development. The coordinator assigns tasks covering economic and environmental effects, but the final report consistently omits social and transportation impacts. All assigned subagents perform their tasks accurately. What is the MOST appropriate architectural improvement?

도시 개발 장기 영향 조사에서 경제·환경만 할당하고 사회·교통 영향이 누락된다. 모든 서브에이전트는 할당 업무를 정확히 수행한다. 가장 적합한 개선은?

- A. Increase the reasoning capability of the existing subagents.
  - 기존 추론 능력 향상
- B. Run the existing research tasks repeatedly until additional findings appear.
  - 기존 조사 반복
- C. Improve the coordinator's task decomposition to cover all required research dimensions.
  - 모든 필수 영역을 포함하도록 업무 분해 개선
- D. Replace the synthesis agent with a faster report-writing model.
  - 더 빠른 보고서 모델로 교체

제출: C / 정답: C / **정답**

- A (오답): 추론 강화는 미할당 영역 해결 못함
- B (오답): 기존 범위 반복
- C (정답): 필수 범위 누락 해결
- D (오답): 작성 속도와 무관

## Q02

A coordinator invokes every available research, analysis, validation, and reporting subagent for every user request, including simple factual lookups. Which change BEST reduces unnecessary latency and resource consumption?

단순 조회에도 조사·분석·검증·보고 에이전트를 모두 호출한다. 불필요한 지연과 자원 사용 감소 방법은?

- A. Dynamically select subagents based on the complexity and requirements of each request.
  - 요청 복잡도와 요구에 따라 동적 선택
- B. Remove all specialized subagents and prohibit future delegation.
  - 모든 전문 에이전트 제거 및 위임 금지
- C. Execute the complete pipeline twice to improve result consistency.
  - 전체 파이프라인 두 번 실행
- D. Increase the maximum context window of every subagent.
  - 모든 문맥 창 확대

제출: A / 정답: A / **정답**

- A (정답): 필요한 에이전트만 선택
- B (오답): 복잡 업무 장점 제거
- C (오답): 비용 증가
- D (오답): 불필요 호출 미해결

## Q03

A research team wants each subagent to explore a distinct aspect of a broad scientific question. However, three agents frequently retrieve the same papers and return nearly identical findings. Which improvement BEST addresses the root cause?

서로 다른 과학 조사 영역을 맡겨야 하나 세 에이전트가 동일 논문과 유사 결과를 반환한다. 근본 해결은?

- A. Increase the number of agents investigating the same general question.
  - 동일 질문 에이전트 증가
- B. Ask the synthesis agent to discard all findings except the longest response.
  - 가장 긴 응답 외 폐기
- C. Require every agent to use exactly the same search queries.
  - 동일 검색 질의 강제
- D. Define distinct research scopes and relevant deliverables for each delegated task.
  - 각 업무별 구분된 조사 범위와 산출물 정의

제출: D / 정답: D / **정답**

- A (오답): 중복 증가
- B (오답): 길이는 품질 아님
- C (오답): 중복 악화
- D (정답): 범위 구분으로 중복 감소

## Q04

A coordinator has collected detailed evidence from a literature-search subagent. It then invokes an analysis subagent with the instruction: 'Analyze the findings from our previous conversation.' The analysis subagent produces unsupported conclusions. What is the MOST likely architectural cause?

문헌 조사 결과를 확보했지만 분석 에이전트에 이전 대화의 결과를 분석하라고만 요청해 근거 없는 결론이 생성됐다. 원인은?

- A. The analysis subagent has too many explicit source references.
  - 출처 참조 과다
- B. The required research findings were not explicitly passed into the subagent's isolated context.
  - 필요 조사 결과를 독립 문맥에 명시적으로 전달하지 않음
- C. The coordinator used a structured task description instead of natural language.
  - 구조화된 업무 설명 사용
- D. The subagent automatically inherited too much of the coordinator's conversation history.
  - 부모 대화 이력 과다 자동 상속

제출: B / 정답: B / **정답**

- A (오답): 근거 없음
- B (정답): 필요 문맥 누락
- C (오답): 구조화는 도움 가능
- D (오답): 자동 상속 가정 금지

## Q05

Which TWO practices help a downstream analysis agent reliably use research findings produced by other subagents? (Select TWO.)

후속 분석 에이전트가 다른 서브에이전트의 조사 결과를 신뢰성 있게 활용하도록 돕는 두 방법은?

- A. Explicitly provide the relevant prior findings and task requirements.
  - 관련 선행 결과와 요구사항 명시 제공
- B. Assume that all agents automatically share the same conversation history.
  - 동일 대화 이력 자동 공유 가정
- C. Preserve source identifiers and relevant uncertainty information when transferring findings.
  - 출처 식별자 및 불확실성 보존
- D. Transfer only a success flag and omit the actual research evidence.
  - 성공 플래그만 전달하고 근거 생략

제출: AB / 정답: AC / **오답**

- A (정답): 필수 입력 제공
- B (오답): 자동 공유 가정은 잘못
- C (정답): 근거 및 한계 추적
- D (오답): 실제 분석 근거 없음

## Q06

Two subagents have separate context windows, but both are configured to access the same confidential file directory. Which statement is MOST accurate?

두 서브에이전트가 독립 문맥 창을 갖지만 동일 기밀 디렉터리에 접근한다. 정확한 설명은?

- A. Separate context windows automatically prevent both agents from reading the same files.
  - 독립 문맥이 동일 파일 읽기 자동 방지
- B. Context isolation makes file access permissions unnecessary.
  - 문맥 격리로 파일 권한 불필요
- C. All files accessed by one agent automatically become part of the other agent's conversation history.
  - 읽은 파일이 다른 이력에 자동 포함
- D. Context isolation separates working context, but actual file access must be controlled independently.
  - 문맥 분리와 실제 파일 접근 별도 통제

제출: D / 정답: D / **정답**

- A (오답): 문맥은 권한 아님
- B (오답): 실제 권한 필요
- C (오답): 파일 접근과 이력 공유 다름
- D (정답): 독립 보안 통제

## Q07

A developer defines several specialized subagents using AgentDefinition. However, the coordinator is not configured to invoke them. According to the exam guide's Agent SDK terminology, which tool should be included in the coordinator's allowedTools configuration for subagent invocation?

AgentDefinition으로 서브에이전트를 정의했으나 호출 설정이 없다. 시험 가이드 기준 allowedTools에 넣을 도구는?

- A. Read
  - 파일 읽기
- B. Task
  - 작업 위임 도구
- C. Glob
  - 파일 패턴 검색
- D. Write
  - 파일 쓰기

제출: A / 정답: B / **오답**

- A (오답): 파일 읽기만
- B (정답): 서브에이전트 호출
- C (오답): 경로 검색
- D (오답): 파일 작성

## Q08

A coordinator frequently selects a document-analysis subagent for tasks that require external literature discovery. The analysis subagent's execution instructions are appropriate, but the coordinator cannot clearly distinguish its intended use from the research subagent. Which configuration should be improved FIRST?

문헌 검색에 분석 에이전트를 잘못 선택한다. 실행 지침은 적절하지만 역할 구분이 어렵다. 우선 개선할 설정은?

- A. The agent descriptions that explain when each specialized subagent should be invoked.
  - 각 전문 에이전트 호출 시점을 설명하는 description
- B. The maximum output token limit of the report-writing agent.
  - 보고서 에이전트 출력 토큰 한도
- C. The session expiration time of the entire application.
  - 세션 만료 시간
- D. The output formatting instructions for the final report.
  - 최종 보고서 형식 지침

제출: A / 정답: A / **정답**

- A (정답): 선택 기준 명확화
- B (오답): 출력 길이 무관
- C (오답): 세션 무관
- D (오답): 형식은 선택 기준 아님

## Q09

A coordinator must run three independent research tasks that take 12, 18, and 25 seconds. A synthesis task takes another 10 seconds and requires all three research results. Assuming sufficient concurrency and negligible coordination overhead, which execution strategy completes all required work in the shortest time?

독립 조사 12/18/25초, 모든 결과에 의존하는 통합 10초. 충분한 동시성 및 오버헤드 무시 시 전체 최단 실행은?

- A. Execute all four tasks simultaneously and complete the workflow in 25 seconds.
  - 넷 모두 동시 25초
- B. Execute all research tasks sequentially and then run synthesis in a total of 65 seconds.
  - 전체 순차 65초
- C. Execute the research tasks concurrently, wait for all results, and then run synthesis in a total of 35 seconds.
  - 조사 병렬 후 통합 35초
- D. Skip the slowest research task and synthesize the remaining findings.
  - 가장 느린 조사 생략

제출: C / 정답: C / **정답**

- A (오답): 의존성 위반
- B (오답): 충족하나 느림
- C (정답): max+10=35초
- D (오답): 필수 누락

## Q10

A coordinator needs to initiate three independent subagent tasks using the Agent SDK. Which TWO practices support efficient parallel execution while preserving reliable result handling? (Select TWO.)

SDK로 독립 서브에이전트 세 업무를 시작한다. 효율적 병렬 실행과 신뢰성 있는 결과 처리 두 방법은?

- A. Wait for each independent subagent to finish before requesting the next one.
  - 각 작업 완료 후 다음 요청
- B. Issue multiple independent subagent tool calls in the same coordinator response when supported.
  - 지원 시 같은 응답에서 복수 독립 호출
- C. Return the first completed subagent result and discard the remaining required results.
  - 첫 완료 결과만 반환하고 나머지 폐기
- D. Collect the corresponding results from all required subagent calls before proceeding to dependent synthesis.
  - 의존 통합 전 모든 필수 호출 결과 수집

제출: BD / 정답: BD / **정답**

- A (오답): 불필요 순차
- B (정답): 병렬 시작 가능
- C (오답): 필수 결과 누락
- D (정답): 전체 결과 취합

## Q11

A research system produces a final report containing unsupported factual claims, even though the original research agents collected reliable citations. The citations are lost as findings pass through analysis and synthesis agents. Which design change BEST addresses this issue?

최초 조사에서 신뢰 출처를 확보했지만 분석·통합 중 출처 손실로 근거 없는 최종 주장이 생성된다. 개선은?

- A. Increase the temperature of the final report-writing model.
  - 보고서 모델 temperature 증가
- B. Require every agent to produce shorter summaries without metadata.
  - 메타데이터 없는 짧은 요약 강제
- C. Add citations generated from the report-writing model's general knowledge.
  - 모델 일반 지식으로 출처 생성
- D. Preserve claim-level source references throughout inter-agent handoffs and synthesis.
  - 인계와 통합 전체에서 주장별 출처 보존

제출: D / 정답: D / **정답**

- A (오답): 근거 복구 못함
- B (오답): 출처 손실 악화
- C (오답): 근거 없는 출처 위험
- D (정답): 추적성 유지

## Q12

A synthesis agent returns a well-written report, but the coordinator identifies insufficient evidence for one required research topic. The other topics are adequately supported. What should the coordinator do NEXT?

보고서는 잘 작성됐지만 한 필수 주제 근거 부족, 나머지는 충분하다. 다음 조치는?

- A. Accept the report because all originally assigned subagents completed their tasks.
  - 할당 작업 완료로 보고서 승인
- B. Delegate targeted follow-up research for the insufficiently supported topic and update the synthesis.
  - 부족 주제 표적 추가 조사 후 통합 갱신
- C. Discard every existing finding and restart the entire research process.
  - 모든 결과 폐기 후 재시작
- D. Remove the insufficiently supported topic from the report regardless of the original requirements.
  - 요구와 무관하게 부족 주제 제거

제출: B / 정답: B / **정답**

- A (오답): 실행 완료와 품질 다름
- B (정답): 누락만 보완
- C (오답): 비용 낭비
- D (오답): 요구 위반

## Q13

During a multi-agent workflow, two independent research tasks succeed and persist their results. A third task fails because of a temporary service outage. Which recovery strategy is MOST appropriate?

독립 조사 둘은 성공해 영속 저장, 셋째 일시 장애로 실패. 복구 전략은?

- A. Delete all saved results and restart every research task.
  - 저장 결과 삭제 후 전부 재시작
- B. Mark the workflow as successful because most research tasks succeeded.
  - 대부분 성공으로 전체 성공 표시
- C. Preserve the successful results and retry or recover the failed task within the configured execution budget.
  - 성공 결과 유지, 예산 내 실패 작업 복구
- D. Retry the failed task indefinitely until it succeeds.
  - 무기한 재시도

제출: C / 정답: C / **정답**

- A (오답): 성공 결과 낭비
- B (오답): 필수 실패 남음
- C (정답): 선택적 복구
- D (오답): 자원 통제 실패

## Q14

A team has completed an extensive research session and wants to explore two alternative report strategies independently, without repeating the shared preliminary analysis. Which session-management approach is MOST appropriate?

공통 초기 분석을 반복하지 않고 두 보고서 전략을 독립 검토한다. 세션 관리 방법은?

- A. Fork the completed session into independent branches for the two strategies.
  - 완료 세션을 독립 분기로 나눔
- B. Start two entirely new sessions without providing prior research findings.
  - 이전 결과 없이 새 세션 둘
- C. Delete the existing session history before evaluating each alternative.
  - 기존 이력 삭제
- D. Use one shared mutable conversation and allow both alternatives to overwrite each other's analysis.
  - 공유 변경 문맥에서 서로 덮어쓰기 허용

제출: A / 정답: A / **정답**

- A (정답): 공통 기반 독립 분기
- B (오답): 재조사 가능
- C (오답): 공통 기반 제거
- D (오답): 독립성 훼손

## Q15

A multi-agent publishing workflow requires reliable recovery after crashes and explicit approval before external publication. Which TWO mechanisms should be implemented? (Select TWO.)

장애 후 신뢰성 있는 복구와 외부 게시 전 명시적 승인이 필요하다. 두 메커니즘은?

- A. Rely on each subagent's natural language statement that its work has been saved.
  - 저장했다는 자연어 진술에 의존
- B. Persist task states and completed result references in a recoverable manifest.
  - 복구 가능한 매니페스트에 작업 상태 및 결과 참조 영속 저장
- C. Enforce a trusted, parameter-specific approval check before the publication tool executes.
  - 게시 실행 전 신뢰 가능한 파라미터별 승인 검사 강제
- D. Allow any subagent to publish when its model confidence exceeds a predefined threshold.
  - 모델 확신도 기준 초과 시 게시 허용

제출: AB / 정답: BC / **오답**

- A (오답): 실제 저장 보장 없음
- B (정답): 복구 가능 상태 저장
- C (정답): 사전 승인 강제
- D (오답): 확신은 승인 아님

## 오답 확인 재시험 — 미응시 6문항

정답은 미응시 상태이므로 공개하지 않으며 점수 미반영.

### Q1

A wildlife research coordinator has collected animal population data from one subagent. A newly invoked statistical analysis subagent is asked to calculate population trends, but it receives only the instruction 'Analyze the data we collected earlier.' Which action BEST resolves the problem?

야생동물 개체 수 조사 후 통계 분석 에이전트에 이전 자료를 분석하라고만 지시했다. 해결 방법은?

- A. Increase the analysis agent's maximum output token limit.
  - 출력 토큰 한도 증가
- B. Wait until the subagent automatically inherits the coordinator's complete conversation history.
  - 전체 대화 자동 상속 대기
- C. Restart the population research without changing the information passed to the analysis agent.
  - 전달 정보 변경 없이 조사 재시작
- D. Explicitly provide the relevant population data, source references, and analysis requirements.
  - 관련 개체 수 자료, 출처 및 분석 요구 명시 제공

### Q2

A multi-agent legal research system transfers evidence from a document research agent to a legal analysis agent. Which TWO practices improve the reliability of the downstream analysis? (Select TWO.)

법률 연구 시스템에서 문서 조사 결과를 법률 분석 에이전트에 전달한다. 신뢰성 향상 두 방법은?

- A. Include relevant evidence and the specific analysis objective in the delegated task.
  - 관련 근거와 구체 분석 목표 포함
- B. Preserve document references, evidence limitations, and unresolved contradictions.
  - 문서 참조, 한계, 미해결 모순 보존
- C. Assume the analysis agent already knows every document examined by the research agent.
  - 모든 문서를 이미 안다고 가정
- D. Transfer only a Boolean flag indicating that research completed successfully.
  - 성공 Boolean 플래그만 전달

### Q3

A coordinator must delegate a complex investigation to a registered specialist that can perform its own reasoning and tool calls. Under the Agent SDK terminology used in the exam guide, which tool initiates this delegated subagent execution?

등록된 전문 에이전트에게 자체 추론·도구 호출 업무를 위임한다. 시험 기준 호출 도구는?

- A. Glob, because it locates files matching a pattern.
  - Glob: 패턴 파일 검색
- B. Read, because it retrieves the contents of a document.
  - Read: 문서 내용 조회
- C. Task, because it invokes a subagent to perform a delegated objective.
  - Task: 위임 목표 수행 서브에이전트 호출
- D. Write, because it creates a file containing the assigned task.
  - Write: 업무 내용 파일 생성

### Q4

A developer wants a coordinator to select an appropriate specialized subagent and then invoke it using the Agent SDK terminology in the exam guide. Which TWO configurations directly support these requirements? (Select TWO.)

적합한 전문 에이전트를 선택하고 시험 기준 SDK로 호출하려 한다. 두 설정은?

- A. Increase the output token limit of the coordinator without defining agent roles.
  - 역할 정의 없이 출력 토큰 증가
- B. Provide clear agent descriptions explaining when each specialist should be used.
  - 호출 시점 설명 description 제공
- C. Enable only the Read tool and assume it can spawn registered subagents.
  - Read만 활성화하고 생성 가능 가정
- D. Configure the coordinator to use the Task tool for subagent invocation.
  - Task 도구 호출 설정

### Q5

A museum catalog agent reports that its updated records have been saved, but a subsequent application crash reveals that no records were actually persisted. Which architectural improvement BEST addresses the root cause?

박물관 목록 에이전트가 저장했다고 보고했지만 장애 후 영속 기록이 없었다. 근본 해결은?

- A. Persist the actual records in a durable store and verify successful persistence before marking the task complete.
  - 실제 기록 영속 저장 및 완료 전 검증
- B. Require the agent to state twice that the records were successfully saved.
  - 저장 성공 진술 두 번 요구
- C. Increase the model's confidence threshold for reporting completion.
  - 완료 보고 확신도 기준 증가
- D. Discard all previous task state after each execution.
  - 실행 후 이전 상태 전부 폐기

### Q6

A multi-agent procurement workflow must resume unfinished tasks after a process failure and must not place an order without approval of the exact supplier, quantity, and price. Which TWO mechanisms are necessary? (Select TWO.)

구매 워크플로는 장애 후 미완료 업무 재개와 정확한 공급업체·수량·가격 사전 승인이 필요하다. 두 메커니즘은?

- A. Allow the coordinator to infer approval from the model's confidence score.
  - 모델 확신도로 승인 추론
- B. Verify trusted approval records against the actual order parameters before execution.
  - 실행 전 실제 주문 파라미터와 신뢰 승인 기록 대조
- C. Persist task statuses, completed results, and recovery checkpoints in durable storage.
  - 상태, 결과, 체크포인트 영속 저장
- D. Trust a subagent's natural language claim that every completed task was saved.
  - 모든 작업 저장했다는 자연어 진술 신뢰

## 최종 평가 및 중요 키워드

Context Isolation / Explicit Context Passing (문맥 격리/명시 전달), Provenance (출처), Task Tool (서브에이전트 호출), State Persistence (영속화), Approval Gate (승인 게이트), Trusted Application State (신뢰 상태), Deterministic Enforcement (결정론적 강제). 단일 11/12, 복수 1/3. 01강 병렬화와 복수 호출 개선 유지, 문맥 전달 및 승인 관련 복습 지속. 영어 독해는 별도 영어 전용 시험에서 검증.
