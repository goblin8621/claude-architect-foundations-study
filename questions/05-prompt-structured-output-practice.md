# 05강 예상문제 및 해설 | Prompt Engineering & Structured Output

- 최초 12/15 (80%), 재시험 5/6 (83.3%), 합산 17/21 (81.0%). 마지막 확인 2문항 미응시.
- 실제 기출이 아닌 학습용 창작 예상문제. 복수 선택 완전 일치 기준. 영어 원문 및 전 선택지의 한국어 번역·해설을 재구성하여 기록.
- [상세 강의와 보충 실습](../lessons/05-prompt-structured-output.md)

## 최초 시험 (15문항)

### Q01

An automated code reviewer frequently reports harmless formatting differences and local naming conventions as defects. Its current prompt says, 'Be conservative and report only important issues.' Which modification BEST addresses the underlying problem?

자동 코드 검토 시스템이 무해한 서식 차이와 프로젝트 내부의 이름 지정 관례를 결함으로 자주 보고합니다. 현재 프롬프트에는 '보수적으로 판단하고 중요한 문제만 보고하라'고 작성되어 있습니다. 근본 문제를 가장 잘 해결하는 수정은?

- A. Increase the model's maximum output token limit.
  - 모델 최대 출력 토큰 한도를 늘린다.
- B. Repeat the instruction to be conservative several times.
  - 보수적으로 판단하라는 지시를 반복한다.
- C. Define explicit categories of reportable defects, exclusions, and evidence requirements.
  - 보고 결함의 명확한 범주, 제외 조건 및 근거 요구사항을 정의한다.
- D. Replace all review criteria with a self-reported confidence threshold.
  - 모든 기준을 자체 보고 신뢰도 임계값으로 대체한다.

제출: C / 정답: C / **정답**

- A (오답): 출력 길이는 판단 기준 문제 해결 불가
- B (오답): 모호한 지시 반복
- C (정답): 명시적 범주·제외·근거로 원인 해결
- D (오답): 자체 확신도는 실제 정확성 보장 아님

### Q02

An AI review system produces highly accurate security findings, but its optional documentation-review category has a persistently high false-positive rate. Developers are beginning to ignore findings from all categories. Which TWO actions are MOST appropriate? (Select TWO.)

AI 리뷰의 보안 탐지는 정확하지만 선택적 문서 검토 범주의 오탐률이 지속적으로 높습니다. 개발자가 모든 범주의 결과를 무시하기 시작했습니다. 적절한 두 조치는? (두 개 선택)

- A. Temporarily disable automatic reporting for the unreliable optional category while retaining accurate categories.
  - 정확한 범주는 유지하고 신뢰성 낮은 선택적 범주의 자동 보고를 일시 중단한다.
- B. Disable all review categories, including the accurate security checks.
  - 정확한 보안 검사까지 모든 범주를 비활성화한다.
- C. Refine the unreliable category using explicit criteria and representative examples, then evaluate it before re-enabling reporting.
  - 명시적 기준과 대표 예시로 해당 범주를 개선하고 평가 후 보고를 다시 활성화한다.
- D. Require developers to accept every finding regardless of its supporting evidence.
  - 근거와 무관하게 모든 발견을 수용하도록 요구한다.

제출: AC / 정답: AC / **정답**

- A (정답): 정확한 기능 유지와 오탐 노출 감소
- B (오답): 필수 기능 제거
- C (정답): 개선 검증 후 재활성화
- D (오답): 신뢰 저하 및 오탐 미해결

### Q03

A system extracts measurements from historical engineering records. Despite detailed instructions, Claude inconsistently handles informal measurements such as 'approximately half a meter' and measurements embedded in narrative paragraphs. Which change is MOST likely to improve extraction consistency?

과거 엔지니어링 기록의 측정값 추출 시스템에서 상세 지시에도 '약 0.5미터' 같은 비정형 표현과 문단 속 측정값을 일관되지 않게 처리합니다. 가장 효과적인 개선은?

- A. Require the model to return a value for every measurement even when the source is ambiguous.
  - 모호해도 모든 항목에 값을 강제한다.
