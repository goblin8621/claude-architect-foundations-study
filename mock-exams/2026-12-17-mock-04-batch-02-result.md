# 4차 실전 모의고사 · 2세트 결과 — 2026-12-17 KST

- [4차 고정 세트](2026-12-17-mock-04-set.json) batch_number=2, 원본 169문항 `answer`와 번호 순서로 실제 제출 20/20 검증.
- **13/20 (65.0%)**, 오답 7개: 28/16/69/21/31/24/7. 4차 누적 **28/40 (70%)**. 3세트 미응시. 목표 48/60 달성에는 20/20 필요.
- 1~3차 108/180 (60.0%) 유지; 실제 정규 응시 누적 136/220 (61.8%), 재시험 별도.
- 제출: 1.A 2.D 3.D 4.B 5.B 6.A 7.A 8.A 9.A 10.C 11.D 12.C 13.A 14.B 15.D 16.A 17.A 18.D 19.D 20.C
- 원본 순서: 125, 28, 129, 35, 16, 69, 17, 113, 55, 21, 131, 144, 158, 31, 24, 111, 7, 22, 152, 68

## 1. 전체 정오표

| Q | 원본 | 제출 | 정답 | 정오 |
|---|---:|---|---|---|
| 01 | 125 | A | A | O |
| 02 | 28 | D | C | X |
| 03 | 129 | D | D | O |
| 04 | 35 | B | B | O |
| 05 | 16 | B | C | X |
| 06 | 69 | A | B | X |
| 07 | 17 | A | A | O |
| 08 | 113 | A | A | O |
| 09 | 55 | A | A | O |
| 10 | 21 | C | A | X |
| 11 | 131 | D | D | O |
| 12 | 144 | C | C | O |
| 13 | 158 | A | A | O |
| 14 | 31 | B | C | X |
| 15 | 24 | D | B | X |
| 16 | 111 | A | A | O |
| 17 | 7 | A | B | X |
| 18 | 22 | D | D | O |
| 19 | 152 | D | D | O |
| 20 | 68 | C | C | O |

## 2. 오답 상세 해설

### Q02 · Original No. 028

내 답: **D** / 정답: **C** — 콘텐츠 유형별 출력 (Content-aware Rendering)

**English Original Question**

A user expands the research system beyond its original web-search agent by adding specialized data sources. A financial API agent returns structured JSON containing revenue, margins, and growth rates. A news-monitoring agent returns prose summaries of recent developments. A patent-analysis agent returns structured lists of technology areas. The synthesis agent combines these results into executive briefings. Currently, it converts everything into bullet points, causing financial comparisons to lose tabular clarity and news summaries to lose their narrative flow. What change would most improve briefing quality?

**English Options**

A. Standardize all subagent outputs as prose summaries with inline citations.

B. Standardize all subagent outputs as JSON containing fields for claim, evidence, source, and confidence.

C. Update the synthesis agent to render each content type appropriately—financial data as tables, news as prose, and technology areas as structured lists.

D. Add a format-conversion layer that transforms every subagent result into a common intermediate representation before synthesis.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 재무 수치, 뉴스 산문, 특허 기술 목록의 원본 표현 특성이 다른데 모두 bullet points로 바꾸면서 비교성과 서사성이 손실된다. 문제는 전달 형식이지 데이터 전달 인터페이스가 아니다.
- 정답: C: 종합 에이전트에서 콘텐츠 유형과 브리핑 목적에 따라 재무 수치는 표, 뉴스는 산문, 기술 분야는 구조화 목록으로 렌더링하고 출처와 근거를 유지한다.
- 제출 오답: D(제출): 공통 중간 표현으로 변환하면 내부 호환성은 좋아질 수 있지만 최종 표현이 모두 글머리 기호인 문제를 직접 해결하지 않는다. 변환 계층을 추가할 이유도 없다.
- 나머지 선택지: A: 모든 내용을 산문으로 바꾸면 재무 비교의 표 구조가 사라진다. B: 공통 JSON은 기계 처리에는 좋지만 최종 독자에게 적합한 렌더링 규칙을 제공하지 않는다.
- 혼동 방지: 데이터 교환 형식과 사용자에게 보여 주는 최종 출력 형식은 서로 다른 설계 책임이다.

