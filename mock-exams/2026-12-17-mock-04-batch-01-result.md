# 4차 실전 모의고사 · 1세트 결과 — 2026-12-17 KST

- 출제: [4차 고정 세트](2026-12-17-mock-04-set.json), batch_number=1; 원본 문제은행 `answer` 기준 20/20 제출, 순서 검증 완료.
- **15/20 (75.0%), 오답 5문항: 74, 96, 134, 65, 154.** 역대 정규 10개 세트 중 최고(기존 최고 14/20). 80% 학습 목표까지 1문항 부족. 4차 15/20 응시 중, 남은 40문항에서 33/40 이상 정답이면 48/60 달성.
- 기존 1~3차 108/180 (60.0%) 유지; 4차 1세트 포함 정규 실제 응시 합산 123/200 (61.5%). 재시험 별도.
- 사용자 답안: 1.A 2.A 3.B 4.B 5.C 6.C 7.A 8.A 9.D 10.C 11.B 12.A 13.A 14.A 15.C 16.B 17.C 18.D 19.B 20.A
- 원본 순서: 121, 4, 148, 74, 96, 52, 61, 141, 50, 63, 134, 103, 65, 71, 29, 43, 139, 114, 54, 154

## 1. 전체 정오표

| Q | 원본 | 제출 | 정답 | 정오 |
|---|---:|---|---|---|
| 01 | 121 | A | A | O |
| 02 | 4 | A | A | O |
| 03 | 148 | B | B | O |
| 04 | 74 | B | C | X |
| 05 | 96 | C | A | X |
| 06 | 52 | C | C | O |
| 07 | 61 | A | A | O |
| 08 | 141 | A | A | O |
| 09 | 50 | D | D | O |
| 10 | 63 | C | C | O |
| 11 | 134 | B | C | X |
| 12 | 103 | A | A | O |
| 13 | 65 | A | D | X |
| 14 | 71 | A | A | O |
| 15 | 29 | C | C | O |
| 16 | 43 | B | B | O |
| 17 | 139 | C | C | O |
| 18 | 114 | D | D | O |
| 19 | 54 | B | B | O |
| 20 | 154 | A | B | X |

## 2. 오답 상세 해설

### Q04 · Original No. 074

내 답: **B** / 정답: **C** — 출처 우선순위 (Source Precedence)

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

**한국어 상세 해설** (원본 ko.explanation 기반; 실무 보완은 별도로 설명)

- 핵심: 한 문서의 동일 속성이 여러 위치에서 서로 다른 값으로 나타나고, 상세 사양 표가 과거 90% 정확했다. 단일 값 스키마를 유지하면서 반복 충돌에 일관된 업무 규칙이 필요하다.
- 정답: C: 정확성이 더 높게 입증된 상세 표를 우선한다는 명시적 추출 지침을 적용한다. 예시에서는 4200 mAh를 선택한다. 이는 90%가 무조건 정확하다는 뜻이 아니며 대표 충돌 사례를 평가해 예외를 보완한다.
- 제출 오답: B(제출): 모든 충돌 문서를 거부하면 약 15%가 처리 중단된다. 이미 신뢰할 만한 우선순위를 확인했는데도 이를 활용하지 않아 과도하다.
- 나머지 선택지: A: 다중 값·출처 기록은 우선순위를 결정할 근거가 없거나 이력을 모두 보존해야 할 때 유용하지만 여기서는 단일값 계약을 바꾼다. D: 모든 충돌을 수동 검토하는 것은 안정성이 입증된 우선순위로 처리 가능한 사례까지 늘린다.
- 혼동 방지: 동일 속성의 입증된 우선순위와, 출처 간 우열을 판단할 수 없거나 여러 버전의 사실을 보존해야 하는 문제를 구분한다.

**주목해야 할 영어 표현**

- a single `battery_capacity` field → 단일 용량 필드
- accurate 90% of the time → 90%의 경우 정확
- take precedence → 우선권을 갖다

