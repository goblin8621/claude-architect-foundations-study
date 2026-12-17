# 3차 모의고사 — 전체 잔여 오답 9문항 최종 재시험 1회 (2026-12-17 KST)

- 출제 기준: [3차 정규 60문항](2026-12-17-exam-result.md), [1세트 오답 재시험](2026-12-17-batch-01-retest-01-result.md), [2세트 오답 재시험](2026-12-17-batch-02-retest-01-result.md). 남은 9개 고유 원본 번호를 명시된 순서대로 출제, 원본 JSON answer 기준 채점.
- 원본 번호: 111, 46, 76, 141, 157, 74, 97, 139, 127.
- 제출: 1.A 2.A 3.A 4.A 5.D 6.C 7.A 8.C 9.C.
- **7/9 (77.8%)**, 7개 개선, 2개 오답(76/97). 3차 정규 오답 24개 중 22개 교정 확인(91.7%). 재시험은 정규 성적 36/60 및 1·2·3차 합산 108/180을 변경하지 않는다.

## 일괄 채점

| R | 원본 No. | 정규 답 | 이전 재시험 | 이번 재시험 | 정답 | 결과 |
|---:|---:|---|---|---|---|---|
| 01 | 111 | D | C | A | A | O |
| 02 | 46 | D | B | A | A | O |
| 03 | 76 | A | A | A | B | X |
| 04 | 141 | C | — | A | A | O |
| 05 | 157 | B | — | D | D | O |
| 06 | 74 | B | — | C | C | O |
| 07 | 97 | C | — | A | B | X |
| 08 | 139 | B | — | C | C | O |
| 09 | 127 | A | — | C | C | O |

## R03 · Original No. 076

내 답 **A** / 정답 **B**

**English Original Question**

You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports.

After the web-search and document-analysis subagents complete their tasks, the coordinator needs to spawn the synthesis subagent to synthesize the findings.

What is the correct approach for providing the synthesis subagent with the information it needs?

**English Options**

A. Provide the subagent with tool definitions that allow it to request outputs from other subagents through callbacks.

B. Include the complete findings from both subagents directly in the synthesis subagent's prompt.

C. Spawn the subagent with only a brief task description, relying on automatic context inheritance from the coordinator.

D. Pass reference identifiers and configure the subagent with read access to a shared memory store where the other subagents deposited their results.

**한국어 상세 해설**

- 실제 요구: 이미 완료된 웹 검색 및 문서 분석의 발견 내용을, 새로 생성할 synthesis subagent가 종합·인용할 수 있도록 제공하는 방법.
- B (정답): 코디네이터가 두 작업의 결과·관련 근거·출처를 수집하고 종합 에이전트의 프롬프트에 직접 입력한다. 독립 컨텍스트에서 필요한 자료를 명시적으로 받으면 재조회나 자동 문맥 상속에 의존하지 않는다. 방대한 결과라면 필요한 근거를 보존한 요약 또는 명시적 파일 인계도 가능하나 이 문제에는 추가 저장소나 콜백이 필요하다는 조건이 없다.
- A (내 답): 콜백 기반 도구는 추가 통신 구조·도구 구현·호출 왕복이 필요하다. 이미 확보된 결과를 전달하는 간단한 요구에 불필요한 복잡성이며, 결과를 직접 전달하는 B가 가장 적합하다.
- C (오답): 서브에이전트 컨텍스트는 독립적이며 부모의 전체 대화 및 형제 도구 결과 자동 상속에 의존할 수 없다.
- D (오답): 공유 저장소 구조가 이미 존재하고 접근 권한 및 자료가 보장된 경우에는 설계 후보이지만 문제에는 그러한 전제가 없다. 추가 인프라 없이 이미 수집된 결과를 직접 전달하는 것이 더 직접적이다.
- 핵심: Context Isolation / Explicit Context Passing / Coordinator-managed handoff.

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| After the web-search and document-analysis subagents complete their tasks | 검색과 문서 분석 하위 에이전트 작업 완료 이후 | 결과가 이미 존재함 |
| spawn the synthesis subagent | 종합 하위 에이전트를 생성 | 새 독립 작업 컨텍스트 |
| providing the synthesis subagent with the information it needs | 종합 에이전트에게 필요한 정보를 제공 | 정확한 질문 목표는 정보 전달이지 새로운 통신 인프라 설계가 아님 |
| directly in the synthesis subagent's prompt | 종합 에이전트의 프롬프트에 직접 | 명시적 컨텍스트 전달 |