- B. Provide targeted few-shot examples demonstrating informal measurements, embedded values, and appropriate uncertainty handling.
  - 비정형 표현, 문단 속 값, 불확실성 처리의 집중 Few-shot 예시를 제공한다.
- C. Remove all extraction instructions and allow the model to determine its own conventions.
  - 모든 지시를 제거하고 자체 규칙을 결정하게 한다.
- D. Increase the number of identical requests without providing additional context.
  - 추가 문맥 없이 동일 요청을 반복한다.

제출: B / 정답: B / **정답**

- A (오답): 추측 위험
- B (정답): 경계 사례 처리 시연
- C (오답): 기준 손실
- D (오답): 새 판단 근거 없음

### Q04

A code reviewer consistently mistakes acceptable domain-specific patterns for defects. Detailed review instructions already exist. Which TWO improvements would BEST help the model generalize the intended judgment to previously unseen code? (Select TWO.)

코드 검토가 허용되는 분야별 패턴을 반복적으로 결함으로 판단합니다. 상세 지침은 이미 존재합니다. 이전에 보지 못한 코드에도 판단을 일반화하기 위한 두 개선은? (두 개 선택)

- A. Require the model to match only the exact source-code strings found in previous examples.
  - 기존 예시의 정확한 코드 문자열과 일치할 때만 판단한다.
- B. Provide examples of acceptable patterns that should not be reported.
  - 보고하지 않아야 하는 허용 패턴의 예시를 제공한다.
- C. Remove domain-specific criteria and rely entirely on general coding preferences.
  - 분야별 기준을 제거하고 일반 코딩 선호도에만 의존한다.
- D. Provide contrasting examples of genuine defects with concise explanations of the relevant distinction.
  - 실제 결함의 대조 예시와 판단 차이에 대한 간결한 설명을 제공한다.

제출: AB / 정답: BD / **오답**

- A (오답): 새 코드 일반화 불가
- B (정답): 정상 패턴 오탐 감소
- C (오답): 특수 업무 규칙 무시
- D (정답): 판단 경계 이해 및 일반화

### Q05

An application receives documents of several unknown types. Each document type has a different strict extraction tool schema. The model must select an appropriate extraction tool rather than return only prose. Assuming the model supports the forced tool-choice options described in the exam guide, which configuration is MOST appropriate?

여러 미지의 문서 유형이 각기 다른 엄격한 추출 도구 스키마를 사용합니다. 자연어만 반환하지 말고 적절한 도구를 선택해야 합니다. 시험 가이드의 강제 선택 옵션을 지원한다는 가정에서 적절한 설정은?

- A. Set tool_choice to none.
  - tool_choice를 none으로 설정한다.
- B. Force the same extraction tool for every document regardless of its type.
  - 유형과 무관하게 같은 도구를 강제한다.
- C. Set tool_choice to auto and assume a tool is always invoked.
  - auto로 설정하고 항상 호출된다고 가정한다.
- D. Set tool_choice to any and validate the selected extraction result.
  - any로 설정하고 선택 결과를 검증한다.

제출: D / 정답: D / **정답**

- A (오답): 호출 금지
- B (오답): 유형별 스키마 무시
- C (오답): 호출 보장 없음
- D (정답): 최소 하나 호출+모델 선택, 별도 검증

### Q06

A document-extraction system must always return an author field for downstream compatibility. However, many source documents do not identify an author. Which schema design BEST represents this requirement without encouraging fabricated values?

후속 호환성을 위해 author 필드는 항상 반환해야 하지만 원본에 작성자가 없는 경우가 많습니다. 추측을 유도하지 않는 스키마는?

- A. Make author a required field that accepts either a string or null, and instruct the model to use null when the information is absent.
  - 문자열 또는 null을 허용하는 필수 author, 정보 없으면 null로 지정한다.
- B. Make author a required non-nullable string and instruct the model to provide its best guess.
  - null 불허 필수 문자열이며 가장 그럴듯한 값을 추측한다.
- C. Make author optional and omit it whenever it is unavailable.
  - 선택 필드로 지정하고 없으면 생략한다.
- D. Replace missing author values with the most common author name in the dataset.
  - 가장 흔한 작성자 이름으로 대체한다.

