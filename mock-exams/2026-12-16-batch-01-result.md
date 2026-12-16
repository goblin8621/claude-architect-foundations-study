# 2차 모의고사 1세트 결과 — 2026-12-16 KST

- 출제 기준: [2026-12-16-set.json](2026-12-16-set.json) batch 1 및 [원본 169문항](../question-bank/README.md).
- 실제 제출: 20/20, 정답 **13/20 (65%)**, 오답 7. 2차 누적 13/20, 60문항 최종 미확정.
- 1차 모의 37/60 (61.7%)와 별도. 순차 97/169 별도 유지.
- 동일 20문항 순차 11/20 (55%) → 13/20 (65%): +2문항/+10%p. 정답 유지 8, 오답 개선 5, 정답→오답 3, 반복 오답 4.
- 목표 48/60을 위해 남은 40문항 중 35개(87.5%) 필요. 공식 시험 점수 환산 불가.

## 답안 기록

| Q | 원본 No. | 사용자 | 정답 | 결과 | 순차 결과 | 대표 개념 |
|---:|---:|---|---|---|---|---|
| 1 | 86 | A | B | X | X | Detection vs Filtering |
| 2 | 69 | B | B | O | O | Durable State Recovery |
| 3 | 144 | C | C | O | O | Explicit Reporting Criteria |
| 4 | 156 | C | B | X | X | Segmented Holdout Evaluation |
| 5 | 61 | A | A | O | X | Open Vocabulary / Normalization |
| 6 | 57 | A | A | O | O | MCP Tool Error Flag |
| 7 | 120 | C | C | O | X | Prompt Chaining |
| 8 | 137 | A | B | X | O | Claim-level Provenance |
| 9 | 167 | B | C | X | X | Dynamic Orchestrator-workers |
| 10 | 3 | A | A | O | O | Path-scoped Rules |
| 11 | 119 | D | D | O | X | Deterministic PostToolUse |
| 12 | 90 | D | D | O | O | Named Session Resume |
| 13 | 23 | A | C | X | O | Detection + Verification |
| 14 | 10 | D | A | X | O | Task-specific Slash Command |
| 15 | 121 | A | A | O | O | Forced Tool Choice |
| 16 | 159 | A | A | O | O | Per-invocation Limits |
| 17 | 13 | B | B | O | X | Selective Delegation |
| 18 | 40 | B | C | X | X | Session Resume with Freshness |
| 19 | 68 | C | C | O | O | Grep vs Glob |
| 20 | 169 | B | B | O | X | Targeted Re-analysis |

## 문항별 해설 및 영어 표현

원본 ko.explanation을 근거로 요약하고 선택지 비교·복습 포인트를 추가했다. 학습자의 실제 생각은 단정하지 않는다.

### Q01 · 원본 86 — A→B (오답)

**Detection vs Filtering** — B: 모든 발견을 confidence/severity 태그와 함께 보고하고 후단 필터링. A: 추론을 늘려도 억제 지시가 남음. C: 명확한 보고 기준·구조 약화. D: 같은 프롬프트 재검토는 억제 원인 유지.

- 중요 영어: genuine bugs, chose not to report, suppressed findings, downstream filtering
- 복습: 1차 원본 81번과 동일 핵심: 과도한 보수적 보고 지침을 제거해야 함. 사고력 부족과 보고 억제를 구별.

### Q02 · 원본 69 — B→B (정답)

**Durable State Recovery** — B: 구조화된 산출물과 코디네이터 manifest로 완료 작업/근거/남은 작업 복원. A: 벡터 검색은 정확한 상태 복구를 보장 못함. C: 개별 파일만으로 전역 완료·의존성 관리 어려움. D: 전체 로그는 비효율적.

- 중요 영어: persist, manifest, inject, fidelity, without repeating work

### Q03 · 원본 144 — C→C (정답)

**Explicit Reporting Criteria** — C: 실제 결함과 허용 스타일을 구분한 명시 기준. A: 불필요한 분류 인프라. B: 높은 확신도가 조치 가치와 같지 않음. D: 추상적인 확신 기준은 실제 버그까지 누락 가능.

- 중요 영어: dismissed, not worth addressing, acceptable patterns, explicit criteria

### Q04 · 원본 156 — C→B (오답)

**Segmented Holdout Evaluation** — B: 고정 대표 holdout에 중요 카테고리별 점수와 배포 임계값 설정. A: 취약 범주를 희석. C: 문서 단위 지표도 유형별 회귀를 가릴 수 있음. D: 전체 평균으로 배포 결정하면 고위험 회귀 무시.

