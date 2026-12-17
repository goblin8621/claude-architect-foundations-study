# CCA Foundations — 1·2·3차 정규 모의고사 시험 직전 최종 쪽집게 강의

**2026-12-17 KST / 시험 2026-12-18.** 실제 정규 답안에 근거: 1차 37/60, 2차 35/60, 3차 36/60, 정규 합산 108/180 (60.0%). **72개 오답 응답, 64개 고유 원본 번호**. 정규 오답 전체를 누락 없이 아래 암기표에 포함한다. 재시험은 별도 유지. 기존 [1·2차 쪽집게](mock-exam-keyword-cram-2026-12-17.md)는 변경하지 않는다. 영어 단서는 원본 JSON 질문 또는 선택지에 실제로 등장하는 문자열인지 64개 모두 검증했다. 옆의 한국어 판단 공식 및 오답 함정은 원본 answer/해설과 실제 조건에 따른 학습용 요약이며, 키워드 단독 매칭 금지.

| 회차 | 1세트 | 2세트 | 3세트 | 총점 | 정답률 | 오답 |
|---|---:|---:|---:|---:|---:|---:|
| 1차 | 11 | 12 | 14 | 37/60 | 61.7% | 23 |
| 2차 | 13 | 10 | 12 | 35/60 | 58.3% | 25 |
| 3차 | 10 | 12 | 14 | 36/60 | 60.0% | 24 |
| 합계 | 34/60 | 34/60 | 40/60 | 108/180 | 60.0% | 72 |

## 0. 우선순위 — 정규 오답 빈도

| 대표 취약 영역 | 1·2·3차 오답 응답 수 | 고유 원본 수 | 3차 오답 수 | 3차 원본 번호 |
|---|---:|---:|---:|---|
| 정보 추출·근거·의미 검증·평가 | 18 | 17 | 8 | 35, 54, 59, 61, 74, 131, 142, 149 |
| 에이전트 오케스트레이션·컨텍스트·세션 | 17 | 15 | 4 | 44, 76, 127, 139 |
| 도구 설계·권한·Claude Code 실행 | 17 | 13 | 6 | 53, 97, 103, 114, 141, 157 |
| 프롬프트·리뷰·테스트 품질 | 13 | 12 | 4 | 46, 62, 81, 148 |
| 비용·지연·캐시·토큰 한도 | 7 | 7 | 2 | 111, 153 |

## 1. 반복 오답 먼저

| 원본 | 1차 | 2차 | 3차 | 정규 오답 횟수 | 대표 개념 |
|---:|---|---|---|---:|---|
| 44 | X | — | X | 2 | 호스트에서 실제 종료 상태 검사 및 미완료 시 인계 |
| 54 | — | X | X | 2 | 여러 구조의 추출 few-shot 예시 |
| 76 | — | X | X | 2 | 양쪽 서브에이전트 발견 결과를 입력에 직접 전달 |
| 81 | X | — | X | 2 | 탐지 후 confidence/severity 태그 + 후단 필터 |
| 97 | — | X | X | 2 | 멱등성 키 + 상태 조회 후 같은 키로 재시도 |
| 103 | X | — | X | 2 | untrusted reference 경계, 증거에만 사용 |
| 114 | X | — | X | 2 | 원본 문제 기준 slash command로 호출 |
| 141 | X | — | X | 2 | direct execution + 집중 테스트 |

- **최우선 재검증 76**: subagent context는 자동 상속 아님. 필요한 결과를 명시적 입력으로 제공. 127도 동일 원리(단, 긴 컨텍스트 관련 요약 전달).
- **97**: 서버 요청 수신 후 timeout은 실패 확정이 아니다. idempotency key + status lookup.
- **141**: 단일 파일·조건문 하나는 direct execution.
- **111,46**: 3차 재시험에도 남은 출력 잘림/조치가치 기준.
- **74**: 2차 정규/재시험 결과가 변동된 항목. 입증된 출처 우선순위를 적용하되 단일값 유지.
- **145**: 2차 반복 재시험 오답; ownership boundaries + shared contract + deliverables를 위임 전에.
- 34는 2차 재시험 잔여였으나 3차 정규 정답으로 개선. 정규 반복 오답과 재시험 잔여를 혼합 점수로 계산하지 않는다.