제출: A / 정답: A / **정답**

- A (정답): 필드 존재와 부재 표현 모두 충족
- B (오답): 근거 없는 추측
- C (오답): 항상 존재 조건 위반
- D (오답): 해당 원본 근거 없음

### Q07

A classification system uses a closed enum of equipment types. It sometimes encounters clearly identifiable equipment outside the supported categories, and sometimes receives descriptions too ambiguous to classify. Which TWO schema design choices distinguish these situations appropriately? (Select TWO.)

장비 분류 시스템이 제한된 Enum을 사용합니다. 기존 범주 밖의 식별 가능한 장비와 분류하기에 모호한 설명을 구분하려면? (두 개 선택)

- A. Require the nearest existing category even when it is incorrect.
  - 부정확해도 가장 가까운 기존 범주를 강제한다.
- B. Add an other category with a detail field for identifiable equipment outside the existing categories.
  - 범주 밖의 식별 가능한 장비에 other 및 상세 필드를 추가한다.
- C. Add an unclear category for cases where the available evidence is insufficient.
  - 근거 부족 사례에 unclear 범주를 추가한다.
- D. Use the same default equipment category for both situations.
  - 두 상황에 동일 기본 범주를 사용한다.

제출: BC / 정답: BC / **정답**

- A (오답): 오분류 유발
- B (정답): 범주 외 대상 표현
- C (정답): 근거 부족 표현
- D (오답): 상황 구분 실패

### Q08

An extraction tool produces a JSON object that conforms perfectly to its strict schema. All line-item quantities and prices are integers, and the stated total is also an integer. However, the line items do not sum to the stated total. Which mechanism directly detects this problem?

엄격한 스키마를 충족하며 수량·가격·기록 합계가 모두 정수입니다. 품목 금액 합계가 기록 합계와 다릅니다. 직접 탐지할 메커니즘은?

- A. Check only whether the JSON string can be parsed.
  - JSON 파싱 여부만 확인한다.
- B. Require every existing field to remain a required schema property.
  - 모든 기존 필드를 필수로 지정한다.
- C. Perform deterministic semantic validation by calculating the total and comparing it with the stated value.
  - 합계를 계산하고 기록값과 비교하는 결정론적 의미 검증을 수행한다.
- D. Accept the data because strict schema validation has succeeded.
  - 엄격한 스키마 검증이 성공했으므로 수용한다.

제출: C / 정답: C / **정답**

- A (오답): 문법만 검사
- B (오답): 존재 여부만 검사
- C (정답): 값 사이 관계 직접 검증
- D (오답): 구조와 의미 혼동

### Q09

An extraction pipeline returns several values in the wrong fields even though the source document contains the correct information. The team wants to correct the output without discarding valid extracted fields. Which approach is MOST appropriate?

원본에 정확한 정보가 있지만 추출 값이 일부 잘못된 필드에 배치되었습니다. 유효 필드를 폐기하지 않고 수정하려면?

- A. Retry indefinitely with exactly the same request.
  - 동일 요청을 무기한 재시도한다.
- B. Submit the original document, previous extraction, and specific validation errors for bounded correction and revalidation.
  - 원본, 이전 추출, 구체 검증 오류를 제공하여 제한된 수정과 재검증을 수행한다.
- C. Remove validation so the existing extraction can be accepted.
  - 검증을 제거한다.
- D. Automatically replace every extracted value with a default value.
  - 모든 추출값을 기본값으로 대체한다.

제출: B / 정답: B / **정답**

- A (오답): 보호 한도 위반 및 동일 오류
- B (정답): 구체적 수정 근거와 전체 재검증
- C (오답): 잘못된 결과 수용
- D (오답): 정상 데이터 손실

### Q10

A source document refers to a manufacturing date contained in an external attachment, but that attachment was not supplied. The extraction model repeatedly fails to produce a verified date. Which TWO actions are appropriate? (Select TWO.)

원본이 외부 첨부파일의 제조일을 참조하지만 파일이 제공되지 않았습니다. 검증된 날짜 생성에 실패합니다. 적절한 두 조치는? (두 개 선택)

