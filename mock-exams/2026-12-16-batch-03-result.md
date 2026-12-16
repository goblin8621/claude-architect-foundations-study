# 2차 모의고사 3세트 결과 — 2026-12-17 KST

- 출제: [2026-12-16-set.json](2026-12-16-set.json) batch 3, 원본 169문항 정답 기준.
- 제출 20/20, **12/20 (60%)**, 오답 8. 2차 최종 **35/60 (58.3%)**, 25개 오답. 1차 37/60과 별도; 재시험 별도.
- 같은 20문항 순차 9/20 → 12/20: 정답 유지 8, 개선 4(28,102,168,62), 정답→오답 1(16), 반복 오답 7(84,26,146,54,97,147,129).
- 49/70은 동일 문구의 별도 번호. 원본 세트 그대로 각각 채점.

## 제출 답안과 채점

| Q | 원본 | 제출 | 정답 | 결과 | 순차 | 개념 |
|---|---:|---|---|---|---|---|
| 1 | 98 | A | A | O | O | Calibrated field-level confidence |
| 2 | 28 | C | C | O | X | Content-aware rendering |
| 3 | 49 | A | A | O | O | Tool description / argument provenance |
| 4 | 84 | B | D | X | X | Dynamic investigation |
| 5 | 102 | A | A | O | X | Requirements interview |
| 6 | 89 | A | A | O | O | Turn-limited agentic review |
| 7 | 26 | D | A | X | X | Goal-oriented delegation |
| 8 | 32 | B | B | O | O | Latency-aware API routing |
| 9 | 168 | A | A | O | X | Focused prompts and consolidation |
| 10 | 116 | D | D | O | O | Existing MCP integration |
| 11 | 16 | D | C | X | O | Iterative evidence-gap feedback |
| 12 | 146 | C | A | X | X | Structured claim-source index |
| 13 | 54 | C | B | X | X | Few-shot varied document formats |
| 14 | 62 | D | D | O | X | Project test standards |
| 15 | 97 | C | B | X | X | Idempotency and status lookup |
| 16 | 66 | D | D | O | O | Whole-context token budget |
| 17 | 147 | C | D | X | X | Fresh session with structured summary |
| 18 | 29 | C | C | O | O | Bare mode plus append prompt file |
| 19 | 70 | A | A | O | O | Tool description / argument provenance |
| 20 | 129 | B | D | X | X | Test-driven iterative refinement |

## 문항별 해설 및 영어 표현

원본 ko.explanation 요약 + 각 오답 선택지에 대한 보충 분석; 실제 학습자의 의도는 단정하지 않음.

### Q01 · 원본 98 — A→A (정답)

**Calibrated field-level confidence** — A: 라벨 검증 세트로 필드별 신뢰도와 실제 오류율을 보정하여 리뷰 가능 20%를 고위험 결과에 집중. B: 레이아웃 이상만으로 의미 오류 위험을 포착하지 못함. C: 무작위 표본은 전체 품질 추정에 유용하나 위험 우선 배분에 부적합. D: 값이 존재하는 잘못된 필드 배치 오류를 놓침.

- 중요 표현: semantic errors, field-level confidence, calibrate, labeled validation set
- 핵심: 구조 유효성과 의미 정확성 구별.

### Q02 · 원본 28 — C→C (정답)

**Content-aware rendering** — C: 숫자 비교는 표, 뉴스는 서술, 기술 분야는 목록으로 표현하고 출처 유지. A: 산문 일괄 통일로 숫자 비교 약화. B: 구조화 JSON만으로 최종 표시 형식 문제 해결 안 됨. D: 공통 중간 형식도 최종 렌더링 개선 보장 없음.

- 중요 표현: tabular clarity, narrative flow, render appropriately
- 핵심: 데이터 교환 형식과 독자용 출력 형식 구분.

### Q03 · 원본 49 — A→A (정답)

**Tool description / argument provenance** — A: order_id는 lookup_order 결과에서만 얻도록 도구 설명에 명시. B: any는 특정 도구/순서 보장 못함. C: 서버 검증은 방어에 유용하지만 모델의 값 구성 원인을 직접 수정하지 않음. D: 메시지에 ID가 없을 수 있고 권위 있는 조회 대체 불가.

- 중요 표현: fabricated, required parameter, prior call, never assumed
- 핵심: 필수 인자의 출처 및 선행 호출 명시; 운영에서는 서버 검증도 유지.

### Q04 · 원본 84 — B→D (오답)

**Dynamic investigation** — D: 발견한 근거에 따라 다음 하위 작업과 오류 추적 경로를 동적으로 결정. A: 읽기 전 전체 경로 파악 불가. B: 중간 결과 무관 고정 순서는 실제 원인 탐색 제약. C: 각 계층에 독립 병렬 위임하면 연관 경로를 놓칠 수 있음.

