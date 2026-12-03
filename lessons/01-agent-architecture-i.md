# 01강 에이전트 아키텍처 I | Agent Architecture I

- 학습일: 2026-12-03
- 종료 기록: 2026-12-04 (KST)
- 상태: Completed — 이론 및 종합 평가 완료, 지속 복습 필요
- 영역: Agentic Architecture & Orchestration
- 예상 학습 시간: 150분 (실제 소요시간 측정하지 않음)
- 자료: [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents), [How Tool Use Works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works), [Stop Reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons), [Exam Guide v1.1 (강의에서 사용한 링크)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf). 강의에서 제시한 영역 비중은 27/18/20/20/15%; 저장 시점에 공식 최신 버전을 재검증하지 않았다.
- 기록 형식: 대화에서 진행한 개념, 사례, 구현, 보충 설명과 평가를 Markdown으로 재구성. UI 시뮬레이터는 정적 Mermaid/표로 변환하며 화면 원문과 문자 단위로 동일한 전사는 아니다.
- 전체 평가: [문제 및 해설](../questions/01-agent-architecture-practice.md)

## 1. 학습 목표 | Learning Objectives

LLM/augmented LLM/workflow/agent의 차이, agentic loop, prompt chaining, routing, parallelization, evaluator-optimizer, orchestrator-workers, stopping conditions, deterministic control, human-in-the-loop를 이해하고 사례별 설계 선택을 할 수 있다. 용어 암기보다 요구사항과 장애 원인에 맞는 구조 선택이 중요하다.

## 2. 개념 상세 강의 | Detailed Concepts

### 2.1 LLM, Augmented LLM, Workflow, Agent

**LLM (Large Language Model)**: 입력 문맥으로 토큰을 생성한다. A large language model generates responses based on the input and available context. 여행 안내 서비스는 외부 연결 없이 다음 주 실제 날씨나 휴관 여부를 알 수 없다.

**Augmented LLM (확장된 LLM)**: An augmented LLM extends the capabilities of a language model through external information sources, tools, and memory. Retrieval은 외부 정보 검색, Tools는 API/시스템 실행, Memory는 이전 정보 활용, Environment는 상호작용 대상이다. 예: get_weather(city,date), search_attractions(city,category), get_opening_hours(attraction_id). 도구가 있다는 사실만으로 자율 agent는 아니다.

**Workflow (워크플로)**: A workflow executes tasks through predefined control paths. 출판사 원고 입력 → 맞춤법 검사 → 문체 분석 → 등장인물 일관성 검사 → 보고서. 조건 분기, 병렬, 반복이 있어도 사전 정의 제어 경로라면 workflow일 수 있다.

**Agent (에이전트)**: An agent dynamically determines its next actions based on its goal, context, and feedback from the environment. 추리소설 결말 이해 실패 원인을 조사할 때 결말, 인물 동기, 사건 시간순서, 복선 등을 중간 결과에 따라 분석한다. Model-driven decision-making이 핵심이다.

| 구분 | Workflow | Agent |
|---|---|---|
| 제어 | 애플리케이션 코드 | 모델 중심 (외부 정책 제한 가능) |
| 실행 경로 | 사전 정의 | 동적 |
| 예측/비용 추정/장애 분석 | 상대적으로 쉬움 | 상대적으로 어려움 |
| 유연성 | 제한적 | 높음 |
| 적합 업무 | 반복적, 명확 | 복잡, 개방형 |

하루 10만 전자문서에서 문서번호/작성일 추출은 단순 workflow가 적합하다. 여러 관측소 자료로 이상기후 원인을 조사하는 업무는 새로운 가설에 따라 agent가 적합할 수 있다. 복잡도가 증가하면 유연성과 관리 부담, 비용도 증가할 수 있다. 이는 정량 측정 결과가 아니라 개념적 경향이다.

**Use the simplest architecture that satisfies the requirements.**

## 3. 아키텍처와 동작 원리 | Architecture & Execution Flow

### 3.1 Agentic Loop

An agentic loop is an iterative execution process in which a model selects actions, observes their results, and determines subsequent actions until a stopping condition is reached.

