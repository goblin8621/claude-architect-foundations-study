# 03강 예상문제 및 해설 | MCP & Tool Design

- 최초 한영 병기 13/15 (86.7%); 재시험 3/4 (75%); 합산 16/19 (84.2%). 최종 확인 2문항 미응시.
- 학습용 창작 문제. 복수 선택 완전 일치 기준. 영어 질문 및 선택지 원문과 한국어 번역·해설을 Markdown으로 정리(번역/해설 일부 재구성).
- [강의](../lessons/03-mcp-tool-design.md)

## 최초 시험 (15문항)

### Q01

An AI application connects to three independent MCP servers that provide laboratory inventory, scheduling, and documentation capabilities. Which component is responsible for managing the MCP clients and coordinating their interaction with the language model?

AI 애플리케이션이 실험실 재고, 일정 관리, 문서 기능을 제공하는 세 독립 MCP 서버에 연결됩니다. MCP 클라이언트를 관리하고 언어 모델과의 상호작용을 조정하는 구성 요소는 무엇입니까?

- A. The laboratory database.
  - 실험실 데이터베이스.
- B. The MCP host.
  - MCP 호스트.
- C. The individual MCP server.
  - 개별 MCP 서버.
- D. The JSON-RPC request identifier.
  - JSON-RPC 요청 식별자.

제출: B / 정답: B / **정답**

- A (오답): 백엔드 데이터 저장 역할
- B (정답): 호스트가 클라이언트와 모델 상호작용 관리
- C (오답): 서버는 기능 제공
- D (오답): 요청 응답 연결 식별자

### Q02

An AI assistant repeatedly invokes exploratory search tools to discover which botanical reference documents and plant categories are available. The document catalog changes infrequently and can be exposed through an identifiable URI. Which MCP design BEST reduces unnecessary exploratory calls?

AI 에이전트가 사용 가능한 식물학 참고 문서와 식물 분류 항목을 확인하기 위해 탐색적인 검색 도구를 반복 호출합니다. 문서 카탈로그는 자주 변경되지 않으며 식별 가능한 URI로 제공할 수 있습니다. 불필요한 탐색 호출을 가장 효과적으로 줄이는 MCP 설계는 무엇입니까?

- A. Increase the maximum iteration limit for the assistant.
  - 에이전트의 최대 반복 실행 한도를 늘린다.
- B. Expose the entire catalog only through a destructive management tool.
  - 전체 카탈로그를 파괴적인 변경 관리 도구를 통해서만 제공한다.
- C. Create more overlapping search tools for the same catalog.
  - 동일한 카탈로그를 위한 중복 검색 도구를 추가한다.
- D. Expose the catalog as an MCP resource that the application can retrieve.
  - 애플리케이션이 조회할 수 있는 MCP 리소스로 카탈로그를 제공한다.

제출: C / 정답: D / **오답**

- A (오답): 더 많은 반복 허용
- B (오답): 조회에 변경 불필요
- C (오답): 중복 및 선택 복잡도 증가
- D (정답): 카탈로그를 한 번에 파악 가능

### Q03

A music archive provides two tools named analyze_recording and analyze_content. Both descriptions simply state 'Analyze musical content.' Claude frequently selects the wrong tool when asked to extract recording metadata. Which improvement should be implemented FIRST?

음악 자료 보관 시스템의 두 도구 analyze_recording과 analyze_content가 모두 '음악 콘텐츠를 분석한다'라는 설명을 사용합니다. 녹음 메타데이터 추출 요청에 Claude가 잘못된 도구를 자주 선택합니다. 우선 적용할 개선은 무엇입니까?

- A. Give the tools distinct names and descriptions specifying their purposes, inputs, outputs, and usage boundaries.
  - 목적, 입력, 출력, 사용 경계를 명시하는 구분된 이름과 설명 제공.
- B. Increase the maximum response token limit.
  - 최대 응답 토큰 한도 증가.
- C. Require both tools to be executed for every request.
  - 모든 요청에 두 도구 실행 강제.
