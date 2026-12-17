# 3차 모의고사 2세트 — 채점·오답 상세 해설·영어 단서 쪽집게 (2026-12-17 KST)

- 출제 기준: [고정 3차 세트](2026-12-17-set.json), 원본 169문항.
- 실제 제출: 1.D 2.D 3.D 4.A 5.C 6.D 7.C 8.A 9.C 10.A 11.D 12.A 13.D 14.A 15.A 16.B 17.C 18.B 19.C 20.B
- **2세트 12/20 (60%)**, 오답 8개, 1세트 대비 +2문항/+10%p.
- 3차 정규 누적 22/40 (55%), 3세트 미응시. 최종 60문항 학습 목표 80%는 남은 20문항 만점이어도 미달(최대 42/60=70%). 기존 1·2차와 1세트 재시험 9/10 별도 기록 유지.

## 전체 채점표 및 이전 이력

| Q | 원본 No. | 제출 | 정답 | 결과 | 순차 | 1차 | 2차 |
|---|---:|---|---|---|---|---|---|
| 01 | 35 | D | B | X | X | O | — |
| 02 | 88 | D | D | O | O | — | — |
| 03 | 65 | D | D | O | O | X | — |
| 04 | 168 | A | A | O | X | — | O |
| 05 | 85 | C | C | O | O | — | — |
| 06 | 129 | D | D | O | X | — | X |
| 07 | 142 | C | A | X | X | — | — |
| 08 | 62 | A | D | X | X | — | O |
| 09 | 101 | C | C | O | X | — | — |
| 10 | 124 | A | A | O | O | O | — |
| 11 | 59 | D | B | X | O | — | — |
| 12 | 44 | A | C | X | X | X | — |
| 13 | 46 | D | A | X | O | — | — |
| 14 | 76 | A | B | X | X | — | X |
| 15 | 67 | A | A | O | O | — | — |
| 16 | 19 | B | B | O | X | O | — |
| 17 | 63 | C | C | O | O | — | O |
| 18 | 153 | B | D | X | O | O | — |
| 19 | 28 | C | C | O | X | — | O |
| 20 | 72 | B | B | O | O | — | O |

## 오답 상세 해설 (원본 영어 전체, 원본 ko.explanation 기반)

### Q01 · Original No. 035

내 답: **D** / 정답: **B**

**English Original Question**

You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JavaScript Object Notation (JSON) schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.

Your extraction pipeline processes contracts that frequently include amendments. When a contract contains both original terms and later amendments (e.g., original clause specifies “30-day payment terms” while Amendment 1 changes this to “45 days”), the model inconsistently extracts one value or the other with no indication of which applies.

What's the most effective approach to improve extraction accuracy for documents with amendments?

**English Options**

A. Preprocess documents with a classifier that identifies and removes superseded sections before the main extraction step.

B. Redesign the schema so amended fields capture multiple values, each with source location and effective date.

C. Add prompt instructions to always extract the most recent amendment value and ignore superseded original terms.

D. Implement post-extraction validation using pattern matching to detect amendments and flag those extractions for manual review.

**한국어 상세 해설 (원본 기반 및 보충 선택지 비교)**

- 실제 요구: 원계약의 30일 지급 조건과 수정계약의 45일 지급 조건이 모두 원문에 있다. 단일 값으로 추출하면 어느 상황과 시점에 적용되는지 알 수 없으므로 계약 변경 이력과 적용 근거를 표현해야 한다.
- B (정답): 수정되는 필드를 값·출처 위치·발효일의 구조화된 목록으로 저장한다. 필요시 amendment ID도 남기고 다운스트림에서 적용 시점에 맞는 값을 선택한다.
- D (사용자 선택 · 오답): 패턴 매칭과 사람 검토는 보조적 안전장치지만 단일 필드가 서로 다른 계약 버전을 표현하지 못하는 근본 문제를 해결하지 못한다.
- A (오답): 이전 조항을 사전 제거하면 원문 이력과 감사 근거가 사라지고 분류기가 실제 적용 여부를 잘못 판단할 수 있다.
- C (오답): 최근 수정 값을 항상 고르면 특정 시점에 적용되지 않는 수정이나 원계약 이력이 필요한 경우를 놓친다. 발효일과 발행 순서는 항상 동일하지 않다.
- 핵심 기술: 계약 변경 이력 및 출처 보존 (Versioned Extraction / Provenance)

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| original terms and later amendments | 원래 조건과 후속 수정 계약 | 서로 다른 버전의 정당한 값 존재 |
| no indication of which applies | 어느 조건이 적용되는지 표시 없음 | 적용 조건·시점 및 출처 필요 |
| source location and effective date | 출처 위치와 발효일 | 각 값의 provenance 및 효력 판단 |

