# 3차 모의고사 2세트 — 오답 8문항 재시험 1회 (2026-12-17 KST)

- 출제 기준: [3차 2세트 정규 채점 기록](2026-12-17-batch-02-result.md)의 오답 8문항, 기존 순서 유지.
- 원본 번호: 35,142,62,59,44,46,76,153.
- 제출 답안: 1.B 2.A 3.D 4.B 5.C 6.B 7.A 8.D
- 재시험 **6/8 (75%)**, 개선 6개, 남은 오답 2개.
- 정규 2세트 12/20, 3차 누적 22/40 유지. 1세트 오답 재시험 9/10 별도. 정규 결과와 합산하지 않음.

## 채점표

| R | SET 2 Q | 원본 No. | 최초 답 | 재시험 답 | 정답 | 결과 |
|---|---:|---:|---|---|---|---|
| 01 | 1 | 35 | D | B | B | O |
| 02 | 7 | 142 | C | A | A | O |
| 03 | 8 | 62 | A | D | D | O |
| 04 | 11 | 59 | D | B | B | O |
| 05 | 12 | 44 | A | C | C | O |
| 06 | 13 | 46 | D | B | A | X |
| 07 | 14 | 76 | A | A | B | X |
| 08 | 18 | 153 | B | D | D | O |

## 남은 오답 상세 해설

### R06 · Original No. 046 (SET 2 Q13)

최초 답 D / 재시험 답 **B** / 정답 **A**

**English Original Question**

Your automated review generates many findings per pull request, but developer feedback shows that roughly half are dismissed as “not worth addressing.” Analysis reveals that dismissed findings are often technically accurate but involve minor style preferences or patterns that are acceptable in your codebase. Before adding infrastructure complexity, what prompt-design change could most effectively reduce dismissals while maintaining the detection of genuine issues?

**English Options**

A. Add explicit criteria defining which issues to report, such as bugs and security defects, and which issues to skip, such as minor style preferences and accepted local patterns.

B. Implement a secondary classification model that filters Claude's findings according to predicted developer acceptance.

C. Ask Claude to rate every finding's confidence from 1 to 10 and include only findings rated 8 or higher.

D. Append instructions telling Claude to “only report findings you are highly confident are genuine problems.”

**한국어 상세 해설 (원본 ko.explanation 기반 및 보충 선택지 비교)**

- 요구사항: 정확한 지적도 팀에 조치 가치가 낮으면 기각될 수 있다. 문제는 추가 인프라 없이 프롬프트 설계만 바꾸어 불필요한 지적을 줄이면서 실제 결함 탐지를 유지하라는 것이다.
- A (정답): 명확한 포함/제외 기준으로 실제 버그·보안 결함 등을 보고하고 사소한 스타일 및 허용된 패턴은 제외하도록 한다. 생성 단계에서 직접 원인을 해결한다.
- B (재시험 선택 · 오답): 보조 분류 모델을 추가하면 모델 호출과 분류 인프라가 필요하다. Before adding infrastructure complexity 및 prompt-design change라는 명시된 제약을 위반한다. 사후 필터는 기존 보고 기준 자체의 불명확성도 해결하지 못한다.
- C (오답): Confidence 8점 이상만 남겨도 기술적으로 정확하지만 조치할 가치가 없는 지적은 남을 수 있고 불확실하지만 실제 결함인 후보는 누락될 수 있다.
- D (오답): 정확성 및 확신도와 조치 가치가 다르다. 높은 확신도만 요구하는 추상적 지시는 팀의 어떤 패턴이 허용되는지 알려주지 않는다.
- 핵심 개념: 명시적 보고 기준 (Explicit Reporting Criteria / Actionability)

| 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| not worth addressing | 조치할 가치가 없는 | Actionability 부족 |
| technically accurate | 기술적으로 정확함 | 정확성/확신도 문제와 구별 |
| Before adding infrastructure complexity | 인프라 복잡성을 추가하기 전에 | 별도 모델이나 추가 파이프라인을 제외 |
| prompt-design change | 프롬프트 설계 변경 | 정답의 해결 범위 |
| while maintaining the detection of genuine issues | 실제 문제 탐지를 유지하면서 | 실제 결함까지 일괄 숨기면 안 됨 |

**한 줄 정답 판단 공식:** 기술적으로 맞지만 가치 낮은 지적 + 프롬프트 변경만 요구 → explicit report/skip criteria.
**오답 함정:** Secondary classification model은 추가 인프라, confidence threshold는 조치 가치 분류를 대신하지 못한다.

---

### R07 · Original No. 076 (SET 2 Q14)

최초 답 A / 재시험 답 **A** / 정답 **B**

**English Original Question**

You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports.

After the web-search and document-analysis subagents complete their tasks, the coordinator needs to spawn the synthesis subagent to synthesize the findings.