**한 줄 정답 판단 공식:** conflicting values + 신뢰성이 입증된 출처 + 단일값 유지 → 명시적 출처 우선순위

### Q05 · Original No. 096

내 답: **C** / 정답: **A** — 요구사항 탐색 (Requirements Discovery)

**English Original Question**

You are using Claude Code to accelerate software development. Your team uses it for code generation, refactoring, debugging, and documentation. You need to integrate it into your development workflow with custom slash commands, CLAUDE.md configurations, and understand when to use plan mode vs direct execution.

You're implementing a caching layer for API responses to speed up the `/products` endpoint. You have a rough idea—Redis with a 5-minute TTL—but you're new to production caching and aren't sure what other considerations a robust implementation requires.

What's the most effective way to start your iterative workflow?

**English Options**

A. Ask Claude to interview you about the caching requirements before implementing, surfacing considerations like invalidation strategies, cache layers, consistency guarantees, and failure modes.

B. Use plan mode to analyze the current `/products` endpoint implementation, then provide your caching requirements once Claude explains how the existing code is structured.

C. Start with a minimal request: “Add Redis caching to /products with 5-minute TTL.” Add features and fix issues through follow-up prompts as problems surface during testing.

D. Write a specification with your known requirements and “TBD” markers for uncertain areas, having Claude propose solutions for each TBD as it implements.

**한국어 상세 해설** (원본 ko.explanation 기반; 실무 보완은 별도로 설명)

- 핵심: Redis와 5분 TTL이라는 대략적인 아이디어만 있으며 운영 캐싱의 요구사항과 위험을 아직 모른다. 코드에 착수하기 전에 필요한 결정을 밝혀야 한다.
- 정답: A: Claude가 먼저 인터뷰하여 캐시 무효화, 계층, 일관성, 장애 시 동작 등 미정 요구사항을 도출한다. 명확하고 테스트 가능한 요구가 정해지면 plan mode로 통합 지점을 탐색하고 구현한다.
- 제출 오답: C(제출): 최소 구현을 하고 테스트에서 문제가 생길 때마다 수정하는 방식은 요구사항이 명확한 작은 변경에는 유용하다. 이 문제에서는 캐시의 신선도·무효화·장애 동작을 모르므로 테스트에서 드러나지 않는 운영 문제 및 재작업 위험이 있다.
- 나머지 선택지: B: 코드 탐색은 도움이 되지만 가장 먼저 해결해야 할 비즈니스 요구 불확실성을 해소하지 않는다. D: TBD 상태로 구현 중 결정을 위임하면 중요한 요구를 사용자 확인 전에 모델이 추정할 수 있다.
- 혼동 방지: Requirements interview는 무엇을 만들지 정의하고, plan mode는 정의된 목표를 어떻게 구현하는지 탐색한다. Iterative refinement는 이미 정의된 목표를 점진적으로 구현·테스트한다.

**주목해야 할 영어 표현**

- a rough idea → 대략적인 아이디어
- aren't sure what other considerations → 추가 고려사항을 확신하지 못함
- before implementing → 구현하기 전에

**한 줄 정답 판단 공식:** rough idea + 미정 운영 요구사항 → 요구사항 인터뷰 → 계획 → 구현·검증

### Q11 · Original No. 134

내 답: **B** / 정답: **C** — 구조화 출력 (Structured Output / Tool Input Schema)

**English Original Question**

You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JavaScript Object Notation (JSON) schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.

Your system must extract event details from calendar invitations and output JSON that strictly conforms to a schema with fields for title, date, time, location, and attendees. Downstream systems reject any malformed or non-conformant JSON.

What approach provides the most reliable schema compliance?

**English Options**

A. Pre-fill Claude's response with an opening brace to force JSON output, then complete and parse the response.