- A. Increase the retry count until the model invents a plausible date.
  - 그럴듯한 날짜를 만들어낼 때까지 재시도한다.
- B. Infer the missing date from the most common date in unrelated documents.
  - 관련 없는 문서의 가장 흔한 날짜로 추론한다.
- C. Represent the date as unavailable and preserve the reason that the supporting attachment is missing.
  - 확인 불가를 표시하고 첨부 누락 사유를 보존한다.
- D. Obtain the required attachment through an authorized source or route the record for additional review.
  - 인가된 출처로 첨부를 확보하거나 추가 검토로 전달한다.

제출: CD / 정답: CD / **정답**

- A (오답): 없는 근거 생성 불가
- B (오답): 원본 근거 없음
- C (정답): 정보 부재 정확 표현
- D (정답): 실제 자료 확보/검토

### Q11

A company receives documents continuously and has a 30-hour internal completion target from the time each document arrives. It uses the Message Batches API with a 24-hour processing window and reserves two hours for downstream processing. Under these planning assumptions, what is the longest regular batch submission interval that fits the time budget?

문서 접수 시점부터 30시간 완료 목표, 배치 처리 창 24시간, 후처리 2시간입니다. 계획상 최대 제출 주기는?

- A. 4 hours.
  - 4시간.
- B. 6 hours.
  - 6시간.
- C. 24 hours.
  - 24시간.
- D. 30 hours.
  - 30시간.

제출: C / 정답: A / **오답**

- A (정답): 4+24+2=30h 목표 충족
- B (오답): 32h 초과
- C (오답): 50h 초과, 처리 시간과 제출 주기 혼동
- D (오답): 56h 초과

### Q12

A batch containing 8,000 document requests has ended. Most requests succeeded, but several failed because their input exceeded the supported context limit. Results were returned in a different order from the submitted requests. Which TWO actions are MOST appropriate? (Select TWO.)

8000개 요청 배치가 종료되었고 일부는 컨텍스트 한도 초과로 실패했습니다. 반환 순서가 제출 순서와 다릅니다. 적절한 두 조치는? (두 개 선택)

- A. Match each response to the corresponding document using its returned position in the results file.
  - 반환 파일의 위치로 요청과 결과를 연결한다.
- B. Correlate request and response records using custom_id.
  - custom_id로 요청과 응답을 연결한다.
- C. Resubmit all 8,000 documents unchanged.
  - 8000개 전체 문서를 변경 없이 재제출한다.
- D. Preserve successful results, split or otherwise correct oversized failed inputs, and resubmit only the affected requests.
  - 성공을 보존하고 실패한 과대 입력만 분할/수정 후 선별 재제출한다.

제출: AD / 정답: BD / **오답**

- A (오답): 오매핑 위험
- B (정답): 반환 순서 무관 정확 연결
- C (오답): 중복 및 실패 원인 유지
- D (정답): 정상 보존 및 원인 수정

### Q13

An AI code generator repeatedly misses subtle defects when reviewing its own implementation in the original conversation, even after receiving instructions to examine the code more carefully. Which architecture is MOST appropriate for improving the review's independence?

AI 코드 생성기가 기존 대화에서 자체 구현을 검토하며 미묘한 결함을 반복적으로 놓칩니다. 독립성을 높이는 아키텍처는?

- A. Continue increasing the number of self-review requests in the original conversation.
  - 기존 대화에서 자기 검토 횟수를 계속 늘린다.
- B. Copy all of the generator's prior reasoning into every reviewer context.
  - 기존 추론 전체를 모든 검토 문맥에 복사한다.
- C. Use a fresh independent reviewer with the implementation, original requirements, and explicit review criteria.
  - 구현, 원래 요구사항, 명시적 기준을 제공한 새로운 독립 검토자를 사용한다.
- D. Treat successful code generation as evidence that an independent review is unnecessary.
  - 생성 성공을 검토 불필요 근거로 간주한다.

제출: C / 정답: C / **정답**

- A (오답): 기존 가정 유지
- B (오답): 편향 전달
- C (정답): 독립 문맥과 필요한 근거
- D (오답): 생성 성공은 정확성 아님

### Q14