What is the correct approach for providing the synthesis subagent with the information it needs?

**English Options**

A. Provide the subagent with tool definitions that allow it to request outputs from other subagents through callbacks.

B. Include the complete findings from both subagents directly in the synthesis subagent's prompt.

C. Spawn the subagent with only a brief task description, relying on automatic context inheritance from the coordinator.

D. Pass reference identifiers and configure the subagent with read access to a shared memory store where the other subagents deposited their results.

**한국어 상세 해설 (원본 ko.explanation 기반 및 보충 선택지 비교)**

- 요구사항: 검색 및 문서 분석이 끝났는데 이제 종합 에이전트를 새로 호출한다. 무엇을 실행할지 이전 결과에 필요한 근거를 확보해 넘기는 것이 핵심.
- B (정답): 코디네이터가 두 에이전트 결과를 모아 종합 에이전트의 프롬프트에 명시적으로 넣는다. 각 결과와 출처·근거를 전달하고 필요한 제약 및 산출물을 정의한다. 큰 결과는 충분한 요약 또는 명시적 산출물 인계 방식을 사용할 수 있다.
- A (재시험 선택 · 오답): 콜백으로 다른 에이전트 결과를 받는 새 도구는 별도로 설계한 구현 방식이다. 기본 동작으로 주어지지 않았고 이미 코디네이터가 확보한 결과를 전달하는 데 불필요한 작업을 추가한다.
- C (오답): 서브에이전트는 독립 컨텍스트이므로 코디네이터의 대화 기록이나 형제 에이전트 결과를 기본적으로 자동 상속한다고 가정할 수 없다.
- D (오답): 이러한 방식은 공유 저장소가 실제로 구성되고 접근 계약이 명시된 경우 사용할 수 있지만 문제에는 그런 인프라가 주어지지 않았다. 직접 전달이 더 적합하다.
- 핵심 개념: 명시적 컨텍스트 전달 (Explicit Context Passing / Context Isolation)

| 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| subagents complete their tasks | 서브에이전트가 작업을 완료 | 선행 산출물이 이미 존재 |
| spawn the synthesis subagent | 종합 서브에이전트 호출 | 별도의 실행 컨텍스트 |
| information it needs | 필요한 정보 | 호출 프롬프트에 실제 입력 필요 |
| directly in the synthesis subagent's prompt | 종합 서브에이전트 프롬프트에 직접 | 명시적 전달 방식 |
| automatic context inheritance | 자동 컨텍스트 상속 | 기본 동작으로 가정 금지 |

**한 줄 정답 판단 공식:** 선행 agent 결과 완료 → coordinator 수집 → 다음 subagent prompt에 명시적으로 전달.
**오답 함정:** Callback·공유 저장소는 별도 설계가 필요하고 자동 상속은 가정할 수 없다.


## 영어 단서 쪽집게

| 원본 | 실제 영어 단서 | 정답 판단 |
|---:|---|---|
| 46 | technically accurate, not worth addressing, Before adding infrastructure complexity, prompt-design change | explicit report/skip criteria; 높은 confidence나 추가 분류 모델이 아님 |
| 76 | subagents complete their tasks, spawn the synthesis subagent, information it needs | coordinator가 확보한 선행 결과를 새 서브에이전트의 프롬프트에 직접 명시 |

### 비교

- 46: 정확한 결과가 낮은 조치 가치로 기각되는 경우 → 명시적 보고 기준. 81처럼 실제 문제를 보고하지 않는 억제 지시가 원인이면 넓게 탐지 후 검증·필터링한다. 148처럼 기각 원인 분석 목적이면 detected_pattern을 구조화한다.
- 76: 코디네이터가 이미 결과를 가진 상황에서 불필요한 조회 도구를 새로 구성할 필요 없이 입력으로 전달한다. 67번 유사 전달 문제는 이번 2세트 정답이므로 문제 조건을 일관되게 적용하는 연습이 필요하다.

### 반복 오답

- 개선 35/142/62/59/44/153. 44번은 이전 순차·1차·3차 정규 오답 이후 이번 정답.
- 46번 D→B 오답: 두 번 모두 명시적 보고 기준을 선택하지 않음. 이번에는 특히 프롬프트 변경/인프라 제약을 확인해야 한다.
- 76번 A→A 오답: 순차, 2차 정규 및 해당 세트 재시험 4회, 3차 정규와 이번 재시험에서 계속 오답. 최우선 복습. 실제 사고 과정은 단정하지 않음.
- 동일 문항 재시험의 개선은 관측 결과이며 새로운 문제 적용이나 공식 합격률로 해석하지 않는다.

### 암기 문장

**Technically accurate but not worth addressing → explicit reporting criteria.**

**Subagent findings → coordinator → directly pass the context.**

다음: 3차 정규 모의고사 3세트(미응시) 또는 남은 오답 복습. 기존 성적 불변.