- 중요 영어: high-impact category, regression, frozen representative holdout, deployment threshold
- 복습: 1차 원본 9번과 연결. 평가 단위를 필드에서 문서로 바꾸는 것보다 취약 카테고리별 독립 검증이 핵심.

### Q05 · 원본 61 — A→A (정답)

**Open Vocabulary / Normalization** — A: 자유 문자열로 원본 유형을 보존하고 후처리로 정규화. B: 가장 가까운 enum으로 강제 매핑하면 의미 손실. C: 새 유형 수시 등장으로 지속 관리 부담. D: other+detail은 폐쇄형 분류가 중요한 경우 유효하나 개방 어휘 장기 확장에는 A가 더 직접적.

- 중요 영어: uncommon, new types continue appearing, long-term, normalization, forward compatibility

### Q06 · 원본 57 — A→A (정답)

**MCP Tool Error Flag** — A: isError:true와 구체적 오류 내용을 반환. B: 성공 응답으로 오류 표현 시 실패 의미 모호. C: 빈 응답으로 원인 소실. D: 실행 실패를 모델이 활용할 수 있는 결과로 전달하지 못할 수 있음.

- 중요 영어: tool-result content, isError, temporary database failure

### Q07 · 원본 120 — C→C (정답)

**Prompt Chaining** — C: 동일한 고정 3단계 검토를 분리하고 마지막에 종합. A: 단일 프롬프트는 책임 간 간섭 가능. B: 동적 분해 불필요. D: PR별 유형 라우팅은 요구되지 않음.

- 중요 영어: same three-step workflow, sequential steps, final synthesis

### Q08 · 원본 137 — A→B (오답)

**Claim-level Provenance** — B: 각 의무에 안정적인 문서 위치 또는 인용을 붙이고 원본 근거 검증. A: 문서 수준 확신도는 개별 근거를 확인하지 못함. C: 추론 설명만으로 검증 가능한 원문 연결 없음. D: 필드 optional은 근거 오류 해결 못함.

- 중요 영어: valid-looking, not supported, auditability, supporting excerpt, stable document location
- 복습: 확신도와 원본 근거 검증을 혼동했을 가능성.

### Q09 · 원본 167 — B→C (오답)

**Dynamic Orchestrator-workers** — C: 다양하고 변화하는 질의에 따라 필요한 서브에이전트 동적 선택. A: 사실 질문도 추가 조회가 필요할 수 있고 그 외의 전체 실행은 낭비. B: classifier 재학습·레이블 관리 부담. D: 정적 매핑이 새로운 복합 질의에 취약.

- 중요 영어: diverse and evolving, varying complexity, dynamically decide, invoke
- 복습: 분류기를 별도로 훈련하는 방법과 런타임 동적 위임의 차이.

### Q10 · 원본 3 — A→A (정답)

**Path-scoped Rules** — A: .claude/rules/ 경로별 YAML paths 적용. B: 제목으로 정리해도 관련 없는 전체 규칙 로드. C: 디렉터리별 CLAUDE.md는 범위 패턴 정밀 제어에 덜 적합. D: import만으로 조건부 로딩 해결 불가.

- 중요 영어: unnecessarily, matching files, path-scoping, YAML frontmatter

### Q11 · 원본 119 — D→D (정답)

**Deterministic PostToolUse** — D: Edit|Write 후 Prettier 자동 실행. A: skill은 자연어 지침 준수에 의존. B: Stop prompt check도 확률적이며 종료까지 지연. C: 경로 범위 규칙은 포맷 강제 아님.

- 중요 영어: ensure, consistently formatted, automatically, matcher

### Q12 · 원본 90 — D→D (정답)

**Named Session Resume** — D: --resume auth-deep-dive 특정 과거 세션. A: --session-id는 기존 세션 재개 옵션과 구별. B: --continue는 최근 세션. C: 이전 탐색 비용 반복.

- 중요 영어: specific investigation, named session, most recent, resume

### Q13 · 원본 23 — A→C (오답)

**Detection + Verification** — C: 포괄 검출 단계와 별도 검증·임계값 적용 단계 분리. A: 고확신 억제 지시 남음. B: 중복 제거·잡음 패턴 필터만으로 실제 결함 검증 부족. D: 컨텍스트 확장은 억제 지시를 제거하지 못함.

- 중요 영어: high precision, low recall, err on the side, verifies, thresholds
- 복습: Q1과 동일 근본 원인. few-shot 예시가 보고 억제 지시를 제거하지 못함.

### Q14 · 원본 10 — D→A (오답)

**Task-specific Slash Command** — A: /review 호출 시 체크리스트 적용. B: 별도 서브에이전트는 필요 이상 복잡. C: 리뷰에만 필요한 지시를 일반 작업에도 제공. D: Plan Mode는 체크리스트 재사용 수단이 아님.

