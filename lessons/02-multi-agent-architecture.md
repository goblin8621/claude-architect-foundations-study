# 02강 멀티 에이전트 아키텍처 | Multi-Agent Architecture

- 학습 및 종료: 2026-12-04 (KST)
- 상태: 완료 (지속 복습)
- 시험 영역: Agentic Architecture & Orchestration (Context Management & Reliability 연계)
- 권장 시간 150분, 실제 시간 미측정
- 참고: [Exam Guide](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf), [Multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), [Context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents). 강의 당시 참고한 자료이며 저장 시점에 다시 검증하지 않았다.
- [시험 및 해설](../questions/02-multi-agent-architecture-practice.md)
- 저장 방식: 이론, 사례, 코드, 해설을 Markdown으로 재구성; 인터랙티브 UI는 정적 설명/표/그림으로 표현. 대화의 문자 단위 원문 전체와 동일하지 않다.

## 1. Learning Objectives | 학습 목표

Coordinator, Subagent, Orchestration, Task Decomposition, Delegation, Hub-and-Spoke, Context Isolation, Explicit Context Passing, Parallel/Sequential Execution, Provenance, Error Handling, Session Resumption/Forking, Race Condition을 이해하고 상황에 맞는 설계를 선택한다. Exam Guide Task Statements 1.2/1.3 중심. 01강 Conversation History, Stopping Conditions, Parallelization, Deterministic Control, Multiple Tool Calls, Human Approval과 연결한다.

## 2. Detailed Concepts | 개념 상세 강의

### 2.1 Multi-Agent Architecture

A multi-agent architecture coordinates multiple agents with specialized responsibilities to accomplish a shared objective.
여러 전문 에이전트가 협력하여 공통 목표를 달성하는 구조. 해양 생태계 연구에서 Coordinator가 수온·해류, 오염, 산호 질병 연구 에이전트에 업무를 위임하고 Synthesis/Report Agent가 비교·보고한다.

| 항목 | Single Agent | Multi-Agent |
|---|---|---|
| 문맥 | 단일 중심 | 독립 문맥 |
| 업무 | 한 에이전트 | 역할별 분리 |
| 전문화/병렬 탐색 | 가능하나 한 문맥 부담 | 확장 용이 |
| 비용/오류 추적 | 비교적 단순 | 통신·통합·상태 관리 추가 |
| 적합성 | 단순·정형 요청 | 복잡하고 분할 가능한 조사 |

전문화, 문맥 격리, 병렬 탐색의 실질적 이점이 있을 때 사용한다. 여러 에이전트가 항상 더 좋은 것은 아니다.

### 2.2 Coordinator / Subagent

A coordinator decomposes tasks, delegates work to appropriate subagents, manages their execution, and aggregates their results.
전체 목표, 제약, 계획, 분해, 에이전트 선택, 위임, 상태 추적, 오류 복구, 결과 취합, 범위 누락 탐지, 최종 판단을 담당한다.
A subagent is a specialized agent that executes a delegated task within a defined scope and returns its findings.
하위 업무, 독립 문맥, 역할별 도구 및 지시, 산출물 요구를 갖는다. 일반 함수와 달리 자체 추론/도구 호출 루프를 수행할 수 있다.

### 2.3 Orchestration / Hub-and-Spoke

Orchestration manages the execution, dependencies, communication, and coordination of multiple tasks and agents.
Hub-and-spoke centralizes agent coordination and communication through a central coordinator.
고고학 자료 조사 → Coordinator → 분석 에이전트. 직접 통신이 아닌 중앙에서 전달 내용과 상태를 조정한다.

```mermaid
flowchart TD
    U[User] --> C[Coordinator]
    C <--> A[Research]
    C <--> B[Analysis]
    C <--> D[Validation]
    C <--> E[Report]
```

| Hub-and-Spoke | Peer-to-Peer |
|---|---|
| 중앙 조정, 관측 가능성, 일관된 오류 처리, 통제된 정보 흐름 | 직접 통신, 분산 제어 |
| 중앙 병목 가능 | 통신 및 상태 관리 복잡 |
| n-1 연결 | 완전 연결형 최대 n(n-1)/2 |

6개 에이전트라면 5개 대 15개 논리 연결; 실제 메시지 수/성능 아님. Peer-to-Peer도 상황에 따라 적합하다.
신약 공개 문헌 조사: 임상 문헌, 공개 데이터, 규제 조사 → 통합 → 범위 검증 → 부족한 영역 추가 조사 → 보고서. Iterative Refinement Loop.

