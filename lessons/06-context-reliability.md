# 06강 컨텍스트 관리 및 에이전트 신뢰성 | Context Management & Reliability

- 강의 및 최초 평가: 2026-12-11; 종료: 2026-12-12 KST
- 상태: 완료 (지속 복습)
- 공식 출제 영역: Domain 5, 15%, Task Statements 5.1~5.6 (강의 당시 Exam Guide v1.1).
- 참고: [Exam Guide](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf), [Context Windows](https://platform.claude.com/docs/en/build-with-claude/context-windows), [Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), [Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction), [Context Editing](https://platform.claude.com/docs/en/build-with-claude/context-editing), [Manage Tool Context](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context), [Stop Reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons), [Long-running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents).
- [예상문제·답안·해설](../questions/06-context-reliability-practice.md)
- 실제 강의, 채점, 보충 설명을 Markdown으로 재구성. 대화 원문 문자 단위 복제는 아니며 인터랙티브 실습은 정적 표 및 Mermaid로 변환. 코드/외부 API 실행 검증 없음. 종료 시 공식 문서를 별도로 재검증하지 않음.

## 1. Learning Objectives
Context Window, Context Engineering, Lost in the Middle, Compaction, Persistent Case Facts, Progressive Disclosure, Conversation History, Multiple Tool Calls, Stopping Conditions, Error Propagation, Partial Failure and Recovery, Human Escalation, Provenance and Uncertainty, Confidence Calibration, Evaluation.
Domain 1 Agentic Architecture 27%, Domain 2 Tool Design & MCP 18%, Domain 3 Claude Code 20%, Domain 4 Prompt & Structured Output 20%, Domain 5 Context & Reliability 15%. 60문항 배분 예시 16/11/12/12/9(실제 배분 보장 아님).
Task 5.1 장기 대화 중요 정보, 5.2 escalation/ambiguity, 5.3 오류 전파 복구, 5.4 대규모 코드 탐색, 5.5 human review/calibration, 5.6 provenance/uncertainty.
이전 취약 개념 직접 확인: Conversation History, Multiple Tool Calls, Stopping Conditions, Batch Time Calculation.

## 2. Context Engineering
Context is the information available to a model when it generates a response or chooses its next action.
시스템 지침, 사용자 요청, 대화 이력, 도구 정의/결과, 검색 지식이 현재 모델 문맥을 구성한다.
Prompt Engineering은 어떻게 지시할 것인가, Context Engineering은 어떤 정보를 제공할 것인가. 가상 악기 수리: 프롬프트는 비용 설명/추측 금지/형식, 컨텍스트는 해당 고객의 악기 모델·접수·부품 비용·합의 금액. 지시가 좋아도 잘못된 고객 자료나 누락된 금액이면 신뢰할 수 없음.
## 3. Context Window and Budget
A context window is the finite token capacity available to a model for processing information during an inference.
모델별 용량과 출력/추론 토큰 정책이 다름. max_tokens 증가만으로 입력 문맥 문제 해결 불가.
가상 공장 장비 유지보수: 시스템/도구 5000, 요청/계획2000, 장비 목록15000, 점검25000, 재고12000, 매뉴얼30000 = 89000 tokens.
가상 200k 용량 실습:
| 구성 | 초기 | 필터링 이후 |
|---|---:|---:|
| 고정 시스템·도구 |10000|10000|
| 대화 이력 |35000|35000|
| 도구 결과 |95000|19000|
| 검색 자료 |30000|30000|
| 출력 여유 |12000|12000|
| 합계 |182000 (91%)|106000 (53%)|
실제 특정 Claude 사양이 아닌 단순 모델. 여유 공간과 입력량, 출력 한도를 구분.

## 4. Lost in the Middle and Context Degradation
Lost in the middle describes a tendency to underutilize relevant information in the middle of long inputs. 모든 모델에서 동일한 정도는 아님. 개념적 U자형 활용도 그림(실측 아님).
가상 식품 감사 300p: 1~50 공정, 51~100 설비, 101~150 원료, 151~200 보관온도, 201~250 포장, 251~300 최종의견. 175p 냉장온도 기준 위반이 중간에서 누락.
```xml
<key_findings>
Finding F-002: Storage temperature exceeded the permitted limit. Source: page 175.
</key_findings>
<section id="production">...</section>
<section id="equipment">...</section>
<section id="storage_temperature">...</section>
<task>Review all findings, preserving their source references and unresolved uncertainties.</task>
```
앞부분 핵심 발견+섹션 구조+필요시 개별 분석과 통합 검토. Context degradation은 더 넓은 품질 문제: 클래스 이름 망각, 반복 검색, 정확 수치 대략화, 실제 코드 대신 일반론, 이전 요구와 모순. 더 큰 용량만으로 해결 보장 아님.
Context capacity is not equivalent to reliable context utilization.

## 5. Context Management Strategies
Compaction summarizes accumulated history to reduce context usage while preserving task-relevant information. 과거 이력 요약으로 공간 확보, 손실 압축이므로 중요한 정확 값 별도 보존. Context Editing은 선택적 오래된 문맥 제거. 지원 모델/API의 구체 파라미터는 사용 시점 확인. 일반 대화 이력 보존과 계획된 문맥 편집은 모순되지 않음. 무작정 삭제 금지.
가상 공연장 음향 대여 RENT-2081: 마이크12개, 2026-12-20~22, 보증금350000 KRW, 할인15%, 12/20 09:30 이전 배송, 동일 주파수 호환 장비로만 대체. 요약1: 12월 하순, 보증금/할인 합의, 오전 배송 및 호환 요청; 요약2: 대여 및 할인 배송 요청. 반복 요약으로 정확 값/필수조건 소실.
| 전략 | 동작 | 주의 |
|---|---|---|
| Compaction | 요약 | 정보 손실 |
| Context Editing | 선택 제거 | 필요 결과 유지 |
| Tool Result Filtering | 관련 필드 | 근거/상태 유지 |
| Retrieval | 필요한 자료 검색 | 권한/누락 |
| External Memory | 지속 상태 저장 | 최신성/정확성 |
| Context Isolation | 별도 문맥 | 명시적 입력 전달 |
### Tool Result Filtering
가상 자전거 정비 REP-501, CUS-108: 고객 연락처/주소/결제/감사로그 등 모든 필드 대신 보증 확인에 관련된 repair_id, part_name Rear derailleur, purchase_date 2026-03-15, warranty_end_date 2027-03-15, warranty_status active, repair_status inspection_complete만 전달. active 자체가 모든 작업 보증 의미는 아님.
```python
RELEVANT_FIELDS={"repair_id","part_name","purchase_date","warranty_end_date","warranty_status","repair_status"}
def filter_repair_record(record):
    return {k:v for k,v in record.items() if k in RELEVANT_FIELDS}
```
권한은 backend 확인. 60개→6개 필드는 개수 90% 감소, 실제 토큰 절감률은 필드 크기 의존. 모델이 전체를 받은 후 요약하는 것보다 전달 전 필터링.
### Progressive Disclosure
필요 시점에 세부 정보 조회: index/metadata→relevant sections→detailed evidence→verification. 가상 조명 장비 매뉴얼500개를 전부 로드하지 않고 모델 식별 후 관련 절차 검색. 도구 검색도 유사. Eager loading은 작은 고정 자료, JIT는 큰 자료/동적 업무에 유리하나 검색 지연/누락 가능. 필수 공통 정책은 초기 로드하고 세부 자료는 필요 시 조회하는 혼합 구조.

## 6. Persistent Case Facts
Structured durable records of critical information maintained separately from summarized conversation history.
```json
{"case_id":"CASE-2081","rental_id":"RENT-2081","equipment":{"type":"wireless_microphone","quantity":12},"rental_period":{"start":"2026-12-20","end":"2026-12-22"},"deposit":{"amount":350000,"currency":"KRW"},"agreed_discount_percent":15,"delivery_deadline":"2026-12-20T09:30:00+09:00","replacement_constraint":"same_frequency_compatibility","status":"agreement_recorded"}
```
```mermaid
flowchart TD
 A[Incoming request] --> B[Conversation summary]
 A --> C[Persistent case facts]
 B --> D[Next model request]
 C --> D
 D --> E[Consistent task execution]
```
Multi-issue session: RENT-2081 마이크12 보증금350000 할인15% 배송12/20 합의완료; RENT-2082 스피커4 보증금500000 할인5% 배송12/23 검토중. 각 case ID로 분리, active_case_id와 관련 정보 전달.
Conversation Summary는 자연어 압축; Case Facts는 정확한 핵심 기록; Authoritative DB는 실제 서비스 상태. Case Facts도 오래되거나 잘못될 수 있음. 합의된 보증금과 실제 결제 상태 별개. deposit source rental_agreement version4, payment_status pending source payment_service verified:true 같은 출처/버전/검증 정보 관리.
압축/세션 경계 이후 보존: 고유 ID, 정확 수치/날짜, 합의 조건, 상태, 검증 근거, 승인 범위, 미해결 질문/불확실성.
Maintain critical transactional facts separately from summarized conversation history.

## 7. Conversation History
일반 Messages API 직접 호출은 관련 이력을 애플리케이션이 전달. SDK 관리 세션과 구분.
가상 도자기 가마 KILN-07 ready for operation 확인. get_kiln_status, get_maintenance_schedule.
```json
[
 {"role":"user","content":"Check whether kiln KILN-07 is ready for operation."},
 {"role":"assistant","content":[{"type":"tool_use","id":"toolu_001","name":"get_kiln_status","input":{"kiln_id":"KILN-07"}}]},
 {"role":"user","content":[{"type":"tool_result","tool_use_id":"toolu_001","content":"{\"sensor_status\":\"normal\",\"maintenance_status\":\"inspection_required\"}"}]}
]
```
최초 user만 매번 보내는 잘못된 루프는 이전 성공 결과를 모델에 전달하지 못해 반복 검색. 강제 첫 호출 종료/추론 예산 증가가 근본 해결 아님.
```python
messages.append({"role":"assistant","content":response.content})
messages.append({"role":"user","content":tool_results})
```
assistant 전체 응답과 대응 user tool_result 유지. API에서 유지해야 하는 thinking 등 블록을 임의 수정하지 않음. 계획된 지원 compaction/editing은 별도.
## 8. Multiple Tool Calls
가마 상태 toolu_001 성공, 점검 일정 toolu_002 timeout, 점검정책 toolu_003 성공.
```json
{"role":"user","content":[{"type":"tool_result","tool_use_id":"toolu_001","content":"{\"sensor_status\":\"normal\"}"},{"type":"tool_result","tool_use_id":"toolu_002","is_error":true,"content":"{\"type\":\"TIMEOUT\",\"retryable\":true}"},{"type":"tool_result","tool_use_id":"toolu_003","content":"{\"inspection_required\":true}"}]}
```
표준 동기식 클라이언트 도구 사용: 한 assistant 응답의 모든 호출에 대응하는 결과를 다음 한 user 메시지에 반환, 실패도 포함. 호출 식별자로 연결. Parallel tool calls=모델 복수 요청, parallel execution=실제 동시 실행. 독립 읽기 작업 병렬 가능, create_inspection_record→approve_inspection_record는 의존성과 권한 때문에 별도 단계. 도구 호출 ID는 업무 중복 방지 키가 아님.

## 9. Stopping Conditions
Normal model termination and application safeguards are distinct. end_turn은 현재 턴 정상 종료, max iterations/time/cost/no progress/cancellation은 보호 한도, 실제 business completion 별도 검증.
| stop_reason | 처리 |
|---|---|
| tool_use | 도구 실행 및 결과 |
| end_turn | 정상 모델 루프 종료 |
| max_tokens | 불완전 응답 처리 |
| stop_sequence | 지정 종료 문자열 |
| pause_turn | 지원 서버 도구 일시 중지, 문서대로 계속 |
| refusal | 거부 상태 처리 |
| model_context_window_exceeded | 지원 모델 문맥 한도 도달 |
20회 한도에서 3~4번째 end_turn이면 정상 루프 종료. 실제 외부 실행 성공 미검증이면 완료 미확인. 텍스트 complete가 있어도 tool_use가 남을 수 있으므로 단어로 종료하지 않음.
No progress: 동일 도구+정규화된 입력+결과/상태 변화 없음+실패 수정 여부+실행 예산. 동일 도구라도 페이지/조건이 바뀌면 진전 가능.
## 10. Agentic Loop
```mermaid
flowchart TD
 A[Initialize history and budget] --> B[Call model]
 B --> C{Stop reason}
 C -->|tool_use| D{Budget available?}
 D -->|Yes| E[Execute authorized tools]
 E --> F[Build results for every call]
 F --> G[Append assistant and user blocks]
 G --> B
 D -->|No| H[Record incomplete state]
 C -->|end_turn| I[End model loop]
 I --> J{Business state verified?}
 J -->|Yes| K[Completed]
 J -->|No| L[Unverified]
 C -->|Other| M[Handle specific stop reason]
```
```python
import json
from anthropic import Anthropic
client=Anthropic()
MAX_MODEL_CALLS=20
def run_agent(user_request):
    messages=[{"role":"user","content":user_request}]
    for iteration in range(MAX_MODEL_CALLS):
        response=client.messages.create(model=MODEL,max_tokens=4096,system=SYSTEM_PROMPT,tools=TOOLS,messages=messages)
        messages.append({"role":"assistant","content":response.content})
        if response.stop_reason=="end_turn":
            return {"loop_status":"END_TURN","response":response,"messages":messages}
        if response.stop_reason!="tool_use":
            return {"loop_status":"OTHER_STOP","stop_reason":response.stop_reason,"messages":messages}
        calls=[b for b in response.content if b.type=="tool_use"]
        results=[]
        for call in calls:
            try:
                if iteration+1>=MAX_MODEL_CALLS:
                    raise RuntimeError("Execution budget exhausted")
                value=execute_authorized_tool(call.name,call.input)
                result={"type":"tool_result","tool_use_id":call.id,"content":json.dumps(value),"is_error":False}
            except Exception as exc:
                result={"type":"tool_result","tool_use_id":call.id,"content":json.dumps(safe_error_details(exc)),"is_error":True}
            results.append(result)
        messages.append({"role":"user","content":results})
    return {"loop_status":"BUDGET_EXHAUSTED","messages":messages}
```
설명용 미실행. MODEL/SYSTEM_PROMPT/TOOLS/execute_authorized_tool/safe_error_details 정의 필요. 실제 비용/시간/도구별 retry, 민감정보 제거, 상태 저장, 서버 도구 stop reason 처리 추가. 업무 성공 별도 검증.

## 11. Escalation and Ambiguity
Escalation transfers a case to a human or another authorized decision-maker when autonomous resolution is inappropriate or insufficient.
가상 맞춤 안경: "I want to speak to a human representative" → 즉각 handoff(필요 최소 인증/전달 절차는 가능), "This is frustrating. My glasses haven't arrived" → 불만 이해/배송 확인 제안. 감정만으로 전달 판단 금지.
정책: 제작결함 30일 무료 교체, 제작 시작 전 색상 변경 허용. 제작 시작 후 재질 변경 요청은 policy gap, 색상 정책 유추 자동 승인 금지, 권한 있는 담당자 전달.
동명이인 Alex Lee CUS-401 2/1 등록, CUS-895 11/15 등록: 최근 기록 추정 선택 금지. 주문번호 등 추가 식별 및 본인확인. Clarification vs heuristic selection.
```mermaid
flowchart TD
 A[Request] --> B{Explicit human request?}
 B -->|Yes| C[Human handoff]
 B -->|No| D{Identity and intent clear?}
 D -->|No| E[Clarify and verify]
 E --> D
 D -->|Yes| F{Policy applicable?}
 F -->|No| C
 F -->|Yes| G{Authorized and resolvable?}
 G -->|Yes| H[Resolve]
 G -->|No| I[Apply policy or bounded recovery]
 I -->|No progress| C
```
Escalation은 처리 주체 전달, HITL Approval은 특정 작업 실행 전 승인. 사람 상담이 모든 후속 작업 승인이라는 뜻 아님.

## 12. Error Propagation
하위 실패 및 복구 문맥을 상위 controller로 전달.
가상 화산 연구: mineral/satellite/field→synthesis. satellite archive timeout, 2025 일부 확보, 2026 누락. 성공 빈 배열은 오류 은폐, generic unavailable은 복구 정보 부족, 전체 폐기는 성공 손실.
```json
{"task_id":"SAT-003","agent":"satellite_data_agent","status":"partial_failure","error":{"type":"TIMEOUT","source":"Satellite Archive B","retryable":true,"attempts":3},"attempted_queries":[{"region":"VOLCANIC-ZONE-12","period":"2025-2026"}],"partial_results":[{"source_id":"SAT-A-041","collection_year":2025,"status":"retrieved"}],"missing_coverage":["2026 satellite observations"],"alternative_sources":["Regional geological survey archive"]}
```
Local recovery: 제한 retry/backoff/대체; 실패 시 structured propagation→coordinator recovery (대체 agent/source, 범위 조정, 부분 결과). 필수 자료 없으면 최종 확정 차단하되 성공 보존.
| 오류 | 처리 |
|---|---|
| transient timeout | 제한 재시도/backoff |
| validation | 입력 교정 |
| permission | 권한 확인 |
| business | 정책 적용 |
| empty result | 정상 빈 결과 |
| uncertain execution | 실제 실행 상태 조회 |
| permanent | 대체/검토 |
Coverage annotation: mineral MIN-014/015 complete, satellite SAT-A-041 partial(2026 retrieval failure), field FIELD-021 complete. report_status partial. 조회 실패를 현상 부재로 변환 금지. Absence of retrieved evidence is not necessarily evidence of absence.

## 13. Recovery and Idempotency
가상 3D 프린팅 DESIGN-092 quantity100. 응답 timeout은 서버 미수신 또는 이미 등록 후 응답 유실 가능. 새 요청이면 중복 200개 위험.
동일 논리적 업무의 idempotency_key PRINT-ORDER-781 유지, backend 실제 dedup/원자성/동시 실행/같은 키 다른 payload 검증 필요. 키 생성만으로 멱등성 보장 아님.
실습: 최초 성공+새 키 retry=2건(200개); 최초 성공+동일키와 dedup=1건; 최초 실패+retry=1건. 최초 실패/no retry=0건. 가정 기반.
```python
import random,time
def call_with_retry(operation,max_attempts=4):
    for attempt in range(max_attempts):
        try:
            return operation()
        except TransientError:
            if attempt==max_attempts-1:
                raise
            delay=min(2**attempt,30)+random.uniform(0,0.5)
            time.sleep(delay)
```
Exponential backoff 개념 1/2/4/8s, 위 4회 총 시도 예시는 대기 1/2/4s만 발생. Jitter 동시 재시도 집중 완화. 상태 변경 작업은 안전 재시도 지원 먼저 검증.

## 14. Large Codebase Exploration
가상 오디오 편집기 2000 소스: decoder→processing→interface 오류 경로 탐색. 긴 탐색 후 실제 파일/클래스 대신 일반론=degradation. 질문별 focused subagent, 결과와 파일 근거만 전달, 통합/검증.
```json
{"task_id":"EXP-DECODER-01","scope":"decoder_error_creation","findings":[{"class":"AudioDecoder","method":"decodeFrame","file":"src/decoder/audio_decoder.cpp","lines":[120,145],"finding":"Returns DecodeError on invalid frame"}],"unresolved_questions":["Whether DecodeError is preserved by the processing layer"]}
```
다음 agent에 AudioDecoder.decodeFrame/파일120~145와 질문(오류 타입 유지/변환, actual call paths and references) 명시 전달.
Scratchpad: exploration/investigation-plan.md, decoder-findings.md, processing-findings.md, interface-findings.md, open-questions.md, manifest.json. 핵심 발견/근거/미해결/원본 버전(example-commit-abc123). 내부 추론 전체 불필요. CLAUDE.md 공통 지침, scratchpad 업무별 발견, manifest 상태/결과 위치, source files 실제 근거. /compact 전 핵심 사실/진도 저장, 이후 관련 파일 다시 읽기.

## 15. Structured State Persistence
가상 CAD 도면 변환: T001 구조20분 완료, T002 재질30분 완료, T003 치수 검증 15분 경과 장애, T004 생성 대기.
```json
{"workflow_id":"CAD-CONVERSION-001","source_version":"drawing-v7","status":"interrupted","tasks":[{"task_id":"T-001","status":"completed","result_uri":"state/geometry.json","attempts":1},{"task_id":"T-002","status":"completed","result_uri":"state/materials.json","attempts":1},{"task_id":"T-003","status":"interrupted","checkpoint_uri":"state/dimensions-checkpoint.json","attempts":1},{"task_id":"T-004","status":"pending","depends_on":["T-001","T-002","T-003"]}]}
```
```mermaid
flowchart TD
 A[Restart] --> B[Load manifest]
 B --> C[Validate versions and artifacts]
 C --> D{Task state}
 D -->|Completed valid| E[Reuse]
 D -->|Interrupted| F[Recover]
 D -->|Pending| G[Check dependencies]
 E --> H[Continue and persist]
 F --> H
 G --> H
```
Session resume 대화 재개 vs workflow recovery 실제 실행 상태 복구. v7→v8 변경 시 영향 결과만 재검증/재생성. Checkpoint, manifest, durable storage, atomic update, idempotency, version validation.

## 16. Human Review and Confidence Calibration
가상 도서 납품 추출: 전자9000/8910=99%, 스캔800/760=95%, 수기200/100=50%, 전체9770/10000=97.7%. Aggregate metric masking. 전체 평균으로 모든 유형 자동화 금지. 문서 유형, 필드, 언어, 원본 품질, 신뢰도, 업무 위험별 평가.
BOOK-108 quantity250, date2026-12-15, total1750000. 문서 confidence0.95만으로 불확실 필드 식별 불가. field-level: id0.99 quantity0.98 date0.96 amount0.62. 모델 자체 신뢰도는 정확도 보장 아님.
Calibration compares predicted confidence with observed correctness on labeled validation data.
가상 reported→observed: 20→12%,40→23%,60→48%,80→69%,95→88%. 위험/검증/신규 유형 고려하여 routing. 높은 신뢰도라도 필수 승인·정책 생략 금지.
## 17. Stratified Random Sampling
높은 확신으로 틀리는 오류를 탐지하려면 자동 처리 후보도 지속 표본 검사. 그룹별 무작위 샘플링. 전자9000(90%), 스캔800(8%), 수기200(2%)에서 100건 단순 무작위 기대 90/8/2, 층화 과대표집 50/25/25.
표본 오류 1/50=2%,2/25=8%,10/25=40%, 단순 13%. 모집단 가중 추정 0.9×0.02+0.08×0.08+0.02×0.4=3.24%. 추정치이지 실제 확정값 아님.
검토 capacity 실습:
| confidence | 문서수 | 가상 정확도 |
|---:|---:|---:|
|50|100|55%|
|70|200|76%|
|80|300|89%|
|90|1400|95%|
|95|8000|99%|
90% 이상 후보9400, 예상 오류70+80=150, 직접 검토600, 후보 2% 표본188, 총 검토788. threshold95%이면 후보8000, 직접2000, 예상오류80, 표본160, 총2160. 검토량/위험 trade-off. 모든 수치 가상.

## 18. Provenance and Uncertainty
Information provenance records origin and supporting evidence. Source→research→analysis→synthesis→report 각 단계에서 claim-source mapping 유지.
가상 도시 조류: BIRD-C001 18% 관측 개체수 증가, Urban Bird Survey A p14 발표2026-06-01, 수집2025-03~05, fixed observation points, Northern district, seasonal limitation; BIRD-C002 11% 둥지 활동 증가, Urban Nesting Survey B p8 발표2026-08-01, nest site inspection, Central district. 참고문헌 목록만으로 주장별 근거 불충분.
2024 1200 vs 2026 1500은 기간 차이, 동일 지역/종/방법 확인 후 비교. Publication/Collection/Effective/Retrieval Date 구분. 동일 지역/기간 C1480 직접관찰 vs D1720 음향 분석: 평균1600을 검증된 값으로 제시 금지. 각 수치, 방법, 차이240 및 methodological review 필요 표시.
상태: well-established, contested, preliminary, insufficient evidence, coverage gap. 수치 비교 표, 사건 경과 자연어, 기술 발견 구조화 등 자료별 표현.
채점 보충: 수질 Study A 봄12mg/L 현장센서, B 여름18mg/L 실험실; 15mg/L 평균을 실제 측정값으로 단정 금지.

## 19. Agent Evaluation
Model quality와 실제 업무 품질 구분. task success, tool selection/argument accuracy, policy compliance, context retention, recovery success, escalation quality, groundedness, latency, cost.
Outcome evaluation: authorized production order expected100 actual100. Trajectory: request_received→authorization_checked→approval_verified→production_order_created. 결과 정확해도 승인 생략은 실패. 금지 업무 올바르게 차단은 성공.
Escalation evaluation: 필요한50 중45 전달/5 미전달; 자동 가능150 중30 전달/120 자동. recall45/50=90%, precision45/75=60%. 필요 전달 누락과 불필요 전달 모두 평가.
Representative datasets: normal, long conversation, multi-issue, ambiguous identity, explicit human request, policy gap, timeout, partial failure, lost response, conflicting sources, compaction, crash, unauthorized action.

## 20. Batch Time Calculation
가상 음원 메타데이터: I5h P24h O3h, 제출 직후 도착 worst-case32h, 27h는 대기 누락.
D_max=I+P+O; I_max=D-P-O. D36h라면 I_max9h. 성공적 처리 계획 가정, 실제 SLA 보장 아님.
06 Q15: I7 P24 O3 →34h B 정답. 05 반복 오답 직접 개선.
## 21. Integrated Reliable Agent System
가상 산업 로봇 부품 유지보수 지원: 기술문서, 호환성, 정비, 교체 요청. 핵심 사실 유지, 부분 복구, 실제 인가/승인, 정책 예외 검토.
```mermaid
flowchart TD
 A[User] --> B[Context manager]
 M[Persistent facts] --> B
 S[Verified state] --> B
 B --> C[Coordinator]
 C --> D[Manual research]
 C --> E[Compatibility]
 C --> F[Maintenance history]
 D --> G[Structured results and provenance]
 E --> G
 F --> G
 G --> H[Semantic and policy validation]
 H -->|Conflict or missing| I[Clarify or human review]
 H -->|Recoverable| J[Bounded recovery]
 J --> C
 H -->|Valid action| K[Authorization and approval gate]
 K -->|Authorized| L[Idempotent tool execution]
 K -->|Not authorized| I
 L --> S
 S --> N[Verified outcome]
 N --> O[Evaluation]
```
01 routing/loop,02 delegation/isolation,03 MCP/scoped tools/errors,04 CLAUDE.md/skills/hooks,05 few-shot/schema/validation,06 context manager/recovery/evaluation. 모델 판단, 도구 실행, 애플리케이션 검증·통제.

## 22. Common Confusions
| 개념 | 차이 |
|---|---|
| Prompt vs Context Engineering | 지시 vs 전체 문맥 |
| Capacity vs Utilization | 용량 vs 활용 |
| Lost in Middle vs Degradation | 위치 문제 vs 전반적 저하 |
| Compaction vs Editing | 요약 vs 선택 제거 |
| Summary vs Case Facts vs Authoritative State | 이력 vs 정확 기록 vs 실제 상태 |
| Context Passing vs Isolation | 명시 전달 vs 독립 문맥 |
| Calls vs Execution | 요청 vs 실행 |
| end_turn vs Business Completion | 턴 종료 vs 업무 완료 |
| Max Iterations vs Normal Stop | 보호 한도 vs 정상 종료 |
| Escalation vs Approval | 전달 vs 실행 승인 |
| Frustration vs Explicit Human Request | 불만 vs 명시 요청 |
| Clarification vs Heuristic | 확인 vs 추정 |
| Empty Result vs Failure | 정상 빈 결과 vs 오류 |
| Local vs Coordinator Recovery | 하위 자체 vs 상위 |
| Retry vs Idempotency | 재실행 vs 중복 효과 방지 |
| Scratchpad vs Manifest | 발견 vs 상태 |
| Session Resume vs Workflow Recovery | 대화 vs 실제 업무 |
| Aggregate vs Segmented | 전체 vs 구간 |
| Confidence vs Calibrated | 자체 보고 vs 실측 |
| Random vs Stratified | 전체 vs 집단별 |
| Citation List vs Claim Mapping | 참고문헌 vs 주장별 |
| Publication vs Collection | 발표 vs 수집 |
| Outcome vs Trajectory | 결과 vs 과정 |

## 23. Practice Assessment and Supplement
최초 14/15 (93.3%), 단일10/10, 복수4/5. Q07 BD→CD 유일 오답. 모든 선택지 해설과 한영 문항은 별도 [문제 파일](../questions/06-context-reliability-practice.md). 재시험 4문항 미응시, 정답 미공개.
Q12 conversation history, Q13 multiple tool calls, Q14 stopping conditions, Q15 batch time 모두 직접 재검증 정답 4/4. Context management3/3, escalation2/2, errors1/2, state1/1, evaluation2/2, provenance1/1, history/calls2/2, stopping1/1, batch1/1.

### Q07 집중 보충: Uncertain Execution and Idempotency
Failure to receive a response does not necessarily mean the requested operation failed.
가상 반도체 검사 장비 JOB-501, 검사50개. backend job committed, response lost, agent timeout. 새 논리적 job 생성 위험.
| 식별자 | 최초 | 안전 재시도 |
|---|---|---|
| Logical Job ID | JOB-501 | JOB-501 |
| Idempotency Key | INSPECTION-501 | INSPECTION-501 |
| Attempt ID | ATTEMPT-001 | ATTEMPT-002 |
| 수량 |50|50|
새 JOB-502/INSPECTION-502로 재시도하면 최초 성공 시 총100개. 동일 키 실제 dedup 또는 상태 확인 후 필요 시 동일 키=50개. 가상 실습이며 실제 status query 정확성과 backend dedup 가정.
```mermaid
flowchart TD
 A[Operation] --> B{Response?}
 B -->|Success| C[Verify and persist]
 B -->|Timeout| D[Check authoritative state]
 D -->|Completed| E[Reuse result]
 D -->|In progress| F[Reconcile status]
 D -->|Confirmed not executed| G[Retry same key]
 D -->|Unknown| H{Safe idempotent retry?}
 H -->|Yes| G
 H -->|No| I[Human reconciliation]
 G --> B
 E --> C
```
```python
def recover_operation(job_id,idempotency_key,payload):
    status=backend.get_operation_status(job_id)
    if status=="COMPLETED":
        return backend.get_existing_result(job_id)
    if status=="IN_PROGRESS":
        return {"status":"RECONCILIATION_REQUIRED"}
    if status=="NOT_EXECUTED":
        return backend.submit_operation(job_id=job_id,idempotency_key=idempotency_key,payload=payload)
    if backend.supports_idempotent_retry():
        return backend.submit_operation(job_id=job_id,idempotency_key=idempotency_key,payload=payload)
    return {"status":"HUMAN_REVIEW_REQUIRED"}
```
의사코드, 미실행. 실제 키 만료/사용자 범위/payload 일치/동시성/재시도 예산, 상태 조회의 일관성 고려.
tool_use_id=도구 호출 대응(새 모델 호출 새 ID 가능), custom_id=배치 결과 연결, JSON-RPC id=프로토콜 요청, task ID=논리 위임, attempt ID=개별 시도(새 값 가능), idempotency key=동일 업무의 재시도 유지, session ID=대화.
Q07에서 D는 정답, B의 새 logical ID는 잘못된 선택. C 실제 상태 확인 필요. Logical ID와 Attempt ID를 혼동했을 가능성이 있으나 실제 생각 단정하지 않음.

## 24. Final Learning Assessment
| 시험 | 정답/문항 | 정답률 |
|---|---:|---:|
|01 영어 최초|7/15|46.7%|
|01 영어 재시험1|4/8|50%|
|01 영어 재시험2|4/8|50%|
|01 한영 종합|18/20|90%|
|02 최초|12/15|80%|
|03 최초|13/15|86.7%|
|03 재시험|3/4|75%|
|04 최초|14/15|93.3%|
|05 최초|12/15|80%|
|05 재시험|5/6|83.3%|
|06 최초|14/15|93.3%|
누적106/136=77.9%, 한영91/105=86.7%, 영어15/31=48.4%(01강만). 02~06 최초65/75=86.7%, 단일49/53=92.5%, 복수16/22=72.7%, 격차19.7%p. 범위·난이도·시점·언어 차이, 공식 점수 환산 불가.
01 deterministic/parallel/approval/history/stopping 개선, 02 context passing/task/durable state 개선, 03 resources/config/credentials 개선, 04 secret 관리 05에서 직접 개선, 05 generalization/result correlation 재시험 개선 및 batch time 06 개선. 06 신규 idempotency uncertain execution 지속 복습. 승인 범위/secret/task 등의 영어 전용 유지 여부 재검증.
복수 선택: identify all requirements→evaluate each independently→reject conflicting choices→check combined coverage. 주요 영어 표현: MOST/BEST, root cause, without sacrificing, while maintaining, before proceeding, must/may, exactly/at most, immediately after, corresponding, authoritative, side-effecting, same logical operation vs each attempt.
강의 당시 제안한 4회 모의시험 일정은 채택하지 않음. 12/12 관리 세션에서 확정한 일정 우선: 12/12 1~40, 12/13 41~105, 12/14 106~169, 12/15·16 고정 랜덤 60문항씩, 12/17 복습, 12/18 시험. 원본 169문항 영어 한 문제씩, 답안 후 해설/단어. 06 종료 시 문제은행 미풀이 상태 유지.

## 25. Key Takeaways
Preserve critical facts separately from summarized history. Reduce irrelevant context without sacrificing essential evidence/state. Preserve tool-use and corresponding results. Distinguish model termination, budgets, business completion. Honor explicit human handoff and escalate unresolved policy exceptions. Propagate structured failures while preserving successes. Use durable state and backend idempotency. Evaluate segments and fields rather than aggregate alone. Calibrate on labeled data and sample high-confidence outputs. Preserve claims, source dates and unresolved conflicts. Include batch waiting time.

## 26. Important Keywords
| English | 한국어 | 시험 핵심 |
|---|---|---|
| Context Engineering / Window / Budget / Growth | 문맥 설계 / 용량 / 예산 / 증가 | 필요한 정보와 공간 |
| Context Degradation / Lost in the Middle / Position Effects / Attention Dilution | 문맥 저하 / 중간 정보 소실 / 위치 효과 / 주의 분산 | 긴 문맥의 한계 |
| Compaction / Context Editing / Progressive Summarization / Lossy Compression | 압축 / 편집 / 점진 요약 / 손실 압축 | 핵심 사실 보존 |
| Persistent Case Facts / Transactional Facts / Multi-issue Session | 지속 사실 / 거래 사실 / 복수 업무 | 정확값 및 ID별 분리 |
| Tool Result Filtering / Progressive Disclosure / Just-in-time Retrieval | 필터링 / 점진 공개 / 필요 시 검색 | 관련 정보만 |
| External Memory / Stale Context | 외부 메모리 / 오래된 문맥 | 최신성 확인 |
| Conversation History / Assistant Message / User Message | 대화 이력 / 모델 / 사용자 메시지 | 호출 및 결과 |
| tool_use / tool_result / tool_use_id | 도구 호출 / 결과 / 식별자 | 대응 관계 |
| Parallel Tool Calls / Parallel Execution | 복수 호출 / 병렬 실행 | 요청과 실제 실행 |
| end_turn / Stopping Conditions / Execution Budget / No Progress Detection | 턴 종료 / 종료 조건 / 예산 / 진전 없음 | 정상 종료와 보호 한도 |
| Error Propagation / Structured Error Context | 오류 전파 / 구조화 오류 | 유형·시도·부분 결과 |
| Local Recovery / Coordinator Recovery | 자체 복구 / 상위 복구 | 제한 복구 |
| Transient Failure / Permanent Failure / Empty Result / Execution Failure / Partial Failure | 일시 / 영구 / 빈 결과 / 실행 실패 / 부분 실패 | 오류 구분 |
| Uncertain Execution / Reconciliation | 실행 상태 불확실 / 대조 확인 | timeout은 실패 확정 아님 |
| Idempotency / Idempotency Key / Logical Operation ID / Attempt ID | 멱등성 / 키 / 업무 ID / 시도 ID | 동일 업무 재시도 키 유지 |
| Exponential Backoff / Jitter | 지수 지연 / 무작위 지연 | 재시도 집중 방지 |
| Scratchpad / Manifest / Checkpoint / Durable Storage / Crash Recovery | 작업 메모 / 상태 명세 / 중간 상태 / 지속 저장소 / 장애 복구 | 성공 재사용 |
| Human Escalation / Explicit Human Request / Sentiment-based Escalation | 사람 전달 / 명시 요청 / 감정 기반 | 명시 요청 존중 |
| Policy Gap / Policy Exception / Ambiguity Resolution / Heuristic Selection | 정책 공백 / 예외 / 모호성 해결 / 추정 선택 | 확인과 권한 |
| Human Approval / Authoritative State | 사람 승인 / 실제 업무 상태 | 결정론적 검증 |
| Aggregate Accuracy / Segmented Evaluation / Field-level Confidence | 전체 정확도 / 구간 평가 / 필드별 신뢰도 | 취약 그룹 확인 |
| Confidence Calibration / Labeled Validation Set | 보정 / 라벨 평가 | 실측 정확도 |
| Stratified Random Sampling / Oversampling / Human Review Capacity / Novel Error Patterns | 층화 표본 / 과대표집 / 검토량 / 새로운 오류 | 높은 확신도 검사 |
| Outcome Evaluation / Trajectory Evaluation | 결과 / 과정 평가 | 실제 정책 준수 |
| Information Provenance / Claim-source Mapping / Source Attribution | 출처 / 주장별 연결 / 귀속 | 근거 보존 |
| Methodological Context / Temporal Context / Publication Date / Collection Date | 방법론 / 시간 / 발표 / 수집 | 비교 가능성 |
| Conflicting Evidence / Well-established Finding / Contested Finding | 상충 근거 / 확립 / 논쟁 | 차이 명시 |
| Coverage Annotation / Coverage Gap / Insufficient Evidence | 범위 표시 / 공백 / 근거 부족 | 불확실성 |
| Submission Interval / Processing Window / Downstream Overhead | 제출 주기 / 처리 창 / 후처리 | 대기 포함 |
| Worst-case End-to-end Time / Maximum Submission Interval / custom_id | 최대 전체 시간 / 최대 제출 주기 / 배치 식별자 | I+P+O, D-P-O, ID 연결 |