- D. Replace the model without changing either tool definition.
  - 도구 정의 변경 없이 모델 교체.

제출: A / 정답: A / **정답**

- A (정답): 선택 기준과 경계 명확화
- B (오답): 길이는 기능 모호성과 무관
- C (오답): 불필요 실행 증가
- D (오답): 근본 원인 남음

### Q04

An agent has access to well-described tools for searching musical publications and reserving rehearsal rooms. However, its system prompt instructs it to always search publications whenever the word 'book' appears. It incorrectly searches publications when users ask to book a room. Which action BEST addresses the root cause?

음악 출판물 검색 및 연습실 예약 도구의 설명은 명확하지만, 시스템 프롬프트가 book이라는 단어가 등장할 때마다 출판물을 검색하도록 지시합니다. 방 예약 요청에도 출판물을 검색합니다. 근본 원인 해결 방법은?

- A. Add another publication search tool with a similar description.
  - 유사한 설명의 출판물 검색 도구 추가.
- B. Increase the number of parallel tool calls.
  - 병렬 호출 수 증가.
- C. Revise the keyword-sensitive system instruction so tool selection follows the user's intended operation.
  - 사용자의 실제 작업 의도를 따르도록 키워드 민감 시스템 지시 수정.
- D. Increase the context window without modifying the system prompt.
  - 시스템 프롬프트 수정 없이 컨텍스트 창 확대.

제출: C / 정답: C / **정답**

- A (오답): 혼동 증가
- B (오답): 선택 기준과 무관
- C (정답): 잘못된 키워드 지시 해결
- D (오답): 지시 자체 유지

### Q05

A generic document-management tool accepts an unrestricted action string and an arbitrary data object for searching, editing, deleting, and exporting documents. The team experiences frequent parameter errors and difficulty enforcing different security policies. Which TWO changes directly address these problems? (Select TWO.)

범용 문서 관리 도구가 검색, 수정, 삭제, 내보내기에 제한 없는 action 문자열과 임의의 data 객체를 받습니다. 파라미터 오류와 서로 다른 보안 정책 적용 문제가 발생합니다. 직접 해결하는 두 가지 변경은? (두 개 선택)

- A. Define purpose-specific tools with clear input and output contracts for operations with distinct requirements.
  - 작업별 명확한 입출력 계약을 갖는 목적별 도구 정의.
- B. Allow the model to invent additional action names when necessary.
  - 모델이 추가 action 이름을 임의 생성하도록 허용.
- C. Replace all input validation with natural language instructions.
  - 모든 입력 검증을 자연어 지시로 대체.
- D. Apply operation-specific validation and authorization policies in the execution layer.
  - 실행 계층에서 작업별 검증 및 인가 정책 적용.

제출: AD / 정답: AD / **정답**

- A (정답): 파라미터 명확화
- B (오답): 미지원 작업 오류
- C (오답): 필수 검증 보장 불가
- D (정답): 정책 강제

### Q06

A synthesis agent needs to combine research results and occasionally verify a specific fact against an approved document repository. It does not need unrestricted web browsing or document modification. Which tool-access strategy is MOST appropriate?

통합 분석 에이전트는 조사 결과 종합 및 승인된 문서 저장소에서 가끔 사실 검증이 필요합니다. 제한 없는 웹 탐색과 문서 수정은 불필요합니다. 가장 적합한 도구 접근 전략은?

- A. Provide unrestricted access to every research and modification tool.
  - 모든 조사 및 수정 도구에 제한 없는 접근 제공.
- B. Provide synthesis-related tools and a constrained fact-verification tool, while delegating complex research through the coordinator.
  - 통합 도구와 제한된 사실 검증 도구 제공, 복잡한 조사는 코디네이터에 위임.
- C. Remove all verification capabilities and trust every research result.
  - 모든 검증 기능 제거 후 조사 결과 신뢰.
- D. Allow the synthesis agent to modify source documents whenever evidence conflicts.
  - 증거 충돌 시 원본 문서 수정 허용.

제출: B / 정답: B / **정답**

