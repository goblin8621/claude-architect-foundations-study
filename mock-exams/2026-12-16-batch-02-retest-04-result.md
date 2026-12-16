# 2차 모의고사 2세트 재시험 4회 — 2026-12-16 KST

- 원본: [2026-12-16-set.json](2026-12-16-set.json) batch 2 및 원본 169문항 JSON answer.
- 최초 10/20 → 재시험 1 10/20 → 재시험 2 13/20 → 재시험 3 13/20 → **재시험 4 17/20 (85%)**. 직전 대비 +4문항/+20%p, 최초 대비 +7문항/+35%p. 정답 유지 13, 개선 4, 반복 오답 3, 새 오답 0.
- 정규 모의고사 최초 2세트 10/20 및 2차 누적 23/40 불변. 별도 재시험 기록.

| Q | 원본 | 최초 | 재시험1 | 재시험2 | 재시험3 | 재시험4 | 정답 | 결과 |
|---:|---:|---|---|---|---|---|---|---|
| 1 | 83 | A | C | C | C | C | C | O |
| 2 | 63 | C | A | C | C | C | C | O |
| 3 | 106 | B | B | B | B | B | B | O |
| 4 | 21 | D | D | A | A | A | A | O |
| 5 | 79 | A | C | A | A | A | A | O |
| 6 | 58 | D | D | D | D | D | D | O |
| 7 | 145 | D | D | C | C | C | B | X |
| 8 | 91 | C | D | D | D | D | D | O |
| 9 | 76 | A | C | A | A | A | B | X |
| 10 | 131 | D | D | D | D | D | D | O |
| 11 | 140 | D | D | A | B | D | D | O |
| 12 | 112 | C | D | D | C | B | B | O |
| 13 | 74 | C | A | B | D | C | C | O |
| 14 | 104 | B | B | B | C | D | D | O |
| 15 | 38 | B | D | B | B | B | B | O |
| 16 | 34 | A | C | D | D | D | C | X |
| 17 | 87 | D | A | A | A | A | A | O |
| 18 | 160 | B | B | B | B | B | B | O |
| 19 | 50 | C | D | D | D | D | D | O |
| 20 | 72 | B | D | B | B | B | B | O |

## 개선
원본 140 (incremental exploration), 112 (conversation history), 74 (source precedence), 104 (stratified random sampling) 개선. 기존 재시험 3회 정답 13개 모두 유지.

## 반복 오답 3개
- Q07 원본 145 C→B, 순차 및 최초·재시험 전부 오답. **Ownership Boundaries + Shared Contract**. 문제에서 동일 middleware 중복 수정, 서로 다른 이벤트 명명과 데이터 가정 충돌이 이미 관찰됨. 순차 실행 C는 실행 순서를 바꿀 뿐 작업 소유권과 공통 계약을 해결하지 않음. B는 위임 전에 책임 경계, 공유 이벤트 계약, 필수 산출물 정의. A 전체 접근/코드 주석은 예방 부족, D 사후 패치 선택 시 필요 작업 누락. Keywords: both modify, incompatible assumptions, ownership boundaries, shared event contract.
- Q09 원본 76 A→B, 순차 및 최초·재시험 전부 오답. **Explicit Context Passing**. A 콜백용 tool definitions는 실제 발견 내용을 제공하지 않음. B는 두 결과를 synthesis subagent 프롬프트에 직접 포함. C 자동 상속 가정 오류, D 공유 메모리는 별도 저장·조회 구성이나 큰 결과 등 조건이 필요하며 문제에는 해당 전제가 없음. Keywords: providing information, complete findings, directly in prompt, context isolation.
- Q16 원본 34 D→C, 재시험 1회만 정답 이후 3회 반복 오답. **Batch Latency Tolerance / Actionability**. C는 최대 24h 이후 결과가 여전히 조치 가능한지 평가하는 핵심 도입 기준. D는 near-instantaneous delivery의 중요성을 묻지만 본문의 비동기 배치 완료 후 업무 유효성 기준이 더 구체적. A 결과 순서 처리는 custom_id, B 단일 요청 여부는 부차적. Keywords: non-blocking, most determines, up to 24 hours, remains actionable.

## 다음
반복 오답 3개 개념 확인 후 2차 모의고사 3세트 (미응시). 동일 문제 반복점수는 새 문제의 일반화 능력과 구분.
