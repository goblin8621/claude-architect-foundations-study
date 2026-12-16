# 1차 모의고사 최종 결과 — Claude Certified Architect – Foundations

- 예정 세트: [2026-12-15-set.json](2026-12-15-set.json), 실제 응시 2026-12-16 KST.
- GitHub 원본 문제은행 JSON의 `answer` 및 고정 `batches` 기준, 실제 제출 60/60, 원본 번호 60개 고유.
- 순차 풀이 97/169 (57.4%)는 별도 기록 유지.

| 세트 | 정답 | 오답 | 정답률 | 기록 |
|---|---:|---:|---:|---|
| 1 | 11/20 | 9 | 55% | [해설](2026-12-15-batch-01-result.md) |
| 2 | 12/20 | 8 | 60% | [해설](2026-12-15-batch-02-result.md) |
| 3 | 14/20 | 6 | 70% | [해설](2026-12-15-batch-03-result.md) |
| 합계 | **37/60** | **23** | **61.7%** | 완료 |

학습 목표 80% (48/60)까지 11문항 부족. 공식 시험 환산 점수/합격 확률이 아님.

## 동일 60문항 순차 풀이와 비교

- 순차 34/60 (56.7%) → 모의 37/60 (61.7%): +3문항, +5%p.
- 정답 유지 22문항; 오답→정답 15문항 (7, 148, 22, 60, 118, 35, 130, 39, 126, 47, 12, 162, 143, 19, 110); 정답→오답 12문항 (65, 25, 75, 8, 43, 4, 141, 81, 80, 33, 122, 103); 반복 오답 11문항 (96, 44, 56, 166, 6, 48, 9, 82, 134, 114, 161).
- 세트별 성적 상승은 관측되었으나 고정 세트 난이도가 동일하다는 보장 없음. 답안만으로 영어 독해와 개념 혼동을 분리 측정할 수 없음.

## 오답 23개

| 세트 | 세트 Q | 원본 No. | 제출 | 정답 | 순차 결과 | 주제 |
|---|---:|---:|---|---|---|---|
| 1 | 1 | 65 | B | D | O | Semantic validation / Source fidelity |
| 1 | 2 | 25 | D | A | O | Role-tool alignment / Least privilege |
| 1 | 4 | 96 | C | A | X | Requirements discovery before implementation |
| 1 | 5 | 75 | B | C | O | Message Batches / Per-token cost |
| 1 | 9 | 44 | A | C | X | Deterministic terminal recovery |
| 1 | 10 | 56 | A | C | X | Test-driven iterative refinement |
| 1 | 11 | 166 | A | C | X | Long-context prompt structure |
| 1 | 12 | 6 | B | C | X | Batch adoption / Latency tolerance |
| 1 | 17 | 48 | B | C | X | Null handling / Grounded extraction |
| 2 | 1 | 9 | B | A | X | Segmented Evaluation / Release Gates |
| 2 | 5 | 82 | C | D | X | Prompt Caching / TTL |
| 2 | 7 | 8 | D | B | O | Tool Consolidation / Semantic Overlap |
| 2 | 8 | 43 | A | B | O | Message Batches / Per-token Discount |
| 2 | 10 | 4 | C | A | O | Structured Error Metadata |
| 2 | 13 | 141 | C | A | O | Direct Execution vs Plan Mode |
| 2 | 15 | 134 | D | C | X | Structured Output / Tool Input Schema |
| 2 | 18 | 114 | B | D | X | MCP Prompts / Slash Commands |
| 3 | 2 | 81 | D | B | O | Detection vs Filtering |
| 3 | 3 | 80 | B | C | O | Role-tool Alignment / Least Privilege |
| 3 | 6 | 161 | C | A | X | Dependency-aware Parallelization |
| 3 | 10 | 33 | B | C | O | Focused Prompts / Sectioning |
| 3 | 12 | 122 | C | B | O | Instructive Tool Error / Explicit Failure |
| 3 | 16 | 103 | D | A | O | Trust Boundary / Prompt Injection |

## 취약 개념 분류

아래 분류는 학습 목적으로 오답마다 대표 개념 하나를 지정한 자체 분류이며 공식 시험 도메인 비율이 아니다.