```mermaid
flowchart TD
    U[User Request] --> M[Call Claude API]
    M --> S{stop_reason}
    S -->|tool_use| T[Process all tool calls]
    T --> H[Append assistant response and tool results]
    H --> M
    S -->|end_turn| V[Validate business status]
    V --> F[Return response]
    S -->|other| E[Handle interruption or error]
```

사용자 요청과 도구 정의 → Claude 판단 → stop_reason 검사 → 도구 실행 → 대화 이력에 결과 추가 → 재호출 → 응답 종료. 실행 예산, 오류, 일시 중단도 처리한다.

### 3.2 Client-side tools

Claude는 함수 호출 요청을 구조화해 반환하며 실제 클라이언트 함수 실행은 애플리케이션이 담당한다. 서버 측 도구는 제공자가 실행을 관리할 수 있다.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Claude
    participant T as Tool
    A->>C: Request + tools
    C->>A: tool_use
    A->>T: Execute function
    T->>A: Result
    A->>C: tool_result + history
    C->>A: Final response or more tool_use
```

| stop_reason | 의미 | 처리 |
|---|---|---|
| tool_use | 도구 호출 요청 | 실행 또는 거부/실패 처리, 결과 반환 |
| end_turn | 현재 모델 턴 종료 | 업무 상태 검증, 응답 반환 |
| max_tokens | 출력 토큰 한도 | 불완전 출력 처리 |
| stop_sequence | 지정 문자열 도달 | 정의된 종료 정책 |
| pause_turn | 서버 도구 등의 일시 중단 | 문서에 따라 재개 |
| refusal | 요청 거부 | 거부 처리 |

잘못된 종료: `if "task completed" in response_text: break` (The task completed flag is not set.도 일치), `if response_text: return response_text` (텍스트와 tool_use가 함께 존재 가능). 올바른 판단: 구조화된 stop_reason. 고정 횟수나 텍스트 존재 여부만으로 성공 판단 금지.

```json
{"stop_reason":"tool_use","content":[{"type":"text","text":"I will check the weather forecast."},{"type":"tool_use","id":"toolu_01","name":"get_weather","input":{"city":"Seoul"}}]}
```

### 3.3 가상 박물관 실습

토요일 오후 성인 2명, 총 6만원 이하 전시 찾기.
| 단계 | 도구/관찰 | 다음 판단 |
|---|---|---|
| 1 | 사용자 목표 | 전시 검색 |
| 2 | search_exhibitions: 인상주의/현대미술/사진전 | 운영시간 확인 |
| 3 | 10~18시/10~12시/13~20시 | 현대미술 제외 |
| 4 | get_ticket_price: 인상주의 35,000원, 사진전 20,000원 | 인상주의 제외 |
| 5 | check_ticket_availability: 사진전 14시/16시 2명 가능 | 조건 충족 |
| 6 | end_turn | 사진전 2인 40,000원 안내; 구매는 요청 범위 아님 |

Decision → Action → Observation → Decision. 실제 전시 정보가 아닌 가상 데이터다.

## 4. 설계 패턴과 트레이드오프 | Design Trade-offs

### 4.1 Prompt Chaining

Prompt chaining decomposes a task into sequential steps, where each model call processes the output of a previous step. 출판 계약 기간/갱신/저작권/인세 조항 추출 → 검증 → 분석 → 보고서. 단계별 검증과 오류 추적이 용이하나 지연과 오류 전파 가능성이 있다.

```python
extracted = extract_contract_terms(document)
if not validate_terms(extracted):
    raise ValueError("Required terms are missing")