**주목할 영어 표현**

- lose tabular clarity → 표의 명확한 비교성을 잃음
- lose their narrative flow → 서술 흐름을 잃음
- render each content type appropriately → 콘텐츠 유형마다 적절하게 표현

**한 줄 정답 판단 공식:** 서로 다른 콘텐츠 유형 + 단일 표현으로 품질 손실 → 최종 출력에서 유형별 렌더링

### Q05 · Original No. 016

내 답: **B** / 정답: **C** — 반복적 근거 보완 (Iterative Evidence-gap Feedback)

**English Original Question**

Users report that final reports sometimes lack depth on specific subtopics. Investigation shows that the document-analysis agent frequently identifies evidence gaps—for example, noting that “the retrieved sources discuss API authentication but lack details about token-refresh patterns.” Under the current strict pipeline, this insight is not actionable because searching has already finished. What is the most effective architectural change?

**English Options**

A. Add a research-planning agent before the initial search phase to decompose every topic into detailed subquestions.

B. Have the synthesis agent assign confidence scores to each report section and flag insufficiently supported sections for manual review.

C. Require the analysis agent to return specific evidence gaps to the coordinator, which launches targeted searches and invokes analysis again until the defined coverage criteria are satisfied.

D. Have the coordinator look for general gap indicators in the analysis output and run additional searches without repeating the analysis stage.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 분석 에이전트가 근거 부족을 발견하지만 단방향 파이프라인에서 검색 단계가 끝났기 때문에 새 조사를 요청할 수 없다.
- 정답: C: 분석 에이전트가 구체적 evidence gaps를 반환하고 코디네이터가 targeted searches를 실행한 뒤 분석을 재호출한다. 정의된 coverage criteria를 검증하며 반복한다. 실제 운영에서는 반복·비용 한도도 적용한다.
- 제출 오답: B(제출): 신뢰도 평가와 수동 검토는 부족함을 표시하지만 실제로 새로운 근거를 수집해 해결하지 않는다.
- 나머지 선택지: A: 사전 계획은 유용하지만 검색 후에 발견되는 동적 공백에 대응하지 못한다. D: 추가 검색은 하지만 재분석하지 않으므로 새 근거가 공백을 충족했는지 확인할 수 없다.
- 혼동 방지: confidence score는 부족한 근거를 표시하는 작업이고 feedback loop는 부족한 근거를 해결하고 재검증하는 작업이다.

**주목할 영어 표현**

- identifies evidence gaps → 근거의 공백을 발견
- not actionable because searching has already finished → 검색이 끝나 실행에 이어지지 않음
- until the defined coverage criteria are satisfied → 정의된 커버리지 기준이 충족될 때까지

**한 줄 정답 판단 공식:** 분석에서 근거 공백 발견 + 검색 종료 → 구체적 공백 반환 → 표적 검색 → 재분석 → 종료 기준

### Q06 · Original No. 069

내 답: **A** / 정답: **B** — 정확한 상태 복구 (Durable Structured State / Manifest)

**English Original Question**

You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports.

Your multi-agent research pipeline crashes after processing 12 of 28 documents. The web-search agent had identified relevant sources, the document analyzer had partially completed extraction, and the synthesizer had begun identifying patterns. You need to resume processing without repeating work or losing fidelity in the prior findings.

What state-management approach best balances information fidelity with context efficiency when restoring agent state?

**English Options**

A. Index all agent outputs in a shared vector store. When resuming, each agent queries the store using semantic search to retrieve relevant prior findings.

