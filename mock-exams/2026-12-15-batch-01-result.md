# 1차 모의고사 · 1세트 결과

- 예정일: 2026-12-15 / 실제 응시·채점일: 2026-12-16 (KST)
- 원본: [1차 고정 랜덤 세트](2026-12-15-set.json), question-bank 원본 answer 필드
- 정답 11/20, 오답 9, 정답률 55.0%, 목표 80% 미달 (5문항 차이)
- 회차 누적: 11/20 (20/60문항 응시, 미응시 40개 제외; 60문항 총점 미확정)
- 제출 답안: 1.B 2.D 3.A 4.C 5.B 6.A 7.B 8.B 9.A 10.A 11.A 12.B 13.B 14.B 15.C 16.B 17.B 18.D 19.A 20.A
- 다음: 1차 모의고사 2세트 (0/20 제출)

| 세트 번호 | 원본 번호 | 제출 | 정답 | 정오 | 순차 풀이 정오 | 핵심 개념 |
|---|---:|:---:|:---:|:---:|:---:|---|
| Q01 | 65 | B | D | X | O | Semantic validation / Source fidelity |
| Q02 | 25 | D | A | X | O | Role-tool alignment / Least privilege |
| Q03 | 125 | A | A | O | O | Targeted codebase exploration |
| Q04 | 96 | C | A | X | X | Requirements discovery before implementation |
| Q05 | 75 | B | C | X | O | Message Batches / Per-token cost |
| Q06 | 105 | A | A | O | O | Tool descriptions / Grounded identifiers |
| Q07 | 7 | B | B | O | X | Explicit procedural instructions |
| Q08 | 123 | B | B | O | O | Scoped instructions / CLAUDE.md |
| Q09 | 44 | A | C | X | X | Deterministic terminal recovery |
| Q10 | 56 | A | C | X | X | Test-driven iterative refinement |
| Q11 | 166 | A | C | X | X | Long-context prompt structure |
| Q12 | 6 | B | C | X | X | Batch adoption / Latency tolerance |
| Q13 | 11 | B | B | O | O | Structured provenance |
| Q14 | 148 | B | B | O | X | Pattern-level evaluation |
| Q15 | 109 | C | C | O | O | Explicit unresolved state |
| Q16 | 135 | B | B | O | O | MCP project vs personal scope |
| Q17 | 48 | B | C | X | X | Null handling / Grounded extraction |
| Q18 | 22 | D | D | O | X | Deterministic policy enforcement |
| Q19 | 60 | A | A | O | X | Calibrated uncertainty |
| Q20 | 111 | A | A | O | O | Chunking / Output token limit |

## 원본 해설 기반 정리 및 추가 선택지 분석

### Q01 · 원본 65 — 오답 (B → D)
- **핵심 개념:** Semantic validation / Source fidelity
- **원본 한국어 해설 중심 요약 및 추가 비교:** D: 원본 stated_total과 계산값을 별도 보존·비교하고 불일치만 사람 검토로 보내 회계 오염을 방지. A: 예시만으로 산술 일치 보장 불가. B: 별도 모델이 정답을 추정하면 원본 OCR/추출 오류를 구분하지 못할 수 있음. C: 품목값을 비례 수정하면 사실을 훼손. 추가 구현: 십진수 코드로 계산하고 차액·검증 상태를 기록.
- **영어 표현:** mismatch (불일치), reconcile (대조/조정), stated (명시된), independently calculated (독립 계산된), human review (사람 검토)
- **가능한 오답 원인:** B는 검증과 근거 없는 수정의 차이를 혼동했을 가능성.

### Q02 · 원본 25 — 오답 (D → A)
- **핵심 개념:** Role-tool alignment / Least privilege
- **원본 한국어 해설 중심 요약 및 추가 비교:** A: 전문가 역할 프롬프트와 역할 밖 도구 접근 권한이 충돌해 책임 경계가 모호해짐. B: 컨텍스트 공간 부족 증거 없음. C: 코디네이터 라우팅 문제로 관측된 것이 아님. D: 도구 수 증가도 부담이지만 보편적인 18개 선택 임계값은 입증되지 않음. 전문화에 맞춰 허용 도구를 제한.
- **영어 표현:** outside specialization (전문 범위 밖), primary cause (주된 원인), conflict with (충돌), misrouted (잘못 전달된), threshold (임계값)
- **가능한 오답 원인:** D는 일반적인 선택 복잡성보다 직접적인 역할·권한 불일치를 놓쳤을 가능성.