analysis = analyze_contract_terms(extracted)
report = generate_report(analysis)
```

### 4.2 Routing

Routing classifies an input and directs it to a specialized processing path. 대학 문의를 입학/등록금/수강/장학금으로 분류해 관련 지시와 도구만 제공한다. 분류를 LLM이 한다고 전체가 자율 agent가 되는 것은 아니다.

```python
category = classify_request(user_message)
handlers = {
    "admission": handle_admission,
    "tuition": handle_tuition,
    "course": handle_course,
    "scholarship": handle_scholarship
}
result = handlers.get(category, handle_unknown)(user_message)
```

Model routing: 단순 분류는 빠르고 저렴한 모델, 정형 추출은 비용/정확도 균형, 복잡 계약 해석은 고성능 추론 모델, 불확실하면 추가 질문/상위 경로.

### 4.3 Parallelization

Parallelization executes independent tasks or evaluations concurrently and combines their results.
- Sectioning: 서로 다른 독립 작업 (게임 현지화의 번역 정확도, 문화 적절성, 용어 일관성).
- Voting: 동일 업무 복수 판단 (주관식 답안 평가 3회). 공유 편향/오류로 다수결이 항상 정확하지는 않다.
- 의존성이 있는 작업은 선행 결과 없이 동시에 실행하면 안 된다.
- 순차 시간 = 작업 시간의 합 + 취합; 병렬 시간 = 최대 작업 시간 + 취합 (충분한 동시성, 오버헤드 제외).

예: 8/12/6초, 취합 3초 → 순차 29초, 병렬 15초, 48.3% 절감, 약 1.93배. 병렬화가 토큰/비용 감소를 보장하지 않는다.

```mermaid
flowchart TD
    I[Task] --> A[Part A]
    I --> B[Part B]
    I --> C[Part C]
    A --> R[Aggregate]
    B --> R
    C --> R
```

### 4.4 Evaluator-Optimizer

An evaluator-optimizer pattern iteratively improves generated outputs using evaluation feedback. 문학 번역 생성 → 의미 보존/문체/문화/고유명사 평가 → 수정. 명확한 품질 기준, 반복 한도, 사람에게 넘길 조건이 필요하다.

```json
{"passed":false,"issues":[{"category":"semantic_accuracy","paragraph":3,"feedback":"The translation changes the speaker's intention."}]}
```

```mermaid
flowchart TD
    G[Generator] --> E[Evaluator]
    E --> P{Pass?}
    P -->|No: feedback| G
    P -->|Yes| F[Final output]
```

### 4.5 Orchestrator-Workers

An orchestrator dynamically decomposes a task, delegates subtasks to workers, and combines their results. Sectioning의 사전 정의 업무와 달리 요청에 따라 작업을 동적으로 생성한다. Coordinator, Subagent, Context Passing, Task Delegation은 02강에서 심화.

| 상황 | 패턴 |
|---|---|
| 단일 호출로 해결 | Single/Augmented LLM |
| 순서/의존성 | Prompt Chaining |
| 유형별 처리 | Routing |
| 독립 업무 | Parallelization |
| 명확한 평가 기준과 반복 개선 | Evaluator-Optimizer |
| 하위 업무 사전 확정 어려움 | Orchestrator-Workers / Agent |

Fixed decomposition: 월별 기후 관측 보고서처럼 단계가 정해진 업무. Dynamic decomposition: 해역 수온 급상승 원인 조사에서 해류, 대기온도, 센서 오류 등 조사 범위가 달라지는 업무.

### 4.6 Attention Dilution / Integration Pass

30개 게임 기획 문서의 세계관, 등장인물, 경제, 전투, 아이템, 퀘스트를 한 번에 검토하면 세부 정보 처리 품질이 떨어질 수 있다. 각 문서의 local review와 문서 간 integration pass를 분리한다. 개별 검토만 반복하면 문서 간 모순을 놓친다.

```mermaid
flowchart TD
    A[Document A] --> L1[Local review]
    B[Document B] --> L2[Local review]
    C[Document C] --> L3[Local review]
    L1 --> I[Cross-document integration]
    L2 --> I
    L3 --> I
```

## 5. 결정론적 제어 및 가상 사례 | Deterministic Control & HITL

Probabilistic control: 자연어 프롬프트 준수에 의존. Deterministic control: 명시적인 코드, 정책, hook으로 행동 통제. 문체/의미 판단은 모델에 맡기고 권한/한도/선행조건은 코드로 강제한다. 검사 구현과 신뢰할 수 있는 입력이 전제되어야 한다.

항공권 변경 전 본인 확인 필수. System prompt: You must verify the passenger's identity before modifying any flight reservation. 이것만으로 규칙 준수가 보장되지 않는다.

```python
def change_flight(reservation_id, new_flight, session):
    if not session.identity_verified:
        return {"success": False, "error": "IDENTITY_VERIFICATION_REQUIRED"}
    if reservation_id not in session.authorized_reservations:
        return {"success": False, "error": "PERMISSION_DENIED"}
    return booking_service.change(reservation_id, new_flight)