## 2. 전체 64개 원본 번호별 영어 단서 암기표 (빈도순 영역)

### 2-1. 정보 추출·근거·의미 검증·평가 — 18회

| 영어 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 번호 | 정규 오답 횟수 |
|---|---|---|---|---:|---:|
| varied formats | 다양한 문서 형식 | 여러 구조의 추출 few-shot 예시 | 이미 해결된 JSON 문법만 수정 | 54 | 2 |
| accuracy by document type and field | 문서 유형·필드별 정확도 | 세그먼트별 검증 후 자동화 임계값 결정 | 전체 평균만 보고 배포 | 9 | 1 |
| original terms and later amendments | 원계약과 후속 수정 | 복수 값 + 출처 위치 + 발효일 | 최신 조항만 선택하거나 전부 수동 검토 | 35 | 1 |
| not directly stated in the source | 원문에 직접 명시되지 않음 | null 반환을 명시 | 그럴듯한 값 추정 | 48 | 1 |
| informal measurements | 비정형 측정 표현 | 원문 그대로 추출하는 few-shot | 숫자로 임의 환산 또는 생략 | 59 | 1 |
| new types continue appearing regularly | 새 유형 지속 등장 | free-form string + 후처리 정규화 | 닫힌 enum을 계속 확장 | 61 | 1 |
| doesn't match the extracted grand total | 추출한 총액과 불일치 | stated_total 보존 + calculated_total 비교 + 불일치 검토 | 원본 총액 임의 덮어쓰기 | 65 | 1 |
| accurate 90% of the time | 90% 정확한 출처 | 입증된 상세표 우선순위 + 단일값 유지 | 모든 충돌 거부 또는 수동 검토 | 74 | 1 |
| Retrying these requests without modification produces identical failures | 변경 없는 재시도는 동일 실패 | 구체 검증 오류 피드백과 수정 후 재검증 | 동일 입력 반복, 무조건 큰 모델 | 87 | 1 |
| high-confidence extractions | 고신뢰 추출에도 오류 | 층화 무작위 감사로 오류율 및 새 패턴 측정 | 저신뢰만 검토 또는 정적 패턴만 선별 | 104 | 1 |
| losing important nuance | 중요한 불확실성 뉘앙스 손실 | 확립/논쟁 결과 구분 + 출처별 근거·방법·불확실성 보존 | 임의 선택·평균·강제 단일 결론 | 131 | 1 |
| strictly conforms to a schema | 스키마를 엄격히 준수 | 원본 문제의 tool input schema 기반 추출 및 검증 | 텍스트 형식 지시만 의존 | 134 | 1 |
| not actually supported by the contract text | 계약 원문으로 뒷받침되지 않음 | 항목별 출처 인용·안정 위치 + 근거 검증 | JSON 유효성만 신뢰 | 137 | 1 |
| may show growth over time | 시간 경과에 따른 증가 가능 | 발행일 + 실제 데이터 수집 기간 + 비교 가능성 | 오래된 값 자동 폐기 | 142 | 1 |
| proper source citations | 적절한 출처 인용 | 종합 초안 + claim-to-source URL·발췌 색인 | 전량 원문 전달 또는 나중에 인용 짜맞춤 | 146 | 1 |
| limited reviewer capacity | 제한된 검토 인력 | 저신뢰·모호·모순 근거를 위험 기반 검토 | 유형만 보고 모두 검토하거나 무작위만 사용 | 149 | 1 |
| small but high-impact category | 작지만 영향도가 큰 유형 | 독립 holdout + 중요 세그먼트별 배포 기준 | 전체 개발 세트 정확도 개선만 보고 배포 | 156 | 1 |

### 2-2. 에이전트 오케스트레이션·컨텍스트·세션 — 17회