**한 줄 공식:** 선행 subagent 완료 → coordinator 결과 수집 → 필요한 발견·출처를 새 subagent prompt에 직접 전달.

**오답 함정:** callback이 유효할 수 있어도 필요하지 않으면 추가 인프라보다 직접적인 전달을 선택한다. 3차 정규 A, 1회 오답 재시험 A, 이번 A 반복. 2차 최초 A 및 4회 재시험(C/A/A/A) 모두 오답 확인. 순차 풀이에서도 오답.

## R07 · Original No. 097

내 답 **A** / 정답 **B**

**English Original Question**

A support agent calls `process_refund`. The backend times out after receiving the request, so the agent cannot determine whether the refund was created before the timeout occurred. A naive retry could issue a duplicate refund, but immediately escalating every timeout would unnecessarily reduce first-contact resolution.

What design change most safely enables recovery from this ambiguous outcome?

**English Options**

A. Retry the refund once after a short delay because a timeout is normally a transient infrastructure failure.

B. Use an idempotency key for the refund request and retrieve the status associated with that key before retrying.

C. Tell the customer that the refund has been submitted, then allow the backend reconciliation process to identify duplicate transactions later.

D. Escalate every refund timeout to a human agent before communicating any eligibility findings to the customer.

**한국어 상세 해설**

- 실제 요구: 요청 수신 후 발생한 타임아웃으로 환불 처리 여부가 불명확하다. 중복 환불을 예방하면서 가능한 자동 복구를 유지해야 한다.
- B (정답): 같은 논리적 환불 의도에 멱등성 키를 부여하고, 백엔드가 해당 키의 중복 실행을 방지하도록 설계한다. 재시도 전에 키의 처리 상태를 조회하며 완료이면 결과 안내, 안전하게 재시도할 수 있는 상태라면 동일 키로 재시도한다. 불확실한 상태가 지속되고 안전한 재시도가 보장되지 않으면 인계한다.
- A (내 답): 일시적 장애는 백오프 재시도가 도움이 될 수 있지만 이번 요청은 이미 서버가 수신했다. 첫 환불이 완료된 경우 동일 작업을 새 환불로 실행할 수 있다. 지연 후 한 번만 재시도하더라도 중복 위험은 남는다.
- C (오답): 완료·접수 상태가 검증되지 않았는데 제출됐다고 안내하고 사후 대사에 의존한다. 중복 거래를 사전에 방지하지 못한다.
- D (오답): 모든 타임아웃을 즉시 사람에게 인계하면 안전하게 복구 가능한 사례도 놓친다. 최초 문의 해결률 목표와 충돌한다.
- 핵심: Ambiguous Outcome / Idempotency Key / Status Lookup / Safe Retry.

| 영어 원문 표현 | 한국어 의미 | 판단 역할 |
|---|---|---|
| after receiving the request | 서버가 요청을 수신한 이후 | 서버에서 처리했을 가능성 |
| cannot determine whether the refund was created | 환불 생성 여부 알 수 없음 | 실패가 확정되지 않음 |
| A naive retry could issue a duplicate refund | 단순 재시도는 중복 환불 가능 | 재실행 안전성 필요 |
| ambiguous outcome | 불명확한 결과 | 상태 확인 이후 복구 |
| before retrying | 재시도 이전 | 순서 제약 |

**한 줄 공식:** 상태 변경 요청 + 서버 수신 후 timeout + 처리 여부 불명확 → idempotency key + status lookup before retry.