## 3. Task Decomposition & Delegation | 작업 분해와 위임

Task decomposition breaks a complex objective into smaller, manageable subtasks.
Task delegation assigns a defined objective, relevant context, constraints, and expected deliverables to a specialized agent.
도심 자전거 정책: 경제(구축·상권·유지비), 환경(탄소·대기·소음), 안전(사고율), 접근성(지역·교통약자).
경제·환경만 할당하면 범위 2/4=50%. 모든 작업자 성공이라도 전체 목표 미충족. 모델 강화보다 누락 업무 추가.
동일한 일반 질문을 여러 작업자에 위임하면 중복 검색. distinct scopes 및 deliverables로 구분. 의도적인 Voting/교차 검증은 예외.

나쁜 위임: Investigate the environmental impact.
좋은 위임:
```text
Objective: Assess the environmental impact of urban cycling policies.
Scope: Carbon emissions, air quality, urban noise.
Constraints: Studies published 2020–2026; comparable population density;
distinguish measured outcomes from projections.
Deliverables: Key findings, supporting evidence, source references,
uncertainties and research gaps.
Quality criteria: Each major claim has evidence; report conflicts explicitly.
```
Goal-oriented delegation은 목표/품질 기준을 주고 방법 자율화; Procedural delegation은 정해진 단계. 정확히 세 웹사이트, 두 기사, 다섯 질의 등 경직된 제한은 정보 충분성을 무시할 수 있다. 충분한 근거 또는 예산 소진까지 조사하고 미해결 문제를 명시하도록 한다. 권한/예산은 실행 계층에서 강제.

## 4. Context Isolation & Passing | 문맥 격리 및 전달

Context isolation separates the working context of each agent so that it can focus on its assigned task.
Explicit context passing provides a subagent with the information required to perform its delegated task.
부모의 전체 대화 이력 자동 상속을 가정하지 않는다. 고문서 100개 언어별 분할은 관련 없는 문맥 누적, 주의 분산, 오류 추적 문제를 줄일 수 있다. 문맥 격리는 보안 격리가 아니다: 공유 파일/DB 권한은 별도 통제.

```json
{"site":"SITE-017","findings":[{"source_id":"DOC-001","claim":"Ceramic fragments date to the 12th century"},{"source_id":"DOC-002","claim":"The settlement was active in the 14th century"}],"uncertainty":"The relationship between the two periods is unclear"}
```

```python
# 잘못된 호출: 이전 결과가 무엇인지 모를 수 있음
invoke_subagent(agent="analysis", prompt="Analyze the previous research findings.")
# 올바른 위임 (의사코드)
invoke_subagent(agent="analysis", prompt=f"""
Objective: Analyze the relationship between ceramic dates
and documented settlement activity.
Research findings: {search_agent_result}
Requirements: Preserve source identifiers; identify evidence gaps;
distinguish confirmed facts from hypotheses.
""")
```

목표, 관련 선행 결과, 출처, 불확실성 및 품질 기준을 전달한다. 전체 이력 무조건 전달은 토큰 낭비, 결론만 전달하면 근거 손실. 대용량 자료는 실제 접근 가능한 참조와 권한 전달 가능.

## 5. Claude Agent SDK | 구현

Messages API는 직접 루프와 도구 실행 구현; Agent SDK는 일반 실행 루프, 도구, 서브에이전트, 세션 관리 기능을 제공. 업무 성공·권한·복구를 자동 보장하지 않는다.
시험 가이드 용어 Task; 강의에서 확인한 최신 SDK 명칭 Agent (기존 Task 호환 설명). 실제 설치 버전 확인 필요.
AgentDefinition: description(언제 선택), prompt(어떻게 실행), tools(역할별 도구), model. 부모 agents에 등록.
allowedTools (TypeScript 시험 용어), allowed_tools (Python)는 도구 사용 승인 설정과 관계되며 단독으로 엄격한 보안 경계가 되지 않는다.