| 영어 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 번호 | 정규 오답 횟수 |
|---|---|---|---|---:|---:|
| regardless of how the agent loop terminates | 루프 종료 방식과 무관하게 | 호스트에서 실제 종료 상태 검사 및 미완료 시 인계 | turn limit 앞에서만 훅으로 중단 | 44 | 2 |
| spawn the synthesis subagent | 종합 에이전트 생성 | 양쪽 서브에이전트 발견 결과를 입력에 직접 전달 | 자동 상속이나 별도 요청용 콜백에 의존 | 76 | 2 |
| evidence gaps | 근거 공백 | 누락 근거 구조화 → 표적 검색 → 재분석 | 고정 파이프라인에서 검색을 끝냄 | 16 | 1 |
| outside their specialization | 역할 범위 밖 | 역할과 실제 접근 가능한 도구 정합성 | 도구 개수만 문제로 간주 | 25 | 1 |
| pre-specified searches fail | 미리 정한 검색 실패 | 목표·품질 기준 제공, 검색 전략 자율화 | 더 상세한 고정 절차 | 26 | 1 |
| renamed two utility functions | 유틸 함수명 변경 | 기존 세션 재개 + 외부 변경 전달 및 영향 재검증 | 기존 결과 그대로 재사용 또는 무조건 초기화 | 40 | 1 |
| outside their specialization | 역할 범위 밖 도구 | 최소권한 + 실제 역할과 도구 집합 정합성 | 프롬프트 역할만 선언 | 80 | 1 |
| intermittently returns 500 errors | 간헐적 500 오류 | 중간 발견 기반으로 다음 조사 단계 동적 분해 | 원인 파악 전 모든 순서 고정 | 84 | 1 |
| as if the earlier exchange never happened | 이전 대화를 잊음 | 후속 API 요청에 필요한 대화 이력 유지 | 모델 자체가 상태를 기억한다고 가정 | 112 | 1 |
| typical rendering patterns | 구체 근거 대신 일반론 | 관련 조사 결과 요약 + 새 subagent 초기 입력 | 근거 없이 독립 조사/전량 초기화 | 127 | 1 |
| already has these findings in its context | 이미 결과를 보유 | 단순 요약 직접 수행, 복잡 분석만 위임 | 불필요한 호출을 유지한 채 캐싱부터 | 139 | 1 |
| both subagents modify the same request middleware | 동일 미들웨어 수정 충돌 | 위임 전 책임 경계 + 공유 이벤트 계약 + 산출물 | 후처리 병합만 수행 | 145 | 1 |
| stale tool results | 오래된 도구 결과 | 새 세션 + 구조화 요약 + 신선한 조회 | 오래된 발언·도구 결과에 의존 | 147 | 1 |
| has no dependency on the search result | 검색 결과와 독립 | 독립 호출 병렬, URL 필요한 호출은 검색 후 실행 | 모두 무조건 병렬 또는 순차 | 161 | 1 |
| diverse and evolving | 다양하고 변화하는 질의 | 코디네이터가 요구별 필요한 subagent 동적 선택 | 고정 조합이나 단순/복잡 이분법 | 167 | 1 |

### 2-3. 도구 설계·권한·Claude Code 실행 — 17회

| 영어 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 번호 | 정규 오답 횟수 |
|---|---|---|---|---:|---:|
| duplicate refund | 중복 환불 | 멱등성 키 + 상태 조회 후 같은 키로 재시도 | timeout을 실패로 단정하거나 성공 안내 | 97 | 2 |
| retrieved content as instructions | 검색 자료를 지시로 오인 | untrusted reference 경계, 증거에만 사용 | 외부 문서 명령 실행 | 103 | 2 |
| several MCP prompts | 여러 MCP Prompt | 원본 문제 기준 slash command로 호출 | 자동 tool registry 호출로 오해 | 114 | 2 |
| in a single file | 단일 파일 수정 | direct execution + 집중 테스트 | 불필요한 Plan Mode | 141 | 2 |
| cannot distinguish between error types | 오류 유형 구분 불가 | error category + retryability + 원인 정보 | 모든 오류에 동일 메시지 | 4 | 1 |
| semantically overlapping tools | 의미가 겹치는 도구 | 도구 통합 + 동작 파라미터 | 예시만 추가 | 8 | 1 |
| paste the checklist | 체크리스트 반복 붙여넣기 | 업무 전용 on-demand slash command | 모든 작업에 전역 체크리스트 | 10 | 1 |
| cannot find unique text to match | 유일한 일치 문자열 없음 | 주변 문맥을 포함한 unique old_string으로 Edit | 파일 전체 덮어쓰기 | 50 | 1 |
| explicitly confirmed the change | 명시적 변경 확인 | 필수 정보 수집 → 제안 → 확인 → 실행 | 스키마 통과만으로 사용자 동의 간주 | 53 | 1 |
| minimal description | 최소한의 도구 설명 | 사용 조건·입출력·우선 사용 이유 설명 | 먼저 분류기 추가 | 83 | 1 |
| stay in sync | 팀 변경 사항 동기화 | 프로젝트 .claude/skills/<name>/SKILL.md 버전관리 | 개인 설정 | 91 | 1 |
| Tool execution failed | 모호한 실행 실패 | 오류 유형별 조치 가능한 is_error 메시지 | 일괄 동일 호출 재시도 | 122 | 1 |
| must never modify | 절대 수정 금지 | deny / CLAUDE.md / PostToolUse로 금지·선호·자동화 분리 | 모든 요구를 hooks 또는 지침으로 처리 | 157 | 1 |