```

Prerequisite Gate: 실행 전 필수 조건 검증, 실패 시 차단. PreToolUse hook은 실행 전 권한/한도/차단, PostToolUse는 결과 검증/정규화 등 (사후 hook은 이미 실행된 작업을 예방할 수 없다). 상세 설정은 이후 강의.

Human-in-the-loop introduces human judgment or approval into an automated execution process. 고위험 작업, 불확실성, 권한 초과, 되돌리기 어려운 변경, 정책 예외에 적용.

Human Approval: 미술품 입찰 전 승인. Human Escalation: 진위 판단 불가 시 전문 감정인에게 이관. 이관에는 완료 검사, 근거, 미해결 문제, 권장 후속 조치 포함.

```json
{"case_id":"ART-2026-001","status":"ESCALATED","reason":"Conflicting provenance records","completed_checks":["Seller registration verified","Ownership documents reviewed"],"unresolved_issue":"Ownership history between 1980 and 1995","recommended_action":"Request expert authentication"}
```

## 6. 종료 조건과 구현 | Code & Implementation

Natural termination: end_turn은 현재 모델 턴 완료. Business task success는 별도 검증. Safety termination: 반복 횟수, 시간, 토큰, 비용 예산, 동일 행동/진행 정체 탐지, 이관. 정확히 5회 실행은 단순 요청에 과도하고 복잡 요청에 부족하다. 최대 20회는 상한이지 정상 완료 기준이 아니다.

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> RUNNING
    RUNNING --> WAITING_FOR_TOOL
    WAITING_FOR_TOOL --> RUNNING
    RUNNING --> COMPLETED
    RUNNING --> ESCALATED
    RUNNING --> FAILED
```

### 도서관 장서 조회 Messages API 예제

```python
import os
import json
from anthropic import Anthropic

client = Anthropic()
MODEL = os.environ["CLAUDE_MODEL"]
MAX_ITERATIONS = 20

tools = [
    {
        "name": "search_books",
        "description": "Search the library catalog by book title. Returns matching book IDs and titles. Does not return loan availability.",
        "input_schema": {"type":"object","properties":{"title":{"type":"string"}},"required":["title"]}
    },
    {
        "name": "check_availability",
        "description": "Check loan availability for a specific book ID returned by search_books.",
        "input_schema": {"type":"object","properties":{"book_id":{"type":"string"}},"required":["book_id"]}
    }
]

def execute_tool(name, args):
    if name == "search_books":
        return {"books":[{"book_id":"BOOK-001","title":args["title"]}]}
    if name == "check_availability":
        return {"book_id":args["book_id"],"available":False,"expected_return":"2026-12-07"}
    raise ValueError(f"Unknown tool: {name}")

def run_agent(user_request):
    messages = [{"role":"user","content":user_request}]
    for iteration in range(MAX_ITERATIONS):
        response = client.messages.create(
            model=MODEL, max_tokens=2048,
            system="You are a library assistant. Use tools to verify catalog and availability information.",
            tools=tools, messages=messages
        )
        if response.stop_reason == "end_turn":
            return {"execution_status":"COMPLETED","answer":"\n".join(b.text for b in response.content if b.type=="text")}
        if response.stop_reason != "tool_use":
            return {"execution_status":"INTERRUPTED","reason":response.stop_reason}
        messages.append({"role":"assistant","content":response.content})
        tool_results = []
        for block in response.content:
            if block.type != "tool_use":
                continue
            try:
                result = execute_tool(block.name, block.input)
                tool_results.append({"type":"tool_result","tool_use_id":block.id,"content":json.dumps(result,ensure_ascii=False)})
            except Exception as error:
                tool_results.append({"type":"tool_result","tool_use_id":block.id,"is_error":True,"content":str(error)})
        messages.append({"role":"user","content":tool_results})
    return {"execution_status":"INTERRUPTED","reason":"MAX_ITERATIONS_REACHED"}

print(run_agent("도서관에 The Hobbit이 있는지 확인하고 지금 대출할 수 있는지 알려줘."))
```

예상 흐름: search_books → check_availability → end_turn (대출 불가, 반납 예정일). 가상 데이터이며 실제 API 실행 검증은 하지 않았다. 운영 시 입력 검증, 오류 메시지 정제, 재시도, 상태 저장, 중복 부작용 방지, 예산 관리 추가.