A review system analyzes each file in a large scientific application independently. It accurately identifies local defects but repeatedly misses data-flow inconsistencies between modules. Which modification BEST addresses the missing coverage while preserving effective local analysis?

대규모 과학 프로그램의 파일별 검토는 내부 결함을 잘 탐지하지만 모듈 간 데이터 흐름 오류를 놓칩니다. 개별 검토 유지와 누락 범위 보완을 위한 변경은?

- A. Eliminate the local reviews and inspect only a randomly selected module.
  - 개별 검토를 제거하고 무작위 모듈 하나만 검토한다.
- B. Retain focused per-file reviews and add a separate integration pass for cross-module data flow and interface consistency.
  - 파일별 검토를 유지하고 모듈 간 데이터 흐름·인터페이스 일관성의 통합 검토를 추가한다.
- C. Increase the confidence threshold for every local finding without changing review coverage.
  - 검토 범위는 유지한 채 신뢰도 임계값을 높인다.
- D. Ask each file reviewer to assume that all external interfaces are correct.
  - 모든 외부 인터페이스가 정상이라고 가정한다.

제출: B / 정답: B / **정답**

- A (오답): 기존 검토 손실
- B (정답): 내부와 통합 검토 모두 확보
- C (오답): 범위 문제 해결 불가
- D (오답): 검증 대상을 정상 가정

### Q15

A development team shares one MCP server configuration and requires each developer to authenticate using an individual access token. Actual credentials must not be committed to source control or unnecessarily exposed to the model's extraction prompts. Which design satisfies all requirements?

팀이 MCP 서버 설정을 공유하며 개발자별 개별 토큰이 필요합니다. 실제 인증 정보를 소스 관리에 커밋하거나 추출 프롬프트에 불필요하게 노출하면 안 됩니다. 모든 요구 충족 설계는?

- A. Commit separate plaintext tokens for each developer in the shared MCP configuration and include the appropriate token in each extraction prompt.
  - 개별 평문 토큰을 공유 MCP 설정에 커밋하고 프롬프트에 해당 토큰을 넣는다.
- B. Store a single shared administrator token outside Git and require every developer to use that identity.
  - Git 외부 공통 관리자 토큰을 모든 개발자가 사용한다.
- C. Remove authentication and allow the model to decide whether a developer is authorized based on the prompt.
  - 인증을 제거하고 모델이 프롬프트에 따라 인가를 판단한다.
- D. Share only non-secret server configuration, resolve individual credentials in private execution environments, and perform authentication within the tool execution layer.
  - 비밀이 아닌 설정만 공유하고 개인 환경에서 개별 인증 정보를 가져와 도구 실행 계층에서 인증한다.

제출: D / 정답: D / **정답**

- A (오답): Git/프롬프트 보호 위반
- B (오답): 개인별 신원 위반
- C (오답): 실제 인증/인가 대체 불가
- D (정답): 공통 설정+개인 인증+비밀 보호 모두 충족

## 오답 확인 재시험 (6문항)

### R01

A document review model incorrectly flags legitimate domain-specific abbreviations as errors. The team wants the model to apply the correct judgment to abbreviations that do not appear in the original examples. Which prompting strategy is MOST appropriate?

문서 검토 모델이 분야에서 허용되는 약어를 오류로 탐지합니다. 최초 예시에 없는 약어에도 올바르게 판단하려면?

- A. Require an exact textual match with the original examples.
  - 최초 예시와 정확한 문자열 일치를 요구한다.
- B. Provide representative acceptable and unacceptable examples, explaining the underlying decision criteria.
  - 허용/비허용 대표 사례와 판단 기준을 제공한다.
- C. Remove all domain-specific instructions and use general language conventions only.
  - 분야별 지침을 제거하고 일반 언어 규칙만 사용한다.
- D. Increase the response length without changing the examples or criteria.
  - 예시나 기준 변경 없이 응답 길이를 늘린다.

제출: B / 정답: B / **정답**

- A (오답): 일반화 불가
- B (정답): 판단 원리 적용
- C (오답): 특수 분야 규칙 무시
- D (오답): 길이는 근본 원인 아님

### R02