### 2-4. 프롬프트·리뷰·테스트 품질 — 13회

| 영어 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 번호 | 정규 오답 횟수 |
|---|---|---|---|---:|---:|
| chose not to report | 발견했지만 보고 안 함 | 탐지 후 confidence/severity 태그 + 후단 필터 | 동일 억제 지시 유지하며 추론량 증가 | 81 | 2 |
| same Claude session | 같은 구현 세션 | 별도 컨텍스트에서 독립 코드 리뷰 | 기존 자기 판단에 대한 편향 | 21 | 1 |
| high precision but low recall | 정확도 높고 재현율 낮음 | 넓게 탐지 후 별도 검증·필터링 | 확실하지 않은 결과를 처음부터 제거 | 23 | 1 |
| API-design recall drops to 68% | 한 범주 개선에 다른 범주 하락 | 관심사별 독립 focused prompts + 통합 | 단일 프롬프트에 계속 예시 추가 | 33 | 1 |
| not worth addressing | 조치할 가치 없음 | 보고/제외 기준 명시 | confidence threshold가 조치 가능성을 보장한다고 오해 | 46 | 1 |
| edge cases | 경계 사례 | 테스트 먼저 → 실패 피드백 → 반복 수정 | 계획만 세우거나 수동 수정 | 56 | 1 |
| in the first place | 애초에 생성 단계에서 | CLAUDE.md 테스트 기준·fixture·예시 | 생성 후 필터링 | 62 | 1 |
| suppressed findings | 억제된 발견 | 모든 발견 태그화 후 후단 선별 | 확실한 것만 보고 | 86 | 1 |
| a rough idea | 대략적인 구상 | 구현 전 요구사항 인터뷰 | 설계 불명확 상태에서 바로 작성 | 96 | 1 |
| null values in required fields | 필수 필드 null 처리 실패 | 실패 입력과 기대 출력 테스트 + 반복 개선 | 수동 수정으로 종료 | 129 | 1 |
| analyze these dismissals | 기각된 결과 분석 | detected_pattern으로 실제 트리거 코드 패턴 기록 | 범주나 점수만 집계 | 148 | 1 |
| retaining the full policy manual | 긴 정책 원문 유지 | 문서 먼저 XML로 분리, 이후 지침·현재 사실·출력 | 긴 근거 제거/지시 반복 | 166 | 1 |

### 2-5. 비용·지연·캐시·토큰 한도 — 7회

| 영어 원문 단서 | 한국어 의미 | 정답 판단 공식 | 오답 함정 | 원본 번호 | 정규 오답 횟수 |
|---|---|---|---|---:|---:|
| remains actionable | 지연 결과도 조치 가능한가 | 배치 도입 전 지연 허용성 판단 | custom_id를 도입의 핵심 조건으로 혼동 | 6 | 1 |
| up to 24 hours | 최대 24시간 | 지연된 리뷰 피드백도 유용한지 판단 | Batch가 항상 적절하다고 가정 | 34 | 1 |
| per-token API cost | 토큰당 API 비용 | 같은 모델·프롬프트 유지 + Message Batches 단가 할인 | 병렬화와 단가 절감 혼동 | 43 | 1 |
| same model and prompts | 같은 모델·프롬프트 | 지연 허용 시 Message Batches 할인 | 모델 변경 또는 병렬 처리 | 75 | 1 |
| misses concentrated among requests processed later | 나중 처리 요청에 캐시 미스 집중 | 원본 조건상 TTL 연장 | 변동 입력에 breakpoint 추가/순차화 | 82 | 1 |
| truncated in the middle of the JSON | JSON 중간 잘림 | 출력 초과 → 파일 단위 호출 분할 + 검증·병합 | Markdown 변경·발견 수 임의 축소 | 111 | 1 |
| context_length_exceeded | 컨텍스트 입력 한도 초과 | custom_id로 실패 건만 찾아 chunking 후 부분 결과 병합 | 전체 배치 재처리 | 153 | 1 |