B. Append instructions like “Output only valid JSON matching the schema exactly” and implement retry logic to re-prompt when JSON parsing fails.

C. Define a tool with your target schema as input parameters and have Claude call it with the extracted data.

D. Include detailed JSON formatting instructions and the target schema in your prompt, then parse Claude's text response as JSON.

**한국어 상세 해설** (원본 ko.explanation 기반; 실무 보완은 별도로 설명)

- 핵심: 다운스트림이 문법 또는 스키마를 위반한 JSON을 거부한다. 자유 형식 텍스트 출력보다 스키마 기반 인터페이스가 요구된다.
- 정답: C: 목표 JSON Schema를 툴의 input_schema로 정의하고 추출 데이터를 tool_use의 구조화된 입력으로 받는다. 엄격한 스키마 준수가 요구되는 실제 구현에서는 strict tool use가 지원되는 경우 활성화하고 앱에서 검증한다.
- 제출 오답: B(제출): 텍스트에 JSON을 요청하고 파싱 실패 시 재시도하는 방식은 유효한 JSON이더라도 필드 누락·타입 불일치가 가능하며 실패를 사후 처리한다. 구조적으로 제약하는 C가 더 직접적이다.
- 나머지 선택지: A: 여는 중괄호 prefill만으로 완전한 JSON이나 스키마 준수를 보장하지 못한다. D: 프롬프트에 스키마를 포함해도 자유 형식 생성에 대한 강제 제약은 아니다.
- 혼동 방지: JSON syntax validity(파싱 여부), schema compliance(필드·타입·필수값), semantic correctness(실제 사실과 업무 규칙)를 별도로 검사한다.

**주목해야 할 영어 표현**

- strictly conforms to a schema → 스키마를 엄격히 준수
- malformed or non-conformant JSON → 잘못된 형식 또는 스키마 불일치 JSON
- target schema as input parameters → 대상 스키마를 입력 파라미터로

**한 줄 정답 판단 공식:** strictly conforms + 다운스트림 거부 → JSON Schema 기반 tool input + 검증

### Q13 · Original No. 065

내 답: **A** / 정답: **D** — 원본 충실성 및 총액 검증 (Source Fidelity / Reconciliation)

**English Original Question**

You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JavaScript Object Notation (JSON) schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.

Your extraction pipeline processes invoices and extracts line items, subtotals, tax amounts, and grand totals. During evaluation, you discover that in 18% of extractions, the sum of extracted line item amounts doesn't match the extracted grand total—sometimes due to OCR errors in the source document, sometimes due to extraction mistakes by the model. Downstream accounting systems reject records with mismatched totals.

What's the most effective approach to improve extraction reliability?

**English Options**

A. Add few-shot examples demonstrating invoices where extracted line items sum correctly to the stated total, encouraging the model to produce mathematically consistent extractions.

B. Extract line items and totals independently, then use a separate validation model to reconcile discrepancies by determining which extracted values are most likely correct.

C. Implement post-processing that automatically adjusts line item amounts proportionally when their sum doesn't match the stated total.

D. Add a `calculated_total` field where the model sums extracted line items alongside a `stated_total` field. Flag records for human review when values differ.

**한국어 상세 해설** (원본 ko.explanation 기반; 실무 보완은 별도로 설명)