- Assistant의 전체 content를 보존하고 user 역할의 tool_result를 후속 요청에 전달한다.
- tool_use_id는 호출과 결과의 연결 식별자.
- 첫 번째 content만 검사하면 텍스트/복수 도구 요청 누락 가능.
- 모든 요청을 처리하되 권한·예산 위반은 실행 거부 결과로 처리한다.

## 7. 혼동하기 쉬운 개념과 종합 사례

| A | B | 차이 |
|---|---|---|
| LLM | Agent | 응답 생성 vs 목표 기반 반복 |
| Augmented LLM | Agent | 도구 보유 vs 동적 제어 |
| Workflow | Agent | 사전 경로 vs 동적 경로 |
| Chaining | Routing | 순차 vs 분류 |
| Sectioning | Voting | 다른 작업 vs 동일 작업 복수 평가 |
| Parallelization | Orchestrator | 동시 실행 vs 동적 분해 |
| Evaluator-Optimizer | Agentic Loop | 품질 개선 vs 범용 행동 반복 |
| Prompt | Hook | 확률적 지시 vs 프로그램 개입 |
| Approval | Escalation | 실행 승인 vs 업무 이관 |
| tool_use | tool_result | 요청 vs 결과 |
| end_turn | Business Success | 턴 완료 vs 업무 성공 |
| Iteration Limit | Natural Termination | 보호 한도 vs 정상 종료 |

온라인 교육 플랫폼: Router → 수업 Q&A(Agentic Loop + 검색), 과제 평가(Parallelization + Evaluator), 행정(Workflow + Gate + HITL). 수강 취소 전 사용자 승인, 해결 불가 문의는 이관. Hybrid architecture로 모델 자율성과 코드 통제를 결합한다.

Anti-pattern: 모든 일을 agent로 구현, 프롬프트로 보안 강제, 텍스트 존재로 종료, 정확히 같은 반복 횟수, 도구 결과 누락, 의존 작업 무조건 병렬, 평가 기준 없는 최적화, 실패 시 무조건 처음부터 재실행.

## 8. 영어 예상문제 | English Practice Questions

[전체 시험 51개 응시 문항 및 마지막 미응시 2문항, 답안, 선택지별 해설](../questions/01-agent-architecture-practice.md) 참조. 실제 기출이 아닌 창작 문제. 복수 선택형 완전 일치 채점.

| 평가 | 점수 | 비고 |
|---|---|---|
| 최초 영어 | 7/15 (46.7%) | 8개 오답 |
| 1차 재시험 영어 | 4/8 (50%) | 기존 8개 중 4개 개선 |
| 2차 재시험 영어 | 4/8 (50%) | 4개 영역 각각 1/2 |
| 전체 범위 한영 병기 | 18/20 (90%) | 목표 80% 달성 |
| 마지막 개념 확인 | 미응시 2문항 | 점수 미반영 |

영어 합산 15/31=48.4%, 전체 33/51=64.7%, 한영 병기 90% (영어 합산 대비 +41.6%p). 반복 학습, 문항 구성 차이가 있어 번역 효과만으로 해석할 수 없다.

## 9. 보충 강의 및 오답 분석 | Q&A and Supplementary Explanations

### 9.1 최초 오답과 1차 재시험

- Chaining vs Voting: 원고 추출→검증→보고서는 순차 의존. Voting은 동일 업무 복수 판단. 장학금 정보 추출→자격 검증→보고서 재시험 정답.
- Routing vs Evaluation: 등록금 문의는 등록금 처리기 선택. Routing은 입력 경로 선택, Evaluation은 출력 품질 평가. 여행 문의 분류 재시험 정답.
- Prerequisite Gate: 본인 확인은 신뢰할 수 있는 세션/인증 상태를 검사해야 한다. 모델 크기 증가/프롬프트 반복은 보장하지 못함. 환불 10만원 한도 예시에서 15만원 요청은 코드로 차단.
- Parallelization: 현지화 세 검사 5/8/7초 → 순차 20초, 병렬 8초 (60% 감소); 하나만 5초 실행하면 요구사항 위반. 과학 보고서 검사 4/6/10초 → 순차 20초, 병렬 10초; 두 개만 선택하면 누락.
- Integration: 소설 1장 Emily 2010년부터 파리 거주, 7장 2020년 첫 방문은 모순. 개별 반복으로 해결 불가; 인물/날짜/장소/근거를 통합 비교. 역사 문서 날짜 충돌 재시험 정답.
- Approval: 입찰 사후 알림은 승인 아님. 승인된 금액/대상/버전/유효기간 검증. 편집자 승인 v2인데 v3 제출 요청이면 차단.
- Business status: HTTP/API 성공과 업무 성공은 다름. end_turn으로 실패 안내 가능. 기상 정보 조회 실패 재시험 정답.
- Multiple tools: 기온/습도 각각 toolu_001/002에 매핑. 가격/재고/배송 조회 모두 처리한 뒤 Claude에 결과 전달. 첫 결과 즉시 return 금지.