```bash
pip install claude-agent-sdk
```
```python
import asyncio
from claude_agent_sdk import AgentDefinition, query, ClaudeAgentOptions

agents = {
    "archive-researcher": AgentDefinition(
        description="Use for discovering historical documents and collecting source-backed evidence.",
        prompt="You are a historical archive researcher. Find relevant documents for the assigned topic. Return findings with file references, dates, supporting evidence, and uncertainties.",
        tools=["Read","Glob","Grep"], model="sonnet"),
    "historical-analyst": AgentDefinition(
        description="Use for comparing historical evidence, identifying contradictions and research gaps.",
        prompt="You are a historical evidence analyst. Analyze the findings explicitly provided to you. Distinguish documented facts from hypotheses. Preserve source references.",
        tools=["Read"], model="sonnet"),
    "report-writer": AgentDefinition(
        description="Use for producing a structured historical report from analyzed research findings.",
        prompt="You are a historical report writer. Produce a coherent report with citations. Preserve uncertainties and conflicting evidence. Do not introduce unsupported claims.",
        tools=["Read"], model="sonnet")
}
async def main():
    options = ClaudeAgentOptions(
        system_prompt="""You are a historical research coordinator.
Analyze the user request and determine which specialized agents are necessary.
Delegate distinct research tasks. Provide relevant findings explicitly when invoking downstream agents.
Check for coverage gaps, contradictions, and missing source references.
Perform targeted follow-up research when necessary.
Return a final report only when required coverage is sufficient.
Clearly report unresolved questions.""",
        allowed_tools=["Agent","Read"], agents=agents, max_turns=30)
    async for message in query(prompt="Analyze the historical development of the town described in the documents under ./archives.", options=options):
        print(message)
asyncio.run(main())
```
실제 SDK/API 실행 미검증. 가상 ./archives, 인증과 모델 필요. 권한 정책, 영속 저장, 재시도, 전체 예산 추가 설계. 시험의 Task 명칭 예: allowedTools: ["Task","Read"].

## 6. Dynamic Agent Selection / Parallel Execution

단순 작성일 조회에 Search만, 문서 5개 주장 비교에 Search+Analysis, 복잡 보고서에 Validation/Report 추가 가능. 고정 전체 파이프라인은 비용 낭비.
Dynamic Selection=등록된 유형 선택, Dynamic Task Creation=실행 중 업무 생성, Spawning=실제 인스턴스 생성. 동일 Search 정의로 서로 다른 조사 인스턴스 여러 개 실행 가능.

```json
{"stop_reason":"tool_use","content":[{"type":"tool_use","id":"task_001","name":"Task","input":{"description":"Research economic impact","subagent_type":"researcher","prompt":"Investigate economic outcomes..."}},{"type":"tool_use","id":"task_002","name":"Task","input":{"description":"Research environmental impact","subagent_type":"researcher","prompt":"Investigate environmental outcomes..."}}]}
```
단순화된 도구 요청 예시. 한 응답에서 여러 독립 호출 생성 가능, 실제 동시성은 SDK/환경 정책에 따름. 모든 결과와 오류를 대응 호출에 연결한다.

```mermaid
flowchart TD
    A[Literature] --> C[Analysis]
    B[Statistics] --> C
    C --> D[Validation]
    D --> E[Report]
```
DAG=방향성 비순환 그래프. 반복 루프 있는 전체 시스템은 단순 DAG와 다름.
Fan-out=분기; Fan-in=결과 취합. 독립 조사 20/30/15초, 분석 12초, 보고 8초: 순차 85초, 혼합 max(20,30,15)+12+8=50초, 41.2% 감소, 1.7배. 충분한 동시성, 오버헤드 제외. 의존 작업은 선행 결과를 기다린다.

## 7. Synthesis & Provenance | 결과 품질

Aggregation=결과 수집. Synthesis=비교, 모순, 중복, 불확실성 검토 및 종합 결론.
가상 단열재 연구 A 20%, B 5% 냉방 감소, C 습도 영향. 조건이 달라 단순 평균 12.5%를 결론으로 제시하면 부적합.
Provenance identifies the origin and supporting evidence of a finding. 각 주장별 출처, 조건, 한계 보존.