**오답 함정:** timeout=실패라는 가정 금지. READ 같은 안전한 조회의 transient failure와 금융 거래 등 상태 변경 작업을 구분. 2차 정규 C, 3차 정규 C, 이번 A 모두 오답; 순차에서도 오답.

## 전체 24개 정규 오답 교정 현황

| 최초 세트 | 최초 Q | 원본 No. | 최초 답 | 정답 | 세트별 재시험 | 최종 9문항 재시험 | 최신 결과 |
|---:|---:|---:|---|---|---|---|---|
| 1 | 03 | 81 | D | B | B | — | O |
| 1 | 04 | 149 | B | A | A | — | O |
| 1 | 05 | 131 | A | D | D | — | O |
| 1 | 06 | 103 | C | A | A | — | O |
| 1 | 07 | 53 | B | C | C | — | O |
| 1 | 09 | 148 | A | B | B | — | O |
| 1 | 12 | 114 | B | D | D | — | O |
| 1 | 14 | 61 | B | A | A | — | O |
| 1 | 18 | 54 | D | B | B | — | O |
| 1 | 19 | 111 | D | A | C | A | O |
| 2 | 01 | 35 | D | B | B | — | O |
| 2 | 07 | 142 | C | A | A | — | O |
| 2 | 08 | 62 | A | D | D | — | O |
| 2 | 11 | 59 | D | B | B | — | O |
| 2 | 12 | 44 | A | C | C | — | O |
| 2 | 13 | 46 | D | A | B | A | O |
| 2 | 14 | 76 | A | B | A | A | X |
| 2 | 18 | 153 | B | D | D | — | O |
| 3 | 04 | 141 | C | A | — | A | O |
| 3 | 05 | 157 | B | D | — | D | O |
| 3 | 06 | 74 | B | C | — | C | O |
| 3 | 07 | 97 | C | B | — | A | X |
| 3 | 08 | 139 | B | C | — | C | O |
| 3 | 09 | 127 | A | C | — | C | O |

| 세트 | 최초 오답 | 교정 확인 | 남은 오답 |
|---|---:|---:|---|
| 1 | 10 | 10 | 없음 |
| 2 | 8 | 7 | 76 |
| 3 | 6 | 5 | 97 |
| 총합 | 24 | 22 (91.7%) | 2 |

- 이번 개선: 111(출력 잘림 분할), 46(명시적 보고 기준), 141(Direct Execution), 157(권한/지침/훅 분리), 74(출처 우선순위), 139(불필요한 위임 제거), 127(요약 인계).
- 3차 대상 재시험 응답 합산 22/27 (81.5%); 일부 번호가 반복되므로 이 정답률은 22/24 고유 오답 교정률과 별개다.
- 교정은 동일 원본 재시험에서 마지막으로 정답을 선택한 것을 의미하며, 새로운 문제의 일반화 능력이나 시험 합격률 보장이 아니다. 한국어 해설은 원본 해설과 선택지 조건 비교를 바탕으로 작성했고 답안만으로 실제 사고 원인을 단정하지 않는다.

## 마지막 두 문항 판별 암기표

| 원본 번호 | 영어 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 |
|---:|---|---|---|---|
| 76 | complete their tasks; spawn the synthesis subagent | 선행 작업 완료, 종합 에이전트 생성 | 수집 결과를 새 프롬프트에 명시 전달 | 이미 존재하는 근거에 콜백/공유 저장소 추가 |
| 97 | after receiving the request; cannot determine; duplicate refund; ambiguous outcome | 요청 수신 후 처리 여부 모름, 중복 환불 위험 | 멱등 키 + 상태 조회 후 안전한 재시도 | 단순 재시도·성공 단정·무조건 인계 |

다음 복습 추천: 76/97 두 문항만 재검증. 2차 별도 재시험 잔여 145(ownership boundaries)는 이번 3차 미출제이므로 교정됐다고 기록하지 않는다.