```python
def refund(order_id, amount):
    if amount > 100000:
        raise PermissionError("Refund limit exceeded")
    return refund_service.execute(order_id, amount)

def place_bid(bid_request, approval_store):
    approval = approval_store.get(bid_request.request_id)
    if approval is None:
        return {"status":"APPROVAL_REQUIRED"}
    if not approval.matches(bid_request):
        return {"status":"APPROVAL_INVALID"}
    if approval.is_expired():
        return {"status":"APPROVAL_EXPIRED"}
    return auction_service.place_bid(bid_request)

def submit_contract(contract, approval):
    if not approval or not approval.editor_authorized:
        raise PermissionError("Approval required or unauthorized")
    if approval.contract_version != contract.version:
        raise PermissionError("Version mismatch")
    return contract_service.submit(contract)
```

실제 운영 시 승인자의 신원, 권한, 내용 해시, 유효기간, 재사용 방지와 금액·주문 상태를 신뢰 가능한 서버 상태로 검증한다.

### 9.2 두 번째 재시험 집중 복습

- 창고 출고 한도 100개: 150개 요청은 실행 계층에서 차단. 해당 문항 개선.
- Authentication(누구인지), Authorization(행동 권한), Model confidence(모델 판단 확신)는 서로 다름. 예약 취소 권한은 로그인 사용자와 실제 소유권 비교. 99% 확신이어도 소유권 불일치면 차단.
- 네 필수 검사 3/5/7/9초: 순차 24초, 병렬 9초, 62.5% 감소. 빠른 두 검사만 수행하는 것은 위반. 사진 아카이브 네 가지 검사 병렬화 문제는 정답.
- 장학금 500달러 승인 후 800달러로 변경: 재승인 필요. 승인 Boolean 하나로 실행하지 않는다. 극장 게시 전 승인 확인 문제는 정답.
- 3개 도구 중 2개 성공/1개 오류: 모두 반환하고 오류는 is_error=true. 텍스트+두 tool_use를 받으면 텍스트가 있더라도 두 도구를 처리, 각각 매핑, 후속 호출. 첫 성공에서 종료하면 안 됨.
- 주관식 active recall 제안: 권한 검증 필요 이유, 필수 검사 최적화, 승인 금액 변경, 복수 도구 처리. 실제 주관식 답변은 제출되지 않음.

```python
def dispatch_order(order_id, quantity):
    if quantity > 100:
        raise PermissionError("Dispatch limit exceeded")
    return warehouse.dispatch(order_id, quantity)

def cancel_booking(booking_id, authenticated_user):
    booking = booking_service.get(booking_id)
    if booking.owner_id != authenticated_user.id:
        raise PermissionError("Access denied")
    return booking_service.cancel(booking_id)

def execute_payment(request, approval):
    if not approval.is_valid():
        raise PermissionError("Approval required")
    if approval.amount != request.amount:
        raise PermissionError("Reapproval required")
    if approval.recipient_id != request.recipient_id:
        raise PermissionError("Recipient mismatch")
    return payment_service.execute(request)
```

```json
{"type":"tool_result","tool_use_id":"toolu_003","is_error":true,"content":"External service temporarily unavailable"}
```

### 9.3 한영 병기 종합 시험 보충

