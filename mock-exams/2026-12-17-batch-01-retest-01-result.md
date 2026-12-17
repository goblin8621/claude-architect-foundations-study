# 3차 모의고사 1세트 — 오답 10문항 재시험 1회 (2026-12-17 KST)

- 출제 기준: [3차 1세트 정규 채점 기록](2026-12-17-batch-01-result.md)의 오답 10문항, 기존 순서 유지.
- 원본 번호: 81, 149, 131, 103, 53, 148, 114, 61, 54, 111.
- 제출 답안: 1.B 2.A 3.D 4.A 5.C 6.B 7.D 8.A 9.B 10.C
- 재시험 성적 **9/10 (90%)**, 9개 개선, 1개 반복 오답.
- 최초 1세트 **10/20 (50%)** 및 기존 1·2차 정규 성적은 변경하지 않는다. 재시험은 별도 복습 기록이며 합격률로 환산하지 않는다.

## 채점표

| R | SET 1 Q | 원본 No. | 최초 답 | 재시험 답 | 정답 | 결과 |
|---|---:|---:|---|---|---|---|
| 01 | 3 | 81 | D | B | B | O |
| 02 | 4 | 149 | B | A | A | O |
| 03 | 5 | 131 | A | D | D | O |
| 04 | 6 | 103 | C | A | A | O |
| 05 | 7 | 53 | B | C | C | O |
| 06 | 9 | 148 | A | B | B | O |
| 07 | 12 | 114 | B | D | D | O |
| 08 | 14 | 61 | B | A | A | O |
| 09 | 18 | 54 | D | B | B | O |
| 10 | 19 | 111 | D | C | A | X |

## R10 · Original No. 111 · SET 1 Q19

최초 답 D / 재시험 답 **C** / 정답 **A**

**English Original Question**

You are integrating Claude Code into your Continuous Integration/Continuous Deployment (CI/CD) pipeline. The system runs automated code reviews, generates test cases, and provides feedback on pull requests. You need to design prompts that provide actionable feedback and minimize false positives.

Your automated review calls the Claude API for each pull request, using `tool_use` with a `report_findings` tool that returns a JSON array of finding objects. Each object contains `file_path`, `line_number`, `severity`, `category`, and `description`. During testing on a large pull request touching more than 30 files, the response reaches the `max_tokens` limit and is truncated in the middle of the JSON, causing your pipeline's parser to fail.

What is the most effective way to handle this?

**English Options**

A. Split the review into multiple API calls that each analyze a subset of the changed files, and then merge the resulting findings arrays.

B. Increase `max_tokens` to the model's maximum and instruct Claude to keep each finding description under 50 words.

C. Switch from `tool_use` to prompting Claude to return findings as a Markdown list.

D. Add retry logic that detects truncated JSON and resends the request with instructions to report only critical and high-severity findings.

**한국어 상세 해설 (원본 ko.explanation 기반 및 보충 설명)**

문제의 원인은 JSON 문법이나 tool_use가 아니라 생성 출력이 max_tokens라는 엄격한 출력 상한에 도달하여 중간에 끊기는 것이다. 30개 넘는 파일을 한 호출에 처리하므로 결과가 너무 커진다. 기존 구조화된 결과 계약과 리뷰 범위를 유지하면서 호출별 작업량을 줄이는 것이 목적이다.

- A 정답: 변경 파일을 작은 단위로 분할하고 각 API 호출의 완료 상태(특히 max_tokens로 종료되었는지)와 JSON 구조를 검증한 후 배열을 병합한다. 동일 이슈를 중복 제거하고 파일 간 의존성을 판단하는 데 필요한 공통 문맥은 유지한다. 분할 후에도 응답이 한도에 도달하면 더 작은 단위로 재처리한다.
- B 오답: max_tokens를 최대화하고 설명을 줄이는 것은 일시적 완화다. 더 큰 PR에서는 여전히 모델의 출력 상한에 도달할 수 있다.
- C 오답 (재시험 선택): Markdown 목록으로 변경해도 생성 토큰 상한은 그대로이며 잘릴 수 있다. 기존의 JSON 스키마 기반 기계 처리 계약도 잃으므로 근본 원인을 해결하지 못한다.
- D 오답 (최초 선택): critical/high만 보고하면 출력량을 줄일 수 있으나 유용한 리뷰 결과를 누락한다. 문제는 품질 범위를 희생할 것이 아니라 작업량을 분할하여 완전한 구조화 결과를 확보하는 것이다.

**핵심 기술 개념**

Output Token Budget, Workload Partitioning, Structured Output, Result Aggregation. max_tokens는 입력 전체 문맥 한도와 구분되는 생성 출력 상한이다. JSON Schema는 구조를 지정하지만 출력이 중간에 종료되는 문제를 스스로 해결할 수 없다.

## 영어 단서 쪽집게

| 실제 영어 표현 | 한국어 의미 | 판별 역할 |
|---|---|---|
| a large pull request touching more than 30 files | 30개가 넘는 파일을 변경하는 대규모 PR | 요청별 작업량이 과다함 |
| reaches the `max_tokens` limit | 출력 토큰 한도 도달 | 출력량 상한이 근본 원인 |
| truncated in the middle of the JSON | JSON 중간에서 잘림 | 형식 선택이 아닌 응답 미완료 |
| causing your pipeline's parser to fail | 파이프라인 파서 실패 | 완결된 구조화 응답이 필요 |
| a subset of the changed files | 변경 파일 일부 | 호출별 작업 분할 |
| merge the resulting findings arrays | 결과 배열을 병합 | 기존 출력 구조 보존 |

**한 줄 정답 판단 공식:** large PR + max_tokens + truncated JSON → Split workload → Validate each complete structured response → Merge findings arrays.

### 오답 함정 비교

- Markdown list: 출력 형식을 변경하는 것일 뿐 출력 한도를 해결하지 않는다.
- Increase max_tokens: 제한적 완화, 고정 상한과 확장성 문제는 남는다.
- Only critical/high findings: 결과 범위를 희생한다.
- Split into subsets + merge: 호출별 생성량을 관리하며 기존 구조와 리뷰 범위를 보존한다.

### 이번 재시험에서 관측된 개선

81, 149, 131, 103, 53, 148, 114, 61, 54 정답으로 개선. 이전 정규 모의고사에서 반복 오답이었던 81/103/114/54 모두 이번 정답. 111은 최초 D에서 재시험 C로 바뀌었으나 연속 오답. 순차 및 1차 모의에서는 111이 정답이었음. 단순 기억 및 반복 학습 효과와 장기 개념 이해는 분리 측정되지 않는다.

### 시험 직전 암기 문장

**Truncated output is a budget problem, not a format problem. Split, validate, and merge.**

다음: 3차 정규 모의고사 2세트 미응시, [고정 순서](2026-12-17-set.json) 유지. 정규 점수와 재시험 점수 분리.