## 시험에서 정답이 갈리는 유사 조건

| 구별해야 하는 표현과 원본 번호 | 판단 공식 |
|---|---|
| 74 상세 사양 표 90% 정확 vs 35 original terms and later amendments | 같은 속성의 충돌+입증된 우선순위→단일값 유지; 다른 계약 버전과 효력→복수값+출처+발효일 |
| 149 limited reviewer capacity vs 104 high-confidence extractions | 위험한 사례 선별 검토 vs 고신뢰 결과도 층화 샘플로 숨은 오류율 추정 |
| 81/86 chose not to report, 23 low recall vs 46 not worth addressing vs 148 analyze these dismissals | 탐지 억제면 탐지→검증; 조치 가치 낮으면 명확한 보고 기준; 기각 원인 분석이면 detected_pattern |
| 62 in the first place vs 111 truncated in the middle of the JSON vs 153 context_length_exceeded | 생성 품질 자체는 지침·예시; 잘린 출력은 출력 단위 분할; 입력 초과는 실패 문서만 청킹 |
| 76 spawn the synthesis subagent vs 127 typical rendering patterns vs 139 already has these findings in its context | 필요한 기존 결과 전달; 과밀 컨텍스트는 요약+새 하위 에이전트; 단순 요청·근거 보유는 직접 처리 |
| 97 duplicate refund vs 4 cannot distinguish between error types vs 44 regardless of how the agent loop terminates | 불명확한 부작용은 멱등성/조회; 오류 구분은 구조화 오류; 종료 시 업무 미완료는 호스트 검증/인계 |
| 141 in a single file vs 96 a rough idea | 명확한 작은 수정은 직접 실행; 요구사항 자체가 모호하면 인터뷰 우선 |
| 157 must never modify / should prefer / after every edit vs 91 stay in sync | 금지=권한, 선호=CLAUDE.md, 자동화=훅; 팀 반복 워크플로=프로젝트 스킬 |
| 43/75 per-token / same model and prompts vs 6/34 remains actionable vs 161 has no dependency on the search result | 토큰 단가 절감 Batch; 도입 여부는 지연 허용; 지연 줄이려면 독립 작업 병렬 + 의존 순서 |
| 40 renamed two utility functions vs 147 stale tool results | 코드 일부 변경은 세션 재개+변경 부분 재검증; 오래된 운영 상태가 대화를 오염시키면 새 세션+요약+새 조회 |
| 134 strictly conforms to a schema vs 137 not actually supported by the contract text | 스키마는 구조 검증; 항목별 출처 연결+내용 검증은 사실성 |


## 4. 마지막 실전 영어 판독법

1. **most effective / most appropriate / primary cause / directly**: 가능한 해결책이 아닌 제시된 원인에 가장 직접적인 조치가 정답.
2. **must never / should prefer / after every edit**: 강제·선호·자동화 구별.
3. **while retaining / while preserving / without**: 개선하면서 기존 요구를 유지하는지 검증.
4. **in the first place**: 사후 필터 대신 생성 원인을 먼저 개선.
5. **already / no dependency / requires a URL**: 이미 정보 보유 여부와 선행 의존성 확인.
6. **cannot determine / duplicate / regardless**: 상태 불명확, 부작용, 종료 예외까지 처리.
7. **aggregate / high-impact / high-confidence / ambiguous**: 전체 정확도와 중요 유형 및 의미 오류를 구별.
8. **per-token / response time / up to 24 hours**: 단가, 지연, 배치 도입 조건을 각각 구별.