기존 반복 오답 4개 영역(정책/인가, 병렬화, 승인 범위, 복수 도구 처리)은 이번 정답 전환. 단일 문제 정답으로 완전 숙달을 보장하지 않는다. 4/8/12/16초 검사: 순차 40초, 병렬 16초 (60% 절감). 불량률 검사 게이트는 trusted inspection records를 기준으로 한다. 인증된 사용자가 타인 계약 변경 시 실제 권한 없으면 거부. 장비 20→35개 변경은 재승인. 전문가에게 구조화된 이관. max_tokens 출력은 예산 범위 복구 후 검증.

남은 오답:
1. Conversation History (Q06 D→B): 문서 조회 성공에도 최초 사용자 요청만 계속 보내면 이전 실행 결과가 모델에 전달되지 않는다. 첫 조회 뒤 강제 종료는 증상만 제거하고 분석/최종 답변을 막는다. assistant tool_use + user tool_result를 보존해 재호출한다.
2. Stopping Conditions (Q19 C,D→A,D): 정확히 5회와 최대 5회는 다르다. end_turn으로 정상 종료하고 설정 가능한 예산으로 보호한다. 예산 15회, 필요 8회 → 8회에서 종료; 필요 18회 → 15회 보호 중단, 미완료. end_turn도 실제 업무 성공은 별도 검증.

```python
# 잘못된 패턴: 매번 최초 요청만 전달
while True:
    response = client.messages.create(model=MODEL, max_tokens=2048,
        tools=tools, messages=[{"role":"user","content":original_request}])
    execute_requested_tools(response)

# 올바른 패턴 (개념 예시)
messages = [{"role":"user","content":original_request}]
for _ in range(MAX_ITERATIONS):
    response = client.messages.create(model=MODEL, max_tokens=2048, tools=tools, messages=messages)
    if response.stop_reason == "end_turn":
        return response
    if response.stop_reason != "tool_use":
        return handle_other_stop_reason(response)
    messages.append({"role":"assistant","content":response.content})
    tool_results = execute_requested_tools(response)
    messages.append({"role":"user","content":tool_results})
raise RuntimeError("Iteration limit reached")
```

위 보충 코드는 함수 내부에 배치하는 의사코드이다. 첫 예시는 잘못된 무한 루프를 설명하기 위한 것이며 실제 실행 금지.

```mermaid
flowchart TD
    U[User request] --> B{Budget available?}
    B -->|No| X[Interrupted: incomplete]
    B -->|Yes| M[Call Claude with conversation history]
    M --> S{stop_reason}
    S -->|tool_use| T[Process all tools including errors]
    T --> H[Preserve history]
    H --> B
    S -->|end_turn| V[Validate business task]
    V --> F[Return final response]
    S -->|other| R[Handle recovery within budget]
```

### 9.4 영어 시험 읽기 전략 및 학습 방향

Identify goal → constraints → root cause → appropriate mechanism. MOST/BEST, must, before, while, independently, depends on, only after, exact, all, each, corresponding, exactly, maximum을 주의한다. 필수 조건을 먼저 확인하고 이를 충족하는 선택지 중 최적화한다. 한영 병기 성적이 높았지만 독해가 원인이라고 단정하지 않는다. 제안: 이론 기간 한영 병기, 초기 모의시험 선택적 번역, 최종 실전 모의시험 영어 전용, 최종 복습 영어 표현. STUDY_RULES는 별도 요청 없이 변경하지 않는다.

## 10. 핵심 요약 | Key Takeaways

1. 요구사항을 충족하는 가장 단순한 구조.
2. Workflow vs Agent의 핵심은 제어 경로.
3. 도구 요청과 결과는 대화 이력에 보존.
4. stop_reason으로 제어하고 모든 도구 요청을 처리.
5. 필수 정책과 사전 승인·인가를 코드에서 강제하며 승인 범위를 확인.
6. 독립적 필수 작업은 제거하지 말고 병렬화.
7. 정상 종료와 보호 한도를 분리하고 실제 업무 결과 검증.
8. 개별 문맥의 결과를 통합 검토.
9. 영어 전용 목표 미달, 한영 병기 목표 달성; 두 종료/문맥 개념은 지속 복습.

## 11. 중요 키워드 | Important Keywords