**한 줄 정답 판단 공식:** 계약 변경으로 여러 값 존재 → 복수 값 + 출처 위치 + 발효일 → 적용 기준에 맞는 값 선택.

**오답 함정:** latest만 선택·이전 조항 삭제·수동 검토만 추가하면 이력 및 적용 근거 부족.

---

### Q07 · Original No. 142

내 답: **C** / 정답: **A**

**English Original Question**

When researching “renewable-energy adoption,” the web-search agent returns recent statistics showing 35% adoption in 2024, while the document-analysis agent extracts an 18% adoption figure from an internal 2021 report. The synthesis agent incorrectly treats the figures as contradictory instead of recognizing that they may show growth over time. What change would best enable the synthesis agent to interpret such temporal differences correctly?

**English Options**

A. Require subagents to include publication dates and data-collection periods in their structured outputs.

B. Configure the web-search agent to return only results published during the previous six months.

C. Add a conflict-resolution agent that automatically discards older data whenever a newer value exists for the same metric.

D. Instruct the synthesis agent to treat the newest value as authoritative and place all older findings in a separate historical section.

**한국어 상세 해설 (원본 기반 및 보충 선택지 비교)**

- 실제 요구: 2021년 18%와 2024년 35%가 서로 모순인지 시간 경과에 따른 변화인지 판단하려면 관측 시점을 포함한 비교 근거가 필요하다.
- A (정답): 발행일과 실제 데이터 수집 기간을 구조화해 서로 다른 시점의 관측을 구분한다. 지표 정의·모집단·지역·단위가 비교 가능한지도 확인해야 한다.
- C (사용자 선택 · 오답): 더 오래된 데이터를 자동 폐기하면 변화 추세를 확인할 수 없고 최신 값이 항상 정확하거나 비교 가능한 것도 아니다.
- B (오답): 최근 6개월 자료만 수집해도 과거와 현재의 변화 원인을 설명할 수 없고 역사 자료가 누락된다.
- D (오답): 최신 자료를 무조건 권위 있는 결과로 삼으면 실제 측정 시점·방법론을 검증하지 못한다.
- 핵심 기술: 시간적 메타데이터 (Temporal Provenance)

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| recent statistics | 최근 통계 | 발행 시점만으로 측정 시점 확정 금지 |
| may show growth over time | 시간 경과에 따른 증가일 수 있음 | 모순과 시계열 변화 구분 |
| temporal differences | 시간적 차이 | 관측 기간 비교 |
| publication dates and data-collection periods | 발행일과 데이터 수집 기간 | 시간적 근거를 구조화 |

**한 줄 정답 판단 공식:** 서로 다른 시점의 수치 → 발행일 + 측정 기간 + 비교 가능성 확인 → 변화인지 모순인지 판단.

**오답 함정:** 최신 값이 있다고 오래된 자료를 폐기하지 않는다.

---

### Q08 · Original No. 062

내 답: **A** / 정답: **D**

**English Original Question**

You are integrating Claude Code into your Continuous Integration/Continuous Deployment (CI/CD) pipeline. The system runs automated code reviews, generates test cases, and provides feedback on pull requests. You need to design prompts that provide actionable feedback and minimize false positives.

