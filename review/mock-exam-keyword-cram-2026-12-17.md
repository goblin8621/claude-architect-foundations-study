# CCA Foundations — 1·2차 모의고사 오답 영어 단서 쪽집게 강의

> 작성 기준: **2026-12-17 KST**. GitHub `mock-exams/2026-12-15-exam-result.md`, `2026-12-16-exam-result.md`의 **정규 응시 오답** 및 각 세트별 결과 기록과 `question-bank/quiz-*.json` 영어 원문에 기반함.
>
> **1차 37/60, 오답 23개; 2차 35/60, 오답 25개; 합계 72/120, 오답 응답 48개.** 2차 2세트 재시험은 정규 성적에 합산하지 않는다. 실제 시험 합격률·점수로 환산하지 않는다.
>
> **사용법:** 문제의 영어 핵심 단서를 **먼저 찾고** → 바꾸려는 대상(토큰 수/토큰 단가/지연 시간/정확성/호출 의존성/최신성)을 구별 → 정답 접근법을 고른다. 키워드만 보고 무조건 정답을 고르는 표가 아니라 **전체 조건과 가장 직접적인 조치를 연결하는 판별 공식**이다.

## 1. 비용·지연·병렬 실행: 잘못 보면 정답이 뒤바뀌는 묶음

| 원문 속 핵심 영어 단서 / 의미 | 정답 판단 공식 | 오답 함정 | 오답 원본 No. |
|---|---|---|---|
| **per-token cost**, **50% cost reduction**, **same model** / 토큰당 비용·할인 | 같은 모델/프롬프트 제약이 있고 지연을 허용한다면 **Message Batches API의 토큰당 청구 할인** 고려 | **in parallel**은 처리 시간 단축 후보이지 **토큰당 단가 할인**이 아님. Batch는 **사용 토큰 개수 절감 보장 아님** | 75, 43 |
| **non-blocking reviews**, **up to 24 hours**, **remains actionable** / 차단 없는 리뷰, 늦어도 유용한가 | **Batch 도입 결정 핵심 = 늦게 온 피드백도 여전히 활용 가능한가?** | 결과 도착 순서가 뒤바뀌는 것은 `custom_id`로 처리할 구현 문제, 주된 도입 판단 조건이 아님 | 6, 34 |
| **cache-hit rates**, **cache misses**, **cache_control**, **TTL** / 캐시 히트율·만료 | 공통 프리픽스와 캐시 구성을 확인하고 **요청 사이 간격이 TTL을 넘는 상황**이면 원본 문제의 **연장 TTL** 선택 검토 | 브레이크포인트를 요청마다 달라지는 스크립트에 두면 안정적 공통 접두부 캐시의 목적에서 벗어남 | 82 |
| **in parallel**, **has no dependency**, **URL returned by search** / 독립 실행·선행 결과 URL 의존 | 검색 + 내부 문서 조회는 **병렬**, 검색 URL이 확보된 뒤 제안서 본문 조회는 **후속 순차** | 모든 호출을 무조건 병렬 실행하면 **필요한 입력이 없는 작업**이 생김. 모든 호출을 순차 실행하면 지연이 불필요하게 늘어남 | 161 |

**10초 암기:** `per-token cost → Batch 단가` / `time, no dependency → 병렬` / `depends on search URL → 검색 후 실행` / `up to 24 hours → 결과 활용 가능 여부`.

## 2. 에이전트 위임·멀티 에이전트