| English | 한국어 | 핵심 의미 / 시험 포인트 |
|---|---|---|
| Agent / Autonomy | 에이전트 / 자율성 | 목표 기반 동적 행동 |
| Augmented LLM | 확장 LLM | 도구·검색·메모리 |
| Workflow / Predefined Control Flow | 워크플로 / 사전 제어 흐름 | 코드 정의 경로 |
| Agentic Loop / Observation | 실행 루프 / 관찰 | 판단-행동-결과 반복 |
| Model-driven Decision | 모델 주도 의사결정 | 동적 경로 |
| Prompt Chaining / Sequential / Dependency | 체이닝 / 순차 / 의존 | 선행 결과 사용 |
| Routing / Specialized Handler | 라우팅 / 특화 처리기 | 분류 후 경로 선택 |
| Parallelization / Concurrency | 병렬화 / 동시성 | 독립 업무 동시 실행 |
| Sectioning / Voting | 분할 / 투표 | 서로 다른 작업 / 동일 작업 비교 |
| Latency / Aggregation Overhead | 지연 / 취합 오버헤드 | 실행시간 최적화 |
| Orchestrator / Dynamic Decomposition | 오케스트레이터 / 동적 분해 | 필요한 업무 결정 및 위임 |
| Evaluator-Optimizer | 평가-최적화 | 피드백 개선 |
| Attention Dilution / Integration Pass | 주의력 분산 / 통합 검토 | 개별 및 교차 문맥 |
| Contradiction | 모순 | 서로 양립 불가 정보 |
| Conversation History / Preserve Context | 대화 이력 / 문맥 보존 | 후속 요청에 이전 결과 포함 |
| tool_use / tool_result / tool_use_id | 도구 요청 / 결과 / 식별자 | 모든 호출 매핑 |
| is_error / Tool Error Handling | 오류 표시 / 오류 처리 | 실패도 전달 |
| Intermediate Result / Final Response | 중간 결과 / 최종 응답 | 도구 결과는 일반적으로 중간 단계 |
| stop_reason / end_turn | 종료 사유 / 턴 완료 | 구조화 상태 |
| Natural Termination / Safety Termination | 정상 종료 / 보호 종료 | 역할 분리 |
| Fixed Iteration Count / Maximum Iterations | 고정 횟수 / 최대 횟수 | 정확히 vs 상한 |
| Execution Budget / Resource Consumption | 실행 예산 / 자원 소비 | 시간·비용·토큰·반복 |
| Exactly / At Most / Up To | 정확히 / 최대 / 최대까지 | 영어 조건 구분 |
| Business Task Status | 업무 상태 | 모델 완료와 별도 |
| Deterministic Control / Enforcement | 결정론적 제어 / 강제 | 프로그램 정책 |
| Probabilistic Compliance | 확률적 준수 | 모델 지시 준수 의존 |
| Mandatory Constraint / Functional Requirements | 필수 제약 / 기능 요구 | 최적화 중 유지 |
| Prerequisite Gate / Pre-execution Validation | 선행조건 / 실행 전 검증 | 미충족 시 차단 |
| Hook / Execution Layer | 개입 지점 / 실행 계층 | 실제 실행 통제 |
| Authentication / Authorization | 인증 / 인가 | 신원 / 작업 권한 |
| Trusted State / Trusted Records | 신뢰 상태 / 기록 | 실제 시스템 데이터 |
| Model Confidence / Resource Ownership | 모델 확신 / 소유권 | 확신은 권한 아님 |
| Human-in-the-Loop / Human Approval | 인간 개입 / 승인 | 실제 실행 전 승인 |
| Approval Scope / Reapproval | 승인 범위 / 재승인 | 파라미터 변경 시 검증 |
| Human Escalation / Structured Handoff | 인간 이관 / 구조화 인계 | 전문가와 조사 근거 |
| Post-execution Notification | 사후 통지 | 사전 승인 아님 |
| Root Cause / Symptom | 근본 원인 / 증상 | 원인 해결 우선 |
| Premature Termination | 조기 종료 | 완료 전 중단 |
| Recovery Strategy / Validation | 복구 / 검증 | 예산 내 복구 및 검증 |
| Trade-off / Anti-pattern | 상충 관계 / 안티패턴 | 적절한 설계 선택 |
| Active Recall | 능동 회상 | 개념 직접 설명 |

다음 강의: 02 Multi-Agent Architecture (12/04). 아직 시작하지 않음.