- 핵심: 18%에서 품목 합계와 명시 총액이 불일치하며, OCR 오류인지 추출 오류인지 확정되지 않는다. 어느 값을 임의로 바꾸지 않고 불일치를 검출해야 한다.
- 정답: D: 문서에 명시된 stated_total과 품목으로부터 도출한 calculated_total을 별도로 보존하고 다르면 검토로 넘긴다. 실제 운영은 모델의 계산에 의존하지 않고 정규화된 decimal 금액을 코드로 합산하며 세금·할인 등 송장 규칙 역시 반영한다.
- 제출 오답: A(제출): 합계가 일치하는 few-shot 예시는 추출 품질을 높일 수 있으나 원본 자체 OCR 오류를 해결하지 못하며 실제 불일치를 확실하게 탐지하거나 원본을 보존하는 검증 장치가 아니다.
- 나머지 선택지: B: 별도 모델의 추정으로 어느 금액이 맞는지 가려도 확정 근거 없이 원본 기록이 변경될 위험이 남는다. C: 품목 금액을 비례 조정하면 회계 수치 자체를 인위적으로 변경한다.
- 혼동 방지: 검증은 불일치를 발견하고 보존하며, 수정은 원본 증거를 통해 실제 오류를 고쳐야 한다. 계산 결과와 문서 기재값을 분리한다.

**주목해야 할 영어 표현**

- doesn't match the extracted grand total → 추출한 총액과 일치하지 않음
- OCR errors in the source document → 원본 문서의 OCR 오류
- Flag records for human review → 사람 검토 대상으로 표시

**한 줄 정답 판단 공식:** 불일치 + 원본/OCR 오류 가능 → stated_total 보존 + calculated_total 비교 + 예외 검토

### Q20 · Original No. 154

내 답: **A** / 정답: **B** — 검증 오류 피드백 기반 수정 (Validation Feedback Loop)

**English Original Question**

You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JavaScript Object Notation (JSON) schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.

Your invoice extraction uses tool use with strict JSON schemas. JSON syntax errors never occur, but 12% of extractions fail semantic validation—for example, line-item amounts do not sum to the extracted total, or vendor IDs do not match valid formats. These failures currently route to manual review.

What is the most effective approach to reduce manual-review volume while maintaining accuracy?

**English Options**

A. Implement post-processing logic that automatically corrects common errors, such as recalculating totals from line items when sums do not match.

B. When validation fails, make a follow-up request containing the document, extraction, and validation errors so the model can correct the result.

C. Retry the extraction up to three times when validation fails, accepting the first result that passes validation.

D. Add stricter schema constraints with detailed field descriptions to prevent the model from initially generating invalid values.

**한국어 상세 해설** (원본 ko.explanation 기반; 실무 보완은 별도로 설명)

- 핵심: 엄격한 JSON 스키마로 문법 오류는 이미 없어졌으나 의미 검증 실패 12%가 수동 검토된다. 정확도를 유지하면서 수동 검토량을 줄이는 것이 목표다.
- 정답: B: 원본 문서, 기존 추출 결과, 구체적 검증 오류를 포함한 후속 요청을 보내 근거 기반으로 해당 값을 수정하게 한다. 결정론적 검증기로 수정 결과를 재검증하고, 수정 횟수 제한 이후에도 실패하면 사람에게 넘긴다.
- 제출 오답: A(제출): 합계를 다시 계산하는 것은 검증에는 좋지만 추출된 품목이 틀렸는지 기재 총액이 틀렸는지 모르는 상태에서 자동 교정하면 잘못된 값을 확정할 위험이 있다. 공급업체 ID 문제도 일괄 계산으로 해결되지 않는다.
- 나머지 선택지: C: 동일 입력 반복은 구체적 실패 원인을 전달하지 않으므로 동일 오류를 반복할 수 있다. D: 필드 형식 제약에는 도움이 되지만 금액 간 산술 일관성이나 원본 근거 정확성 등 의미 검증 전부를 해결하지 못한다.
- 혼동 방지: 형태 검증 통과가 의미 검증 통과를 보장하지 않는다. 검증 실패 알림만 주는 무작위 retry와 오류 내용을 알려주는 targeted correction의 차이.

**주목해야 할 영어 표현**

- JSON syntax errors never occur → JSON 문법 오류는 발생하지 않음
- fail semantic validation → 의미 검증에 실패
- reduce manual-review volume while maintaining accuracy → 정확도를 유지하며 수동 검토량 감소
- document, extraction, and validation errors → 문서·추출 결과·검증 오류