| 원문 단서 | 정답 판단 공식 | 오답 함정 | 오답 원본 No. |
|---|---|---|---|
| **outside specialization**, **access to tools** / 전문 범위 밖 도구 접근 | **Role-tool alignment / Least privilege**: 역할에 맞는 실제 허용 도구 제한 | 도구가 많다는 숫자 자체가 주요 원인이라는 보편 임계값 없음 | 25, 80 |
| **both subagents modify the same middleware**, **different event names** / 파일 충돌·이벤트 불일치 | 위임 **전에** ownership boundaries + **shared contract** + 각 산출물·검증 기준 명시 | 결과만 합치는 후처리나 동시/순차 실행 변경만으로 충돌 경계가 해결되지 않음 | 145 |
| **spawn the synthesis subagent**, **findings from both subagents** / 종합 에이전트에 이전 발견 전달 | **Explicit Context Passing**: 출처 포함 선행 결과를 하위 에이전트 입력에 명시적으로 전달 | 부모/형제 에이전트의 문맥이 자동 상속된다고 가정하면 근거 누락 | 76 |
| **diverse and evolving**, **varying query complexity** / 다양한 변화하는 질의 | **Dynamic Orchestrator-Workers**: 질의의 요구·근거·범위에 따라 필요한 하위 에이전트만 선택 | 모든 질문을 고정 파이프라인에 태우거나 이분법 라우팅/주기적 분류기 재학습만으로 해결하지 않음 | 167 |
| **intermediate findings**, **intermittently**, **unfamiliar codebase** / 중간 조사 결과가 경로를 결정 | **Dynamic investigation / Progressive exploration**: 관측한 근거로 다음 조사 단계 구성 | 수집 결과와 무관하게 고정된 순서로 모든 단계 수행하지 않음 | 84 |
| **pre-specified search queries**, **emerging topics**, **adaptability** / 정해진 검색어로 새 주제를 놓침 | **Goal-oriented delegation**: 목표·품질 기준을 주고 하위 에이전트가 탐색 전략을 조정 | 세부 명령만 늘리거나 새 분류기 추가보다 작업 자율성이 직접 해결책 | 26 |
| **evidence gaps**, **strict pipeline**, **lack details** / 분석 시 근거 부족 발견 | **Feedback loop**: 누락 증거를 구조화해 코디네이터로 반환 → 표적 검색 → 재분석 → 충족 여부 검증 | 키워드로 대략 재검색하고 **분석 단계 없이** 끝내면 공백 해소 검증 불가 | 16 |

**10초 암기:** `same file conflict → ownership + contract` / `subagent needs findings → explicit passing` / `diverse / evolving → dynamic delegation` / `gap found → feedback + re-analysis`.

## 3. 데이터 추출·근거·검증·평가

| 원문 단서 | 정답 판단 공식 | 오답 함정 | 오답 원본 No. |
|---|---|---|---|
| **high-confidence**, **aggregate**, **by document type and field** / 전체 점수와 주요 유형별 점수 차이 | **Segmented evaluation**: 필드·문서 유형별 성능 점검 후 자동화 경계 최적화 | 전체 confidence threshold부터 조절하면 작은 고위험 유형의 오류를 가릴 수 있음 | 9 |
| **overall field-level accuracy**, **multi-claimant**, **high-impact** / 전체 정확도 상승, 중요 유형 악화 | **Frozen representative holdout + per-critical-segment release gate** | 전체 지표 하나로 통합하거나 개발 세트 개선만 보고 배포하지 않음 | 156 |
| **missing genuine bugs**, **only flag critical**, **high precision but low recall** / 확실한 것만 보고해 진짜 버그 누락 | **먼저 넓게 탐지 → 다음 단계에 근거 검증·필터링** (Detection then Filtering) | 검출 단계에서 confidence가 낮다고 버리면 나중에 복구 어려움 | 86, 23, 81(1차) |
| **high-confidence extractions**, **quarterly audit**, **unknown error patterns** / 고신뢰 문서에서도 숨은 오류 | **Stratified random audit**: 고신뢰 결과도 층화 무작위로 표본 확인 | 이미 알려진 레이아웃만 정적 휴리스틱으로 필터링하면 신규 패턴을 놓칠 수 있음 | 104 |
| **stated total**, **independently calculated**, **mismatch** / 원본 합계와 계산 합계 불일치 | **Semantic validation**: 원본 숫자 보존 + 독립 계산 + 불일치만 검토 | 모델로 수치를 재추정하거나 비례 수정하면 문서의 사실을 훼손 | 65 |
| **not directly stated in the source**, **nullable** / 원문에 없는 메타데이터 | **return null**을 추출 지침에 명시하고 근거 없는 필드 채우기 차단 | 스키마의 non-null 필수화는 오히려 정보 날조 압박 | 48 |
| **strictly conforms to a schema**, **tool input parameters** / JSON 구조 강제 | 목표 구조를 **tool input_schema**로 설정해 구조화 도구 입력을 받음 + 필요시 앱 검증 | 프롬프트 형식 지시만으로 일관된 스키마 준수 보장 못함; 스키마 통과와 원본 사실 정확성은 별개 | 134 |
| **valid-looking obligations**, **not supported by the contract**, **source citation** / 겉으로 유효하나 원문 근거 없음 | **Claim-level provenance**: 각 추출 항목의 안정적 원문 위치·근거를 연결하고 내용 검증 | 문서 전체 신뢰도 점수만으로 개별 의무의 출처가 입증되지 않음 | 137 |
| **120,000 tokens**, **supporting citations**, **source index** / 대량 원문을 넘기기엔 비효율적 | **초안 + claim-to-source 구조화 색인(URL·발췌문)** 함께 전달 | 보고서 작성 후 사후에 인용을 짜맞추면 실제 증거가 뒤바뀔 위험 | 146 |
| **different document structures**, **missing methodology**, **citations** / 형식 다양해 의미 필드 누락 | **varied few-shot examples**로 여러 문서 레이아웃에서 근거 찾는 패턴 제시 | JSON 문법 문제가 이미 해결되었으면 정규식으로 빈칸 채우기만 해서는 의미 추출 원인 미해결 | 54 |
| **Pydantic validation**, **expected float**, **specific errors** / 구체 검증 오류 있음 | **Validator-guided correction**: 오류 메시지·원본 입력·기존 결과로 표적 수정/재검증 | 먼저 큰 모델로 전량 재처리하지 않아도 되는 복구 가능 오류 | 87 |