### Q03 · 원본 125 — 정답 (A → A)
- **핵심 개념:** Targeted codebase exploration
- **원본 한국어 해설 중심 요약 및 추가 비교:** A: Grep으로 고유 오류 코드/문자열을 찾아 Read로 호출 경로 확인. B: Glob은 이름/경로 중심으로 파일 내부 코드 탐색에 우회적. C: 전수 읽기는 과도. D: 오류 모듈 import는 간접 단서이며 실제 메시지를 놓칠 수 있음.
- **영어 표현:** distinctive (고유한), locate (찾다), responsible source code (원인 소스), matching files (일치 파일), efficiently (효율적으로)

### Q04 · 원본 96 — 오답 (C → A)
- **핵심 개념:** Requirements discovery before implementation
- **원본 한국어 해설 중심 요약 및 추가 비교:** A: 먼저 캐시 무효화, 일관성, 장애, 범위 등 요구사항을 인터뷰로 확정. B: plan mode 탐색은 구현 범위가 정의된 뒤 유용. C: 단순 TTL부터 구현하면 미발견 요구에 따른 재작업 발생. D: TBD를 구현 단계에 위임하면 핵심 비즈니스 결정이 미정. 이후 계획·검증.
- **영어 표현:** rough idea (대략적 구상), robust (견고한), surface considerations (고려사항 발굴), invalidation (무효화), consistency guarantees (일관성 보장), failure modes (실패 유형)
- **가능한 오답 원인:** C는 빠른 반복 구현과 불명확한 요구사항의 사전 확인을 혼동했을 가능성.

### Q05 · 원본 75 — 오답 (B → C)
- **핵심 개념:** Message Batches / Per-token cost
- **원본 한국어 해설 중심 요약 및 추가 비교:** C: 같은 Sonnet·프롬프트를 독립 배치 요청으로 유지하고 custom_id로 결과 매핑, 문제 기준 입출력 토큰 50% 할인. A: 단일 호출 통합은 단가 할인 보장 없음. B: 병렬 연결은 지연을 줄일 수 있으나 단가 할인 아님. D: 모델 변경은 제약 위반. 실무에서 12시간이 엄격한 마감이라면 원본 해설상 최대 24시간 배치 창을 고려해 마감 위험 별도 검증.
- **영어 표현:** per-token cost (토큰당 비용), acceptable latency (허용 지연), in parallel (병렬), discount (할인), same model (동일 모델)
- **가능한 오답 원인:** B는 동시성에 의한 속도와 청구 단가 절감을 혼동했을 가능성.

### Q06 · 원본 105 — 정답 (A → A)
- **핵심 개념:** Tool descriptions / Grounded identifiers
- **원본 한국어 해설 중심 요약 및 추가 비교:** A: 주문 ID는 성공한 lookup_order 결과에서만 사용하도록 도구 설명에 의존 관계와 금지 조건 명시. B: any는 호출 강제이지 올바른 도구/입력 보장 아님. C: 검증은 후단 방어일 뿐 생성 원인 해결 아님. D: 고객이 주문 ID를 제공하지 않으면 해결 불가. 실무에서는 서버 검증도 병행.
- **영어 표현:** fabricated (지어낸), plausible-looking (그럴듯한), root cause (근본 원인), must never (절대 금지), inferred (추론된)

### Q07 · 원본 7 — 정답 (B → B)
- **핵심 개념:** Explicit procedural instructions
- **원본 한국어 해설 중심 요약 및 추가 비교:** B: 각 조건·예외 경로 열거 후 대응 assertion 확인을 명시해 단일 리뷰 호출 내 누락 탐지. A: 배치 순서 개선만으로 분석 절차 없음. C: 이중 호출은 추가 복잡도. D: 예시는 유용하나 전 경로 열거·대조 절차보다 간접적.
- **영어 표현:** branch-level (분기 수준), enumerate (열거), corresponding (대응), assertion (검증문), overcomplicate (과도하게 복잡하게 만들다)

### Q08 · 원본 123 — 정답 (B → B)
- **핵심 개념:** Scoped instructions / CLAUDE.md
- **원본 한국어 해설 중심 요약 및 추가 비교:** B: 공통 지침은 루트, 결제 도메인 지침은 관련 경로에 배치. A: 공통 기준 손실. C: 매 요청 수동 전달 비일관적. D: 무관한 세션에 불필요한 지침 포함.
- **영어 표현:** repository-wide (저장소 전반), scoped (범위 지정), conflict (충돌), burden (부담), unrelated (무관한)

### Q09 · 원본 44 — 오답 (A → C)
- **핵심 개념:** Deterministic terminal recovery
- **원본 한국어 해설 중심 요약 및 추가 비교:** C: 에이전트 루프 종료 후 호스트 코드가 resolved/escalated 여부 검사하고 미완료 시 컨텍스트 포함 인계를 직접 호출. A: 80% 도달만 처리해 그 전 오류/취소 등 미포착. B: 분할 루프도 중단 위험. D: 종료 후 모델 턴이 없으면 지시 실행 불가. 인계 멱등성 권장.
- **영어 표현:** regardless of (무관하게), exhaust (소진), loop termination (루프 종료), completed resolution (해결 완료), human handoff (사람 인계)
- **가능한 오답 원인:** A는 사전 예방 훅과 모든 종료 후 최종 결과 검증을 혼동했을 가능성.