- A (오답): 최소 권한 위반
- B (정답): 필요 기능과 중앙 조정 유지
- C (오답): 필요 검증 제거
- D (오답): 원본 근거 훼손

### Q07

An application requires Claude to invoke at least one of several available tools on a particular turn, but the application does not need to specify which tool. Assuming the selected model and configuration support forced tool use, which tool_choice setting is MOST appropriate?

특정 턴에서 Claude가 사용 가능한 도구 중 적어도 하나를 호출해야 하지만 어떤 도구인지는 지정할 필요가 없습니다. 모델과 설정이 강제 호출을 지원한다고 가정할 때 가장 적합한 tool_choice 설정은?

- A. {"type":"auto"}
  - 도구 호출 여부 자율 결정 auto.
- B. {"type":"none"}
  - 도구 호출 금지 none.
- C. {"type":"tool","name":"search_catalog"}
  - search_catalog 특정 도구 강제 tool.
- D. {"type":"any"}
  - 적어도 하나 호출 필수 any.

제출: D / 정답: D / **정답**

- A (오답): 호출 생략 가능
- B (오답): 호출 금지
- C (오답): 특정 도구는 과도한 제약
- D (정답): 호출 필수, 종류 자율

### Q08

A document-processing workflow requires extract_metadata to run before any enrichment tools because subsequent operations depend on the extracted document identifier. Which approach BEST ensures the intended sequence on a model that supports forced tool selection?

문서 처리의 후속 작업이 추출된 문서 식별자에 의존하므로 extract_metadata가 보강 도구보다 먼저 실행되어야 합니다. 강제 도구 선택 지원 모델에서 실행 순서를 가장 잘 보장하는 방법은?

- A. Allow every tool to execute concurrently before metadata is available.
  - 메타데이터 확보 전 모든 도구 동시 실행 허용.
- B. Force extract_metadata on the initial turn, validate its execution result, and configure subsequent turns for the remaining operations.
  - 최초 턴에서 extract_metadata 강제, 실행 결과 검증 후 남은 작업을 위한 턴 설정.
- C. Force extract_metadata on every subsequent turn regardless of completed work.
  - 완료 여부와 무관하게 매 턴 extract_metadata 강제.
- D. Use a natural language completion statement as the only prerequisite check.
  - 자연어 완료 진술만 선행조건 검사에 사용.

제출: B / 정답: B / **정답**

- A (오답): 의존성 위반
- B (정답): 선행 호출 및 실제 결과 검증
- C (오답): 불필요 반복
- D (오답): 실제 결과 보장 없음

### Q09

An MCP inventory tool sometimes fails because of temporary service unavailability and sometimes rejects requests because of invalid product identifiers. Both cases currently return the same generic message: 'Operation failed.' Which TWO changes enable more reliable recovery decisions? (Select TWO.)

MCP 재고 도구의 일시 서비스 장애와 잘못된 상품 식별자 오류가 모두 '작업 실패'로 반환됩니다. 신뢰성 있는 복구 판단을 위한 두 가지 변경은? (두 개 선택)

- A. Automatically retry every failure until the operation succeeds.
  - 성공까지 모든 실패 자동 재시도.
- B. Return successful empty results for all failures.
  - 모든 실패를 정상 빈 결과로 반환.
- C. Return tool execution failures with isError and meaningful error categories.
  - isError 및 의미 있는 오류 분류로 도구 실패 반환.
- D. Include retryability metadata and actionable error descriptions that distinguish transient failures from invalid input.
  - 일시 장애와 잘못된 입력을 구분하는 재시도 가능성 정보 및 조치 가능한 설명 포함.

제출: CD / 정답: CD / **정답**

- A (오답): 무한 반복/입력 오류 해결 불가
- B (오답): 실패 왜곡
- C (정답): 실패 및 분류 명시
- D (정답): 적절한 복구 판단

### Q10

A catalog search tool receives a valid query and successfully searches the database, but finds no matching records. Which response MOST accurately represents this outcome?

