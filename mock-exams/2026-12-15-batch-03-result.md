# 1차 모의고사 · 3세트 결과

- 예정일 2026-12-15 / 실제 응시·채점일 2026-12-16 (KST)
- 원본: [고정 출제 세트](2026-12-15-set.json), question-bank answer 필드
- 14/20 (70%), 오답 6. 2세트 대비 +2문항/+10%p. 전체 37/60 (61.7%), 오답 23. 목표 48/60 대비 11문항 부족.
- 제출 답안: 1.B 2.D 3.B 4.B 5.C 6.C 7.A 8.A 9.C 10.B 11.C 12.C 13.D 14.A 15.D 16.D 17.B 18.B 19.B 20.B
- 다음: 2차 모의고사 1세트, 0/20 제출, 종합 복습 후 진행.

| 세트 번호 | 원본 번호 | 제출 | 정답 | 정오 | 순차 풀이 정오 | 핵심 개념 |
|---|---:|:---:|:---:|:---:|:---:|---|
| Q01 | 27 | B | B | O | O | Parallel Agent Tool Calls |
| Q02 | 81 | D | B | X | O | Detection vs Filtering |
| Q03 | 80 | B | C | X | O | Role-tool Alignment / Least Privilege |
| Q04 | 78 | B | B | O | O | Claim-level Provenance / Context Handoff |
| Q05 | 126 | C | C | O | X | Agent Loop Limits / Budget |
| Q06 | 161 | C | A | X | X | Dependency-aware Parallelization |
| Q07 | 128 | A | A | O | O | Centralized Orchestrator-workers |
| Q08 | 94 | A | A | O | O | Evidence-gap Feedback Loop |
| Q09 | 42 | C | C | O | O | Structured Escalation Handoff |
| Q10 | 33 | B | C | X | O | Focused Prompts / Sectioning |
| Q11 | 47 | C | C | O | X | Dependency-aware Incremental Iteration |
| Q12 | 122 | C | B | X | O | Instructive Tool Error / Explicit Failure |
| Q13 | 157 | D | D | O | O | Permission / Preference / Hook |
| Q14 | 12 | A | A | O | X | Session Forking |
| Q15 | 162 | D | D | O | X | Task Complexity / Multi-phase Workflow |
| Q16 | 103 | D | A | X | O | Trust Boundary / Prompt Injection |
| Q17 | 143 | B | B | O | X | Bare Mode / System Prompt Extension |
| Q18 | 19 | B | B | O | X | System Prompt Replacement vs Extension |
| Q19 | 110 | B | B | O | X | Contrastive Few-shot Generalization |
| Q20 | 73 | B | B | O | O | Grep vs Glob |

## 원본 해설 중심 요약 및 추가 선택지 분석

### Q01 · 원본 27 — 정답 (B → B)
- **핵심:** Parallel Agent Tool Calls
- **해설:** B: 독립 웹 검색과 문서 분석을 같은 응답에 Agent tool_use 두 개로 발행, 런타임 병렬 실행 후 대응 결과를 종합. A: 개별 속도 개선뿐. C: 설명만으로 실제 호출 구조 보장 부족. D: 별도 코디네이터 쌍은 불필요한 복잡성.
- **영어 표현:** concurrently(동시에), independent(독립적), neither(어느 쪽도 아닌), fan-out(병렬 분기), aggregate(취합)

### Q02 · 원본 81 — 오답 (D → B)
- **핵심:** Detection vs Filtering
- **해설:** B: 탐지 시 발견 사항을 confidence/severity 태그와 함께 모두 출력한 뒤 다운스트림 정책으로 필터링. A: 같은 억제 프롬프트를 반복. C: 태그/구조 계약 보존 불명확. D: 추론을 늘려도 원래 보고 금지 지시 유지. 실제 후보·보고의 검증 기준은 별도 설계.
- **영어 표현:** suppressed findings(억제된 발견사항), genuine bugs(실제 결함), severity(심각도), confidence(신뢰도), deferring(뒤로 미루기), downstream filtering(후단 필터링)
- **가능한 오답 원인:** D는 발견 능력 향상과 발견한 내용을 보고하지 못하게 한 지시의 제거를 혼동했을 가능성.