**한 줄 정답 판단 공식:** 구문 정상 + 의미 검증 실패 + 정확도 유지/수동검토 감소 → 구체 오류 피드백 수정 → 재검증 → 제한 초과 시 사람 검토

## 3. 세트별 쪽집게 (오답 5문항만)

| 실제 영어 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 |
|---|---|---|---|---:|
| a single `battery_capacity` field / accurate 90% of the time | 단일 용량 필드 / 90%의 경우 정확 | conflicting values + 신뢰성이 입증된 출처 + 단일값 유지 → 명시적 출처 우선순위 | 모든 충돌을 거부·수동 검토하거나 스키마를 불필요하게 배열로 변경 | 74 |
| a rough idea / aren't sure what other considerations | 대략적인 아이디어 / 추가 고려사항을 확신하지 못함 | rough idea + 미정 운영 요구사항 → 요구사항 인터뷰 → 계획 → 구현·검증 | iterative workflow라는 표현만 보고 바로 최소 기능 구현 | 96 |
| strictly conforms to a schema / malformed or non-conformant JSON | 스키마를 엄격히 준수 / 잘못된 형식 또는 스키마 불일치 JSON | strictly conforms + 다운스트림 거부 → JSON Schema 기반 tool input + 검증 | 텍스트 프롬프트·prefill·재시도만으로 엄격한 스키마 준수를 보장한다고 생각 | 134 |
| doesn't match the extracted grand total / OCR errors in the source document | 추출한 총액과 일치하지 않음 / 원본 문서의 OCR 오류 | 불일치 + 원본/OCR 오류 가능 → stated_total 보존 + calculated_total 비교 + 예외 검토 | 정상 예시만 추가하거나 합계 일치를 위해 원본 값을 임의 수정 | 65 |
| JSON syntax errors never occur / fail semantic validation | JSON 문법 오류는 발생하지 않음 / 의미 검증에 실패 | 구문 정상 + 의미 검증 실패 + 정확도 유지/수동검토 감소 → 구체 오류 피드백 수정 → 재검증 → 제한 초과 시 사람 검토 | 검증 없이 자동 보정하거나 같은 입력만 반복 | 154 |

## 4. 반복 오답 및 개선

- 정규 1차 또는 2·3차에서 오답이었으나 이번 정답: **4, 148, 61, 141, 50, 103, 43, 139, 114, 54 (10개)**. 특히 141/103/114/54는 정규에서 각 2번 오답이었던 항목으로 이번 정답. 3차 마지막 재시험에서 맞았던 141/139는 4차 정규에서도 정답.
- 정규 반복 오답: **74, 96, 134, 65**. 74는 2차 정규 C, 3차 정규 B, 3차 최종 재시험 C였으나 이번 B로 재발. 96은 1차와 이번 모두 C→A. 134는 1차 D, 이번 B로 오답 선택지는 바뀌었으나 정답 C. 65는 1차 B→3차 D 정답→4차 A 오답으로 재발.
- 154는 1~3차 정규 미출제, 순차 오답 기록 존재(이번 정규 첫 오답). 5개 오답 중 4개(74/134/65/154)가 구조화 추출·의미 검증에 해당. 나머지 96은 요구사항 인터뷰.
- 3차 재시험 잔여 76/97 및 2차 재시험 잔여 145는 이번 세트 미출제이며 별도 기록 그대로 유지한다.
- 점수 상승은 관측된 결과로, 서로 다른 난이도 및 반복 문제 노출 때문에 공식 합격률 또는 능력 증가를 확정할 수 없다.

## 5. 다음 단계

4차 2세트 20문항 (미응시). 기존 고정 JSON 순서 유지. 3세트 완료 후 최종 총점, 이전 회차 비교, 전체 오답 쪽집게 작성. 원본 JSON과 1~3차 파일 및 정규·재시험 점수 변경 금지.