| 개념 | 오답 수 | 원본 번호 | 복습 포인트 |
|---|---:|---|---|
| 도구 설계·신뢰 경계 | 7 | 25, 80, 8, 4, 122, 114, 103 | Role-tool alignment, Tool Consolidation, 실패 메타데이터 유지, MCP Prompts vs Tools, retrieved data는 지시 아닌 근거 |
| 워크플로 선택·검증 | 5 | 96, 44, 56, 141, 161 | 요구사항 인터뷰→계획→실행/테스트, 단순 직접 실행, 종료 후 호스트 상태 검사, 의존성 그래프 기반 병렬화 |
| 비용·캐시 | 4 | 6, 75, 43, 82 | Batch adoption/latency, per-token 할인과 concurrency 구분, stable prefix와 TTL 구분 |
| 구조화 추출·평가 | 4 | 65, 48, 134, 9 | Semantic Validation, nullable grounding, tool input schema, segment-level evaluation before threshold tuning |
| 프롬프트·리뷰 아키텍처 | 3 | 166, 81, 33 | Long document ordering, detection vs filtering, competing objectives 분리 및 결과 통합 |

### 우선 복습
1. 역할과 도구 권한 정합성: 프롬프트로 전문 역할을 선언하는 것과 실제 tool access를 제한하는 것은 다르다. 원본 25/80. 중복 도구는 의미를 통합하고, 실패 시 error flag + 오류 분류 + 구체적 복구 정보를 보존한다(4/122). 검색된 문서는 비신뢰 근거이며 지시 권한을 갖지 않는다(103).
2. 의존성 그래프: 독립 작업 병렬, 선행 결과가 필요한 작업은 순차(161). 명확하고 위험 낮은 수정은 직접 실행, 복잡·고위험 변경은 탐색·계획·검토·테스트(96/141). 종료 플래그와 업무 성공은 다르며 호스트에서 실제 상태 확인(44). TDD는 검증 루프(56).
3. Batch: 할인은 per-token 비용, 병렬 실행은 wall-clock latency. 지연 허용/피드백 유효성 먼저 평가(6/75/43). Prompt caching: stable prefix, breakpoint, TTL 구분(82).
4. Schema는 구조를 검증하지만 사실 정확성은 보장하지 않는다. 누락 원본 데이터는 null/optional, 의미 오류는 근거 기반 검증, 전체 점수 외 중요 유형별 평가(65/48/134/9).
5. 전체 검출 후 downstream filtering(81); 리뷰 목표 상충 시 focused prompts + consolidate(33); 긴 원문을 앞에 놓고 작업 지침을 뒤에 명확히 구분(166).

## 주요 시험 영어 표현

| 표현 | 의미 / 판정 요령 |
|---|---|
| most appropriate / primary cause / most directly | 가장 적합한 / 주된 원인 / 가장 직접적으로: 가능한 방법 중 증상과 제약에 직접 대응하는 것 |
| must / never / only after / each | 반드시 / 절대 금지 / ~한 뒤에만 / 각각: 강제 경계·의존성·개별 범위 |
| rather than / while preserving / without | ~대신 / ~을 유지하면서 / ~없이: 개선과 동시에 보존할 요구 확인 |
| independent / concurrently / incomplete inputs / dependent on | 독립 / 동시 / 불완전 입력 / 의존: 병렬화 가능 조건 |
| per-token / wall-clock latency / remains actionable / TTL | 토큰당 / 실제 경과 시간 / 여전히 조치 가능 / 유효 기간: 비용·시간·캐시 구별 |
| semantic validation / source fidelity / nullable / holdout | 의미 검증 / 원본 충실성 / null 허용 / 독립 평가: 형태와 사실 구분 |
| suppress / genuine / downstream filtering / recall / trade-off | 억제 / 실제 / 후단 필터 / 재현율 / 상충: 검출과 선별 구별 |
| transient / instructive error / recovery / explicit failure | 일시적 / 조치 가능한 오류 정보 / 복구 / 명시적 실패: 실패 상태 보존 |
| untrusted / evidence / authority / least privilege | 비신뢰 / 근거 / 권한·권위 / 최소 권한: 데이터와 지시 분리 |
| append / overwrite / fork / invocation | 추가 / 대체 / 분기 / 호출: CLI 및 세션 관리 |

## 다음 단계

1차 완료. 2차 모의고사 1세트(0/20 제출, 미응시), 기존 [2026-12-16-set.json](2026-12-16-set.json) 순서 그대로 진행. 원본 JSON과 순차 학습 이력은 변경하지 않는다. 취약 개념 복습 후 다음 20문항을 정답 비공개로 출제.
