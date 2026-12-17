# 시험 D-1 최종 쪽집게 — 1·2차 모의고사 오답 48문항

2026-12-17 KST. 시험 12/18. 1차 37/60(오답 23), 2차 35/60(오답 25), 합계 72/120(60%). 정규 최초 응시 오답 기준 48개를 38개 판단 공식으로 정리. 재시험 2차 2세트 4회 17/20은 정규 합계와 별도. 최신 재시험 잔여 145,76,34 우선 복습.

출처: [1차 최종 결과](2026-12-15-exam-result.md), [2차 최종 결과](2026-12-16-exam-result.md), 각 세트 원본 기준 채점 및 해설, [4차 재시험](2026-12-16-batch-02-retest-04-result.md). 모든 문항은 문제은행 원본 판단 근거를 따르며, 새 문제를 작성하지 않는다. 암기 공식은 조건과 함께 적용해야 하며 공식 시험 점수/합격 가능성으로 환산하지 않는다.

## 최우선 암기 10개
1. same middleware + incompatible assumptions → ownership boundaries + shared contract (145)
2. subagent findings needed by next agent → explicit context passing (76)
3. batch adoption + up to 24 hours → delayed result remains actionable (6,34)
4. diverse / evolving / intermediate findings → dynamic delegation/decomposition (84,167)
5. pre-specified search + adaptability → goal + quality criteria (26)
6. genuine bugs suppressed / low recall → detect all candidates, then verify/filter (81,86,23)
7. aggregate improves / critical type regresses → segmented holdout + release gates (9,156)
8. proper citations + efficiency → claim-source index (137,146)
9. ambiguous timeout + duplicate refund → idempotency + status lookup (97)
10. stale tool results despite fresh calls → new session + summary + fresh lookup (147)

## 38개 영어 키워드 → 정답 판단 공식
### 1. 멀티에이전트 / 오케스트레이션

| 원본 No. | 영어 단서 | 정답 방향 | 판별 및 함정 |
|---|---|---|---|
| 25, 80 | outside specialization / role descriptions / access to all tools | Role-tool alignment + least privilege | 전문 역할과 허용 도구가 일치해야 한다. 도구 개수 임계값이나 컨텍스트 부족이 원인이라고 단정하지 않는다. |
| 161 | independent / depends on previous result / minimize latency | Dependency-aware parallelism | 독립은 병렬, 선행 결과가 필요한 단계만 순차. URL 등을 추측해서 병렬화하지 않는다. |
| 167, 84 | diverse and evolving / intermittent / intermediate findings | Dynamic delegation / task decomposition | 실행 도중 발견한 정보로 다음 작업을 동적으로 결정. 고정 분류·고정 순서·전체 실행을 피한다. |
| 26 | pre-specified search / emerging topics / improve adaptability | Goal + quality criteria; autonomous strategy | 목표·범위·품질 기준만 명확히 하고 검색 방식은 자율적으로 맡긴다. 분류기 추가는 본질적 해법이 아니다. |
| 145 | same middleware / incompatible assumptions / conflicting changes | Ownership boundaries + shared contract | 위임 전에 책임·파일 소유권·인터페이스·이벤트 계약 정의. 단순 순차 실행으로는 공유 계약 부재 해결 불가. |
| 76 | subagent findings / complete findings / synthesis | Explicit context passing | 코디네이터가 필요한 발견 결과를 다음 에이전트 프롬프트에 명시 전달. AgentDefinition은 발견 데이터가 아니다. |
| 16 | evidence gaps / strict pipeline / lack depth | Targeted search + re-analysis until coverage criteria | 공백을 구조화해 보고하고 추가 검색→재분석→커버리지 확인. 검색만 다시 하면 검증이 빠진다. |

### 2. 평가 / 프롬프트 / 구조화 추출