Your test generation produces unit tests for new code, but reviews show that 55% are low-value: trivial assertions that only verify functions do not throw exceptions, tests duplicating existing coverage, or tests ignoring your team's fixture conventions.

How do you reduce the rate of low-value tests being generated in the first place?

**English Options**

A. Implement two-phase generation in which a second Claude call scores each test against quality criteria, filtering out low-scoring tests before presenting results to developers.

B. Add post-generation coverage analysis that automatically filters out any generated test that does not increase line coverage beyond existing tests.

C. Restrict test generation to directories where historical quality metrics show higher acceptance rates, disabling it for areas where generated tests consistently require substantial editing.

D. Document testing standards in CLAUDE.md, including valuable-test criteria, available fixtures and their intended use cases, and examples distinguishing meaningful behavioral tests from trivial assertions.

**한국어 상세 해설 (원본 기반 및 보충 선택지 비교)**

- 실제 요구: 좋지 않은 테스트를 생성한 뒤 제거하는 것이 아니라 처음부터 생성 비율을 줄여야 한다. 팀 기준과 fixture를 모르는 상태가 원인이다.
- D (정답): CLAUDE.md에 지속적으로 적용되는 가치 있는 테스트의 조건, fixture 관례, 의미 있는 동작 테스트와 사소한 assertion의 대조 예시를 적어 모델이 생성 전 판단하도록 한다.
- A (사용자 선택 · 오답): 두 번째 모델 호출로 낮은 품질을 걸러도 이미 생성되었다. 비용도 추가되어 in the first place 요구와 맞지 않는다.
- B (오답): 라인 커버리지 증가만으로 의미 있는 행동 검증을 보장하지 않고 사후 필터링이다.
- C (오답): 특정 디렉터리의 생성 자체를 끄면 필요한 테스트까지 누락하고 다른 영역의 테스트 품질 원인도 고치지 않는다.
- 핵심 기술: 생성 이전 테스트 기준 제공 (Project-level Test Standards)

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| low-value | 가치가 낮은 | 출력 품질·유효성 문제 |
| trivial assertions | 사소한 단언 | 단순 실행이 의미 있는 검증이 아님 |
| fixture conventions | 픽스처 사용 관례 | 프로젝트 기준 필요 |
| in the first place | 애초에 / 처음부터 | 사후 필터가 아닌 생성 원인 개선 |

**한 줄 정답 판단 공식:** 팀 표준 미반영 + in the first place → CLAUDE.md 기준과 대표 예시를 생성 전에 제공.

**오답 함정:** 사후 점수화·커버리지 필터는 생성 자체의 개선과 다르다.

---

### Q11 · Original No. 059

내 답: **D** / 정답: **B**

**English Original Question**

You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JavaScript Object Notation (JSON) schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.

Your system has been running for 3 weeks and human reviewers have corrected 847 extractions. Analysis reveals a recurring pattern: when recipes use informal measurements like “a handful” or “a splash,” the model either invents specific amounts or leaves fields empty—accounting for 23% of all corrections.

How should you use this feedback to improve extraction accuracy?

**English Options**

A. Fine-tune the model on the 847 corrected extractions.

B. Add few-shot examples to your prompt demonstrating correct handling of informal measurements—extracting them verbatim rather than converting or omitting them.

C. Implement a post-processing layer that uses pattern matching to detect informal measurement phrases in source text and automatically populate values when the extraction is empty.

D. Update your JSON schema to add a `measurement_type` enum field (precise/informal).

**한국어 상세 해설 (원본 기반 및 보충 선택지 비교)**