카탈로그 검색 도구가 유효한 질의로 데이터베이스를 정상 검색했으나 일치 기록이 없습니다. 가장 정확한 응답은?

- A. A successful tool result containing an empty collection and a result count of zero.
  - 빈 목록과 결과 수 0의 정상 응답.
- B. A transient error indicating that the database could not be reached.
  - DB 접근 실패 일시 오류.
- C. A permission error indicating unauthorized access.
  - 인가되지 않은 접근 권한 오류.
- D. A business failure requiring indefinite automatic retries.
  - 무기한 재시도 필요한 업무 실패.

제출: A / 정답: A / **정답**

- A (정답): 정상 0건
- B (오답): 실제 접근 성공
- C (오답): 권한 문제 없음
- D (오답): 정상 결과를 장애로 오인

### Q11

A research subagent encounters a retryable timeout while calling an MCP tool. Two other queries have already succeeded, and the subagent has a remaining retry budget. Which recovery strategy is MOST appropriate?

연구 서브에이전트가 MCP 호출 중 재시도 가능한 타임아웃을 경험했습니다. 다른 두 질의는 성공했고 재시도 예산이 남았습니다. 가장 적합한 복구 전략은?

- A. Discard all successful results and restart the entire multi-agent workflow.
  - 성공 결과 폐기 후 전체 재시작.
- B. Hide the failure and report that every research requirement was satisfied.
  - 실패를 숨기고 모든 요구 충족 보고.
- C. Attempt bounded local recovery, preserve successful findings, and report unresolved failures with partial results to the coordinator if necessary.
  - 제한된 로컬 복구와 성공 결과 보존, 필요 시 미해결 실패 및 부분 결과를 코디네이터에 보고.
- D. Retry the timed-out operation indefinitely regardless of the execution budget.
  - 예산과 무관하게 무기한 재시도.

제출: C / 정답: C / **정답**

- A (오답): 성공 작업 낭비
- B (오답): 전체 성공 오판
- C (정답): 예산 내 선택적 복구
- D (오답): 실행 예산 위반

### Q12

A development team wants every team member to use the same project-specific MCP servers. Each member has an individual authentication token that must not be committed to source control. Which TWO practices are appropriate? (Select TWO.)

개발팀은 모든 팀원이 동일한 프로젝트 전용 MCP 서버를 사용하길 원합니다. 각 팀원은 소스 버전 관리에 커밋하면 안 되는 개별 인증 토큰을 갖습니다. 적절한 두 가지 방법은? (두 개 선택)

- A. Store the actual authentication token directly in the shared repository.
  - 실제 인증 토큰을 공유 저장소에 저장.
- B. Define shared MCP server configurations in the project's .mcp.json file.
  - 프로젝트 .mcp.json에 공유 MCP 설정 정의.
- C. Use environment variable expansion or appropriate secret management for credentials.
  - 인증 정보를 환경변수 치환 또는 비밀정보 관리로 제공.
- D. Require every member to maintain unrelated personal server definitions with different tool names.
  - 각 팀원에게 서로 다른 도구 이름의 독립 개인 서버 설정 유지 요구.

제출: CD / 정답: BC / **오답**

- A (오답): 비밀 노출
- B (정답): 공유 구성
- C (정답): 개인 토큰 분리
- D (오답): 공유 설정 요구 위반

### Q13

A developer needs to identify all files that reference a function named calculate_duration and then inspect the relevant source files. According to the exam guide's built-in tool terminology, which approach is MOST appropriate?

calculate_duration 함수를 참조하는 모든 파일을 식별하고 관련 소스를 검토해야 합니다. 시험 가이드 기본 도구 용어 기준 가장 적합한 방법은?

- A. Use Grep to locate content references, then Read the relevant files and trace related symbols.
  - Grep으로 내용 참조 검색 후 Read로 관련 파일 읽고 연관 심볼 추적.
- B. Use Glob with the function name as a file-extension pattern, then stop.
  - 함수명을 확장자 패턴으로 Glob 실행 후 종료.