B. Have each agent persist a structured export to a known location. On resumption, the coordinator loads the manifest and injects relevant state into agent prompts.

C. Have each agent maintain its own persistent state file and reload it independently at the beginning of every session.

D. Persist the coordinator's conversation log containing all task delegations and responses, providing this log to agents when resuming.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 28개 중 12개 처리 후 중단된 멀티에이전트 워크플로를 중복 작업 없이 복구하고 근거·인용 정확도를 유지하면서 컨텍스트를 절약해야 한다.
- 정답: B: 각 에이전트의 완료 문서 ID, 추출 결과, 출처, 검증 상태, 남은 작업 등을 구조화된 산출물로 외부 저장한다. 코디네이터는 manifest에서 권위 있는 완료 상태와 위치를 읽고 작업별 관련 상태만 주입한다. 저장 완료가 확인된 후 manifest를 갱신하는 방식으로 일관성을 유지할 수 있다.
- 제출 오답: A(제출): 벡터 검색은 의미상 관련 내용을 찾는 기능으로, 모든 완료 문서와 정확한 상태 및 인용이 빠짐없이 복원된다는 보장이 없다.
- 나머지 선택지: C: 에이전트별 독립 상태 파일은 전체 단계 간 의존성 및 완료 위치를 코디네이터가 통합 일관되게 복구하기 어렵다. D: 전체 대화 로그를 전달하면 불필요한 토큰 사용과 상태 재구성 비용이 늘어난다.
- 혼동 방지: Semantic retrieval은 관련 정보를 찾는 것, durable structured state는 정확한 완료 기록과 근거를 복구하는 것이다.

**주목할 영어 표현**

- without repeating work or losing fidelity → 작업 반복 및 정확성 손실 없이
- restoring agent state → 에이전트 상태 복구
- loads the manifest and injects relevant state → 매니페스트를 읽어 관련 상태 주입

**한 줄 정답 판단 공식:** 중단 복구 + 정확한 완료 상태 + 컨텍스트 효율 → 구조화 체크포인트 + 중앙 manifest + 필요한 상태 전달

### Q10 · Original No. 021

내 답: **C** / 정답: **A** — 독립 리뷰 (Independent Review / Context Bias)

**English Original Question**

A developer uses Claude Code to refactor a function during a development session. Before committing, the developer asks the same Claude session to review the code for issues. Later, a separate automated CI review catches several bugs that the same-session review missed. What best explains this discrepancy?

**English Options**

A. Claude retains context about its prior reasoning in the session, making it less likely to question its own decisions.

B. The CI review uses a more specific prompt tailored to catching bugs, while the developer's request was too general.

C. The CI environment has access to the complete codebase, while the local session can see only the current file.

D. The extended session caused the context window to fill with conversation history, leaving insufficient capacity for thorough analysis.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 코드를 작성한 세션이 자신의 코드를 리뷰했으나 별도의 CI 리뷰에서 결함을 발견했다. 질문에는 파일 접근 범위나 컨텍스트 초과에 대한 정보가 없다.
- 정답: A: 같은 세션에는 구현 당시의 가정과 기존 판단이 남으므로 독립적으로 결함을 의심하지 못할 수 있다. 새 세션 또는 격리된 리뷰어로 구현 이력에 덜 얽매인 검토를 수행한다.
- 제출 오답: C(제출): CI가 전체 코드에 접근하고 로컬 세션은 파일 하나만 접근한다는 근거가 없다. 관측된 차이는 같은 세션과 독립 리뷰의 차이다.
- 나머지 선택지: B: CI 프롬프트가 더 구체적이라는 근거는 없다. D: 컨텍스트 한도에 도달했다는 관측도 없다.
- 혼동 방지: Implementation context는 구현 연속성에 도움이 되지만 독립 리뷰에서는 기존 판단에 대한 anchoring bias를 일으킬 수 있다.

**주목할 영어 표현**

