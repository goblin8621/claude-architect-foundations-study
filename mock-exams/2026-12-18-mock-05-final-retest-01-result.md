# 5차 모의고사 전체 오답 15문항 재시험 1차 결과 — 2026-12-18 KST

- [5차 정규 결과](2026-12-18-mock-05-exam-result.md)의 오답 번호 15개와 제출 순서 일치 확인. 원본 문제은행 JSON의 `answer` 필드 기준 채점.
- **12/15 (80.0%), 교정 12개, 남은 오답 3개(155/26/99).**
- 정규 5차 45/60 (75.0%) 및 정규 1~5차 합산 194/300 (64.7%) 불변. 기존 순차 풀이 및 정규·재시험 기록을 덮어쓰지 않는다.

## 1. 전체 정오표

원본 번호 순서: 100, 79, 169, 76, 56, 48, 161, 142, 85, 2, 155, 26, 134, 99, 150.

제출 답안: 1.A 2.A 3.B 4.B 5.C 6.C 7.A 8.A 9.C 10.A 11.C 12.C 13.C 14.B 15.A.

| 재시험 Q | 원본 번호 | 제출 답안 | 정답 | 결과 |
|---:|---:|:---:|:---:|:---:|
| 01 | 100 | A | A | O |
| 02 | 79 | A | A | O |
| 03 | 169 | B | B | O |
| 04 | 76 | B | B | O |
| 05 | 56 | C | C | O |
| 06 | 48 | C | C | O |
| 07 | 161 | A | A | O |
| 08 | 142 | A | A | O |
| 09 | 85 | C | C | O |
| 10 | 2 | A | A | O |
| 11 | 155 | C | B | X |
| 12 | 26 | C | A | X |
| 13 | 134 | C | C | O |
| 14 | 99 | B | A | X |
| 15 | 150 | A | A | O |

## 2. 남은 오답 영어 원문 및 상세 해설

### Q11 · Original No. 155

**내 답: C / 정답: B** — Few-shot Examples / Generalization

**English Original Question**

You are integrating Claude Code into your Continuous Integration/Continuous Deployment (CI/CD) pipeline. The system runs automated code reviews, generates test cases, and provides feedback on pull requests. You need to design prompts that provide actionable feedback and minimize false positives.

After deploying automated code review, developers report that approximately 35% of findings are false positives following consistent patterns: style suggestions that contradict team conventions, security warnings for patterns that are safe in the deployment environment, and performance suggestions that would degrade this particular use case.

You want to reduce false positives while enabling the model to generalize its judgment to novel code patterns it has not seen before.

Which approach is most effective?

**English Options**

A. Create a comprehensive specification of every pattern that must not be flagged and include the complete document in the system prompt.

B. Include few-shot examples containing annotated code snippets that distinguish acceptable project patterns from genuine issues in each category.

C. Use keyword-based post-processing to remove findings containing terms such as “convention,” “context-dependent,” or “trade-off.”

D. Add general instructions telling Claude to be conservative and report only definite issues.

**한국어 상세 해설**

- 문제의 핵심 요구사항: 약 35%의 오탐이 일정한 유형으로 발생한다. 처음 보는 코드에도 판단 기준을 일반화할 수 있어야 한다.
- 정답 B가 맞는 이유: B는 허용된 프로젝트 패턴과 실제 이슈를 구분하는 주석 달린 코드를 카테고리별로 제공한다. 경계 사례와 이유를 보여 주면 모델은 특정 단어가 아니라 코드와 실행 컨텍스트에 기반하여 새로운 패턴을 판단하도록 유도된다.
- 내가 선택한 C가 틀린 이유: C는 convention, context-dependent, trade-off 등 고정 문자열이 등장하면 제거한다. 진짜 결함의 설명에도 같은 단어가 있을 수 있고 새로운 표현의 오탐은 놓친다. 모델의 판단 기준을 개선하지 않는 사후 필터이며 정규 시험과 동일한 오답 선택이다.
- 나머지 선택지: A: 모든 금지 패턴 나열은 새로운 패턴 대응이 어렵고 관리 비용이 크다. D: 확실한 이슈만 보고하도록 하면 recall이 낮아져 실제 결함을 놓칠 수 있다.
- 혼동하기 쉬운 기술 개념: 반복 오탐 감소와 새로운 코드에 대한 일반화를 함께 요구하면 대표 사례와 판단 근거를 제시하는 few-shot을 고려한다. 키워드 필터와 구별한다.

**주목해야 할 영어 표현**

| 영어 원문 단서 | 한국어 의미 | 정답 판단 조건 |
|---|---|---|
| false positives following consistent patterns | 일정 유형의 반복 오탐 | 대표 사례를 만들 수 있음 |
| generalize its judgment | 판단 기준 일반화 | 고정 문자열 매칭이 아님 |
| novel code patterns it has not seen before | 이전에 보지 못한 새 코드 패턴 | 판단 경계를 예시로 학습 |