| 원본 No. | 영어 단서 | 정답 방향 | 판별 및 함정 |
|---|---|---|---|
| 9, 156 | aggregate accuracy / high-impact category / regression | Segmented evaluation + frozen holdout + release gates | 전체 평균이 좋아도 고위험 유형 성능을 별도로 검증. 임계값 조정이나 평균 점수만으로 배포하지 않는다. |
| 104 | high-confidence errors / sustainable / novel patterns | Stratified random sampling | 고신뢰 결과도 유형·위험별 층화 무작위 검토. 알려진 오류 패턴만 필터링하면 새 오류를 놓친다. |
| 81, 86, 23 | genuine bugs / suppressed / high precision, low recall | Detection first → verification/filtering | 모델이 찾았지만 보고하지 않는다면 모든 후보+confidence/severity 출력 후 검증. 더 깊은 사고가 핵심이 아니다. |
| 33 | recall trade-off / one improves, another drops | Separate focused prompts + consolidate | 경쟁하는 리뷰 목표를 분리하고 결과 통합·중복 제거. 같은 프롬프트에 예시·체크리스트만 추가하는 것과 구분. |
| 21 | same session / separate review / prior reasoning | Independent review in fresh context | 자기 구현 판단에 편향될 수 있으므로 독립 검토. 컨텍스트 창 부족과 구분. |
| 65 | stated total / independently calculated / mismatch | Preserve both values + deterministic validation + flag | 원본 총액과 코드 계산값을 보존하고 불일치만 검토. 그럴듯하게 수정하거나 모델에게 추정시키지 않는다. |
| 48 | not directly stated / plausible value / nullable | Return null when unsupported | 원문에 근거 없으면 null. non-null 강제는 오히려 환각 유발. |
| 134 | malformed JSON / must strictly conform to schema | Tool input_schema / strict tool use | 형식과 타입은 구조화된 계약으로 제한. 자연어로 JSON 요구하거나 중괄호 prefill만으로 보장 못함. |
| 54 | valid JSON / empty required fields / varied formats | Diverse few-shot examples | 원문에는 값이 존재하지만 문서 형식 때문에 찾지 못하면 대표 입력-출력 예시 추가. regex/optional 전환은 핵심 해결책 아님. |
| 87 | identical failures / validation error / retry | Validation feedback loop | 이전 JSON과 구체적 오류를 전달하여 수정 및 재검증. 동일 요청 반복·큰 모델 전환보다 직접적. |

### 3. 컨텍스트 / 근거 / 세션

| 원본 No. | 영어 단서 | 정답 방향 | 판별 및 함정 |
|---|---|---|---|
| 166 | long document / retaining citations / instruction adherence | Long documents first; XML boundaries; instructions last | 긴 참조 원문을 앞에 명확히 구분하고 판단 지시·요청·출력 형식을 뒤에 배치. 원문 제거·반복은 피한다. |
| 137, 146 | not supported / auditability / citations + efficiency | Claim-level evidence + structured source index | 주장별 URL·문서 위치·관련 발췌문을 명시. 전체 원본 대신 적절한 초안과 근거 색인을 전달. 사후 출처 맞추기 금지. |
| 112 | earlier exchange / subsequent API request / stateless | Preserve full relevant conversation history | Messages API 후속 요청에 대화 이력과 대응하는 tool_use/tool_result를 포함. 기억하라는 지시만으로 누락 이력 복원 불가. |
| 40 | interrupted / teammate merged / renamed | Resume + targeted re-analysis | 기존 분석을 보존하고 변경 파일·함수만 명시하여 최신 상태 재검증. |
| 147 | returning customer / stale tool results / outdated despite fresh calls | New session + structured summary + fresh lookup | 오래된 운영 상태의 편향이 반복되면 안정적 이력만 새 세션에 전달 후 현재 상태 조회. 기존 자료 일괄 재호출보다 직접적. |

### 4. Claude Code / MCP 사용법

| 원본 No. | 영어 단서 | 정답 방향 | 판별 및 함정 |
|---|---|---|---|
| 96 | rough idea / not sure / robust implementation | Requirements interview before implementing | 요구사항 자체가 불명확하면 먼저 인터뷰로 결정. plan mode는 정의된 목표의 구현 경로 분석. |
| 141 | single file / existing function / one conditional | Direct execution + targeted tests | 명확하고 국소적이면 직접 실행. 광범위·복잡·고위험이면 plan mode. |
| 56, 129 | iterative refinement / edge case / null values / expected output | Test-driven refinement | 실패 입력과 기대 결과로 검증 가능한 테스트를 만든 뒤 수정→실행→재검증. 전체 재생성·think harder보다 직접적. |
| 114 | MCP exposes a prompt / user invokes / arguments | MCP Prompt → Slash Command | 원본 문제 기준 사용자가 호출하는 /mcp__servername__promptname. Tools는 모델 호출, Resources는 데이터 참조. |
| 10 | repeated checklist / paste / starting reviews | Custom slash command / on-demand skill | 리뷰를 시작할 때마다 적용하는 반복 작업에는 호출형 명령. 일반 프로젝트 규칙이나 plan mode와 구분. |
| 91 | every developer / stay in sync / version control | Project-scoped skill | 원본 기준 .claude/skills/<skill>/SKILL.md를 프로젝트 Git에 커밋하여 공유. 개인 범위·가상의 설정 키와 구분. |
| 50 | repetitive text / unique match / intended insertion point | Edit with unique old_string anchor | 주변 문맥을 충분히 포함하여 정확히 한 번 매칭. replace_all이나 전체 파일 덮어쓰기보다 안전. |

### 5. 도구 설계 / 오류 / 신뢰 경계