- the same Claude session → 동일한 Claude 세션
- a separate automated CI review → 별도의 자동 CI 리뷰
- its prior reasoning → 기존 추론

**한 줄 정답 판단 공식:** 작성 세션 자체 리뷰에서 누락 + 독립 리뷰에서 발견 → 기존 추론 문맥 편향 / 독립 리뷰

### Q14 · Original No. 031

내 답: **B** / 정답: **C** — 명시적 사람 인계 요청 (Explicit Human Escalation)

**English Original Question**

A customer sends: “This is frustrating. I've explained my issue twice and nothing is being resolved. I want to talk to a real person NOW.” The agent has not yet called any tools to investigate the customer's account. What should the agent do?

**English Options**

A. Briefly explain what the agent can help with and offer to resolve the issue quickly, escalating only if the customer repeats the request.

B. First call `get_customer` and `lookup_order` to gather account context, and then escalate to a human agent.

C. Immediately call `escalate_to_human` with the conversation history.

D. Acknowledge the frustration and ask one targeted question to understand the specific issue before escalating.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 고객이 이미 설명을 반복했고 즉시 사람과 대화하고 싶다고 명시적으로 요구한다.
- 정답: C: 현재까지의 대화 기록을 포함해 즉시 escalate_to_human을 호출한다. 아직 계정 조사를 하지 않았다는 현재 상태도 인계에서 사실대로 드러낼 수 있다.
- 제출 오답: B(제출): get_customer와 lookup_order를 우선 호출하면 명시적인 즉시 인계를 불필요하게 지연한다.
- 나머지 선택지: A: 같은 요구를 다시 말해야 하는 마찰을 만든다. D: 문제를 또 설명하도록 요구해 고객의 명시적 요청을 지연한다.
- 혼동 방지: 모호한 요청을 해결하기 위한 조사와, 사용자의 명시적 즉시 상담원 인계 요청은 다르다.

**주목할 영어 표현**

- I've explained my issue twice → 이미 문제를 두 번 설명했다
- I want to talk to a real person NOW → 지금 당장 실제 사람과 대화하고 싶다
- with the conversation history → 대화 기록과 함께

**한 줄 정답 판단 공식:** 명시적 즉시 사람 요청 → 추가 조사/질문 없이 대화 기록과 인계

### Q15 · Original No. 024

내 답: **D** / 정답: **B** — 추출 정책 일관성 (Few-shot Extraction)

**English Original Question**

You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JavaScript Object Notation (JSON) schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.

Your schema includes a `skills: string[]` field. Production monitoring reveals three consistency issues: (1) compound phrases like “Python and SQL” are sometimes kept as one entry, sometimes split; (2) implied but unstated skills occasionally appear in extractions; (3) similar documents produce wildly different array lengths (5-10 vs 40+ entries). Your prompt currently says “Extract all skills mentioned.”

What's the most effective improvement?

**English Options**

A. Enrich the schema to `{skill: string, confidence: float, source_quote: string}[]` to capture extraction metadata.

B. Add few-shot examples demonstrating compound phrase handling, explicit mention criteria, and appropriate entry granularity.

C. Add constraints: “Extract 10-20 skills maximum, one skill per entry, only explicitly named skills.”

D. Add post-extraction normalization that maps skills to a canonical taxonomy and deduplicates similar entries.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 복합 구문 분리, 명시되지 않은 기술의 추정, 항목 단위의 불일치가 동시에 발생한다. 스키마는 string[]이지만 실제 추출 정책이 충분하지 않다.
- 정답: B: 복합 구문 처리, 명시 언급 기준, 적절한 항목 세분화 수준을 다양한 입력·출력 예시로 보여 준다. 예를 들어 'Python and SQL'은 두 항목, 직함만 근거로 추론한 기술은 제외하는 예시를 제공한다.
- 제출 오답: D(제출): 표준 분류 및 중복 제거는 추출 후 정규화에 유용하지만 누락된 기술이나 원문에 없는 기술, 잘못된 granularity를 처음부터 바로잡지 못한다.
- 나머지 선택지: A: 메타데이터 필드가 늘어도 추출 정책 자체가 정의되지 않는다. C: 인위적인 10~20개 제한은 실제 명시 기술이 더 적거나 많을 때 정확한 추출을 방해한다.
- 혼동 방지: Schema는 구조, few-shot examples는 추출 판단 기준, post-processing normalization은 추출된 값의 표준화·중복 제거를 담당한다.

