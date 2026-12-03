# 학습 진행 현황 | Progress Tracker

> 기준일: 2026-12-04 (KST) / 01강 완료 (학습일 12/03) / 02강 시작 대기
>
> 일정 변경: 12/02 → **12/03** 학습 시작. 이론 12/03~12/08, 모의시험 12/09~12/15, 복습 12/16~12/17, 시험 12/18.

## 이론 진행 현황

| 강의 | 예정일 | 주제 | 상태 | 완료일 | 강의 링크 | 영어 예상문제 결과 |
|---|---|---|---|---|---|---|
| 01 | 12/03 | Agent Architecture I | 완료 (지속 복습) | 12/04 | [강의](lessons/01-agent-architecture-i.md) | 영어 최초 7/15; 한영 종합 18/20 |
| 02 | 12/04 | Multi-Agent Architecture | 대기 | — | — | — |
| 03 | 12/05 | MCP & Tool Design | 대기 | — | — | — |
| 04 | 12/06 | Claude Code | 대기 | — | — | — |
| 05 | 12/07 | Prompt & Structured Output | 대기 | — | — | — |
| 06 | 12/08 | Context & Reliability | 대기 | — | — | — |

## 모의시험 성적 기록

| 회차 | 응시일 | 정답/60 | 정답률 | 취약 영역 | 복습 완료 |
|---|---|---|---|---|---|
| 1 | — | — | — | — | — |
| 2 | — | — | — | — | — |
| 3 | — | — | — | — | — |
| 4 | — | — | — | — | — |
| 5 | — | — | — | — | — |
| 6 | — | — | — | — | — |

**목표:** 새로운 60문항 모의시험에서 80% 이상을 안정적으로 기록. 공식 점수와 직접 환산 불가.

## 지속 복습이 필요한 개념

### 01강 지속 복습

- Conversation History: assistant tool-use 및 user tool-result 보존; 반복 호출 근본 원인 해결.
- Stopping Conditions: end_turn 정상 턴 종료와 최대 반복/시간/비용 보호 한도 구분; 정확히 N회 실행 금지; 업무 성공 별도 검증.
- 기존 반복 오답이 종합 평가에서 개선된 영역: Deterministic Control/Authorization, Parallelization, Human Approval/Approval Scope, Multiple Tool Calls. 추후 영어 전용 문제로 재검증.
- 영어 독해: mandatory, only after, while preserving, each, corresponding, exactly vs maximum 등 조건 표현. 번역 효과와 반복 학습 효과는 분리 측정되지 않음.

## 01강 평가 이력

| 평가 | 언어 | 정답/문항 | 정답률 |
|---|---|---:|---:|
| 최초 예상문제 | 영어 | 7/15 | 46.7% |
| 1차 재시험 | 영어 | 4/8 | 50.0% |
| 2차 재시험 | 영어 | 4/8 | 50.0% |
| 전체 범위 종합 재시험 | 한영 병기 | 18/20 | 90.0% |
| 마지막 확인 | 한영 병기 | 미응시 2문항 | — |

영어 합산 15/31 (48.4%), 전체 응시 33/51 (64.7%). 한영 병기 학습 목표 달성, 영어 전용 목표 미달. [전체 문제·답안·해설](questions/01-agent-architecture-practice.md). 60문항 정규 모의시험과 별도 기록.