**한 줄 정답 판단 공식:** 반복 오탐 + 새 코드 유형 판단 일반화 → annotated few-shot examples

---

### Q12 · Original No. 026

**내 답: C / 정답: A** — Goal-oriented Delegation / Adaptability

**English Original Question**

You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports.

The coordinator provides detailed step-by-step instructions to the web-search subagent, specifying exact search queries, source priorities, and date filters. Production monitoring reveals three issues: (1) the subagent reports “insufficient results” rather than trying alternative approaches when the pre-specified searches fail, (2) research quality drops for emerging topics that do not match expected patterns, and (3) the subagent rarely surfaces valuable tangential sources.

What is the most effective way to improve subagent adaptability?

**English Options**

A. Specify research goals and quality criteria—coverage breadth, source diversity, and recency—rather than procedural steps, allowing the subagent to determine its search strategy.

B. Remove procedural details entirely, delegating with simple goals such as “research X thoroughly” and relying on the subagent's general capabilities.

C. Add explicit fallback directives to the detailed instructions: “If specified searches yield fewer than N results, attempt alternative query formulations before reporting failure.”

D. Implement a topic-classification step where the coordinator categorizes requests as “well-defined” or “exploratory” and uses different instruction styles for each category.

**한국어 상세 해설**

- 문제의 핵심 요구사항: 검색어·출처 우선순위·날짜를 세세하게 규정해 서브에이전트가 새로운 주제나 예상 밖의 자료에 적응하지 못한다. 성공 기준을 지키면서 검색 전략을 바꿀 수 있어야 한다.
- 정답 A가 맞는 이유: A는 목표와 품질 기준(커버리지, 출처 다양성, 최신성)을 명확하게 주면서 구체적인 검색 전략 선택은 위임한다. 미리 예상하지 못한 관련 용어·새 소스·추가 탐색 방향도 유연하게 선택할 수 있다.
- 내가 선택한 C가 틀린 이유: C는 지정 검색이 특정 결과 수 미만일 때 대체 쿼리를 쓰라는 fallback만 추가한다. 결과 수가 충분하지만 다양성이 낮거나 새로운 주제 및 인접 근거를 놓치는 문제까지 해결하지 못한다. 정규 시험의 D에서 C로 바뀌었으나 여전히 절차를 세세하게 규정한다.
- 나머지 선택지: B: 모호한 목표만 남기면 품질·범위 평가 기준이 사라진다. D: 주제를 분류하는 단계를 추가해도 고정 절차의 근본 문제가 남는다.
- 혼동하기 쉬운 기술 개념: 복구 조건 추가와 자율적인 목표지향 위임을 구별한다. Goal-oriented delegation은 결과 기준을 명확히 하고 전략 선택을 맡기는 방식이다.

**주목해야 할 영어 표현**

| 영어 원문 단서 | 한국어 의미 | 정답 판단 조건 |
|---|---|---|
| detailed step-by-step instructions | 세부 단계별 지시 | 과도한 절차 규정 |
| emerging topics | 새롭게 등장하는 주제 | 사전 검색 경로 확정 곤란 |
| subagent adaptability | 서브에이전트 적응성 | 목표와 품질 기준으로 위임 |

**한 줄 정답 판단 공식:** 고정 절차 + 새로운 주제에서 실패 → research goals and quality criteria, 전략은 서브에이전트 결정

---

### Q14 · Original No. 099

**내 답: B / 정답: A** — Focused Subagents / Context Isolation

**English Original Question**

You are building developer productivity tools using the Claude Agent SDK. The agent helps engineers explore unfamiliar codebases, understand legacy systems, generate boilerplate code, and automate repetitive tasks. It uses the built-in tools (Read, Write, Bash, Grep, Glob) and integrates with Model Context Protocol (MCP) servers.

An engineer asks your agent to identify untested code paths in a legacy payment processing module spanning 45 files. After reading the first 8 source files, the agent's responses are becoming noticeably less accurate—it's forgetting previously discussed code patterns and hasn't yet located all test files or traced critical payment flows.

What's the most effective approach to complete this investigation?

**English Options**

A. Spawn subagents to investigate specific questions (e.g., “find all test files for payment processing,” “trace refund flow dependencies”) while the main agent coordinates findings and preserves high-level understanding.

B. Clear context with `/clear`, then selectively re-read only the most critical files discovered so far, writing key findings to a scratchpad file that persists between context resets.

C. Switch to using Grep to search for specific function names instead of reading full files, reducing the content loaded into context for remaining exploration.

D. Document all current findings in a summary report, clear context completely, then use that report as the sole reference for continuing the investigation.

**한국어 상세 해설**