**주목할 영어 표현**

- compound phrases → 복합 구문
- implied but unstated skills → 암시되지만 명시되지 않은 기술
- appropriate entry granularity → 적절한 항목 세분화 수준

**한 줄 정답 판단 공식:** 구문 분리 + 명시 기준 + 세분화 불일치 → 대표 few-shot 예시로 추출 정책 정의

### Q17 · Original No. 007

내 답: **A** / 정답: **B** — 분기별 테스트 누락 (Explicit Branch Enumeration)

**English Original Question**

Your code-review prompts include both implementation changes and the corresponding test file, but the review comments fail to identify untested code paths. The model correctly flags functions that have no tests at all, but it fails to recognize when conditional branches or error-handling paths within tested functions lack coverage. What is the most effective way to improve branch-level gap detection without overcomplicating the pipeline?

**English Options**

A. Interleave the implementation and tests in the prompt, presenting each function immediately before its test cases.

B. Add explicit instructions requiring Claude to enumerate every conditional branch and exception path, then verify that each path has a corresponding test assertion.

C. Implement a two-pass pipeline in which one model call extracts all conditional branches and another cross-references them against test assertions.

D. Include few-shot examples showing code with an uncovered branch and the corresponding review comment identifying the missing test case.

**한국어 상세 해설** (원본 ko.explanation 기반)

- 핵심: 함수 단위 테스트 존재 여부는 잘 검사하지만 내부 조건 분기와 예외 처리 경로가 테스트되는지 놓친다. 파이프라인 복잡성을 크게 늘리지 말아야 한다.
- 정답: B: 모든 조건 분기와 예외 경로를 먼저 열거하고 각 경로에 대응하는 테스트 assertion을 비교하도록 명시한다. 단일 리뷰 호출에서 체계적으로 빠진 분기를 찾을 수 있다.
- 제출 오답: A(제출): 구현과 테스트를 가까이 배치하면 읽기 편할 수 있으나 각 분기가 실제로 테스트되는지 검사하는 명시적 절차가 없다.
- 나머지 선택지: C: 두 단계 파이프라인도 가능한 설계지만 여기서는 추가 호출 없이 명확한 절차를 지시하는 편이 제약에 더 잘 맞는다. D: few-shot은 도움될 수 있지만 모든 분기와 예외를 누락 없이 검사하는 절차가 더 직접적이다.
- 혼동 방지: 함수에 테스트가 있는지와 그 함수의 모든 조건·예외 경로별 검증이 있는지는 다르다. 실제 실행 커버리지 도구와 LLM의 정적 리뷰도 구별한다.

**주목할 영어 표현**

- conditional branches or error-handling paths → 조건 분기 또는 오류 처리 경로
- without overcomplicating the pipeline → 파이프라인을 과도하게 복잡하게 하지 않고
- enumerate every conditional branch and exception path → 각 조건 분기와 예외 경로를 열거

**한 줄 정답 판단 공식:** 함수는 테스트됨 + 내부 분기 누락 + 복잡성 최소화 → 모든 분기/예외 열거 → assertion 대조

## 3. 세트별 쪽집게 (오답 7문항만)