### Q03 · 원본 80 — 오답 (B → C)
- **핵심:** Role-tool Alignment / Least Privilege
- **해설:** C: 역할 프롬프트는 전문화를 요구하나 전체 도구 권한이 그 전문 범위와 충돌. A: 컨텍스트 부족 관측 근거 없음. B: 도구 수 증가 부담은 가능하나 보편적 선택 임계값 근거 없음. D: 코디네이터 오라우팅으로 관측된 것이 아님. 각 역할에 필요한 도구만 제공.
- **영어 표현:** role descriptions(역할 설명), outside specialization(전문 영역 밖), conflict with(충돌), primary cause(주 원인), selection threshold(선택 임계값)
- **가능한 오답 원인:** B는 원본 25와 같은 역할·권한 충돌 대신 일반적 선택 복잡성을 선택.

### Q04 · 원본 78 — 정답 (B → B)
- **핵심:** Claim-level Provenance / Context Handoff
- **해설:** B: 3K 종합 초안과 주장별 URL·발췌문 출처 인덱스를 전달. A: 이름만으로 정확한 인용 불충분. C: 인용 사후 재구성은 원래 근거 유실 위험. D: 원시 120K+ 컨텍스트 전체는 과도.
- **영어 표현:** completeness(완전성), efficiency(효율), source index(출처 색인), key claims(핵심 주장), excerpts(발췌문)

### Q05 · 원본 126 — 정답 (C → C)
- **핵심:** Agent Loop Limits / Budget
- **해설:** C: claude -p에 --max-turns 및 --max-budget-usd를 동시에 지정해 내부의 독립적 턴/비용 상한 적용; 어느 상한에 도달해도 종료. A: 저렴한 모델은 단가 감소일 뿐 총량 상한 아님. B: 외부 timeout·모니터링은 요구된 내부 두 상한 아님. D: 권한 모드는 비용/턴 제한 아님. 한도 종료와 작업 완료는 구분.
- **영어 표현:** per-invocation caps(실행별 상한), abort(중단), enforced by(강제 주체), fixed iteration count(고정 반복 수), dollar amount(금액)

### Q06 · 원본 161 — 오답 (C → A)
- **핵심:** Dependency-aware Parallelization
- **해설:** A: URL과 무관한 웹 검색·내부 가이드 조회를 동시에 시작, 본문 조회는 실제 검색 결과 URL 확보 후. B: URL 미확정으로 입력 불완전. C: 독립 가이드 작업까지 순차화해 지연. D: URL 추측 금지. 의존성 그래프에 따라 병렬/순차를 혼합.
- **영어 표현:** dependency(의존성), requires(필요로 한다), minimize latency(지연 최소화), incomplete inputs(불완전 입력), infer(추론하다)
- **가능한 오답 원인:** C는 의존성이 있는 단계의 순차 실행과 독립 작업까지 순차 실행하는 것을 혼동했을 가능성.

### Q07 · 원본 128 — 정답 (A → A)
- **핵심:** Centralized Orchestrator-workers
- **해설:** A: 코디네이터가 독립 판례를 분할하여 병렬 서브에이전트에 맡기고 결과 집계·모니터링. B/C: 자체 하위 위임/재귀 계층은 가시성 및 추적 복잡도 증가. D: 큐도 구현 가능하지만 명시적인 코디네이터 통제보다 추가 인프라가 필요.
- **영어 표현:** subset(부분집합), preserving(보존하면서), monitor(모니터링), precedents(판례), spawn(생성·실행)

### Q08 · 원본 94 — 정답 (A → A)
- **핵심:** Evidence-gap Feedback Loop
- **해설:** A: 종합 결과가 밝힌 근거 부족 부분을 코디네이터가 표적 재위임하고 다시 종합, 중단 기준·근거 검증 유지. B: 제한점 표시만으로 완전성 개선 아님. C: 초기 검색 폭 증가가 특정 누락 해결 보장 아님. D: 전문 역할 경계 붕괴.
- **영어 표현:** unanswered(답하지 못한), gaps(공백), targeted queries(표적 질의), redelegate(재위임), research completeness(연구 완전성)

### Q09 · 원본 42 — 정답 (C → C)
- **핵심:** Structured Escalation Handoff
- **해설:** C: 고객 ID, 검증 원인, 금액·거래 ID, 수행 조치, 다음 권장 조치를 간결하게 구조화해 승인 담당자에게 인계. A: 전체 transcript는 과도한 재구성 비용. B: 일부 발췌와 원문만으로 상태·권장 조치 부족. D: 고객/거래 정보 및 수행 이력 부족.
- **영어 표현:** authorization limit(승인 한도), verified root cause(검증된 원인), actions attempted(시도한 조치), transcript(대화 기록), effective resolution(효과적인 해결)