### Q10 · 원본 56 — 오답 (A → C)
- **핵심 개념:** Test-driven iterative refinement
- **원본 한국어 해설 중심 요약 및 추가 비교:** C: 기대동작·경계·성능 테스트를 먼저 만들고 구현-실행-실패수정-재검증 반복. A: 상세 계획만으로 객관적 개선 검증 불가. B: 참조 구현은 요구 성능/모든 엣지 케이스를 보장하지 않음. D: 수동 평가는 주관적·반복 비용 높음.
- **영어 표현:** edge case (경계 사례), iterative refinement (반복 개선), progressive improvement (점진 개선), test suite (테스트 묶음), performance requirements (성능 요구)
- **가능한 오답 원인:** A는 사전 계획과 실행 가능한 반복 검증의 목적 차이를 놓쳤을 가능성.

### Q11 · 원본 166 — 오답 (A → C)
- **핵심 개념:** Long-context prompt structure
- **원본 한국어 해설 중심 요약 및 추가 비교:** C: XML로 구획한 긴 자료를 먼저, 작업 지시·고객 사실·출력 형식을 뒤에 배치. A: 동일 지시와 매뉴얼 반복은 비용/충돌 위험. B: 더 깊은 추론은 구조 문제 해결 아님. D: 원문 인용 근거 제거.
- **영어 표현:** instruction adherence (지시 준수), retaining (유지하며), supporting citations (근거 인용), clearly labeled (명확히 이름 붙인), decision criteria (판단 기준)
- **가능한 오답 원인:** A는 반복 강조와 참조 자료·실행 지시의 구분을 혼동했을 가능성.

### Q12 · 원본 6 — 오답 (B → C)
- **핵심 개념:** Batch adoption / Latency tolerance
- **원본 한국어 해설 중심 요약 및 추가 비교:** C: 최대 24시간 후라도 리뷰 결과가 조치 가능한지가 핵심. A: 즉시성 개선이 배치의 장점이 아님. B: 순서가 달라도 custom_id로 대응 가능하며 구현 문제. D: 단일 요청 구성은 부차적. 비차단 리뷰도 지연 허용 확인.
- **영어 표현:** non-blocking (차단하지 않는), remains actionable (여전히 조치 가능), up to (최대), determines (결정한다), synchronous (동기)
- **가능한 오답 원인:** B는 구현상 순서 매핑 문제를 도입 타당성보다 우선했을 가능성.

### Q13 · 원본 11 — 정답 (B → B)
- **핵심 개념:** Structured provenance
- **원본 한국어 해설 중심 요약 및 추가 비교:** B: 내용 요약과 URL·문서명·페이지 메타데이터를 구조화해 각 인계에서 주장-근거 관계 유지. A: 사후 재검색은 원래 근거 유실 위험. C: 원본 전체는 비효율. D: 산문 내 인라인 인용만으로 구조적 연계 보장이 어려움.
- **영어 표현:** source attribution (출처 귀속), metadata (메타데이터), provenance (출처 추적), consolidated (통합된), factual claims (사실 주장)

### Q14 · 원본 148 — 정답 (B → B)
- **핵심 개념:** Pattern-level evaluation
- **원본 한국어 해설 중심 요약 및 추가 비교:** B: detected_pattern 필드로 구체 코드 패턴별 기각률 집계·개선 효과 비교. A: confidence는 필터링 신호이지 원인 분류 아님. C: 산문 확장은 일관 집계 어려움. D: 카테고리 삭제는 분석 차원 손실.
- **영어 표현:** dismiss (기각), detected pattern (탐지 패턴), triggered (유발한), aggregate (집계), calibrated (보정된)

### Q15 · 원본 109 — 정답 (C → C)
- **핵심 개념:** Explicit unresolved state
- **원본 한국어 해설 중심 요약 및 추가 비교:** C: 원본 시간 표현, 선택적 정규화 timestamp, 해결 상태를 보존하여 확인 요청 후 이벤트 생성. A: 위치 추정은 근거 없음. B: 승인된 기본값이라도 상대 날짜 모호성 미해결. D: 재시도는 없는 정보를 만들지 못함.
- **영어 표현:** unambiguous (명확한), unresolved (미해결), optional (선택적), clarification (확인 요청), unsupported (근거 없는)