- 문제의 핵심 요구사항: 45개 파일 조사 중 8개만 읽었는데 정확도가 이미 저하되었고 테스트 파일 및 핵심 결제 흐름 탐색도 미완료다. 큰 조사 부담을 분리하여 마무리해야 한다.
- 정답 A가 맞는 이유: A는 테스트 파일 발견, 환불 경로 추적 등의 집중 하위 질문을 서브에이전트에게 위임한다. 별도 컨텍스트에서 필요한 근거를 조사하게 하고 메인 에이전트는 핵심 결과를 통합하여 전체 구조 이해를 유지한다.
- 내가 선택한 B가 틀린 이유: B는 /clear 뒤 주요 파일을 재독하고 scratchpad에 발견을 남긴다. 기억 보존에는 도움이 되지만 아직 조사가 크게 남은 상황에서는 초기화와 반복 작업을 일으키고 남은 조사 부담을 분리하지 못한다.
- 나머지 선택지: C: Grep은 탐색을 효율화하지만 검색만으로 아직 조사하지 않은 호출 흐름·테스트·분기를 모두 이해하기 어렵다. D: 요약만을 유일한 참조로 삼으면 세부 근거와 미발견 정보를 잃을 수 있다.
- 혼동하기 쉬운 기술 개념: 원본 150은 이미 탐색한 사실을 잊는 장기 세션→scratchpad; 원본 99는 대규모 미완료 조사 및 컨텍스트 부담→focused subagents. 전략을 조합할 수 있어도 이 문항에서는 가장 직접적인 방법을 고른다.

**주목해야 할 영어 표현**

| 영어 원문 단서 | 한국어 의미 | 정답 판단 조건 |
|---|---|---|
| spanning 45 files | 45개 파일에 걸침 | 큰 작업 범위 |
| responses are becoming noticeably less accurate | 응답 정확도가 눈에 띄게 낮아짐 | 컨텍스트 부담 |
| hasn't yet located all test files or traced critical payment flows | 테스트 파일과 핵심 흐름을 아직 찾지 못함 | 미완료 조사와 나눌 수 있는 하위 작업 |

**한 줄 정답 판단 공식:** 대형 미완료 조사 + 메인 컨텍스트 정확도 저하 → focused subagents + 메인 결과 통합

---

## 3. 남은 오답 쪽집게

| 영어 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 번호 |
|---|---|---|---|---:|
| false positives following consistent patterns / generalize its judgment / novel code patterns it has not seen before | 일정 유형의 반복 오탐 / 판단 기준 일반화 / 이전에 보지 못한 새 코드 패턴 | 반복 오탐 + 새 코드 유형 판단 일반화 → annotated few-shot examples | 키워드 기반 사후 제거 | 155 |
| detailed step-by-step instructions / emerging topics / subagent adaptability | 세부 단계별 지시 / 새롭게 등장하는 주제 / 서브에이전트 적응성 | 고정 절차 + 새로운 주제에서 실패 → research goals and quality criteria, 전략은 서브에이전트 결정 | 고정 fallback만 추가하거나 품질 기준까지 삭제 | 26 |
| spanning 45 files / responses are becoming noticeably less accurate / hasn't yet located all test files or traced critical payment flows | 45개 파일에 걸침 / 응답 정확도가 눈에 띄게 낮아짐 / 테스트 파일과 핵심 흐름을 아직 찾지 못함 | 대형 미완료 조사 + 메인 컨텍스트 정확도 저하 → focused subagents + 메인 결과 통합 | /clear와 재조사 또는 scratchpad만으로 조사 부담 해결 | 99 |

## 4. 교정 및 지속 복습 현황

- 교정 확인 12개: 100, 79, 169, 76, 56, 48, 161, 142, 85, 2, 134, 150.
- 원본 76/134는 정규 3회 오답이었으나 이번 재시험 정답. 특히 76은 기존 3차 미교정 목록에도 있었으므로 5차 재시험에서 최신 교정 확인으로 분류한다. 3차 재시험 기존 7/9 성적은 수정하지 않는다.
- 5차 정규 반복 오답 7개(76/56/48/161/142/26/134) 중 이번 6개 정답, 26만 잔여. 155는 정규와 동일한 C, 26은 D→C, 99는 C→B로 오답 선택 변경.
- 잔여 3개는 공통적으로 증상에 대한 사후 완화보다 요구사항과 원인에 직접 대응하는 설계가 필요하다. 일반화→대표 few-shot, 적응성→목표와 품질 기준, 대형 미완료 조사→focused subagents.
- 3차 미교정 97(모호한 timeout에서 idempotency key+status retrieval), 2차 지속 복습 145(ownership boundaries+shared event contract)는 이번 재시험에도 미출제. 5차 잔여 3개와 별도 지속 복습 대상이다.
- 이번 결과는 이미 노출된 문항의 오답 교정 확인이며, 새로운 문항에 대한 성적이나 공식 시험 합격 가능성과 구분한다.

## 5. 다음 복습

5차 잔여 오답 3문항: **155, 26, 99**. 별도 재시험 진행 전까지 미응시. 기존 미교정 97, 145는 필요 시 별도 복습한다. 정규 45/60 및 정규 누적 194/300 유지.