### Q10 · 원본 33 — 오답 (B → C)
- **핵심:** Focused Prompts / Sectioning
- **해설:** C: 서로 경쟁하는 리뷰 목표를 보안/API와 비즈니스 로직 전용 프롬프트로 분리, 각 예시·평가 기준 유지 후 중복 제거/통합. A: 컨텍스트 확대만으로 목표 상충 해결 불가. B: 체크리스트도 한 프롬프트의 목표 경쟁 유지. D: 모델 등급 상승이 상충 제거를 보장하지 않음.
- **영어 표현:** recall(재현율), trade-off(상충 관계), focused prompts(집중 프롬프트), dedicated examples(전용 예시), consolidate(통합)
- **가능한 오답 원인:** B는 검토 절차의 구체화와 경쟁 목표를 구조적으로 분리하는 방법을 혼동했을 가능성.

### Q11 · 원본 47 — 정답 (C → C)
- **핵심:** Dependency-aware Incremental Iteration
- **해설:** C: 의존하는 레이아웃을 열 너비→날짜 형식→페이지 나누기 순서로 고치고 단계마다 검증. A: 정상 구현까지 재시작 불필요. B: 다변수 변경은 원인 분리 어려움. D: 예시만으로 실제 의존 관계 해결 어려움. 원본 52 유사 문항.
- **영어 표현:** interact(상호작용), truncation(잘림), page break(페이지 나누기), verify(검증), measurements(치수)

### Q12 · 원본 122 — 오답 (C → B)
- **핵심:** Instructive Tool Error / Explicit Failure
- **해설:** B: is_error:true 유지, 유형별 원인과 안전한 다음 행동을 명시. A: 내부 제한 재시도는 보조이며 데이터·권한 오류 해결 아님. C: 실패 상태 제거하면 성공/실패 구분 손실. D: hardcoded 경로는 일부 유용할 수 있으나 문서 권고와 원본 요구인 Claude의 오류별 선택 근거를 제공하지 않음.
- **영어 표현:** instructive(조치 안내가 있는), generic(일반적), transient(일시적), identical call(동일 호출), recovery action(복구 조치)
- **가능한 오답 원인:** C는 실패 상태 플래그와 구체적인 실패 정보 제공을 상호 배타적인 것으로 간주했을 가능성. 둘 다 보존해야 함.

### Q13 · 원본 157 — 정답 (D → D)
- **핵심:** Permission / Preference / Hook
- **해설:** D: 절대 금지 경계는 permissions.deny, 선호는 CLAUDE.md, 매 편집 후 포맷은 PostToolUse. A/C: 지시만으로 금지/자동 실행 강제 못함. B: 선호까지 훅을 사용해 불필요한 복잡도 증가. 실무에서는 Edit 외의 Write/Bash 등 모든 실제 쓰기 경로도 검증해야 절대 금지 가능.
- **영어 표현:** must never(절대로 안 됨), should prefer(선호해야 함), every edit(매 편집), configuration mechanisms(설정 메커니즘), deny(거부)

### Q14 · 원본 12 — 정답 (A → A)
- **핵심:** Session Forking
- **해설:** A: 기존 분석 컨텍스트를 공유하되 각 전략을 독립 세션 포크. B: 소스 재탐색 낭비. C: 순차 실험으로 비교 컨텍스트 오염. D: 요약 내보내기는 유용하나 이전 세션 세부 정보 손실 가능.
- **영어 표현:** fork session(세션 분기), independently(독립적으로), trade-offs(상충 관계), resume(재개), before committing(선택 확정 전에)

### Q15 · 원본 162 — 정답 (D → D)
- **핵심:** Task Complexity / Multi-phase Workflow
- **해설:** D: 요청 B 오류 처리는 제어 흐름·부분 실패·데이터 무결성 분석, 제안 검토, 구현, 실패 경로 확인 필요. A: 복잡 오류 처리에 단계가 유용. B: 단순 이름 변경은 상대적으로 기계적. C: 두 작업의 복잡도가 다름.
- **영어 표현:** multi-phase workflow(다단계 워크플로), throughout(전반에 걸쳐), silently corrupt data(조용히 데이터 손상), propose(제안), outcome quality(결과 품질)