- 중요 영어: checklist, paste, starting reviews, invoked, task-specific
- 복습: 반복 워크플로를 호출하는 방법과 작업 계획 모드를 혼동했을 가능성.

### Q15 · 원본 121 — A→A (정답)

**Forced Tool Choice** — A: 첫 턴에 extract_metadata 지정 후 결과의 DOI 확보·검증하고 후속 턴에서 보강. B: 도구 배열 순서 보장 없음. C: 매 턴 추출 강제하면 보강 도구 호출 방해. D: any는 특정 도구 보장 못함.

- 중요 영어: happens first, needs DOI, subsequent turns, enrich

### Q16 · 원본 159 — A→A (정답)

**Per-invocation Limits** — A: --max-turns와 --max-budget-usd 독립 상한. B: 권한 제한이지 비용/반복 제한 아님. C: 외부 시간 제한·비용 관찰만 수행. D: 저렴한 모델도 누적 비용 상한 보장 못함.

- 중요 영어: abort, either, fixed iteration count, enforced by, expenditure

### Q17 · 원본 13 — B→B (정답)

**Selective Delegation** — B: 코디네이터가 기존 컨텍스트로 단순 요약을 직접 수행. A: 불필요한 위임 및 컨텍스트 이동 유지. C: 사전 캐시 생성 추가 비용. D: 캐시가 불필요한 위임 자체 제거 못함.

- 중요 영어: already has, straightforward, reserving, accumulated findings

### Q18 · 원본 40 — B→C (오답)

**Session Resume with Freshness** — C: 이전 transcript 재개 + 변경된 함수 명시 + 재검증. A: 요약 기반 새 세션은 세부 정보 손실. B: 기존 상태가 최신이라고 가정. D: 전체 transcript 새 세션 전달은 비용 증가.

- 중요 영어: interrupted, teammate merged, renamed, previous transcript
- 복습: 변경 사항에 대한 최신성 확인을 놓쳤을 가능성. Q20에서는 같은 원리를 맞힘.

### Q19 · 원본 68 — C→C (정답)

**Grep vs Glob** — C: 파일 내용의 import pattern 검색. A: package.json 의존성만으로 사용 위치 확인 불가. B: 파일명 검색은 import 내용 검색 아님. D: auth 이름 디렉터리만 찾아 범위 누락.

- 중요 영어: every file, imports, file contents, pattern

### Q20 · 원본 169 — B→B (정답)

**Targeted Re-analysis** — B: 이전 세션 유지하고 변경된 3개 파일만 지정 재분석. A: 전체 분석 재시작. C: 12개 모두 다시 읽어 불필요한 비용. D: 변경 미고지로 stale assumptions.

- 중요 영어: modified overnight, specific files changed, targeted re-analysis, balances efficiency and accuracy

## 오답 분석 및 다음 복습
- 반복 오답: 86, 156, 167, 40. 순차 정답→오답: 137, 23, 10. 순차 오답→정답: 61, 120, 119, 13, 169.
- 탐지/필터 분리(86,23): 보고 억제 지시를 제거하고 후보 모두 메타데이터 포함 출력, 별도 검증/필터. 1차 81번과 동일 계열 반복 오답.
- 평가/근거(156,137): aggregate accuracy 상승으로 소수 고위험 유형의 regression 은폐 가능, frozen representative holdout + segment thresholds. valid-looking JSON/문서 confidence는 claim-level source evidence를 대신 못함.
- 동적 오케스트레이션(167): diverse/evolving queries → dynamic selective delegation. 고정 워크플로(120)→prompt chaining; 기존 정보 단순 요약(13)→direct coordinator.
- 실행 지침(10): 반복 리뷰 체크리스트만 필요→on-demand slash command, 경로별 rule·항상 실행 hook·Plan Mode와 분리.
- 세션 최신성(40): resume + 알려진 변경 정보 전달/표적 재분석; 같은 핵심 169번은 정답으로 개선했으나 불일치하므로 복습 필요.
- 다음: 2차 모의고사 2세트 (0/20 제출), 취약점 복습 후 고정 출제 순서 유지.

## 시험 영어 쪽집게

| 표현 | 정답 방향 |
|---|---|
| chose not to report / suppressed | detection first, filtering later |
| overall improves / critical category worse | segmented holdout + release thresholds |
| valid-looking / not supported / auditability | claim-level citation and evidence validation |
| diverse and evolving / varying complexity | dynamically select subagents |
| repeated checklist / paste / only review | on-demand slash command |
| prior transcript / merged / renamed | resume + targeted re-analysis |
| same three-step workflow | prompt chaining |
| already has findings / straightforward | direct coordinator |