```json
{"agent_id":"research-agent-01","task_id":"TASK-001","status":"SUCCEEDED","findings":[{"claim":"Insulation reduced cooling energy use","source_id":"STUDY-001","source_location":"page 17, table 3","measured_reduction":"20%","conditions":"Dry climate, office buildings","limitations":"Single climate zone"}],"unresolved_questions":["Performance in high-humidity environments"]}
```
가상 자료. Content(결과/근거/미해결 사항)와 metadata(ID, 상태, 출처, 오류, 시각) 구분. 구조화 출력은 사실 정확성 보장 아님.
Coverage Gap: 원래 사용자 요구사항과 결과 비교. 공공 도서관 운영비/만족도/지역 접근성/장애인 편의 중 마지막 누락이면 해당 항목만 추가 조사.
```json
{"task":"follow_up_research","missing_topic":"Wheelchair accessibility","existing_findings":"Accessibility data is available for three branches","required_evidence":"Accessibility information for remaining branches","avoid_duplicate_research":true}
```
Targeted Re-delegation: 충분한 9개 영역은 보존하고 부족한 1개 영역만 추가 조사. 품질 검증 후 종료.

## 8. Error Handling & Recovery | 장애 복구

기상 재난 조사: Weather/Infrastructure 성공, Population 타임아웃, Damage Analysis 선행 결과 대기. 성공 결과 유지; 오류 종류/중요도/남은 예산에 따라 재시도, 대체, 부분 완료 또는 사람 이관.
```json
{"agent_id":"population-agent","task_id":"TASK-003","status":"FAILED","error":{"type":"TIMEOUT","retryable":true,"message":"Population data service timed out"},"partial_findings":["Population data for district A was retrieved"]}
```
| 오류 | 처리 |
|---|---|
| Timeout / Temporary Service Error | 제한 재시도, 지연 또는 대체 |
| Permission Denied | 권한 확인/승인 |
| Invalid Input | 입력 수정 |
| Data Not Found | 대체 자료 |
| Validation Failure | 결과 수정 |
| Budget Exhausted | 보호 종료 |

Retry=동일 방법, Fallback=대체 방법, Escalation=전문가/상위 담당자 이관. 모든 오류 무조건 재시도 금지.
Idempotency: An idempotent operation can be repeated without producing additional unintended effects.
주문 실행 응답 전에 타임아웃 발생 시 성공 여부 확인 및 멱등성 키 사용.
```python
def create_order(order, task_id):
    return order_service.create(order=order, idempotency_key=task_id)
```
외부 서비스가 키 중복 처리를 실제로 방지해야 함.

## 9. Agent State / Session Management

개별 성공과 전체 성공 분리. 연구·분석 성공, 필수 검증 실패라면 PARTIAL.
State Persistence: workflow_id, task_id, agent_type, task_status, result_reference, attempt_count, dependencies, checkpoint 등을 영속 저장.
```json
{"workflow_id":"RESEARCH-001","tasks":[{"id":"TASK-001","status":"COMPLETED","result_uri":"./results/task-001.json"},{"id":"TASK-002","status":"COMPLETED","result_uri":"./results/task-002.json"},{"id":"TASK-003","status":"FAILED","attempts":1}]}
```
문헌 20초, 통계 30초, 전문 자료 40초, 통합 15초: 전체 105초; 앞 두 결과 저장되어 유효하면 복구 55초. 입력 변경 시 영향받는 후속 작업 재검증.

Session resumption continues an existing session using its retained conversation state.
소설 20장 검토 이후 7/12장 수정 시 Resume, 변경 문서를 다시 읽음.
Session forking creates independent branches from a shared session baseline so that alternative approaches can be explored separately.
전시 기획 공통 조사 기반 교육형/체험형 독립 분기.
```mermaid
flowchart TD
    A[Shared research baseline] --> B[Fork A]
    A --> C[Fork B]
    B --> D[Educational exhibition]
    C --> E[Experiential exhibition]
```
Resume=같은 작업 계속, Fork=대안 독립 검토, New Session=무관 요청, Spawn=하위 작업자 생성.
```python
from claude_agent_sdk import query, ClaudeAgentOptions, fork_session
# async 함수 내부에서 실행하는 예시
async for message in query(prompt="Continue the review using the updated documents.", options=ClaudeAgentOptions(resume=session_id)):
    print(message)
# 분기 개념 예시: 설치 버전 반환 타입/호출 방식 확인 필요
branch = fork_session(session_id)
```
Fork는 파일시스템 복제를 보장하지 않는다. SDK 코드 실행 미검증.

## 10. Concurrency & Permissions

Race Condition: 두 전자책 에이전트가 목차 v1 읽고 v2-A/v2-B를 쓰면 변경 유실 가능. File Lock, Version Check, Isolated Workspace, Coordinator-controlled Merge, Sequential Writes 활용.
Least Privilege grants each agent only the permissions necessary to perform its assigned task.
연구/검증 읽기만, 편집 수정 허용, 게시 에이전트는 승인 후 게시. 위임이 실제 사용자 권한/승인을 대체하지 않는다.