- C. Use Write to recreate every source file before searching.
  - 검색 전 Write로 모든 소스 재작성.
- D. Read every file in the repository into context before attempting any targeted search.
  - 표적 검색 전 전체 저장소를 문맥에 읽음.

제출: A / 정답: A / **정답**

- A (정답): 점진 탐색
- B (오답): Glob은 경로
- C (오답): 불필요 변경
- D (오답): 문맥/토큰 낭비

### Q14

A reservation tool receives arguments that conform perfectly to its JSON input schema. However, the requested reservation belongs to a different user, and the authenticated caller does not have permission to change it. What should the MCP execution layer do?

예약 도구 입력이 JSON 스키마를 완벽히 충족하지만 타인 예약이며 인증된 요청자에게 변경 권한이 없습니다. 실행 계층은 어떻게 해야 합니까?

- A. Allow the change because strict schema validation has succeeded.
  - 엄격한 스키마 검증 성공으로 변경 허용.
- B. Allow the change if the model's confidence exceeds a specified threshold.
  - 모델 확신도 기준 초과 시 변경 허용.
- C. Ask the model to set an is_admin argument to true before retrying.
  - 모델에 is_admin=true 설정 후 재시도 요청.
- D. Reject the operation using trusted authorization records, regardless of schema validity.
  - 스키마 유효성과 관계없이 신뢰 인가 기록에 따라 실행 거부.

제출: D / 정답: D / **정답**

- A (오답): 형식과 권한 별개
- B (오답): 확신은 권한 아님
- C (오답): 모델 입력은 권한 근거 아님
- D (정답): 실제 권한 강제

### Q15

An MCP tool changes irrigation schedules. The user approves a ten-minute watering operation for greenhouse A, but the model later requests a thirty-minute operation for greenhouse B. The system also needs protection against accidental duplicate execution after a timeout. Which TWO mechanisms directly address these requirements? (Select TWO.)

MCP 관수 변경 도구에서 사용자는 온실 A 10분을 승인했지만 모델은 온실 B 30분을 요청합니다. 타임아웃 후 중복 실행 방지도 필요합니다. 두 가지 해결 메커니즘은? (두 개 선택)

- A. Rely on the original approval without comparing the modified operation parameters.
  - 변경 파라미터 비교 없이 기존 승인 의존.
- B. Verify the actual action and parameters against trusted approval records before allowing execution.
  - 실행 전 실제 작업과 파라미터를 신뢰 승인 기록과 대조.
- C. Implement a stable idempotency mechanism and reconcile uncertain execution outcomes before unsafe retries.
  - 안정적 멱등성 및 안전하지 않은 재시도 전 불확실한 실행 결과 확인.
- D. Repeat every timed-out operation immediately using a newly generated operation identifier.
  - 타임아웃 작업마다 새 작업 ID로 즉시 반복.

제출: BC / 정답: BC / **정답**

- A (오답): 승인 범위 위반
- B (정답): 사전 승인 검증
- C (정답): 중복 방지 및 결과 확인
- D (오답): 별도 작업으로 중복 실행 위험

## 오답 확인 재시험 (4문항)

### R01

A geological research assistant repeatedly calls search functions to determine which geological datasets, reference manuals, and classification schemas are available. The collection can be identified through a stable URI. Which architectural change BEST reduces unnecessary discovery operations?

지질학 연구 에이전트가 사용 가능한 지질 데이터세트, 참고 매뉴얼, 분류 스키마를 확인하기 위해 검색 함수를 반복 호출합니다. 자료 모음은 안정적인 URI로 식별할 수 있습니다. 불필요한 탐색 작업을 가장 효과적으로 줄이는 아키텍처 변경은 무엇입니까?

- A. Create a separate overlapping search tool for each possible dataset category.
  - 각 데이터 분류별 중복 검색 도구 생성.
- B. Expose the available dataset catalog as an MCP resource that the application can retrieve.
  - 애플리케이션이 조회할 MCP 리소스로 데이터세트 카탈로그 제공.