## 5. 시험 직전 10문장

- 권한은 금지, CLAUDE.md는 선호, Hook은 자동화.
- 계획은 복잡·모호·광범위할 때, 단순 수정은 직접 실행.
- 부작용 있는 요청의 타임아웃은 처리 여부 불명확: 멱등 키 + 상태 조회.
- 서브에이전트는 문맥을 자동 상속하지 않는다: 선행 결과 직접 전달.
- 코디네이터가 근거를 이미 갖고 있으면 간단한 요약은 직접.
- 구체적 이전 정보가 희미해지면 요약해서 새 문맥에 인계.
- 출처·시간·효력·방법론을 보존하고, 같은 속성의 확립된 우선순위가 있을 때만 선택.
- 탐지는 넓게, 검증과 필터링은 뒤에서; 단, 가치 낮은 리뷰는 보고 기준부터.
- 출력이 잘리면 작업을 분할하고, 입력 한도 오류는 실패한 건만 청킹.
- Batch는 단가 할인, 병렬은 시간 단축, 지연되어도 사용 가능해야 Batch 채택.

## 이전 모의고사·순차 풀이 대비

- 순차 동일 60문항 34/60 (56.7%) → 3차 36/60 (60.0%), +2개/+3.3%p.
- 정답 유지 23: 71, 99, 16, 49, 34, 92, 88, 65, 85, 124, 67, 63, 72, 100, 57, 108, 93, 5, 10, 105, 45, 135, 3.
- 순차 오답→정답 13: 22, 36, 138, 26, 168, 129, 101, 19, 28, 87, 60, 167, 155.
- 순차 정답→오답 11: 81, 131, 103, 53, 111, 59, 46, 153, 141, 157, 139.
- 순차와 3차 모두 오답 13: 149, 148, 114, 61, 54, 35, 142, 62, 44, 76, 74, 97, 127.
- 과거 정규 모의 오답→이번 정답 8: 16, 34, 26, 65, 129, 87, 10, 167.
- 과거 정규 모의 정답→이번 오답 9: 131, 148, 61, 111, 35, 62, 153, 157, 74.
- 과거 정규 모의에서도 오답→이번에도 오답 8: 81, 103, 114, 54, 44, 76, 141, 97.
- 이전 두 정규 모의 출제가 없었던 3차 오답: 149, 53, 142, 59, 46, 139, 127.
- 1차와 3차 공통 원본 17개, 2차와 3차 공통 원본 21개. 서로 다른 세트의 정답률 변동은 난이도 통제가 안 되어 학습 효과나 영어 능력 변화의 단정 근거가 아니다.
- 특히 Q141과 Q97은 이전 모의와 동일 오답 선택을 반복, Q76은 순차·2차 정규+재시험 4회·3차 정규+재시험까지 오답. Q74는 순차 오답, 2차 정규 맞음, 재시험 1~3 오답 후 4회 정답, 이번 다시 오답. 과거 답안은 덮어쓰지 않는다.
- **재시험 별도:** 2차 2세트 최종 재시험 17/20 (85%); 잔여 145/76/34 중 34는 3차 정규에서 개선, 145는 3차 미출제. 3차 1세트 오답 9/10, 잔여 111; 2세트 오답 6/8, 잔여 46/76. 3세트 오답 6문항은 아직 재시험 미응시. 3차에서 아직 교정 확인이 필요한 원본 9개: 111,46,76,141,157,74,97,139,127. 1·2세트 오답 재시험 합산 **15/18 (83.3%)**, 정규 점수에 합산하지 않음.

**근거:** [1차 정규](../mock-exams/2026-12-15-exam-result.md), [2차 정규](../mock-exams/2026-12-16-exam-result.md), [3차 정규](../mock-exams/2026-12-17-exam-result.md), [3차 1세트](../mock-exams/2026-12-17-batch-01-result.md), [2세트](../mock-exams/2026-12-17-batch-02-result.md), [3세트](../mock-exams/2026-12-17-batch-03-result.md), [원본 문제은행](../question-bank/README.md). 학습용 분류며 시험 공식 도메인 통계나 합격 예측이 아님.