## 11. Integrated Case & Implementation

자연사 박물관 화석 보고서: 문헌, 연대, 종 분류, 증거 비교, 출처 보존, 품질 검증, 전문가 검토, 외부 게시 승인.
```mermaid
flowchart TD
    U[User] --> C[Coordinator]
    C --> A[Archive]
    C --> B[Dating]
    C --> D[Taxonomy]
    A --> S[Synthesis]
    B --> S
    D --> S
    S --> V[Validation]
    V --> Q{Sufficient?}
    Q -->|No| T[Targeted research]
    T --> C
    Q -->|Yes| R[Report]
    R --> G[Approval gate]
    G --> P[Authorized publication]
```
실제 에이전트 간 정보 전달은 Coordinator 관리. 시대 누락=분해 개선; 문헌 결과 미전달=Context Passing; 중복 검색=Scope Partitioning; 일시 실패=Retry; 분류 충돌=Synthesis/전문가; 출처 손실=Provenance; 완료 작업 반복=Checkpoint; 무승인 게시=Gate; 단순 조회 전부 호출=Dynamic Selection.

```python
import asyncio

async def run_worker(agent_name, task):
    return {"agent":agent_name,"task_id":task["id"],"status":"SUCCEEDED","findings":[f"Result of {task['objective']}"]}

async def safe_run_worker(agent_name, task):
    try:
        return await asyncio.wait_for(run_worker(agent_name, task),timeout=60)
    except asyncio.TimeoutError:
        return {"agent":agent_name,"task_id":task["id"],"status":"FAILED","error":{"type":"TIMEOUT","retryable":True}}
    except Exception:
        return {"agent":agent_name,"task_id":task["id"],"status":"FAILED","error":{"type":"EXECUTION_ERROR","retryable":False}}

async def run_coordinator():
    tasks=[
        {"id":"TASK-001","agent":"archive","objective":"Investigate existing records"},
        {"id":"TASK-002","agent":"dating","objective":"Investigate age evidence"},
        {"id":"TASK-003","agent":"taxonomy","objective":"Investigate classification evidence"}
    ]
    results=await asyncio.gather(*[safe_run_worker(t["agent"],t) for t in tasks])
    succeeded=[r for r in results if r["status"]=="SUCCEEDED"]
    failed=[r for r in results if r["status"]=="FAILED"]
    if failed:
        return {"status":"PARTIAL","successful_results":succeeded,"failed_tasks":failed}
    synthesis_task={"id":"TASK-004","objective":"Synthesize research findings","context":succeeded}
    synthesis_result=await safe_run_worker("synthesis",synthesis_task)
    return {"execution_status":"COMPLETED","synthesis":synthesis_result,"validation_required":True}
print(asyncio.run(run_coordinator()))
```
가상 함수, 실제 모델 호출/저장 없음. 고정 병렬 워크플로에 가까우며 동적 업무 생성 추가 필요. COMPLETED는 실행 반환 상태이지 실제 업무 성공 아님; 운영에서는 synthesis 실패도 별도 분류하고 검증한다.

## 12. 혼동 개념 및 Anti-pattern

| A | B | 차이 |
|---|---|---|
| Coordinator | Subagent | 전체 조정 / 개별 업무 |
| Orchestration | Delegation | 전체 관리 / 개별 위임 |
| Decomposition | Delegation | 분할 / 할당 |
| AgentDefinition | Instance | 역할 / 실행 |
| Description | Prompt | 선택 / 실행 |
| Hub-and-Spoke | Peer-to-Peer | 중앙 / 직접 |
| Context Isolation | Context Passing | 분리 / 전달 |
| Context Isolation | Security Isolation | 문맥 / 실제 권한 |
| Dynamic Selection | Full Pipeline | 필요 작업자 / 전부 |
| Fan-out | Fan-in | 분기 / 취합 |
| Parallel | Sequential | 독립 / 의존 |
| Aggregation | Synthesis | 수집 / 통합 |
| Provenance | Summary | 출처 / 요약 |
| Retry | Fallback | 동일 / 대체 |
| Resume | Fork | 계속 / 분기 |
| Checkpoint | History | 복구 상태 / 대화 문맥 |
| Local Success | Global Success | 개별 / 전체 |

