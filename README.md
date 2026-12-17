# Claude Certified Architect – Foundations | Study Repository

> 시험 예정일: **2026-12-18**  
> 운영 방식: **강의 관리 세션**과 **강의 전용 세션**을 분리  
> 문서 규칙: Markdown (`.md`)을 단일 원본(Single Source of Truth)으로 사용

이 저장소는 **Claude Certified Architect – Foundations** 자격증 시험 대비를 위한 학습 자료 저장소입니다. 회차별 강의 및 평가 기록을 관리합니다.

## 바로가기

| 문서 | 용도 |
| --- | --- |
| [CURRICULUM.md](./CURRICULUM.md) | 6강 이론 + 문제풀이 + 최종 복습 커리큘럼 |
| [STUDY_RULES.md](./STUDY_RULES.md) | 한국어/영어 병행 상세 강의 운영 규칙 |
| [PROGRESS.md](./PROGRESS.md) | 강의 진도, 모의고사 점수, 오답 현황 |
| [LESSON_TEMPLATE.md](./LESSON_TEMPLATE.md) | 일일 강의 전체 원문 저장 서식 |
| [lessons/](./lessons/) | 회차별 전체 강의 기록 |
| [questions/](./questions/) | 영어 원문·한국어 번역 병기 예상문제, 정답 및 해설 |
| [question-bank/](./question-bank/README.md) | **첨부 원문 169문항(EN/KO) + 순차 풀이 진도** |
| [mock-exams/](./mock-exams/) | **12/15·12/16 랜덤 60문항 모의시험 세트·기록** |
| [review/](./review/) | 오답 노트 및 영어·한국어 핵심 키워드 |
| [영어 단서 쪽집게 강의](./review/mock-exam-keyword-cram-2026-12-17.md) | **1·2차 모의고사 오답만 기준으로 영어 표현 → 정답 판단 공식 정리** |

## 학습 원칙

1. 설명은 한국어 중심으로 하되 **주요 영문 용어와 시험 표현을 반드시 병기**합니다.
2. **1~6강 이론 예상문제는 한영 병기**. **6강 이후 첨부 169문항 순차 풀이는 영어 원문을 먼저 한 문제씩** 제시하고, 답안 뒤 한국어 해설·오답 원인 분석·영단어 요약을 제공합니다. 12/15·16 모의시험은 **첨부 169문항에서만 랜덤 60문항씩 출제하되 20문항 × 3세트로 나누며, 세트별 영어 20문항을 한 번에 출제하고 **문항별 클릭 가능한 라디오 버튼으로 단일 선택**, 하단 단일 제출 버튼으로 20개 답안을 일괄 제출한 후 세트별 채점·한글 해설**을 합니다.
3. 강의 마지막에는 **중요 키워드 (English / 한국어 / 핵심 의미)** 표를 포함합니다.
4. **이전 개인 프로젝트나 대화에서 가져온 사례를 절대 사용하지 않습니다.** 독립된 가상 사례를 만듭니다.
5. `lessons/`에는 **해당 강의의 전체 내용**을 저장합니다. 요약본만으로 대체하지 않습니다.
6. 강의는 학습자가 명시적으로 "N강 시작"이라고 요청하기 전까지 시작하지 않습니다.
7. 공개 문제은행과 강사가 작성한 **예상문제는 실제 기출로 표기하지 않습니다**.

## 강의 진행

- 강의 관리 세션: 일정 변경, 커리큘럼 조정, 학습 규칙 변경
- 별도의 강의 세션: 강의, 연습문제, 채점, 보충 설명
- 강의 종료 시 학습자가 **"오늘 강의 끝, 저장해줘"**라고 요청하면 `lessons/`에 전체 강의 내용을 기록하고, `PROGRESS.md`를 업데이트합니다.
- 다른 세션으로 이동할 때는 최신 `CURRICULUM.md`, `STUDY_RULES.md`, `PROGRESS.md`, `question-bank/README.md`, `question-bank/PROGRESS.md`를 읽고 이어갑니다.

> 현재 상태: **06강 완료 (6/6), 첨부 169문항 순차 풀이 시작 대기**. 첨부 문제은행(169문항) 등록 및 12/12~16 학습 일정 반영(2026-12-12 KST).

## 완료 강의

| 강의 | 이론 및 보충 설명 | 문제 및 해설 | 평가 |
|---|---|---|---|
| 01 Agent Architecture I | [강의 기록](lessons/01-agent-architecture-i.md) | [51개 응시 문항 + 미응시 2문항](questions/01-agent-architecture-practice.md) | 영어 최초 7/15, 영어 재시험 각 4/8, 한영 종합 18/20 (90%) |
| 02 Multi-Agent Architecture | [강의 기록](lessons/02-multi-agent-architecture.md) | [15개 응시 문항 + 미응시 6문항](questions/02-multi-agent-architecture-practice.md) | 한영 최초 12/15 (80%) |
| 03 MCP & Tool Design | [강의 기록](lessons/03-mcp-tool-design.md) | [19개 응시 문항 + 미응시 2문항](questions/03-mcp-tool-design-practice.md) | 한영 최초 13/15 (86.7%), 재시험 3/4 (75%), 합산 16/19 (84.2%) |
| 04 Claude Code | [강의 기록](lessons/04-claude-code.md) | [15개 응시 문항 + 미응시 4문항](questions/04-claude-code-practice.md) | 한영 최초 14/15 (93.3%), 복수 선택 5/5 (100%) |
| 05 Prompt & Structured Output | [강의 기록](lessons/05-prompt-structured-output.md) | [21개 응시 문항 + 미응시 2문항](questions/05-prompt-structured-output-practice.md) | 한영 최초 12/15 (80%), 재시험 5/6 (83.3%), 합산 17/21 (81.0%) |
| 06 Context & Reliability | [강의 기록](lessons/06-context-reliability.md) | [15개 응시 문항 + 미응시 4문항](questions/06-context-reliability-practice.md) | 한영 최초 14/15 (93.3%), 단일10/10, 복수4/5 |

지속 복습: Idempotency / Uncertain Execution / Reconciliation, 영어 전용 실전 독해, 복수 선택형 조건 확인. Conversation History, Multiple Tool Calls, Stopping Conditions, Batch End-to-end Time 직접 개선 4/4. 전체 누적 106/136 (77.9%), 한영 91/105 (86.7%), 영어 15/31 (48.4%). 문제은행 0/169, 모의시험 0/2. 기존 확정 일정 유지.