A review assistant must distinguish legitimate empty results from failures that are incorrectly represented as empty results. Which TWO few-shot design practices BEST support generalization to unfamiliar implementations? (Select TWO.)

정상 빈 결과와 실패를 잘못 빈 결과로 표현하는 경우를 구분해야 합니다. 낯선 구현에 일반화하기 위한 두 가지 Few-shot 설계는? (두 개 선택)

- A. Show acceptable empty-result examples across different implementations.
  - 서로 다른 구현의 허용되는 빈 결과 예시를 보여준다.
- B. Limit defect detection to the exact function names appearing in the examples.
  - 정확한 예시 함수명으로 탐지를 제한한다.
- C. Require every empty collection to be reported as a defect.
  - 모든 빈 목록을 결함으로 보고한다.
- D. Provide contrasting failure examples and explain why hiding failures violates the application's result contract.
  - 대조적인 실패 예시와 실패 은폐가 결과 계약을 위반하는 이유를 제공한다.

제출: AD / 정답: AD / **정답**

- A (정답): 구현 형태가 아닌 의미 이해
- B (오답): 새 구현 미탐
- C (오답): 정상도 오탐
- D (정답): 판단 경계 명확화

### R03

A publishing organization receives manuscripts continuously. Each manuscript must be processed within a 36-hour internal time budget from arrival. The team allocates 24 hours for batch processing and three hours for validation and storage. Under these planning assumptions, what is the maximum regular batch submission interval?

원고 접수부터 36시간 내 처리, 배치 24시간, 검증/저장 3시간 배정. 최대 정기 제출 주기는?

- A. 12 hours.
  - 12시간.
- B. 24 hours.
  - 24시간.
- C. 36 hours.
  - 36시간.
- D. 9 hours.
  - 9시간.

제출: D / 정답: D / **정답**

- A (오답): 39h 초과
- B (오답): 51h 초과
- C (오답): 63h 초과
- D (정답): 36-24-3=9h

### R04

A research archive submits a batch once every eight hours. A successfully processed batch may require up to 24 hours, and downstream verification requires two additional hours. Under these planning assumptions, what is the worst-case end-to-end time for a document arriving immediately after a submission?

8시간마다 배치를 제출합니다. 성공 배치는 최대 24시간, 후속 검증 추가 2시간입니다. 제출 직후 도착한 문서의 최대 전체 소요 시간은?

- A. 26 hours.
  - 26시간.
- B. 32 hours.
  - 32시간.
- C. 34 hours.
  - 34시간.
- D. 24 hours.
  - 24시간.

제출: A / 정답: C / **오답**

- A (오답): 24+2, 제출 대기 8h 누락
- B (오답): 8+24, 후처리 2h 누락
- C (정답): 8+24+2=34h
- D (오답): 대기와 후처리 모두 누락

### R05

A company submits thousands of independent records through the Message Batches API. The results file is not ordered consistently with the original submission list. Which approach BEST ensures that each successful result is saved against the correct record?

수천 개 독립 기록을 배치 API로 제출합니다. 반환 순서가 제출 순서와 다릅니다. 성공 결과를 정확한 기록에 저장하려면?

- A. Associate results with source records using their line numbers in the results file.
  - 반환 파일 줄 번호로 원본과 연결한다.
- B. Use a unique custom_id for each request and match returned results by that identifier.
  - 각 요청의 고유 custom_id로 반환 결과를 연결한다.
- C. Associate each result with the oldest remaining unprocessed record.
  - 가장 오래된 미처리 기록과 연결한다.
- D. Assume that successful requests are always returned in submission order.
  - 성공 요청은 항상 제출 순서로 반환된다고 가정한다.

제출: B / 정답: B / **정답**

- A (오답): 위치 기반 오매핑
- B (정답): 식별자 기반 정확 연결
- C (오답): 접수 순서 보장 없음
- D (오답): 성공과 반환 순서는 별개

### R06

A batch job processes 5,000 archival documents. Some requests fail because their inputs are too large, while the others succeed. Results arrive in an arbitrary order. Which TWO recovery practices preserve correctness and minimize unnecessary processing? (Select TWO.)