Anti-pattern: 모든 요청 전부 호출, 자동 상속 가정, 좁은 분해, 무의미한 중복, 의존 작업 병렬, 충돌 검증 생략, 출처 삭제, 전체 재시작, 모델 확신도를 승인으로 간주, 최대 반복을 정상 완료 기준으로 사용.

## 13. 시험 및 보충 강의

[15문항 및 선택지별 해설, 미응시 재시험 6문항](../questions/02-multi-agent-architecture-practice.md).
최초 12/15=80%, 단일 11/12=91.7%, 복수 1/3=33.3%. 복수 선택지 단위 4/6 맞음, 문항 완전 일치 기준. 오답 Q05 A,B→A,C; Q07 A→B; Q15 A,B→B,C.
영역별 3/3 분해, 2/3 문맥, 1/2 SDK, 2/2 병렬, 2/2 통합, 2/3 복구/세션.

### Q05 보충
농업 조사 강수량 30% 감소, 토양 수분 15%, DATA-001, 한 지역 한정. 분석 에이전트에 단순히 이전 결과 분석 요청하면 자료 누락.
```python
research_result=run_agent(agent="research",task="Investigate crop production decline")
# 잘못된 예
analysis_result=run_agent(agent="analysis",task="Analyze the previous research")
# 올바른 예 (의사코드)
analysis_result=run_agent(agent="analysis",task={
    "objective":"Analyze crop production decline",
    "prior_findings":research_result,
    "requirements":["Preserve source references","Report uncertainty","Identify conflicting evidence"]
})
```
01강 Conversation History는 동일 에이전트 후속 호출, Context Passing은 서로 다른 에이전트 간 전달. 둘 다 필요한 정보 실제 제공. Q04와 Q11은 정답이므로 복수 조건을 함께 판단하는 연습 필요.

### Q07 보충
Read 파일 읽기, Write 작성, Edit 수정, Glob 경로 패턴, Grep 내용 검색, Bash 명령 실행, Task/Agent 서브에이전트 호출. AgentDefinition 정의와 Task 호출, allowedTools 사용 허용을 구분.
```typescript
{
  agents: { researcher: { description: "Research historical documents", prompt: "Collect source-backed findings" } },
  allowedTools: ["Task", "Read"]
}
```
시험 용어와 설치 SDK 버전 구분. Q08 description 선택 기준은 정답.

### Q15 보충
복구와 승인 두 요구사항. 자연어 저장 진술은 실제 영속화가 아니다. 실제 상태/결과 참조를 저장하고 검증. 승인 기록과 버전/파라미터를 실행 전 검사. 문서 v3 승인 시 v2/v4는 승인 범위 불일치.
```json
{"workflow_id":"PUB-001","task_id":"TASK-003","status":"COMPLETED","result_uri":"./results/task-003.json","document_version":"v3"}
```
```python
def publish_document(document, approval_store):
    approval=approval_store.get(document.id)
    if approval is None:
        raise PermissionError("Approval required")
    if not approval.is_valid():
        raise PermissionError("Invalid approval")
    if approval.document_version != document.version:
        raise PermissionError("Reapproval required")
    return publishing_service.publish(document)
```
운영에서 승인자 권한, 내용 해시, 유효기간, 재사용도 검사. 모델 진술/확신을 trusted application state로 대체하지 않는다.

### 학습 성과
01강 최초 7/15, 재시험 각 4/8, 한영 18/20; 02강 최초 12/15. 전체 45/66=68.2%, 한영 30/35=85.7%, 영어 15/31=48.4%.
병렬화/복수 호출 개선 유지 (Q09: 12+18+25+10=65초 vs max+10=35초, 46.2% 감소; Q10 전체 결과 수집). Routing, 통합 검토, 업무 성공 구분 응용 성공. Stopping Conditions 관련 예산 내 복구 Q13 정답이지만 정상 종료 자체는 미재검증. Context Passing 관련 오답, Deterministic Control/Human Approval 재발, Task 도구 신규 오답. 한국어 번역 있는 시험이므로 영어 독해 개선 단정 불가.
복수 선택형: 요구사항 각각 분리 → 선택지 독립 검증 → 요구사항 매핑 → 모순 확인 → 전체 충족 검사. Q05 A와 B 불일치; Q15 A/B는 승인 요구 누락.

## 14. Key Takeaways