- 실제 요구: 사람 수정 이력이 특정한 의미 추출 오류를 반복적으로 드러낸다. 비공식 계량 표현을 임의로 수치화하거나 비워 두지 않고 원문 그대로 보존해야 한다.
- B (정답): 실제 a handful/a splash 등의 대표 입력과 원문 그대로 값을 저장한 기대 JSON을 쌍으로 제시한다. 관련 변형도 예시로 제공하고 홀드아웃에서 효과를 검증한다.
- D (사용자 선택 · 오답): precise/informal enum은 타입 분류 메타데이터일 뿐, 해당 원문 표현을 어떻게 저장하고 숫자 추론을 금지할지 가르치지 않는다.
- A (오답): 전체 교정 데이터로 모델을 튜닝하는 것은 재현되는 좁은 규칙 문제에 과도하며 해당 API의 튜닝 지원도 전제할 수 없다.
- C (오답): 빈 값만 채우는 사후 패턴 매칭은 만들어 낸 수치도 고치지 못하며 문맥과 표현 다양성에 취약하다.
- 핵심 기술: 운영 오류 패턴을 대표 Few-shot으로 반영 (Targeted Few-shot)

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| human reviewers have corrected | 리뷰어가 수정했다 | 운영 피드백이 있음 |
| recurring pattern | 반복되는 패턴 | 표적 예시를 구성할 근거 |
| informal measurements | 비공식 계량 표현 | 그대로 보존할 원문 값 |
| invents specific amounts | 구체적인 양을 지어냄 | 근거 없는 수치 변환 방지 |
| extracting them verbatim | 원문 그대로 추출 | 기대 의미 동작 |

**한 줄 정답 판단 공식:** 반복 교정 패턴 + 기대 동작 명확 → 대표 Few-shot으로 원문 보존 규칙 시연.

**오답 함정:** 스키마 분류 필드를 추가하는 것만으로 의미 추출 규칙이 해결되지 않는다.

---

### Q12 · Original No. 044

내 답: **A** / 정답: **C**

**English Original Question**