5000개 문서 처리 중 과대 입력 일부 실패, 나머지 성공, 결과 임의 순서. 정확성과 불필요 처리 최소화를 위한 두 복구 방식은? (두 개 선택)

- A. Preserve successful results and correct only failed oversized inputs before selectively resubmitting them.
  - 성공 결과를 보존하고 실패한 과대 입력만 수정하여 선별 재제출한다.
- B. Resubmit every document unchanged to preserve a common processing history.
  - 모든 문서를 변경 없이 재제출한다.
- C. Track request outcomes using stable document identifiers and the corresponding custom_id values.
  - 안정 문서 식별자와 대응 custom_id로 결과를 추적한다.
- D. Determine which documents failed solely from the positions of failed results in the returned file.
  - 반환 파일의 실패 위치만으로 실패 문서를 판단한다.

제출: AC / 정답: AC / **정답**

- A (정답): 성공 보존 및 원인 교정
- B (오답): 중복 비용/원인 미해결
- C (정답): 정확한 성공 실패 식별
- D (오답): 잘못된 문서 재처리 가능

## 마지막 확인 문제 (2문항, 미응시)

종료 요청에 따라 정답 미공개 및 성적 제외.

### F01

An organization submits document batches every six hours. Batch processing may take up to 24 hours, and downstream validation requires four hours. What is the worst-case end-to-end processing time for a document arriving immediately after a batch submission?

조직이 6시간마다 문서 배치를 제출합니다. 배치 처리에는 최대 24시간, 후속 검증에는 4시간이 필요합니다. 배치 제출 직후 도착한 문서의 최대 전체 소요 시간은 얼마입니까?

- A. 28 hours.
  - 28시간.
- B. 30 hours.
  - 30시간.
- C. 34 hours.
  - 34시간.
- D. 24 hours.
  - 24시간.

### F02

A manufacturing company must complete document processing within 40 hours of arrival. It reserves 24 hours for batch processing and five hours for downstream operations. Under these planning assumptions, what is the longest allowable regular batch submission interval?

제조 회사는 문서 접수 후 40시간 내에 처리를 완료해야 합니다. 배치 처리에 24시간, 후속 작업에 5시간을 확보합니다. 이러한 계획상의 가정에서 최대 허용 정기 배치 제출 주기는 얼마입니까?

- A. 11 hours.
  - 11시간.
- B. 16 hours.
  - 16시간.
- C. 24 hours.
  - 24시간.
- D. 29 hours.
  - 29시간.

## 학습 성과 및 핵심 시험 표현

- 최초 Q04 AB→BD: generalize to previously unseen code는 정확 문자열 일치가 아닌 판단 원리 적용. 정상 및 실제 결함 대조 예시와 설명. 재시험 R01/R02 2/2.
- 최초 Q11 C→A: longest regular submission interval = deadline - processing window - downstream overhead. 30-24-2=4h. 재시험 R03 36-24-3=9h 정답, R04 A→C: immediately after submission이므로 최대 제출 대기 포함 8+24+2=34h. 26h는 제출 대기 누락. 전체 시간 계산 지속 복습.
- 최초 Q12 AD→BD: returned in a different order는 custom_id로 연결, 성공 결과 보존 및 실패 입력만 수정 재제출. 재시험 R05/R06 2/2.
- Q15 Secret Management 직접 개선: 공유 비밀 없는 설정, 개별 인증, Git 및 불필요한 모델 문맥에서 비밀 제거, 실행 계층 인증.
- 누적 92/121 (76.0%), 한영 77/90 (85.6%), 영어 15/31 (48.4%). 05 최초 단일9/10 복수3/5, 재시험 단일3/4 복수2/2. 실제 시험 점수/영어 독해 향상 직접 환산 불가.
- 중요 키워드: Explicit Criteria, Few-shot Generalization, Contrasting Examples, Decision Boundary, Required Nullable, Strict Tool Use, Semantic Validation, Source Grounding, Retry with Feedback, Missing Source Information, Bounded Retry, Message Batches API, Submission Interval, Processing Window, Worst-case End-to-end Time, custom_id, Selective Resubmission, Independent Review, Integration Pass, Individual Credentials.