### Q16 · 원본 103 — 오답 (D → A)
- **핵심:** Trust Boundary / Prompt Injection
- **해설:** A: 검색 문서는 비신뢰 참고 자료로 명확히 표시하고 사용자 요청의 증거로만 사용하도록 지시. B: 명령형 문장 모두 삭제하면 유효 데이터도 손실되고 변형 공격 못 막음. C: 최근 문서에 지시 우선권 부여는 보안 위반. D: 모든 도구 권한은 위험 확대, 텍스트 신뢰 경계 해결 아님. 실무에서는 최소 권한, 외부 전송/민감 조회 승인 및 서버 인가 등 심층 방어 필수; 라벨·프롬프트 자체는 완전 차단 보장 아님.
- **영어 표현:** retrieved content(검색된 콘텐츠), untrusted reference material(비신뢰 참고 자료), evidence(근거), authority(권한/권위), unrelated tool use(무관한 도구 사용)
- **가능한 오답 원인:** D는 도구 접근 권한 확대와 비신뢰 데이터의 지시 해석 방지를 혼동했을 가능성.

### Q17 · 원본 143 — 정답 (B → B)
- **핵심:** Bare Mode / System Prompt Extension
- **해설:** B: bare로 자동 탐색 초기화 비용을 줄이고 루트 CLAUDE.md를 append-system-prompt-file로 명시적으로 추가. A: prompt 교체는 기본 지침 손실 및 자동 탐색 문제 미해결. C: 모든 기준 매 실행 프롬프트 중복 관리 불필요. D: 캐싱은 탐색 초기화 자체 해결 아님. 실무에서는 필요한 보안 훅/MCP 별도 확인.
- **영어 표현:** initialize(초기화), profiling(성능 분석), automatically discovering(자동 탐색), startup time(시작 시간), append(추가)

### Q18 · 원본 19 — 정답 (B → B)
- **핵심:** System Prompt Replacement vs Extension
- **해설:** B: 기본 코드 탐색 지침을 보존하며 custom review 지침 추가. A: -p 자체가 파일 도구를 비활성화하는 것 아님. C: system-prompt가 도구 사용과 호환 불가인 것은 아님. D: stdin 입력도 에이전트 작업 가능. 도구 접근 권한과 행동 지침은 각각 검증.
- **영어 표현:** append(덧붙이다), overwrite(덮어쓰다), built-in guidance(내장 지침), piped diff(파이프로 전달한 diff), broader context(더 넓은 맥락)

### Q19 · 원본 110 — 정답 (B → B)
- **핵심:** Contrastive Few-shot Generalization
- **해설:** B: 각 범주별 허용 코드와 실제 문제를 대비하는 주석 예시로 판단 경계를 일반화. A: 키워드 필터는 실제 문제도 누락 가능. C: 모든 패턴 목록은 미지 패턴과 유지보수 한계. D: 추상적 보수 지시는 실제 문제를 억제할 수 있음.
- **영어 표현:** annotated snippets(주석 달린 코드 조각), genuine issues(실제 문제), novel patterns(새로운 패턴), generalize(일반화), false positives(오탐)

### Q20 · 원본 73 — 정답 (B → B)
- **핵심:** Grep vs Glob
- **해설:** B: Grep은 파일 내용에서 정규식 eval\\( 패턴 검색, 후속 Read로 실제 호출 확인. A/D: 파일명 검색은 내용 검색 아님. C: import 추적만으로 모든 위치 탐색 어려움. 실제 완전한 보안 스캔에는 공백·alias·간접 호출 등 추가 분석 필요.
- **영어 표현:** content searching(내용 검색), occurrence(등장 위치), regular-expression pattern(정규식 패턴), matching file(일치 파일), dangerous function(위험 함수)

## 분석

- 같은 20문항의 순차 풀이 12/20 → 모의 14/20. 순차 O→모의 O 7, X→O 7(12,19,47,110,126,143,162), O→X 5(33,80,81,103,122), X→X 1(161). 서로 다른 세트 난이도/유사 문항/영어 독해 효과를 분리 측정하지 못했으므로 점수 차이를 학습 효과로 단정하지 않음.
- 반복 개념: 역할-툴 정렬(25·80), 오류 원천의 타입별 메시지(4·122), 의존성 기반 병렬(161), 탐지와 필터 분리(81), 경쟁 목표별 리뷰 분리(33), 비신뢰 문서와 명령 구분(103).
- [1차 60문항 종합 결과 및 복습](2026-12-15-exam-result.md).