| 실제 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 |
|---|---|---|---|---:|
| lose tabular clarity / lose their narrative flow | 표의 명확한 비교성을 잃음 / 서술 흐름을 잃음 | 서로 다른 콘텐츠 유형 + 단일 표현으로 품질 손실 → 최종 출력에서 유형별 렌더링 | 중간 데이터 형식을 통일하면 자동으로 최종 출력 품질이 개선된다고 가정 | 28 |
| identifies evidence gaps / not actionable because searching has already finished | 근거의 공백을 발견 / 검색이 끝나 실행에 이어지지 않음 | 분석에서 근거 공백 발견 + 검색 종료 → 구체적 공백 반환 → 표적 검색 → 재분석 → 종료 기준 | 신뢰도 표시 또는 검색만 반복하고 재분석하지 않음 | 16 |
| without repeating work or losing fidelity / restoring agent state | 작업 반복 및 정확성 손실 없이 / 에이전트 상태 복구 | 중단 복구 + 정확한 완료 상태 + 컨텍스트 효율 → 구조화 체크포인트 + 중앙 manifest + 필요한 상태 전달 | 근사 벡터 검색을 정확한 상태 저장소로 간주 | 69 |
| the same Claude session / a separate automated CI review | 동일한 Claude 세션 / 별도의 자동 CI 리뷰 | 작성 세션 자체 리뷰에서 누락 + 독립 리뷰에서 발견 → 기존 추론 문맥 편향 / 독립 리뷰 | 원문에 없는 접근 권한·프롬프트 차이·컨텍스트 초과를 가정 | 21 |
| I've explained my issue twice / I want to talk to a real person NOW | 이미 문제를 두 번 설명했다 / 지금 당장 실제 사람과 대화하고 싶다 | 명시적 즉시 사람 요청 → 추가 조사/질문 없이 대화 기록과 인계 | 인계 앞에 계정 조회를 필수처럼 추가 | 31 |
| compound phrases / implied but unstated skills | 복합 구문 / 암시되지만 명시되지 않은 기술 | 구문 분리 + 명시 기준 + 세분화 불일치 → 대표 few-shot 예시로 추출 정책 정의 | 사후 중복 제거 또는 무조건 개수 제한 | 24 |
| conditional branches or error-handling paths / without overcomplicating the pipeline | 조건 분기 또는 오류 처리 경로 / 파이프라인을 과도하게 복잡하게 하지 않고 | 함수는 테스트됨 + 내부 분기 누락 + 복잡성 최소화 → 모든 분기/예외 열거 → assertion 대조 | 배치 순서 조정 또는 추가 파이프라인을 먼저 도입 | 7 |

## 4. 이전 정규 대비

- 이전 정규 오답→이번 정답 4개: 129(2차 오답·3차 정답), 35(3차 오답), 131(3차 오답), 111(3차 오답: 최종 재시험 교정 후 정규에서도 유지). 또한 152는 순차 오답에서 개선 확인. 1세트 개선 10개와 합쳐 과거 정규 오답 번호 14개에서 이번 정답 확인.
- 이전 정규에서도 오답: 16(2차 오답→3차 정답→4차 오답 재발), 21(2차 오답→4차 오답 반복). 28(2·3차 정답), 69(2차 정답), 7(1차 정답)은 이전 정규 정답→이번 오답. 31/24는 이전 1~3차 정규 미출제, 이번 정규 첫 오답.
- 2세트 대표 취약점: 에이전트 조정·상태 복구(28/16/69), 리뷰 독립성·분기별 테스트(21/7), 명시적 사람 인계(31), 추출 정책 일관성(24). 원본 76/97/145는 미출제, 기존 재시험 잔여 기록 유지.
- 4차 누적 오답 12개(74/96/134/65/154/28/16/69/21/31/24/7). 시험 공식 합격 예측이 아니라 학습용 점수이며 세트 간 난이도 통제가 없음.

## 5. 다음 단계

4차 3세트 20문항 미응시. 기존 고정 JSON 순서 유지. 3세트 완료 후 전체 결과 및 전체 오답 쪽집게/누적 비교 작성. 기존 원본과 1~3차 정규·재시험 이력 유지.