- 중요 표현: intermittently, unfamiliar codebase, intermediate findings, dynamically
- 핵심: 고정 절차와 열린 탐색 구별. 반복 오답.

### Q05 · 원본 102 — A→A (정답)

**Requirements interview** — A: 구현 전 인터뷰로 캐시 무효화·일관성·장애 대응 등 요구 발견. B: 기존 코드 조사만으로 미정 요구 해결 못함. C: 시행착오로 늦게 위험 발견. D: 구현 중 TBD 해결은 사용자 결정 누락 가능.

- 중요 표현: rough idea, not sure, interview, invalidation, consistency
- 핵심: 요구사항 자체가 미정이면 먼저 질문.

### Q06 · 원본 89 — A→A (정답)

**Turn-limited agentic review** — A: 제한된 턴의 도구 기반 리뷰로 변경되지 않은 참조 파일까지 찾아 검증. B: 추론 지시만으로 없는 코드 확인 불가. C: 모든 2홉 파일 주입은 낭비 및 경계 밖 의존성 누락. D: 직접 종속 파일만 포함하면 간접 상호작용 누락.

- 중요 표현: unchanged files, cross-file interactions, following references, turn-limited
- 핵심: 누락된 근거는 검색·읽기 도구로 확보.

### Q07 · 원본 26 — D→A (오답)

**Goal-oriented delegation** — A: 커버리지·출처 다양성·최신성 등 목표와 품질 기준을 명시, 검색 전략은 서브에이전트에 맡김. B: 단순 목표만으로 품질 기준 부족. C: 제한적 fallback만 추가해 새 주제의 유연성 부족. D: 분류 단계를 더해도 경직된 지시가 남고 복잡해짐.

- 중요 표현: pre-specified, emerging topics, tangential sources, adaptability
- 핵심: 절차와 목표 구분. 반복 오답.

### Q08 · 원본 32 — B→B (정답)

**Latency-aware API routing** — B: 비긴급 표준 보고서는 배치, 30분 이내 알림이 필요한 예외는 실시간 Messages API. A/C: 배치 완료 시점 보장 불가. D: 모두 실시간이면 비용 절감 기회 상실.

- 중요 표현: urgent, within 30 minutes, minimize API costs, latency requirements
- 핵심: 비용과 기한을 동시에 충족하는 경로.

### Q09 · 원본 168 — A→A (정답)

**Focused prompts and consolidation** — A: 보안/API와 비즈니스 로직 리뷰를 별도 집중 프롬프트로 나누고 결과 통합. B: 상세 체크리스트도 동일 프롬프트 내 경쟁 해결 못함. C: 상위 모델이 상충 제거를 보장하지 않음. D: 전체 저장소를 제공해도 목표 간 간섭 유지.

- 중요 표현: recall, trade-off, focused prompts, consolidate
- 핵심: 한 목표 개선 시 다른 목표 성능 하락 → 분리.

### Q10 · 원본 116 — D→D (정답)

**Existing MCP integration** — D: 표준 Jira 티켓·댓글·메타데이터를 제공하는 기존 MCP 통합. A: Bash/curl은 인증·구조 처리 부담. B: 표준 기능에 커스텀 구축 불필요. C: 파일 내보내기는 최신성·자동화 저하.

- 중요 표현: standard data, directly, existing MCP server, discoverable
- 핵심: 기존 표준 통합 우선, 필요한 권한만.

### Q11 · 원본 16 — D→C (오답)

**Iterative evidence-gap feedback** — C: 분석가가 정확한 근거 공백을 반환, 코디네이터가 표적 검색 후 재분석을 반복하여 커버리지 기준을 충족. A: 최초 계획만으로 실제 발견한 공백 해결 못함. B: 수동 검토 플래그는 공백 자체를 채우지 않음. D: 재분석 없이 검색하면 새 근거가 부족함을 해결했는지 확인 불가.

- 중요 표현: evidence gaps, targeted searches, invokes analysis again, coverage criteria
- 핵심: 검색→분석→공백 발견→검색→재분석. 순차 정답 후 재오답.

### Q12 · 원본 146 — C→A (오답)

**Structured claim-source index** — A: 종합 초안 + 핵심 주장별 원문 발췌와 URL 색인을 전달. B: 모든 원시 컨텍스트는 토큰 낭비. C: 인용을 나중에 맞추면 잘못된 근거 연결 위험. D: 출처명만으로는 검증 가능한 세부 근거 부족.

- 중요 표현: proper source citations, completeness, efficiency, structured source index
- 핵심: 요약하되 claim-source mapping은 손실 금지. 반복 오답.

### Q13 · 원본 54 — C→B (오답)