- C. Increase the agent's maximum iteration budget to permit more exploratory calls.
  - 더 많은 탐색 호출을 위해 최대 반복 예산 증가.
- D. Require the model to infer the available datasets without retrieving catalog information.
  - 카탈로그 조회 없이 모델이 자료 추론.

제출: B / 정답: B / **정답**

- A (오답): 중복 및 복잡도 증가
- B (정답): 자료 목록 효율적 조회
- C (오답): 불필요 탐색 증가
- D (오답): 존재하지 않는 자료 추측 위험

### R02

A theater management MCP server must provide a reference catalog describing performance categories and must allow authorized staff to reschedule individual performances. Which TWO design choices appropriately represent these capabilities? (Select TWO.)

공연장 MCP 서버가 공연 분류 참고 카탈로그와 권한 있는 직원의 개별 공연 일정 변경을 지원해야 합니다. 적절한 두 가지 설계는? (두 개 선택)

- A. Expose the reference catalog through an MCP resource identified by a URI.
  - URI 기반 MCP 리소스로 참고 카탈로그 제공.
- B. Expose schedule modification only as a read-only catalog resource without implementing an executable operation.
  - 실행 기능 없이 읽기 전용 리소스로 일정 변경 제공.
- C. Require users to create a new MCP server for every performance category.
  - 공연 분류마다 새 MCP 서버 생성 요구.
- D. Expose rescheduling as a purpose-specific tool with validated parameters and authorization checks.
  - 검증된 파라미터와 인가 검사를 갖춘 목적별 일정 변경 도구 제공.

제출: AD / 정답: AD / **정답**

- A (정답): 문맥 데이터 제공
- B (오답): 실제 변경 불가
- C (오답): 불필요 서버 복잡도
- D (정답): 상태 변경 도구와 권한 검증

### R03

A team developing a digital publishing application wants a consistent MCP server configuration that can be reviewed and version-controlled alongside the project source code. Which Claude Code configuration approach is MOST appropriate?

디지털 출판 앱 개발팀이 소스 코드와 함께 검토·버전 관리 가능한 일관된 MCP 서버 설정을 원합니다. 가장 적합한 Claude Code 설정 방법은?

- A. Configure unrelated user-scoped servers independently on every developer's machine.
  - 각 개발자 컴퓨터에 독립 User Scope 서버 설정.
- B. Place every developer's actual authentication credentials in a shared source file.
  - 모든 개발자의 실제 인증 정보를 공유 소스 파일에 저장.
- C. Use only local-scoped settings and prohibit sharing the configuration.
  - Local Scope만 사용하고 설정 공유 금지.
- D. Define the shared servers using the project's .mcp.json configuration.
  - 프로젝트 .mcp.json으로 공유 서버 정의.

제출: D / 정답: D / **정답**

- A (오답): 일관성과 중앙 관리 어려움
- B (오답): 비밀 노출
- C (오답): 팀 공유 부적합
- D (정답): 프로젝트 버전 관리

### R04

An educational software team needs all developers to use identical MCP server names and endpoints. Each developer must authenticate using a separate access token, and the repository must contain no actual secrets. Which TWO practices satisfy all requirements? (Select TWO.)

교육 소프트웨어 팀의 모든 개발자가 동일한 MCP 서버 이름과 엔드포인트를 사용해야 합니다. 각 개발자는 별도 액세스 토큰을 사용해야 하고 저장소에는 실제 비밀정보가 없어야 합니다. 모든 요구사항을 충족하는 두 방법은? (두 개 선택)

- A. Maintain the same personal user-scoped configuration separately by manual copying instead of a shared project configuration.
  - 공유 프로젝트 설정 대신 동일한 개인 User Scope 설정을 수동 복사하여 개별 관리.
- B. Version-control a shared project-scoped .mcp.json containing server names and endpoints.
  - 서버 이름과 엔드포인트를 포함하는 공유 Project Scope .mcp.json 버전 관리.
- C. Resolve individual credentials through environment variables or an appropriate secret-management mechanism.
  - 환경변수 또는 적절한 비밀정보 관리로 개별 인증 정보 제공.