### Q16 · 원본 135 — 정답 (B → B)
- **핵심 개념:** MCP project vs personal scope
- **원본 한국어 해설 중심 요약 및 추가 비교:** B: 공유 서버는 프로젝트 .mcp.json, 개인 실험은 ~/.claude.json. A: 공유 정의 배포 불가. C: 반대 범위. D: 개인 서버까지 커밋/공유. 개인 인증 토큰은 공유 설정에 평문 저장하지 않음.
- **영어 표현:** shared (공유), personally (개인적으로), experimental (실험적), scope (적용 범위), project-level (프로젝트 수준)

### Q17 · 원본 48 — 오답 (B → C)
- **핵심 개념:** Null handling / Grounded extraction
- **원본 한국어 해설 중심 요약 및 추가 비교:** C: 원문에 직접 명시되지 않은 정보에 null 반환하도록 명시. A: 모델 등급 개선만으로 근거 없는 추출 방지 불가. B: non-null 강제는 없는 값을 지어내도록 압박. D: 2차 검증도 가능하나 이미 nullable인 스키마에 직접 추출 계약을 추가하는 것이 우선.
- **영어 표현:** nullable (null 허용), non-nullable (null 불가), directly stated (직접 명시), plausible (그럴듯한), verifiable (검증 가능)
- **가능한 오답 원인:** B는 스키마의 구조적 유효성과 원본 의미에 대한 근거 검증을 혼동했을 가능성.

### Q18 · 원본 22 — 정답 (D → D)
- **핵심 개념:** Deterministic policy enforcement
- **원본 한국어 해설 중심 요약 및 추가 비교:** D: 실행 전 훅으로 500달러 초과 환불을 막고 사람 인계를 실행. A/B: 예시·강조는 확률적 지시. C: 오류 반환 후 모델의 추가 에스컬레이션 행동에 의존. 백엔드에서도 같은 정책 검증 권장.
- **영어 표현:** exceeding (초과하는), discretion (재량), guaranteed (보장되는), intercept (가로채다), block (차단)

### Q19 · 원본 60 — 정답 (A → A)
- **핵심 개념:** Calibrated uncertainty
- **원본 한국어 해설 중심 요약 및 추가 비교:** A: 입증된 결과·논쟁 중인 결과를 분리하고 각 출처의 방법론과 불확실성 유지. B: 독립 출처 2개 기준은 중요한 단일 출처 삭제 가능. C: 비교 불가능한 수치를 임의 확률로 평균. D: 고확신만 남기면 중요한 이견 누락.
- **영어 표현:** contested (이견 있는), well-established (충분히 입증된), conflicting (상충하는), over-hedge (과도하게 유보), methodological context (방법론 맥락)

### Q20 · 원본 111 — 정답 (A → A)
- **핵심 개념:** Chunking / Output token limit
- **원본 한국어 해설 중심 요약 및 추가 비교:** A: 변경 파일을 여러 그룹으로 분할해 완결된 JSON 결과를 검증·병합·중복제거. B: 상한 확대와 설명 축약만으로 대규모 결과 보장 못함. C: Markdown도 잘릴 수 있고 구조 계약 상실. D: 심각도 필터는 중요도가 낮은 유효 발견 누락.
- **영어 표현:** truncated (잘린), subset (부분집합), merge (병합), parser (파서), max_tokens (출력 토큰 상한)

## 종합 취약점 및 복습 우선순위

- 반복 오답 6개(원본 6, 44, 48, 56, 96, 166): 배치의 지연 허용, 종료 후 결정론적 복구, null grounding, 테스트 우선 반복 검증, 요구 사항 인터뷰, 긴 컨텍스트 순서.
- 순차 정답→이번 오답 3개(원본 25, 65, 75): 역할-툴 정렬, 의미적 산술 검증·원본 보존, 배치 할인 vs 병렬성.
- 순차 오답→이번 정답 4개(원본 7, 22, 60, 148): 분기 테스트 검증, 결정론적 툴 훅, 불확실성 보존, 패턴별 평가. 동일 문항 재응시이므로 새로운 문제 일반화로 단정하지 않음.
- 동일 20문항 순차 풀이 10/20, 이번 11/20 (+1). 전체 순차 풀이 97/169는 수정하지 않음.
- 시험 조건 표현: primary cause(주된 원인), most effective(가장 효과적), guarantees/regardless of(보장/무관), without overcomplicating(과잉 복잡도 금지), directly stated(직접 명시), per-token(토큰당), remains actionable(여전히 조치 가능), retaining(유지하면서), before implementation(구현 전). 조건을 읽고 선택지가 전부 충족하는지 대조할 것.
- 본 결과는 첨부 문제은행 채점이지 공식 시험 점수나 합격 가능성 추정이 아님. 원본 해설과 추가 설명은 구분하고 학습자의 실제 사고와 독해 실수는 단정하지 않음.