**Few-shot varied document formats** — B: 본문 인용·참고문헌·서론의 방법론 등 다양한 문서 구조를 대표하는 추출 예시 제공. A: 동일 요청 재시도는 패턴 인식 부족 해결 못함. C: regex 규칙은 비정형 표현에 취약. D: 실제 존재하는 필드를 optional로 바꾸면 누락 허용.

- 중요 표현: empty arrays, varied formats, few-shot examples, locate
- 핵심: JSON 유효하나 내용 누락이면 의미적 추출 예시. 반복 오답.

### Q14 · 원본 62 — D→D (정답)

**Project test standards** — D: CLAUDE.md에 의미 있는 테스트 기준·fixtures·중복 회피 예시 명시하여 생성 전 교육. A: 생성 후 평가·필터. B: 줄 커버리지 증가가 행동 검증 보장 아님. C: 문제 있는 영역을 제외할 뿐 품질 개선 아님.

- 중요 표현: low-value, fixture conventions, in the first place
- 핵심: 생성 자체 예방 vs 사후 필터 구별.

### Q15 · 원본 97 — C→B (오답)

**Idempotency and status lookup** — B: 동일 멱등성 키로 거래를 식별하고 재시도 전 상태 조회. A: 요청 수신 이후 timeout이므로 재시도 중복 가능. C: 확인 없이 제출 완료를 알리는 것은 부정확하고 중복을 사후 방치. D: 모든 timeout 수동 인계는 복구 가능한 케이스도 포기.

- 중요 표현: backend times out, ambiguous outcome, duplicate refund, idempotency key
- 핵심: 타임아웃이 실패를 의미하지 않음. 반복 오답.

### Q16 · 원본 66 — D→D (정답)

**Whole-context token budget** — D: 문서+tool definitions+system prompt+기타 입력 및 출력 여유를 전체 한도로 계산. A: 필드 수 자체 원인 단정 근거 없음. B/C: 길이 관련 주의력 가설보다 전체 예산 부족이 원문이 제시한 원인.

- 중요 표현: context window, tool definitions, approaches the context limit
- 핵심: 문서만이 컨텍스트가 아님. 문제은행 정답 기준.

### Q17 · 원본 147 — C→D (오답)

**Fresh session with structured summary** — D: 안정적 사례 요약만 새 세션에 전달 후 변동 가능한 백엔드 상태를 새 조회. A: 모든 도구 재호출은 불필요하며 오래된 결과도 남음. B: 최신 결과 우선 지시로 기존 편향 제거 보장 못함. C: 오래된 도구 결과만 제거해도 이전 assistant 발언에 오래된 상태가 남을 수 있음.

- 중요 표현: returning customer, stale tool results, fresh tool calls, structured summary
- 핵심: 실제 운영 상태는 새 조회로 확인. 반복 오답.

### Q18 · 원본 29 — C→C (정답)

**Bare mode plus append prompt file** — C: --bare로 자동 발견 생략, --append-system-prompt-file ./CLAUDE.md로 필요한 프로젝트 표준 명시 추가. A: 기준 매번 반복 관리. B: 기본 시스템 프롬프트를 대체. D: 캐시 개선은 자동 발견 지연 원인을 해결하지 않음.

- 중요 표현: initialize, automatically discovering, skipping, append
- 핵심: 시작 지연과 프롬프트 캐시 구분; 기본 지시 유지.

### Q19 · 원본 70 — A→A (정답)

**Tool description / argument provenance** — A: lookup_order 반환 ID만 사용하도록 process_refund 설명에 의존성 명시. B: any는 선행 특정 도구 강제 못함. C: 존재 검증은 사후 방어로 근본 모델 판단 수정 아님. D: 사용자 발화 파싱으로 권위 있는 ID 보장 불가.

- 중요 표현: fabricated, root cause, prior lookup, never invented
- 핵심: 원본 49와 동일 문구의 별도 번호; 동일하게 채점.

### Q20 · 원본 129 — B→D (오답)

**Test-driven iterative refinement** — D: null 포함 입력과 기대 출력을 테스트로 명시하고 표적 수정·실행·반복 검증. A: think harder는 성공 조건 모호. B: 수동 수정만으로 객관적 재검증 및 회귀 테스트 보장 못함. C: 전체 재생성은 이미 동작하는 부분 회귀 위험.

- 중요 표현: initial output, null values, test case, expected output
- 핵심: 재현 가능한 실패와 명확한 성공 조건. 반복 오답.

## 복습 우선순위
- 동적 탐색·목표 위임(84/26), 피드백 검증 루프(16), 근거 보존(146), 다양한 문서 few-shot(54), 멱등성(97), 최신 상태 조회(147), 실패 입력/기대 출력 기반 테스트(129).
- 다음 단계: 두 회차 완료. 12/17 취약 개념과 오답 집중 복습, 12/18 시험. 추가 시험은 사용자 요청 후 진행.