- D. Commit a single shared access token so every developer can authenticate identically.
  - 모든 개발자가 동일 인증을 하도록 단일 공유 토큰 커밋.

제출: BD / 정답: BC / **오답**

- A (오답): 수동 복제는 일관성 관리 측면 부적합
- B (정답): 공유 서버 정의
- C (정답): 개인 인증 및 비밀 보호
- D (오답): 개별 인증과 비밀 보호 모두 위반

## 최종 취약 개념 확인 (2문항, 미응시)

종료 요청에 따라 미응시 기록. 정답은 공개하지 않으며 성적에 반영하지 않음.

### F01

A development team wants a version-controlled MCP configuration shared by all project contributors. However, each contributor must use their own authentication credentials. Which approach BEST meets these requirements?

개발팀은 모든 프로젝트 참여자가 공유하는 버전 관리 가능한 MCP 설정을 원합니다. 단, 각 참여자는 자신의 인증 정보를 사용해야 합니다. 가장 적합한 접근 방식은 무엇입니까?

- A. Commit a common access token together with the MCP configuration.
  - MCP 설정과 함께 공통 액세스 토큰을 커밋한다.
- B. Store all server definitions exclusively in unrelated personal settings.
  - 모든 서버 정의를 서로 관련 없는 개인 설정에만 저장한다.
- C. Version-control the project's .mcp.json and resolve credentials from each contributor's private environment.
  - 프로젝트의 .mcp.json을 버전 관리하고 각 참여자의 개인 환경에서 인증 정보를 가져온다.
- D. Disable authentication to simplify shared server access.
  - 공유 서버 접근을 단순화하기 위해 인증을 비활성화한다.

### F02

An organization requires identical MCP server definitions across a project, separate credentials for each developer, and no plaintext secrets in source control. Which TWO practices should be implemented? (Select TWO.)

조직은 프로젝트 전체에서 동일한 MCP 서버 정의, 개발자별 독립적인 인증 정보, 소스 버전 관리에서 평문 비밀정보의 미포함을 요구합니다. 어떤 두 가지 방법을 구현해야 합니까? (두 개 선택)

- A. Maintain a shared project-scoped MCP configuration without actual credential values.
  - 실제 인증 정보 값이 포함되지 않은 프로젝트 범위의 공유 MCP 설정을 관리한다.
- B. Resolve credentials individually through environment variables or a secure credential store.
  - 환경변수 또는 안전한 인증 정보 저장소를 통해 개별 인증 정보를 가져온다.
- C. Commit a shared administrator token to guarantee consistent authentication.
  - 일관된 인증을 보장하기 위해 공통 관리자 토큰을 커밋한다.
- D. Give every developer the same access token and store it in the project source code.
  - 모든 개발자에게 동일한 액세스 토큰을 제공하고 프로젝트 소스 코드에 저장한다.

## 평가 및 키워드

- 최초 오답 Q02 Resource, Q12 설정. 재시험 R01/R02 Resource 2/2 개선, R03 Project Scope 및 R04 B 선택 개선. R04 D는 공유 토큰 커밋으로 개별 인증/비밀 보호 두 조건 위반. 최초 Q12에서는 환경변수 정답을 골랐으므로 개념 미이해로 단정하지 않음.
- 03강 단일 최초 10/11, 복수 최초 3/4; 재시험 단일 2/2, 복수 1/2. 전체 16/19 (84.2%), 복수 4/6 (66.7%). 누적 61/85 (71.8%), 한영 46/54 (85.2%).
- 핵심 표현: Share configuration, not credentials. Never commit actual secrets to source control. Use individual credentials with shared project configurations.
- 키워드: MCP Resource, Content Catalog, Stable URI, Project/User/Local Scope, Shared Configuration, Individual Credentials, Environment Variable, Secret Management, Plaintext Secret, Source Control, Version-controlled Configuration, Deterministic Enforcement, Authorization, Approval Scope, Idempotency.