You are building a customer support resolution agent using the Claude Agent SDK. The agent handles high-ambiguity requests like returns, billing disputes, and account issues. It has access to your backend systems through custom Model Context Protocol (MCP) tools (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`). Your target is 80%+ first-contact resolution while knowing when to escalate.

Production logs show that when the agent handles complex billing disputes requiring 6+ tool calls, it sometimes exhausts its `max_turns` limit after gathering data but before completing resolution or escalating. The team's goal is to guarantee that every customer interaction ends with either a completed resolution or a human handoff, regardless of how the agent loop terminates.

Which approach achieves this guarantee?

**English Options**

A. Implement a pre-tool-use hook that counts tool invocations and terminates the loop with an automatic escalation once the agent reaches 80% of its `max_turns` limit.

B. Split the workflow into two sequential agent invocations—a first agent gathers information via `get_customer` and `lookup_order`, then a second agent receives that data and handles `process_refund` or `escalate_to_human`, each with separate turn budgets.

C. Add orchestration-layer code that checks the agent's outcome after each loop termination—if the loop ended without a completed resolution or escalation, programmatically call `escalate_to_human` with the accumulated conversation context and tool results.

D. Add system prompt instructions telling the agent to call `escalate_to_human` with a summary of its findings whenever it determines it cannot complete resolution within its remaining actions.

**한국어 상세 해설 (원본 기반 및 보충 선택지 비교)**

- 실제 요구: max_turns 또는 다른 종료 원인에 관계없이 모든 상담이 resolved 또는 escalated로 끝나야 한다. 모델이 다음 도구를 호출할 턴이 없을 수 있다.
- C (정답): 호스트 오케스트레이션이 모든 실행 종료 후 업무 결과를 검사하고 resolved/escalated가 아니면 누적 컨텍스트를 포함한 인계 처리를 프로그램으로 호출한다. 실제 인계 성공 여부 확인 및 멱등·지속적 복구가 필요하다.
- A (사용자 선택 · 오답): 80%에서 조기 종료하는 훅은 다른 조기 실패, 취소, 런타임 오류, 비정상 종료를 포괄하지 못한다. 도구 호출 개수와 턴 수가 항상 동일하지도 않으며 정상 해결을 조기 중단할 수 있다.
- B (오답): 두 번의 실행으로 예산을 늘려도 두 번째 단계까지 어떤 이유로든 미완료될 가능성이 남는다.
- D (오답): 모델 프롬프트에 지시하더라도 모델 실행이 이미 종료되면 추가 도구 호출을 보장하지 못한다.
- 핵심 기술: 루프 종료 후 결과 보장 (Deterministic Terminal Recovery)

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| exhausts its `max_turns` limit | 턴 한도를 소진 | 후속 모델 호출 기회 없을 수 있음 |
| regardless of how the agent loop terminates | 에이전트 루프 종료 방식과 관계없이 | 모든 종료 경로를 포괄 |
| guarantee | 보장 | 결정론적 호스트 통제 |
| after each loop termination | 각 루프 종료 이후 | 실제 종료 결과 검사 |

**한 줄 정답 판단 공식:** 모든 종료 경로에서 업무 결과 보장 → 호스트가 종료 상태 검사 → 미완료 시 프로그램으로 인계.

**오답 함정:** max_turns 자체가 업무 성공이 아니며 80% 훅도 모든 종료 경로를 막지 못한다.

---

### Q13 · Original No. 046

내 답: **D** / 정답: **A**

**English Original Question**

Your automated review generates many findings per pull request, but developer feedback shows that roughly half are dismissed as “not worth addressing.” Analysis reveals that dismissed findings are often technically accurate but involve minor style preferences or patterns that are acceptable in your codebase. Before adding infrastructure complexity, what prompt-design change could most effectively reduce dismissals while maintaining the detection of genuine issues?

**English Options**

A. Add explicit criteria defining which issues to report, such as bugs and security defects, and which issues to skip, such as minor style preferences and accepted local patterns.

B. Implement a secondary classification model that filters Claude's findings according to predicted developer acceptance.

C. Ask Claude to rate every finding's confidence from 1 to 10 and include only findings rated 8 or higher.

D. Append instructions telling Claude to “only report findings you are highly confident are genuine problems.”

**한국어 상세 해설 (원본 기반 및 보충 선택지 비교)**

- 실제 요구: 지적은 기술적으로 정확하지만 가치가 낮은 스타일 선호와 허용된 패턴에 대한 것이 많다. 추가 인프라 없이 실제 결함 탐지를 유지하면서 불필요한 보고를 줄인다.
- A (정답): 실제 버그·보안 결함은 보고하고 사소한 스타일과 로컬 허용 패턴은 건너뛰라는 구체적인 포함·제외 기준을 제시한다.
- D (사용자 선택 · 오답): 높은 확신도만 요구하면 기술적으로 정확한 저가치 지적이 그대로 남고 실제 결함까지 누락될 수 있다.
- B (오답): 보조 분류기는 인프라 복잡성을 추가하며 프롬프트 차원에서 먼저 해결하라는 제약에 맞지 않는다.
- C (오답): 확신도가 높다고 지적이 조치할 가치가 높은 것은 아니다. 8점 이상만 남겨도 정확하지만 쓸모없는 스타일 지적은 남을 수 있다.
- 핵심 기술: 명시적 보고 기준 (Explicit Reporting Criteria / Actionability)

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| not worth addressing | 조치할 가치가 없음 | actionability 문제 |
| technically accurate | 기술적으로 정확함 | 확신도·정확성 문제와 구분 |
| minor style preferences | 사소한 스타일 선호 | 명시적 제외 대상 |
| before adding infrastructure complexity | 인프라 복잡성 추가 전 | 프롬프트 설계 변경 우선 |

**한 줄 정답 판단 공식:** 정확하지만 조치 가치 낮은 지적 → 구체적 포함·제외 보고 기준 → 실제 버그 유지.

**오답 함정:** Confidence threshold는 Actionability를 대신하지 못한다.

---

### Q14 · Original No. 076

내 답: **A** / 정답: **B**

**English Original Question**

You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports.

After the web-search and document-analysis subagents complete their tasks, the coordinator needs to spawn the synthesis subagent to synthesize the findings.

What is the correct approach for providing the synthesis subagent with the information it needs?

**English Options**

A. Provide the subagent with tool definitions that allow it to request outputs from other subagents through callbacks.

B. Include the complete findings from both subagents directly in the synthesis subagent's prompt.

C. Spawn the subagent with only a brief task description, relying on automatic context inheritance from the coordinator.

D. Pass reference identifiers and configure the subagent with read access to a shared memory store where the other subagents deposited their results.

**한국어 상세 해설 (원본 기반 및 보충 선택지 비교)**

- 실제 요구: 검색 및 분석 작업이 완료되었다. 독립적으로 호출되는 종합 서브에이전트가 결과와 근거를 실제 입력으로 받게 해야 한다.
- B (정답): 두 서브에이전트의 발견 결과를 코디네이터가 종합 서브에이전트 프롬프트에 명시적으로 전달한다. 필요한 출처와 근거를 보존한다. 큰 결과는 충분한 요약 또는 명시적 산출물 인계로 처리 가능하다.
- A (사용자 선택 · 오답): 다른 서브에이전트의 결과를 콜백으로 가져오는 도구를 새로 만들 수는 있으나 그 기능이 기본적으로 존재한다는 전제가 없다. 이미 코디네이터가 결과를 받았으므로 추가 복잡성보다 직접 전달이 적합하다.
- C (오답): 서브에이전트는 독립적 컨텍스트이므로 부모나 형제의 이력을 자동 상속한다고 가정하면 정보가 유실된다.
- D (오답): 파일이나 메모리 기반 공유는 별도로 설계된 저장소와 조회 권한·계약이 있을 때 유효하다. 원문 상황에 그런 인프라가 주어지지 않았으므로 직접 전달이 가장 적합하다.
- 핵심 기술: 명시적 컨텍스트 전달 (Explicit Context Passing / Context Isolation)

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| subagents complete their tasks | 서브에이전트가 작업 완료 | 선행 산출물 존재 |
| spawn the synthesis subagent | 종합 서브에이전트를 생성 | 새 컨텍스트의 호출 |
| information it needs | 필요한 정보 | 명시적 입력 전달 |
| automatic context inheritance | 자동 컨텍스트 상속 | 잘못된 가정 |

**한 줄 정답 판단 공식:** 선행 subagent findings → coordinator 수집 → 종합 subagent prompt에 명시적 전달.

**오답 함정:** 자동 상속·별도 콜백·가정된 공유 저장소가 기본 동작인 것으로 착각 금지.

---

### Q18 · Original No. 153

내 답: **B** / 정답: **D**

**English Original Question**

You are building a structured data extraction system using Claude. The system extracts information from unstructured documents, validates the output using JavaScript Object Notation (JSON) schemas, and maintains high accuracy. It must handle edge cases gracefully and integrate with downstream systems.

After your daily batch of 10,000 documents completes, 300 documents (3%) fail with `context_length_exceeded` errors. The results file identifies each failure by `custom_id`.

What is the most cost-effective approach to process these failures?

**English Options**

A. Resubmit the entire 10,000-document batch using a model tier with a larger context window.

B. Reprocess the entire batch with prompt caching enabled to reduce the cost of retrying requests with identical system prompts.

C. Increase the `max_tokens` parameter for the 300 failed documents and resubmit them in a new batch.

D. Resubmit only the 300 failed documents after chunking them into smaller pieces, and then combine the partial extractions.

**한국어 상세 해설 (원본 기반 및 보충 선택지 비교)**

- 실제 요구: 10,000개 문서 중 300개만 컨텍스트 길이 오류로 실패했다. custom_id가 제공되므로 성공한 요청의 재처리를 피하고 실패 원인을 해결해야 한다.
- D (정답): custom_id로 실패한 300건만 식별하여 의미 있는 단위로 청킹하고 재제출한다. 각 부분 결과를 검증한 뒤 문서 ID 기준으로 병합하고 중복을 제거한다.
- B (사용자 선택 · 오답): Prompt Caching은 같은 입력 접두부 재사용 비용을 줄이는 방법이지 컨텍스트 길이 상한을 늘리지 않는다. 전체 배치를 재처리할 이유도 없다.
- A (오답): 더 큰 컨텍스트 모델은 일부 실패에 도움될 수 있지만 성공한 9,700건까지 전량 재제출하면 비용 낭비다.
- C (오답): max_tokens는 최대 생성 출력량을 제어하며 입력 및 전체 컨텍스트 한도 초과를 해결하지 않는다. 늘리면 요청 예산이 더 커질 수 있다.
- 핵심 기술: 선택적 배치 복구와 컨텍스트 분할 (Selective Batch Recovery / Chunking)

**시험 영어 핵심 표현**

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| 300 documents (3%) fail | 300건, 3% 실패 | 성공한 97% 유지 |
| context_length_exceeded | 컨텍스트 길이 초과 | 문서 분할 필요 |
| identifies each failure by `custom_id` | custom_id로 각 실패 식별 | 실패 요청만 재처리 |
| most cost-effective | 비용 대비 가장 효과적 | 재처리 비용 최소화 |
| chunking them into smaller pieces | 더 작은 조각으로 분할 | 입력 한도 해결 |

**한 줄 정답 판단 공식:** 부분 배치 실패 + custom_id + context_length_exceeded → 실패 건만 청킹·재제출 → 부분 결과 병합.

**오답 함정:** 캐싱이나 max_tokens 증가는 컨텍스트 길이 상한을 확장하지 못한다.

## 세트별 쪽집게

| 영어 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 No. |
|---|---|---|---|---:|
| original terms and later amendments; no indication of which applies | 원래 조건과 후속 수정 계약; 어느 조건이 적용되는지 표시 없음 | 계약 변경으로 여러 값 존재 → 복수 값 + 출처 위치 + 발효일 → 적용 기준에 맞는 값 선택. | latest만 선택·이전 조항 삭제·수동 검토만 추가하면 이력 및 적용 근거 부족. | 35 |
| recent statistics; may show growth over time | 최근 통계; 시간 경과에 따른 증가일 수 있음 | 서로 다른 시점의 수치 → 발행일 + 측정 기간 + 비교 가능성 확인 → 변화인지 모순인지 판단. | 최신 값이 있다고 오래된 자료를 폐기하지 않는다. | 142 |
| low-value; trivial assertions | 가치가 낮은; 사소한 단언 | 팀 표준 미반영 + in the first place → CLAUDE.md 기준과 대표 예시를 생성 전에 제공. | 사후 점수화·커버리지 필터는 생성 자체의 개선과 다르다. | 62 |
| human reviewers have corrected; recurring pattern | 리뷰어가 수정했다; 반복되는 패턴 | 반복 교정 패턴 + 기대 동작 명확 → 대표 Few-shot으로 원문 보존 규칙 시연. | 스키마 분류 필드를 추가하는 것만으로 의미 추출 규칙이 해결되지 않는다. | 59 |
| exhausts its `max_turns` limit; regardless of how the agent loop terminates | 턴 한도를 소진; 에이전트 루프 종료 방식과 관계없이 | 모든 종료 경로에서 업무 결과 보장 → 호스트가 종료 상태 검사 → 미완료 시 프로그램으로 인계. | max_turns 자체가 업무 성공이 아니며 80% 훅도 모든 종료 경로를 막지 못한다. | 44 |
| not worth addressing; technically accurate | 조치할 가치가 없음; 기술적으로 정확함 | 정확하지만 조치 가치 낮은 지적 → 구체적 포함·제외 보고 기준 → 실제 버그 유지. | Confidence threshold는 Actionability를 대신하지 못한다. | 46 |
| subagents complete their tasks; spawn the synthesis subagent | 서브에이전트가 작업 완료; 종합 서브에이전트를 생성 | 선행 subagent findings → coordinator 수집 → 종합 subagent prompt에 명시적 전달. | 자동 상속·별도 콜백·가정된 공유 저장소가 기본 동작인 것으로 착각 금지. | 76 |
| 300 documents (3%) fail; context_length_exceeded | 300건, 3% 실패; 컨텍스트 길이 초과 | 부분 배치 실패 + custom_id + context_length_exceeded → 실패 건만 청킹·재제출 → 부분 결과 병합. | 캐싱이나 max_tokens 증가는 컨텍스트 길이 상한을 확장하지 못한다. | 153 |

### 헷갈리는 개념 비교

- 35 vs 142: 둘 다 출처/시간 메타데이터 보존. 계약 amendment는 복수 값·effective date·source location; 시계열 통계는 publication date·data-collection period·비교 가능성.
- 62 vs 46: 생성 자체 개선(in the first place)은 CLAUDE.md 테스트 기준과 fixture 및 대조 예시, 기술적으로 맞지만 낮은 가치의 리뷰는 명시적 report/skip 기준. 1세트 81처럼 이미 실제 문제를 보고하지 않는 억제 정책이면 넓게 탐지하고 후단 필터링. Confidence와 actionability 구분.
- 59: recurring correction pattern / informal measurement / verbatim → 원문 보존을 대표 few-shot으로 시연. schema 타입 추가나 단순 후처리만으로 의미 규칙 미해결.
- 44: max_turns와 실제 완료 상태를 구분. 종료 후 호스트가 resolved/escalated 여부 검증; 미완료를 프로그램으로 이관. 22번 임계값 위반의 실행 전 차단 훅과 구별.
- 76: 종합 서브에이전트는 독립 컨텍스트. 코디네이터가 관련 선행 결과를 명시적으로 전달. 같은 세트 67은 정답으로 유사 개념의 응용 문제에서 불일치 관측.
- 153 vs 1세트 111: context_length_exceeded → 입력 문서 청킹; max_tokens truncated → 출력량을 줄이는 작업 분할; prompt caching은 컨텍스트 한도 확장 아님. 배치 custom_id가 있으면 실패 건만 재처리.

### 반복 오답 분석

- 과거 정규 모의고사에서도 오답인 동일 번호 **44, 76**. 둘 다 순차에서도 오답. 76은 2차 2세트 모든 재시험에서 오답이었던 우선 복습 항목.
- 과거 정규 모의고사 정답→이번 오답 **35, 62, 153**.
- 과거 정규 모의고사 오답→이번 정답 **65, 129**.
- 이번 회차에서 처음 정규 모의 응시한 문항 중 오답: 142(순차 X), 59(순차 O), 46(순차 O).
- 동일 원본 20문항 순차 10/20 → 이번 12/20. 순차 정답 유지 7 (88,65,85,124,67,63,72), 개선 5 (168,129,101,19,28), 재오답 3 (59,46,153), 반복 오답 5 (35,142,62,44,76).
- 이전 1·2차 중복 번호 13문항: 이전 9/13 → 이번 8/13. 동일 문구 유사 문항 85/28 포함에 유의. 학습자의 실제 사고 과정 및 장기 지식 이해를 단정하지 않음.

### 시험 직전 암기 문장

- **Amendment → preserve multiple values with source and effective date.**
- **Temporal difference → publication date + data-collection period.**
- **In the first place → fix instructions before generation.**
- **Recurring semantic pattern → targeted few-shot examples.**
- **Regardless of how the loop terminates → host-level outcome check + fallback escalation.**
- **Technically accurate but not worth addressing → explicit report/skip criteria, not confidence.**
- **Subagent needs findings → explicitly pass the context.**
- **Context length exceeded + custom_id → retry only failed documents after chunking, then merge.**

## 다음

3차 3세트 [고정 영어 원문 20문항](2026-12-17-set.json) 미응시. 2세트 오답 재시험은 정규 점수에 포함하지 않는다.