| 원본 No. | 영어 단서 | 정답 방향 | 판별 및 함정 |
|---|---|---|---|
| 8 | semantically overlapping / structurally eliminate | Tool consolidation | 중복된 기능을 action 또는 optional flag로 통합. few-shot이나 deferred loading은 인터페이스의 의미 중복을 제거하지 않음. |
| 83 | connected and healthy / minimal description / prefers generic tool | Improve tool descriptions | 언제 전문 도구가 더 적합한지, 입력·출력·제약 명시. 분류기 추가나 범용 도구 제거부터 하지 않는다. |
| 4, 122 | uniform generic error / transient / permission / retryable | Explicit error flag + structured actionable metadata | 실패 표시 유지, 원인 분류·retryability·안전한 조치 정보 전달. 일괄 재시도·실패 표시 삭제 금지. |
| 103 | retrieved content / instructions inside document / unrelated tool use | Untrusted data as evidence, not instructions | 검색 문서의 지시는 권한이 없다. 참고 자료 경계와 최소 권한·인가를 적용. 프롬프트만으로 완벽 차단되지는 않음. |

### 6. 안정성 / 완료 / 복구

| 원본 No. | 영어 단서 | 정답 방향 | 판별 및 함정 |
|---|---|---|---|
| 44 | regardless of termination / budget exhausted / unresolved | Deterministic host-side terminal verification + handoff | 어떤 이유로 루프가 종료되든 호스트가 실제 해결/인계 완료 상태 확인, 미완료 시 인계. 이전 단계 훅이나 종료 후 모델 지시로는 보장 못함. |
| 97 | timeout after receipt / ambiguous outcome / duplicate refund | Idempotency key + status lookup before retry | 요청을 받았으나 결과 불명 → 동일 작업 키와 상태 조회. 성공 확인 없이 고객에게 완료 통보하거나 무작정 재시도하지 않는다. |

### 7. 비용 / 속도 / 캐시

| 원본 No. | 영어 단서 | 정답 방향 | 판별 및 함정 |
|---|---|---|---|
| 75, 43 | per-token cost / same model / acceptable latency | Message Batches API | 배치 할인은 토큰당 과금 단가 절감. 병렬은 실제 경과시간 절감이며 단가 할인 아님. 배치 처리 기한 허용 필요. |
| 6, 34 | batch adoption / up to 24 hours / remains actionable | Latency tolerance + delayed feedback actionability | 배치 도입 결정 요인은 늦게 도착해도 결과가 유용한가. custom_id는 결과 매핑 구현 수단. |
| 82 | cache misses concentrated later / shared prefix / batch duration | Extend cache TTL | 초기에 적중하고 후반에 미스면 만료 시간 의심. 원본 기준 5분→1시간 TTL, 안정된 접두부 유지. |

## 핵심 혼동 비교
- Batch API는 비용(토큰당 과금 단가), parallel execution은 실행시간, prompt caching은 안정된 접두부 재사용. 입력 토큰 수 자체 감소는 관련 자료만 전달·압축 등의 컨텍스트 엔지니어링.
- 배치 도입 타당성(latency tolerance)과 배치 구현(custom_id)을 구분.
- 미정 요구사항 → interview / 광범위 복잡 변경 → plan / 국소 기계적 변경 → direct / 반복 검증 → test case.
- malformed JSON → schema / 원문에 없는 값 → null / 원문에 있지만 놓침 → diverse few-shot / 의미 불일치 → deterministic validation and review / 근거 확인 → claim-source reference.
- 고정 절차가 문제인지, 동시 수정 책임 충돌인지, 에이전트 사이 데이터 전달 부족인지 분리한다.
- 과거 코드 변경 → resume + targeted re-analysis, 업무 상태 오염이 지속 → new session + structured summary + fresh lookup.
- 탐지 자체가 부족하면 근거 확보·예시/구조 개선; 이미 탐지했지만 보고를 억제하면 보고 규칙 수정 및 별도 검증.

## 영어 판독 순서
1. MOST/BEST/most directly/root cause: 무엇을 최적화하는지(정확도·비용·시간·보안·가독성) 확인.
2. MUST/NEVER/ONLY/required: 제약을 위반하는 선택지 제거.
3. while preserving/without/rather than: 개선과 동시에 유지해야 할 조건 확인.
4. NOT/EXCEPT/LEAST: 부정 질문인지 확인.
5. in the first place: 생성 전에 예방; after/then: 순서 조건; remains actionable: 지연 후 조치 가능 여부.
6. 과도한 모델 교체·전체 재실행·추가 분류기·사후 필터가 관측 원인을 직접 해결하는지 확인. 무조건 오답이라고 외우지 말고 문제 조건으로 판단.

## 다음 복습
오늘 38공식 점검 후 잔여 반복 오답 및 통합 오답 재시험 추천. 실제 응시/답안 제출 전에는 완료·점수 기록하지 않는다.
