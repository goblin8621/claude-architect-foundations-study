# 05강 프롬프트 엔지니어링 및 구조화 출력 | Prompt Engineering & Structured Output

- 예정일: 2026-12-07; 종료일: 2026-12-11 (KST)
- 상태: 완료 (지속 복습)
- 공식 출제 영역: Domain 4 (강의 당시 Exam Guide v1.1, 20%), Task Statements 4.1~4.6.
- 공식 참고: [Exam Guide](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf), [Prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [Structured Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), [Strict Tool Use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use), [Batch Processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing), [Evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests).
- [한영 예상문제 및 답안·해설](../questions/05-prompt-structured-output-practice.md)
- 실제 강의와 채점·보충 학습을 Markdown으로 재구성한 기록. 인터랙티브 실습은 정적 예시/표로 변환. 대화 문자 단위 원문 복제는 아니며 예제 API/코드는 실행하지 않음. 공식 자료는 강의 당시 확인 기준이며 종료 시 재확인하지 않음.

## 1. 학습 목표 및 출제 범위

모델이 의도한 결과를 일관되게 생성하고 프로그램이 안전하게 처리하도록 설계한다. JSON 구조가 맞아도 실제 데이터가 맞는 것은 아니다.
Task 4.1 Explicit Criteria / false positives; 4.2 Few-shot; 4.3 Tool-based extraction / JSON Schema; 4.4 Validation / retry / feedback; 4.5 Message Batches API; 4.6 Independent and multi-pass review. Batch API와 제출 주기 계산은 공식 범위에 맞추어 기존 커리큘럼에 추가했다.
01 Evaluator-Optimizer와 결정론적 제어, 02 Context Passing/Isolation/Dilution, 03 Tool Schema/Business Validation, 04 Iterative Refinement/Independent Review/Secret Management 연계.

## 2. Prompt Engineering

Prompt engineering is the process of designing and refining model inputs to obtain reliable, task-appropriate outputs.
Role(역할), Task(업무), Context(자료), Criteria(판정 기준), Examples(정상/경계 사례), Output Contract(필드/형식), Uncertainty Handling(불확실성 처리) 중 필요한 요소를 선택한다.
가상 우편 문의 분류 시스템:
```text
You are a postal inquiry classification assistant.
Classify each inquiry into one of the supported categories.
Use only information present in the inquiry.
Do not invent tracking numbers or delivery dates.
If the request is ambiguous, mark it as unclear.
```
User prompt: My parcel arrived yesterday, but the box was damaged and several items were missing.
System prompt는 지속 역할/정책, User prompt는 현재 입력. 시스템 지시만으로 보안 정책을 실제 강제할 수 없다.
```python
response = client.messages.create(
    model=MODEL, max_tokens=1024,
    system=SYSTEM_PROMPT,
    messages=[{"role":"user","content":user_input}]
)
```
XML 구조화:
```xml
<instructions>
Classify the postal inquiry.
Return only supported categories.
Do not infer missing facts.
</instructions>
<categories>
delivery_delay
address_change
damaged_parcel
other
unclear
</categories>
<examples>
Inquiry: The package has not arrived.
Category: delivery_delay
</examples>
<customer_inquiry>
My parcel was damaged during delivery.
</customer_inquiry>
```
태그로 지시·참고·예시·데이터 구분. XML 자체가 prompt injection 방지책은 아니며 신뢰하지 않는 자료는 데이터로 취급, 실행 계층에서 권한 통제.

## 3. Explicit Criteria / False Positives

가상 교통카드 리뷰의 모호한 지시: Review the code carefully. Report important problems. Be conservative. Only report high-confidence issues.
개선:
```text
Review the code using the following criteria.
Report:
- Incorrect fare calculations that violate fare rules.
- Missing authorization checks.
- Unhandled exceptions affecting normal transactions.
- Data corruption or loss.
Do not report:
- Variable naming preferences.
- Formatting differences.
- Harmless local coding conventions.
- Speculative defects without supporting evidence.
For every finding, provide file and line number, evidence of
incorrect behavior, expected behavior, severity, and suggested correction.
```
Explicit categorical criteria and evidence requirements rather than vague confidence instructions. 토큰 증가/동일 지시 반복/모델 자체 확신도만으로 근본 원인 해결 불가.
가상 심각도: Critical 광범위 데이터 손실/중대한 보안 침해; High 주요 업무 결과 오류(반복 요금 오류); Medium 제한된 할인 조건 오류; Low 비핵심 안내/유지보수. 공식 보안 등급 아님.
### Confusion Matrix
| | 실제 결함 | 정상 |
|---|---:|---:|
| 탐지 | TP 40 | FP 20 |
| 미탐지 | FN 10 | TN 130 |

Accuracy=(TP+TN)/(TP+FP+FN+TN)=170/200=85%.
Precision=TP/(TP+FP)=40/60=66.7%.
Recall=TP/(TP+FN)=40/50=80%.
FPR=FP/(FP+TN)=20/150=13.3%. 1-Precision과 다름.
실습: 실제 결함 50/정상150 고정, TP40 FP5이면 FN10 TN145, 정확도92.5%, 정밀도88.9%, 재현율80%, FPR3.3%. TP0 FP0이면 정확도75%, 재현율0%, 정밀도 분모0으로 정의 불가. 정확도만 높다고 좋은 탐지 아님.
| 검토 범주 | 보고 | 실제 | 정밀도 |
|---|---:|---:|---:|
| 보안 | 40 | 38 | 95% |
| 계산 | 50 | 45 | 90% |
| 문서 주석 | 100 | 30 | 30% |

오탐이 높은 비필수 범주의 자동 게시만 일시 중단하고 효과적인 검사 유지. 해당 범주의 기준/예시 개선→평가→재활성화. 필수 안전 검사를 생략하지 않는다. 개발자 신뢰와 업무 기능 유지.

## 4. Few-shot Prompting

Zero-shot=예시 없이 지시, One-shot=한 예시, Few-shot=복수 예시. Fine-tuning과 달리 모델 가중치를 학습시키지 않고 요청 문맥의 예시를 활용한다.
가상 수족관 관찰 기록의 feeding/abnormal_behavior/habitat_maintenance/unclear 분류. "The fish remained near the surface ... did not eat"는 feeding과 abnormal_behavior 경계.
```xml
<instructions>
Classify aquarium observations according to their primary operational significance.
If unusual behavior accompanies a feeding issue, prioritize abnormal_behavior.
If evidence is insufficient, use unclear.
</instructions>
<examples>
<example><input>Fish consumed the morning food normally.</input>
<output>{"category":"feeding","reason":"Normal food consumption was observed."}</output></example>
<example><input>Fish refused food and displayed unusual swimming behavior.</input>
<output>{"category":"abnormal_behavior","reason":"Unusual behavior takes priority over feeding."}</output></example>
<example><input>The filtration system was cleaned today.</input>
<output>{"category":"habitat_maintenance","reason":"The observation concerns equipment maintenance."}</output></example>
<example><input>Something seemed different this morning.</input>
<output>{"category":"unclear","reason":"Insufficient observable information."}</output></example>
</examples>
```
Typical, positive, negative, ambiguous, edge, missing-information 사례. 시험 가이드의 집중 예시 2~4개는 절대 상한 아님. Explicit Criteria는 무엇을 판단할지, Few-shot은 어떻게 판단할지 시연.
가상 화물 무게 계산: 빈 화물은 0 반환이 정상 규칙, 근거 없이 합계에 2를 곱하는 것은 결함.
```python
def calculate_weight(items):
    if not items:
        return 0
    return sum(item.weight for item in items)
# 정상: 빈 목록 허용
def calculate_weight_wrong(items):
    return sum(item.weight for item in items) * 2
# 근거 없는 두 배 계산 오류
```
채점 보충 측정 추출: 50 cm→0.5m, approximately half a meter→0.5m+approximate:true, two meters→2m, 길이 확인 불가→null.
### Generalization 집중 보충
Few-shot examples should demonstrate decision boundaries, not merely exact patterns to copy.
가상 식물 관리 시스템: 정상 빈 목록과 조회 실패를 구분.
```python
def list_plants(zone_id):
    plants = repository.find(zone_id)
    if not plants:
        return []
    return plants
# 정상 빈 결과
def list_plants_wrong(zone_id):
    try:
        return repository.find(zone_id)
    except DatabaseError:
        return []
# DB 실패 은폐
def list_seedlings(greenhouse_id):
    result = seedling_store.search(greenhouse_id)
    if result.status == "TIMEOUT":
        return []
    return result.items
# 새 코드에도 동일한 실패 은폐 결함
```
Exact Matching은 예시 B만 발견하고 새로운 C를 놓칠 수 있다. Generalization은 코드 이름/문법이 달라도 업무 규칙 적용. 실습 A 정상, B/C 결함; 실제 모델 성공 보장 아님.
```text
Report cases where a failed retrieval operation is represented as a successful empty result.
Do not report legitimate empty collections.
Example 1: A successful query returns no records. Returning [] is acceptable.
Example 2: A database exception is caught and converted to []. Report this as incorrect error handling.
Reason: The second case hides an execution failure and prevents downstream systems
from distinguishing failure from a successful empty result.
Apply this distinction to unseen implementations. Do not rely on exact string matching.
```
03강 Empty Result vs Execution Error 연계. 재시험 보충: 천문학 약어 AU, SNR은 정상; pc는 기존 예시에 없어도 분야에서 통용; 미정의 약어는 근거 확인. 단순 문자열 목록이 아니라 분야의 허용 규칙을 적용한다.
재시험 R01/R02 모두 정답으로 일반화 개선 확인.

## 5. Structured Output and JSON Schema

가상 농산물 경매 기록 AUC-2026-001 사과 30상자×20,000원, 배 20상자×25,000원, 총 1,100,000원.
```json
{"auction_id":"AUC-2026-001","currency":"KRW","items":[{"name":"Apples","quantity":30,"unit_price":20000},{"name":"Pears","quantity":20,"unit_price":25000}],"stated_total":1100000}
```
자연어 결과는 후속 자동 처리 불편. Prompt-only JSON 지시는 형식 강제 아님; Tool-based extraction은 도구 입력으로 구조화; Native Structured Outputs는 응답 JSON 구조를 제약.
```mermaid
flowchart TD
 A[Unstructured document] --> B[Claude prompt and schema]
 B --> C[Structured JSON]
 C --> D[Application validation]
 D -->|Pass| E[Downstream system]
 D -->|Fail| F[Retry or review]
```
가상 미술품 lot ART-105:
```json
{"type":"object","properties":{"lot_id":{"type":"string"},"category":{"type":"string","enum":["painting","sculpture","photograph","other","unclear"]},"estimated_price":{"type":["integer","null"]},"artist":{"type":["string","null"]}},"required":["lot_id","category","estimated_price","artist"],"additionalProperties":false}
```
type=유형, properties=필드, required=필드 존재, enum=허용값, items=배열 원소, additionalProperties=미정의 필드 허용, null=정보 부재.
| 출력 | Required string | Optional string | Required nullable |
|---|---|---|---|
| artist:"Kim" | O | O | O |
| artist:null | X | X | O |
| 필드 생략 | X | O | X |
| artist:123 | X | X | X |

Required is about field presence. Nullable is about permitted values. 필수이면서 null 허용 가능. 작가 없는 원본에서 억지 문자열을 강제하면 추측 위험. 후속 시스템에 필드 항상 필요하면 required + string/null. 실습은 위 표의 12가지 조합 검증이며 실제 작가 정확성은 확인하지 않는다.
Missing→null, 훼손/판단 근거 부족→unclear와 이유, 식별되지만 지원 범주 밖→other와 detail. 섬유공예 textile_art는 other, 판독 불가는 unclear. 장비 분류 예: pump는 기존 범주, laser cutting machine은 other, unidentified mechanical object는 unclear.
```mermaid
flowchart TD
 A[Input] --> B{Enough evidence?}
 B -->|No| C[unclear]
 B -->|Yes| D{Supported category?}
 D -->|Yes| E[Existing category]
 D -->|No| F[other + detail]
```
Format normalization: December 8, 2026 / 2026.12.08 / 8 December 2026→2026-12-08. 03/04/2026 날짜 순서 근거 없으면 null/unclear; next Tuesday 기준일 없으면 확정 불가. 날짜/단위/통화 정규화 중 추측 금지.

## 6. Tool-based Extraction and Native Structured Outputs

일반 도구 search_inventory(product_id)는 외부 작업; 추출용 tool_use.input을 데이터 인터페이스로 사용 가능, 실제 거래 생성 불필요.
```python
extraction_tool = {
    "name":"extract_auction_record",
    "description":"Extract auction data explicitly supported by the source document.",
    "strict":True,
    "input_schema":{
        "type":"object",
        "properties":{
            "auction_id":{"type":"string"},
            "currency":{"type":"string"},
            "stated_total":{"type":["integer","null"]}
        },
        "required":["auction_id","currency","stated_total"],
        "additionalProperties":False
    }
}
response = client.messages.create(
    model=MODEL,max_tokens=1024,tools=[extraction_tool],
    tool_choice={"type":"tool","name":"extract_auction_record"},
    messages=[{"role":"user","content":document}]
)
for block in response.content:
    if block.type=="tool_use" and block.name=="extract_auction_record":
        extracted_data=block.input
```
단일 추출 예시, Agentic Loop 계속할 경우 대응 tool_result 반환 필요.
여러 문서 종류: extract_shipping_record / extract_warehouse_receipt / extract_inspection_record. 지원 모델 기준 tool_choice any=최소 하나 호출 및 모델 선택; tool=지정 도구 강제; auto=호출 안 할 수 있음; none=금지. any는 정확히 하나를 보장하지 않음. 최신 일부 모델의 강제 tool_choice 지원 차이는 실제 모델 문서 확인. 시험 문제는 지원 전제.
Strict Tool Use는 도구 인자(strict:true), JSON Outputs는 응답 형식(output_config.format). 둘 다 의미 정확성은 별도 검증.
```bash
pip install -U anthropic jsonschema
```
```python
import os,json
from anthropic import Anthropic
from jsonschema import validate
client=Anthropic()
MODEL=os.environ["CLAUDE_MODEL"]
schema={
    "type":"object",
    "properties":{
        "lot_id":{"type":"string"},
        "artist":{"type":["string","null"]},
        "category":{"type":"string","enum":["painting","sculpture","other","unclear"]}
    },
    "required":["lot_id","artist","category"],
    "additionalProperties":False
}
document="""Auction lot: ART-105
Object: Oil painting on canvas
Artist: Not recorded"""
response=client.messages.create(
    model=MODEL,max_tokens=1024,
    system="Extract facts supported by the source. Return null for missing artist information. Never fabricate missing values.",
    messages=[{"role":"user","content":document}],
    output_config={"format":{"type":"json_schema","schema":schema}}
)
if response.stop_reason!="end_turn":
    raise RuntimeError(f"Incomplete extraction: {response.stop_reason}")
text=next(block.text for block in response.content if block.type=="text")
data=json.loads(text)
validate(instance=data,schema=schema)
print(data)
```
예상 ART-105, artist:null, category:painting. SDK/모델 호환 필요, 실행 미검증.
```python
from typing import Literal
from pydantic import BaseModel
class Artwork(BaseModel):
    lot_id: str
    artist: str | None
    category: Literal["painting","sculpture","other","unclear"]
response=client.messages.parse(
    model=MODEL,max_tokens=1024,
    messages=[{"role":"user","content":"Extract artwork information. Use null for missing values.\n"+document}],
    output_format=Artwork
)
artwork=response.parsed_output
```
parsed_output 및 종료 상태 확인. JSON Schema 전체 표준 지원과 API 문법 제약은 다름. minimum/maximum, minLength/maxLength 등 별도 검증 또는 SDK 변환 가능, 복잡 스키마 컴파일 제한, max_tokens 출력 잘림, refusal 스키마 불일치 가능, 강의 당시 문서의 문자열 enum 대소문자 예외 확인. Schema-constrained output does not guarantee semantic correctness.

## 7. Output Validation

| 계층 | 질문 |
|---|---|
| Syntax | JSON 파싱 가능? |
| Schema | 필수/타입/허용값? |
| Semantic | 값 사이 관계와 계산? |
| Source-grounded | 원본에 해당 값 근거? |
| Business & Policy | 실제 업무 및 보안 조건? |

Syntax error: 마지막 쉼표가 붙은 JSON. Schema error: lot_id 숫자 105, 필수 artist 누락. Semantic error: 사과 30×20000=600000, 배20×25000=500000, stated_total=1200000. 타입은 정상이지만 실제 합계1100000, 차이100000. 프로그램 검증.
실습: 수량/단가/합계 정수 및 비음수 조건, 계산값과 문서 합계 비교. 초기 schema PASS, semantic FAIL. 합계를 1100000으로 바꾸면 실습 PASS이지만 실제 원본 기록을 덮어쓰면 안 된다.
```json
{"stated_total":1200000,"calculated_total":1100000,"conflict_detected":true,"difference":100000,"review_required":true}
```
원본 자체 오류 가능. 원본의 stated_total과 프로그램 계산값을 구분. 수량30과 단가20000을 뒤바꾸면 합계는 같으므로 원본 근거 검증도 필요.
```json
{"quantity":{"value":30,"source_page":2,"source_text":"Quantity: 30"},"unit_price":{"value":20000,"source_page":2,"source_text":"Unit price: 20,000 KRW"}}
```
모델이 생성한 출처도 실제 문서 대조 필요. Q08 보충: quantity10×unit_price5000=50000, stated_total60000, syntax/schema PASS 의미 FAIL.

## 8. Retry with Feedback and Feedback Loop

동일 요청만 반복하면 같은 오류 발생 가능. Retry with error feedback provides specific validation failures for subsequent correction.
가상 건설 납품 DELIVERY-008 wood panels25, steel brackets50, date2026-12-08. 최초 추출 wood50 steel25 date12/08/2026.
```json
{"error_type":"semantic_validation","errors":[{"field":"wood_panels","message":"The source states 25, but the output contains 50."},{"field":"steel_brackets","message":"The source states 50, but the output contains 25."},{"field":"delivery_date","message":"The required format is YYYY-MM-DD."}]}
```
후속 입력 원본+실패 결과+구체 오류. Correct the previous extraction using the original document and supplied validation errors. Preserve fields already supported by the source. Do not invent missing information. Return complete corrected result. 수정 후 전체 재검증.
| 오류 | 처리 |
|---|---|
| malformed JSON | 구조화 출력 및 재시도 |
| format mismatch / wrong field | 구체 오류 피드백 |
| calculation | 코드 재계산 |
| missing source | null/자료 요청 |
| source conflict | 불일치 표시/사람 검토 |
| context overflow | 분할/입력 개선 |
| transient API error | 제한 재시도/backoff |
| permission error | 적법한 권한 확인 |

원본에 작성자 존재하지만 null→추출 실패 가능, 원본 어디에도 없음→null 유지, 미제공 첨부 참조→인가된 추가 자료 확보, 훼손→unclear/검토. Retries cannot recover facts absent from the available source material.
```mermaid
flowchart TD
 A[Source] --> B[Extract]
 B --> C{Validate}
 C -->|Pass| D[Accept]
 C -->|Recoverable| E{Retry budget?}
 E -->|Yes| F[Source + previous output + errors]
 F --> B
 E -->|No| G[Review]
 C -->|Missing or conflicting source| G
 C -->|Permission failure| H[Verify authorized access]
```
```python
MAX_CORRECTIONS=2
def run_extraction(document):
    feedback=None
    for attempt in range(MAX_CORRECTIONS+1):
        result=extract_structured_data(document=document,previous_failure=feedback)
        errors=validate_extraction(source=document,extracted_data=result)
        if not errors:
            return {"status":"VALIDATED","data":result,"attempts":attempt+1}
        if any(e["type"] in ("source_conflict","missing_required_source") for e in errors):
            return {"status":"REVIEW_REQUIRED","data":result,"errors":errors}
        feedback={"failed_extraction":result,"validation_errors":errors}
    return {"status":"REVIEW_REQUIRED","data":result,"errors":errors,"reason":"Correction budget exhausted"}
```
의사코드, 구현 함수 별도 필요. 최대 수정 2회=최초 포함 최대3회, 통과하면 조기 종료. 보호 한도는 정확히 N회 실행과 다르다.
Feedback loop는 개별 요청 수정과 달리 운영 사례를 축적하여 전체 시스템 개선.
가상 물류 리뷰 FIND-001 src/routing.py line42 severity medium potential empty route; detected_pattern empty_collection_handling; 개발자 dismissed 이유 Empty routes are valid by business rules.
| 패턴 | 보고 | 기각 | 기각률 |
|---|---:|---:|---:|
| missing_null_check |50|5|10%|
| empty_collection_handling |40|30|75%|
| incorrect_boundary |30|3|10%|
| local_naming_pattern |20|18|90%|

기각은 곧 정답 데이터가 아니며 실제 근거 검증. 운영 발견→개발자 검토→패턴/피드백 기록→실패 원인 분석→criteria/examples 수정→대표 평가→개선 검증 후 배포.
| 버전 | 변경 | Precision | Recall |
|---|---|---:|---:|
| v1 | 기본 지침 |65%|85%|
| v2 | 명시 오류 범주 |82%|83%|
| v3 | 경계 예시 |92%|86%|
가상 수치. 프롬프트 버전 관리 및 precision/recall 함께 검토.

## 9. Message Batches API

Synchronous Messages API는 즉각 응답, 다음 단계 의존 업무. Asynchronous Message Batches API는 지연 허용 대량 독립 요청. 강의 당시 공식 문서의 토큰 비용 50% 절감 및 최대 24시간 처리 창, 성공 완료 SLA 아님. 야간 분류/주간 감사/과거 문서 추출은 batch, 실시간 조회/병합 전 차단형 검증/동적 승인 및 도구 루프는 일반 API.
가상 요금 $3/MTok 입력, $15/MTok 출력, 문서10000, 각 입력3000 출력500: 표준 $165, 배치 $82.50, 절감 $82.50. 캐싱/도구/재처리/인프라 제외, 실제 모델 요금 아님.
### Submission Interval and SLA
문서 접수부터 30h 목표, 처리 창24h, 후처리2h. 4시간 제출 주기면 4+24+2=30h. 후처리 제외 시 28h. 최대 주기=30-24-2=4h. 실제 만료/장애/재처리를 위해 마감 감시 및 대체 경로 필요.
| 제출 주기 | 처리 | 후처리 | 전체 최대 계획 |
|---:|---:|---:|---:|
|4|24|2|30|
|6|24|2|32|
|24|24|2|50|
|30|24|2|56|

### 반복 오답 보충
Submission Interval과 Processing Window 구분. 09:00 제출 직후 09:01 접수면 다음 13:00 제출까지 3h59m 대기. 전체 시간은 접수부터 계산한다.
D_max=I+P+O; I_max=D-P-O. 실제 대기 W는 0~I에 근사하며 전체 실제 시간 W+P+O. D=deadline, I=interval, P=processing, O=overhead.
재시험 R03 36h 목표-24h처리-3h후처리=9h 최대 주기 정답.
재시험 R04 8h마다 제출, 24h 처리, 2h 검증, 제출 직후 도착: 8+24+2=34h 정답 C, 제출 A26h는 8h 대기 누락.
| 시점 | 진행 |
|---|---|
|1일차 00:00 직후|접수|
|1일차 08:00|다음 배치 제출|
|2일차 08:00|처리 완료 가정|
|2일차 10:00|검증 완료|
대기 시뮬레이션: 제출 주기8h, 처리24h, 후처리2h. 제출 직후(0%) 대기8h→34h; 중간(50%) 대기4h→30h; 다음 제출 직전(100%) 대기0h→26h. 시험의 worst-case는 34h. 직후/직전은 근사. 계획 시간 예산이며 실제 API 성공 보장 아님. 최대 제출 주기 계산 개선, 전체 소요 시간 반복 오답.

### custom_id / Batch Result Correlation / Selective Resubmission
제출 DOC-001/002/003/004, 반환 003 succeeded,001 succeeded,004 expired,002 errored. 순서로 연결 금지, custom_id 사용. 성공 9700/10000이면 성공 보존, 실패300만 원인 수정 후 재처리. context limit→분할; invalid params→수정; transient→bounded retry; expired→마감 고려 재제출 또는 일반 API; permission→권한 확인; semantic→구체 피드백.
```python
from anthropic import Anthropic
client=Anthropic()
requests=[]
for doc in documents:
    requests.append({"custom_id":doc["id"],"params":{
        "model":MODEL,"max_tokens":1024,"system":SYSTEM_PROMPT,
        "messages":[{"role":"user","content":doc["text"]}]
    }})
batch=client.messages.batches.create(requests=requests)
print(batch.id)
status=client.messages.batches.retrieve(batch.id)
print(status.processing_status)
# 종료 이후 결과 수집
successful_ids=[]
failed_ids=[]
for item in client.messages.batches.results(batch.id):
    if item.result.type=="succeeded":
        save_result(document_id=item.custom_id,response=item.result.message)
        successful_ids.append(item.custom_id)
    else:
        failed_ids.append(item.custom_id)
```
save_result 내부 검증/중복 방지, 실제 API 실행 성공과 업무 성공 구분. batch 개별 요청 독립; 클라이언트 도구 결과 의존 다중 턴은 앱 관리, 단계 배치 가능하나 별도 워크플로.
보충 코드: REC-001/002/003 제출, 반환 REC-003 Result C, REC-001 A, REC-002 B.
```python
# Wrong: positional mapping
for request,result in zip(requests,results):
    save_result(request["custom_id"],result["value"])
# Correct
request_by_id={r["custom_id"]:r for r in requests}
for result in results:
    document_id=result["custom_id"]
    if document_id not in request_by_id:
        raise ValueError("Unknown request ID")
    save_result(document_id,result["value"])
```
누락/중복 ID, 실패 상태 및 결과 검증도 필요. DOC-001~004 반환 순서를 바꾸어도 ID 매핑 4/4, 위치 기준은 오매핑 가능. custom_id는 배치 요청 연결; tool_use_id는 도구 호출 대응; JSON-RPC id는 프로토콜 요청; Task ID는 위임 작업; Idempotency Key는 중복 실행 방지. 역할을 혼동하지 말 것.
재시험 R05/R06 모두 정답. 복구 실습 5000건, 실패150건이면 성공4850, 전체 재제출5000 중 불필요4850, 선택 재제출150 중 불필요0. 동일 문서 비용 가정. 결과 순서 무관하게 식별 후 실패 원인 교정. 02 local recovery/03 structured errors/04 dedup 연계.

## 10. Multi-instance and Multi-pass Review

Self-review는 최초 구현의 잘못된 가정을 유지할 수 있음(원의 반지름/지름 혼동). Fresh independent reviewer에는 실제 구현+원래 요구사항+명시적 검토 기준을 제공, 기존 추론 전체는 전달하지 않음. 동일 모델의 새 인스턴스 가능, 다른 공급자/고가 모델 필수 아님. 독립 검토도 완전 정확성 보장 아님.
```mermaid
flowchart TD
 A[Generator] --> C[Fresh independent reviewer]
 B[Source requirements and criteria] --> C
 C --> D[Evidence-backed findings]
 D --> E[Correction or human review]
```
가상 기상 관측 프로그램 sensor_reader.py, unit_converter.py, quality_filter.py, weather_report.py. 센서 섭씨→변환 화씨→리포트가 섭씨 가정하면 각 파일 정상이어도 통합 오류.
Pass1 local: 센서 읽기/오류, 변환 단위, 필터 조건, 보고서 형식. Pass2 integration: unit/type/error/state consistency, contradictory findings. Pass3 verification: 실제 코드/테스트/근거 확인.
```mermaid
flowchart TD
 A[Sensor local review] --> E[Integration pass]
 B[Converter local review] --> E
 C[Filter local review] --> E
 D[Report local review] --> E
 E --> F[Verification pass]
 F --> G[Consolidated evidence-backed findings]
```
Multi-pass=목적별 여러 단계, Multi-instance=독립 실행 세션. 01 cross-document integration, 02 task decomposition/context isolation, 04 독립 CI 검토 연계.
### Confidence Calibration
가상 WX-014 temperature mismatch severity high confidence0.65, evidence unit_converter returns Fahrenheit / report expects Celsius, verification_required true. 자체 confidence는 실제 65% 정확도 보장 아님.
| confidence band | 가상 실제 정확도 |
|---|---:|
|90~100|92%|
|70~89|75%|
|50~69|48%|
|50 미만|25%|
검증 통과/낮은 위험→자동 처리 후보; 근거 부족→추가 모델 검토; 높은 위험/충돌→사람; 필수 정책 위반→차단. 초기 오탐 개선은 explicit criteria, 검토 라우팅은 실측 보정 confidence+위험. 확신도가 인가/승인을 대체하지 못함.

## 11. Evaluation

가상 문화유산 추출 성공 기준 schema compliance99.9%+, field extraction accuracy95%+, 누락 추측 최소화, 정확한 evidence, 지연/비용 예산. 가상 목표.
대표 평가 데이터 normal/missing/ambiguous/conflicting/long/unusual format/adversarial input. Development set 개선 반복, held-out set 일반화 최종 평가(개선 과정 분리). Few-shot 예시만 평가하지 말 것.
Code-based: 숫자/타입/JSON/분류; Human: 주관적·복잡 의미, 비용; LLM-as-a-Judge: 대량 의미 평가, 평가자 편향; Hybrid: 결합/복잡도. 날짜와 계산은 코드 우선.
## 12. Secret Management and Prompt Security

가상 해양 관측 서비스. 시스템 프롬프트에 실제 토큰 불필요하게 노출하지 말 것.
```python
import os,requests
def get_observation(station_id):
    token=os.environ["OBSERVATION_TOKEN"]
    response=requests.get("https://example.com/observations",
        params={"station_id":station_id},
        headers={"Authorization":f"Bearer {token}"},
        timeout=10)
    response.raise_for_status()
    return response.json()
```
```json
{"name":"get_observation","description":"Retrieve data for an observation station.","input_schema":{"type":"object","properties":{"station_id":{"type":"string"}},"required":["station_id"]}}
```
모델은 station_id만, 실행 환경은 토큰, backend 권한 확인 및 허용 반환 필드. 공통 서버 설정+개별 인증+실제 비밀 Git 외부+불필요한 모델 문맥 외부+실행 계층 인증. api_key 필드를 schema에서 빼도 다른 문자열 필드 누출 가능. 입력 최소화, 접근 통제, 로그 필터링, 실제 출력 검사 필요. 03~04강 반복 오답이 05 Q15에서 개선.
Share configuration, not credentials.

## 13. Integrated Scenario

가상 문화유산 디지털화: 식별자/명칭 문자열, 제작 시기 null 허용, 재질 enum+other, 원본 페이지/근거, conflict_detected, review_required. 대화형 조회는 Messages, 대량 문서 batch, 예시/스키마/검증/제한 재시도/추가 검토/검증된 데이터만 저장.
```mermaid
flowchart TD
 A[Documents] --> B{Latency requirement}
 B -->|Interactive| C[Messages]
 B -->|Bulk| D[Batches]
 C --> E[Structured extraction]
 D --> E
 E --> F[Schema validation]
 F --> G[Semantic and source validation]
 G --> H{Status}
 H -->|Valid| I[Verified records]
 H -->|Recoverable| J[Bounded retry with feedback]
 J --> E
 H -->|Missing or conflicting| K[Independent or human review]
 K -->|Verified| I
 I --> L[Authorized storage]
 G --> M[Evaluation and feedback logs]
 M --> N[Prompt refinement]
 N --> E
```
Prompt=기준/예시, schema=구조, model=의미 추출, validator=실제 검사, controller=한도/분기, reviewer=복잡 충돌, secret store=비밀 보호, evaluation=개선, storage=인가+검증.

## 14. Common Confusions and Trade-offs

| 개념 | 차이 |
|---|---|
| System/User prompt | 지속 지침/현재 요청 |
| Explicit criteria/Few-shot | 조건/적용 사례 |
| Few-shot/Fine-tuning | 요청 문맥/가중치 학습 |
| Precision/Recall/FPR | 보고 중 정탐/실제 결함 중 탐지/정상 중 오탐 |
| Prompt JSON/Structured Output | 자연어 지시/구조 제약 |
| Strict Tool Use/JSON Outputs | 도구 인자/응답 구조 |
| Required/Optional/Nullable | 존재 필수/생략 가능/null 허용 |
| Missing/Other/Unclear | 부재/범주 외/근거 부족 |
| Syntax/Schema/Semantic/Source | 문법/구조/값 관계/원본 근거 |
| Stated/Calculated Total | 원본 기록/계산값 |
| Simple retry/Retry with feedback | 동일 반복/구체 수정 |
| Retry loop/Feedback loop | 개별 복구/시스템 개선 |
| Sync/Batch | 즉각 응답/지연 허용 대량 |
| Submission interval/Processing window | 제출 대기/처리 |
| custom_id/tool_use_id | 배치/도구 호출 대응 |
| Self/Independent review | 기존/새 문맥 |
| Local/Integration | 내부/연결 검토 |
| Confidence/Calibrated confidence | 자체 주장/실측 보정 |
| Configuration/Credentials | 공통 설정/실제 비밀 |

Anti-pattern: 모호한 지시 모델만 교체, 경계 예시 없음, 없는 값 강제, JSON=정확성 가정, 기록값 덮어쓰기, 정보 부재 무한 재시도, 성공 배치까지 재제출, 실시간 batch, local만 검토, confidence로 필수 검증 생략, 토큰 Git/프롬프트 저장.

## 15. Practice, Grading and Supplementary Evaluation

[문제·모든 선택지의 한영 병기 및 해설](../questions/05-prompt-structured-output-practice.md). 최초 12/15(80%), 단일9/10, 복수3/5. Q04 AB→BD, Q11 C→A, Q12 AD→BD. 오답 집중 재시험 5/6(83.3%), 단일3/4, 복수2/2, R04 A→C. 합산17/21(81.0%). 최종 확인 2문항 미응시, 정답 미공개.
최초 시험 영역: Explicit Criteria 2/2, Few-shot1/2, Structured Output3/3, Validation/Retry3/3, Batch0/2, Independent/Multi-pass2/2, Secret1/1. 재시험 일반화2/2, 시간 계산1/2, 결과 연결/복구2/2. 두 영역 직접 개선, 시간 계산 부분 개선.
01~05 누적 92/121=76.0%, 한영77/90=85.6%, 영어 전용15/31=48.4%. 02~05 최초 단일39/43=90.7%, 복수12/17=70.6%; 05 최초 복수 선택지 자체8/10이나 완전 일치3/5. 시험 범위/난이도/시점 달라 실제 합격률이나 영어 독해 개선으로 환산 불가.
Secret Management Q15 직접 개선(공통 설정, 개인별 인증, Git/프롬프트 비밀 보호 모두 충족). Context Passing, Task Tool, Deterministic Control 및 통합 검토 개선 유지. 06강 직접 재검증: Conversation History, Stopping Conditions, Multiple Tool Calls. 영어 전용 시험 별도 평가. Batch End-to-end Time 지속 복습. 마지막 확인 2문항 종료 요청에 따라 미응시.

## 16. Key Takeaways

Define explicit criteria instead of vague confidence instructions. Use targeted few-shot examples to demonstrate decision boundaries and edge cases. Use schema-constrained generation for machine-readable output. Required is field presence; nullable is permitted value. Validate semantic correctness independently. Preserve source facts and flag conflicts. Retry with specific errors and bounded budget. Never invent missing evidence. Choose API by latency requirements. Batch worst-case time includes waiting, processing and downstream work. Correlate using IDs, not position. Preserve successful results. Combine local and integration checks. Keep actual credentials outside shared configuration and unnecessary model context.

## 17. Important Keywords

| English | 한국어 | 시험 포인트 |
|---|---|---|
| Prompt Engineering / System Prompt / User Prompt | 프롬프트 설계 / 시스템 / 사용자 | 역할·업무·문맥 |
| Explicit Criteria / Categorical Criteria / Severity Criteria | 명시 / 범주 / 심각도 기준 | 판정 기준 |
| Supporting Evidence / Developer Trust | 근거 / 개발자 신뢰 | 오탐 감소 |
| False Positive / False Negative | 오탐 / 미탐 | 정상 오류 판정 / 실제 오류 누락 |
| Accuracy / Precision / Recall / FPR | 정확도 / 정밀도 / 재현율 / 오탐률 | 분모 구분 |
| Zero-shot / Few-shot / Fine-tuning | 무예시 / 소수 예시 / 미세조정 | 문맥 vs 학습 |
| Positive / Negative / Contrasting Examples | 긍정 / 부정 / 대조 예시 | 정상과 결함 |
| Generalization / Exact String Matching / Decision Boundary | 일반화 / 정확 문자열 / 판단 경계 | 새로운 입력 적용 |
| Edge Case / XML Tags | 경계 사례 / XML 태그 | 예외 처리 및 구조화 |
| Structured Output / Unstructured Data / Structured Extraction | 구조화 출력 / 비정형 데이터 / 구조화 추출 | 기계 처리 |
| JSON Schema / Schema Compliance / Strict Tool Use | 스키마 / 준수 / 엄격 도구 | 구조 제약 |
| Grammar-constrained Sampling / output_config.format | 문법 제약 생성 / 출력 설정 | 네이티브 출력 |
| Required / Optional / Nullable Field | 필수 / 선택 / null 허용 | 존재 vs 타입 |
| Enum / Other / Unclear | 열거 / 기타 / 불명확 | 허용값 및 모호성 |
| Format Normalization | 형식 정규화 | 날짜·단위 |
| Syntax / Schema / Semantic Validation | 문법 / 스키마 / 의미 검증 | 구조와 내용 구분 |
| Source Grounding / Conflict Detection / Hallucination | 원본 근거 / 충돌 / 환각 | 근거 검증 |
| Stated Total / Calculated Total | 기록 합계 / 계산 합계 | 원본 보존 |
| Retry with Feedback / Failed Extraction / Specific Validation Error | 피드백 재시도 / 실패 추출 / 구체 오류 | 수정 |
| Missing Source Information | 원본 정보 부재 | 근거 확보, 추측 금지 |
| Bounded Retry / Correction Budget | 제한 재시도 / 수정 한도 | 조기 종료 |
| Feedback Loop / detected_pattern / Dismissal Reason | 피드백 루프 / 탐지 패턴 / 기각 사유 | 운영 개선 |
| Prompt Versioning / Success Criteria | 버전 관리 / 성공 기준 | 평가 가능 |
| Evaluation Dataset / Held-out Test Set / LLM-as-a-Judge | 평가 데이터 / 분리 테스트 / LLM 평가 | 일반화 |
| Confidence Calibration | 신뢰도 보정 | 실측 정확도 |
| Synchronous / Asynchronous / Message Batches API | 동기 / 비동기 / 배치 API | 지연 요구 |
| Blocking Workflow / Non-blocking Workload / Latency-tolerant | 차단 / 비차단 / 지연 허용 | API 선택 |
| Submission Interval / Processing Window | 제출 주기 / 처리 창 | 대기와 처리 분리 |
| Downstream Processing / Worst-case End-to-end Time / SLA | 후속 처리 / 최대 전체 시간 / 서비스 수준 | I+P+O |
| Maximum Allowable Interval | 최대 허용 제출 주기 | D-P-O |
| custom_id / Result Correlation | 배치 식별자 / 결과 연결 | 위치 아닌 ID |
| Expired Request / Selective Resubmission / Preserve Successful Results | 만료 / 선별 재제출 / 성공 보존 | 실패 복구 |
| First-pass Success Rate | 최초 성공률 | 대량 처리 평가 |
| Multi-instance Review / Multi-pass Review | 독립 인스턴스 / 다단계 검토 | 문맥과 단계 |
| Local Analysis / Integration Pass / Attention Dilution | 개별 / 통합 / 주의 분산 | 누락 방지 |
| Contradictory Findings / Verification Pass | 모순 발견 / 확인 검토 | 근거 확인 |
| Legitimate Empty Result / Execution Error | 정상 빈 결과 / 실행 실패 | 의미 구분 |
| Credential Reference / Individual Credentials / Secret Management | 인증 참조 / 개별 인증 / 비밀 관리 | 설정과 비밀 분리 |

다음 06강 Context & Reliability. 종료일 12/11, 시험 12/18 D-7. 기존 일정은 별도 요청 전 유지.