전체 목표는 Coordinator가 관리; 충분한 범위와 최소 중복; 필요한 문맥 명시 전달; 필요한 에이전트만 실행; 독립 작업 병렬 및 의존 유지; 출처 보존; 성공 결과 유지 및 선택적 복구; 대안 독립 비교는 Fork; 권한과 승인 실행 계층 강제. 모델의 자연어 진술은 실제 상태가 아니다.

## 15. Important Keywords

| English | 한국어 | 핵심 의미 / 시험 포인트 |
|---|---|---|
| Multi-Agent Architecture | 멀티 에이전트 | 전문 협업 |
| Coordinator / Subagent / Worker | 조정자 / 하위 에이전트 / 작업자 | 전체 / 개별 |
| Orchestration / Specialization | 오케스트레이션 / 전문화 | 실행 관리 / 역할 |
| Hub-and-Spoke / Peer-to-Peer | 중앙형 / 직접 통신 | 통신 구조 |
| Observability / Controlled Information Flow | 관측 가능성 / 통제된 정보 흐름 | 추적 및 조정 |
| Task Decomposition / Delegation | 업무 분해 / 위임 | 분할 / 할당 |
| Dynamic Agent Selection / Spawning | 동적 선택 / 생성 | 필요 유형 / 인스턴스 |
| Scope Partitioning / Overlapping Tasks | 범위 분할 / 중복 업무 | 불필요 중복 방지 |
| Overly Narrow Decomposition | 지나치게 좁은 분해 | 요구 누락 |
| Deliverables / Quality Criteria | 산출물 / 품질 기준 | 명확한 위임 |
| Goal-Oriented Delegation | 목표 중심 위임 | 방법 자율화 |
| Context Isolation / Inheritance | 문맥 격리 / 상속 | 전체 자동 상속 가정 금지 |
| Explicit Context Passing / Downstream Agent | 명시 문맥 전달 / 후속 에이전트 | 선행 자료 제공 |
| Context Window / Dilution | 문맥 창 / 희석 | 관련 정보 집중 |
| Session Resumption / Forking | 세션 재개 / 분기 | 계속 / 대안 |
| Shared Baseline / Isolated Workspace | 공통 기반 / 독립 작업 공간 | 문맥과 파일 분리 |
| Agent SDK / AgentDefinition | SDK / 역할 정의 | 실행 도구 / 설정 |
| Description / System Prompt | 설명 / 시스템 프롬프트 | 선택 / 실행 |
| Task Tool / Agent Tool / Invocation | 위임 도구 / 에이전트 도구 / 호출 | 서브에이전트 실행 |
| allowedTools / allowed_tools | 허용 도구 설정 | TS / Python |
| Parallel / Sequential / Dependency | 병렬 / 순차 / 의존성 | 독립 / 선행 |
| DAG / Fan-out / Fan-in | 방향성 비순환 그래프 / 분기 / 취합 | 작업 관계 |
| Aggregation / Synthesis | 취합 / 통합 분석 | 수집 / 비교 |
| Provenance / Citation / Source Identifier | 출처 / 인용 / 출처 ID | 근거 보존 |
| Uncertainty / Inter-agent Handoff | 불확실성 / 업무 인계 | 한계와 근거 전달 |
| Coverage Gap / Targeted Research / Re-delegation | 범위 누락 / 표적 조사 / 재위임 | 누락 보완 |
| Iterative Refinement / Structured Output / Metadata | 반복 개선 / 구조화 출력 / 메타데이터 | 품질 및 관리 |
| Partial Failure / Retry / Fallback | 부분 실패 / 재시도 / 대체 | 선택적 복구 |
| State Persistence / Durable Storage | 상태 영속화 / 영속 저장소 | 실제 저장 |
| Checkpoint / Manifest | 체크포인트 / 매니페스트 | 복구 위치 및 참조 |
| Idempotency / Race Condition | 멱등성 / 경쟁 상태 | 중복 효과 / 동시 충돌 |
| Least Privilege / Global Task Success | 최소 권한 / 전체 성공 | 권한 제한 / 요구 충족 |
| Trusted Application State / Natural Language Statement | 신뢰 상태 / 자연어 진술 | 실제 검증 |
| Approval Gate / Approval Scope | 승인 게이트 / 승인 범위 | 실행 전 파라미터 검증 |
| Deterministic Enforcement | 결정론적 강제 | 프로그램 정책 검사 |

다음 강의: 03 MCP & Tool Design (12/05). 추가 재시험 미응시로 종료.