**10초 암기:** `schema → 구조` / `source citation → 사실 근거` / `null → 없는 정보 추측 금지` / `aggregate hides weak segments → segment holdout` / `specific validation errors → feedback retry`.

## 4. 세션·도구·복구·코드 작업

| 원문 단서 | 정답 판단 공식 | 오답 함정 | 오답 원본 No. |
|---|---|---|---|
| **backend times out**, **cannot determine**, **duplicate refund** / 타임아웃 후 실행 여부 모름 | **Idempotency key + status lookup before retry** | 타임아웃 = 실패로 단정하거나 중복 실행을 허용하지 않음 | 97 |
| **conversation history isn't being passed**, **repeated validation step** / 상태를 잊고 반복 | Messages API 사용 시 **이전 대화 메시지의 필요한 이력 전체를 전달** | 검증 도구가 상태를 지웠다고 근거 없이 추정하지 않음 | 112 |
| **stale tool results**, **returning customer** / 오래된 운영 결과가 판단을 오염 | **Fresh session + structured summary + fresh tool calls** | 오래된 tool_result만 삭제해도 이전 assistant 발언의 오래된 상태가 남을 수 있음 | 147 |
| **resume**, **renamed functions**, **changes** / 기존 세션 재개 중 외부 코드 변경 | 세션은 이어가되 **변경된 파일·함수명을 알려 주고 영향 부분 재분석** | 예전 결과를 변경 검증 없이 그대로 사용하면 stale assumption | 40 |
| **loop termination**, **completed resolution or escalation** / 루프 종료와 업무 성공 구별 | **호스트 오케스트레이션에서 결과 상태를 검사**하고 미완료 시 명시적 인계 수행 | 루프 예산 80%로 조기 종료하는 훅은 모든 실패 경로를 포괄하지 않음 | 44 |
| **adding MCP server**, **specialized tools not used** / 도구는 있는데 일반 텍스트 편집만 사용 | **Tool descriptions**에 사용 조건, 우선순위, 입력·출력을 명확히 설명 | 사용자 요청 분류기를 먼저 추가하는 것이 항상 근본 해결은 아님 | 83 |
| **several MCP prompts**, **slash commands** / MCP Prompt 템플릿 노출 | MCP **Prompts는 slash command** 형태로 호출 | MCP Prompt를 자동 호출 Tool registry 항목으로 착각하지 않음 | 114 |
| **migrate components**, **reusable workflow**, **project** / 팀 공용 워크플로 파일 | 프로젝트 **`.claude/skills/<name>/SKILL.md`**에 보존 | `skillOverrides` 같은 임의 설정 항목에 기대지 않음 | 91 |
| **150-line utility**, **insert helper**, **exactly once** / 파일 중간의 국소 삽입 | **Edit + unique old_string/context** | 전체 Write 덮어쓰기보다 목표 위치만 정확히 수정 | 50 |
| **same session reviews own code**, **separate CI catches bugs** / 같은 문맥 편향 | **독립 리뷰 / fresh-context verification** | 단순히 문맥이 길어서 누락됐다고 단정하지 않음 | 21 |
| **rough idea**, **cache invalidation**, **consistency** / 구현 요구 불명확 | 먼저 **requirements interview / clarification** | TTL 코드부터 작성하면 중요한 사전 의사결정을 건너뜀 | 96 |
| **edge cases**, **performance requirements**, **iterative refinement** / 경계·성능 요구 | **Test-first + 실패 피드백 반복 개선** | 상세 계획 또는 수동 수정만으로 요구사항 충족 검증 불가 | 56 |
| **null values**, **expected output**, **initial output** / 구체 실패 입력 | **입력·기대 출력 테스트 케이스 제시 후 표적 수정·재실행** | 직접 수동 수정 후 이동하면 회귀 방지 및 재검증 부재 | 129 |
| **single local change**, **clear scope** / 작은 수정 | **Direct execution**, 필요 시 테스트 | 모든 작은 변경에 Plan Mode가 필수 아님 | 141 |
| **large policy manual**, **instruction adherence**, **supporting citations** / 긴 문맥에서 지침 준수 불량 | 긴 참조 원문을 **XML로 구획해 앞에** 놓고 판단 기준·현재 질문·출력 요구를 **뒤에** 둠 | 지시를 자료 사이마다 반복하거나 긴 원문 근거 삭제는 문제 | 166 |
| **untrusted retrieved content**, **instructions in documents** / 외부 텍스트의 프롬프트 주입 | 검색 자료는 **증거 데이터**, 상위 시스템 지시/권한 아님. **Trust boundary** | 자료 속 명령문을 도구 실행 지시로 승격하지 않음 | 103 |
| **error metadata**, **retryable**, **specific failure** / 실패 원인·복구 단서 | 구조화된 **실패 유형 + retryability + 구체적 오류 정보** 보존 | 한 개의 모호한 오류 메시지로 모든 실패 처리 불가 | 4, 122 |
| **redundant tools**, **semantic overlap** / 기능 겹치는 도구 | 겹치는 동작을 통합하고 명확한 파라미터로 분기 | few-shot 예시만으로 중복된 도구 설계 자체를 없애지 못함 | 8 |
| **only report high-confidence issues**, **comprehensive coverage** / 탐지와 확신도 충돌 | **탐지와 검증을 분리**해 충분한 recall 확보 | 처음부터 버리면 후단에서 찾지 못함 | 86, 23 |

## 5. 최종 정답 판단 순서 (반복 문제 풀 때)

1. **질문의 최상급/강제 표현**: `MOST effective`, `BEST`, `PRIMARY cause`, `MOST directly`, `MUST`, `ONLY`, `LEAST`를 표시한다.
2. **무엇을 줄이거나 보장하려는가?** 토큰 **개수**, 토큰당 **비용**, 사용자 **응답 지연**, 사실 **정확성**, **최신성**, **출처 추적성**, 권한 경계.
3. **의존성은 존재하는가?** 독립 입력은 병렬 가능, 선행 결과가 필요한 호출은 종속 순서 유지.
4. **원인이 앞단인지 뒷단인지?** 도구 설명/권한/출력 계약/검증 중 무엇이 직접 원인인지 구별한다.
5. **보기의 제약 위반 찾기**: `without`, `while preserving`, `same model`, `strict deadline`, `only if` 중 하나라도 깨면 후보 제거.
6. **모든 보기와 비교**: 키워드가 맞아도 결과의 성공·실패와 추가 조건이 다르면 오답일 수 있다.

## 6. 세트별 신규 오답 해설 템플릿

각 20문항 세트를 채점할 때 **정답 문항은 요약표**, **오답 문항은 아래 상세 서식**을 사용한다.

```md
### Q07 · 원본 No. NNN · 오답 (내 답 B → 정답 C)

**English original question**
(원본 question을 한 글자도 빼지 않고 표시)

A. (원본 선택지)
B. (원본 선택지)
C. (원본 선택지)
D. (원본 선택지)

**한국어 해설**
- 정답 C인 이유: ...
- 내가 고른 B가 틀린 이유: ...
- A/D를 배제하는 이유: ...

**영어 단서 → 정답 판단 공식**
- "문제 원문에서 실제 찾은 표현" = 의미
- 시험 목표와 제약 = ...
- 정답 공식 = ...
- 함정 = ...
```

**세트 끝 쪽집게 미니 강의:** 오답 원본 No. / 원문 영어 표현 / 정답 판단 공식 / 틀린 원인 / 비슷하지만 다른 조건을 1개 표로 정리한다. **60문항 전체가 끝난 뒤**에는 3세트와 과거 회차의 반복 오답을 묶어 우선순위 강의를 만든다.

---

**근거 파일**: [1차 정규 성적](../mock-exams/2026-12-15-exam-result.md), [2차 정규 성적](../mock-exams/2026-12-16-exam-result.md), [세트별 상세 결과](../mock-exams/README.md), [문제은행 원본](../question-bank/README.md). 원본 문제 전체 문장은 **그 문제를 해설할 때 원본 JSON에서 직접 읽어 그대로 표시**해야 하며, 이 노트의 단서 테이블은 그 축약을 대신하지 않는다.
