# 04강 Claude Code | Configuration & Development Workflows

- 예정일: 2026-12-06; 종료일: 2026-12-08 (KST)
- 상태: 완료 (지속 복습)
- 공식 출제 영역: Domain 3 Claude Code Configuration & Workflows (강의 당시 Exam Guide v1.1, 20%); Domain 1 정책 강제 연계
- 공식 참고: [Exam Guide v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf), [Memory](https://code.claude.com/docs/en/memory), [Settings](https://code.claude.com/docs/en/settings), [Skills](https://code.claude.com/docs/en/skills), [Hooks](https://code.claude.com/docs/en/hooks), [Subagents](https://code.claude.com/docs/en/sub-agents), [Permissions](https://code.claude.com/docs/en/permissions), [Programmatic Execution](https://code.claude.com/docs/en/headless).
- [한영 문제 및 해설](../questions/04-claude-code-practice.md)
- 기록 방식: 실제 진행한 상세 강의 및 보충 설명을 Markdown으로 재구성하고 인터랙티브 실습을 정적 표/예시로 변환. 문자 단위 대화 원문 복제는 아님. 예제 코드는 실행 검증하지 않았으며 공식 문서는 강의 당시 확인한 자료로 종료 시 재검증하지 않음.

## 1. Learning Objectives

CLAUDE.md 및 설정 계층, 경로별 Rules, Custom Slash Commands, Skills, Hooks, PreToolUse/PostToolUse, Permissions, Subagents, Plan Mode, Iterative Refinement, Session Management, CI/CD, Secret Management. Task 3.1 계층 및 모듈화, 3.2 Commands/Skills, 3.3 경로별 규칙, 3.4 Plan vs Direct, 3.5 반복 개선, 3.6 CI/CD. 01~03강의 결정론적 제어, 승인 범위, Task Tool, Context Isolation/Passing, 비밀정보, 실행 한도 연계. 자연어 지시와 실제 정책 강제를 구분한다.

## 2. Claude Code 기본 개념

Claude Code is an agentic coding tool that can explore codebases, modify files, execute commands, and iteratively solve software development tasks.
코드 문자열 출력에 그치지 않고 실제 도구를 사용하며 결과를 다음 판단에 반영한다. 실제 업무 성공은 별도 검증.
```mermaid
flowchart TD
    U[Developer request] --> A[Claude Code agentic loop]
    A --> T[Read / Grep / Edit / Write / Bash / MCP]
    T --> R[Execution result / tests / errors]
    R --> A
    R --> V[Verified deliverable]
```

| 비교 | Claude API | Agent SDK | Claude Code |
|---|---|---|---|
| 목적 | 모델 호출 | 에이전트 앱 개발 | 개발 업무 |
| 루프 | 직접 구현 가능 | SDK 제공 | 기본 제공 |
| 파일 도구 | 별도 정의 | 지원 도구 | 기본 제공 |
| 지침 | 직접 전달 | 설정에 따라 활용 | CLAUDE.md |
| 인터페이스 | 직접 구현 | 직접 구현 | CLI/IDE |

## 3. CLAUDE.md 및 설정 계층

CLAUDE.md provides persistent instructions that guide Claude Code across development sessions. 모델 지침이며 보안 경계가 아니다.
가상 도서관 좌석 프로그램:
```markdown
# Project Instructions
## Development Standards
- Use Python for application logic.
- Store timestamps in UTC.
- Preserve backward compatibility.
## Testing
- Use pytest for automated tests.
- Cover normal cases and boundary conditions.
- Run relevant tests after changing business logic.
## Change Management
- Explain significant architectural changes.
- Do not introduce unrelated modifications.
```
Auto Memory는 Claude가 발견한 패턴 및 디버깅 정보를 기본적으로 로컬에 기록. CLAUDE.md는 개발자가 의도적으로 관리하는 표준.
| Scope | 위치 | 적용 |
|---|---|---|
| Managed | 조직 관리 CLAUDE.md | 공통 조직 지침 |
| User | ~/.claude/CLAUDE.md | 개인 여러 프로젝트 |
| Project | CLAUDE.md 또는 .claude/CLAUDE.md | 프로젝트 |
| Directory | 하위 디렉터리 CLAUDE.md | 관련 경로 |
| Local | CLAUDE.local.md | 개인 프로젝트 |

상위 지침은 시작 시, 하위 지침은 관련 작업 시 로드. 관련 지침이 누적되므로 단순 덮어쓰기 가정 금지, 충돌 피하기.
개인 지침 예: Explain architectural trade-offs before major changes; Prefer concise implementation summaries; Provide examples when explaining unfamiliar concepts.
공통 프로젝트 표준 예: Use existing error-handling convention; Add regression tests for bug fixes; Maintain public interface compatibility.
실습: Developer A/B가 Project X(frontend/backend), Y(src)를 사용. User는 A의 전체, Project X는 양쪽 X, Directory frontend는 양쪽 X frontend에 적용(공유 및 해당 경로 접근 가정).
스포츠 분석 프로그램 신규 팀원만 테스트 지침 누락: ~/.claude/CLAUDE.md에 공통 지침이 있으면 project CLAUDE.md 또는 공유 .claude/rules/로 이동. /memory로 로드 상태 확인.

## 4. Modular Configuration & Path-specific Rules

Monolithic CLAUDE.md에 frontend/backend/testing/database/deployment 모두 넣으면 관련 없는 문맥 증가. Context Dilution.
```text
project/
  CLAUDE.md
  standards/
    coding.md
    testing.md
    documentation.md
```
```markdown
# Project Instructions
Follow the shared development standards.
@standards/coding.md
@standards/testing.md
@standards/documentation.md
```
@path 상대 경로는 import하는 파일 기준. Import는 유지보수성 향상이지 자동 문맥 감소 아님. 선택적 import와 조건부 rules.
.claude/rules/에 testing.md, documentation.md, security.md, error-handling.md 등 주제 분리.
사진 편집 프로그램 filters/brightness.ts 및 brightness.test.ts, rendering/canvas.ts 및 canvas.test.ts, export/encoder.ts 및 encoder.test.ts. 여러 디렉터리에 분산된 테스트 파일에 적용:
```markdown
---
paths:
  - "**/*.test.ts"
---
# Testing Standards
- Test public behavior rather than implementation details.
- Include boundary conditions.
- Use deterministic test data.
- Avoid duplicate test cases.
```
관련 파일 읽기/쓰기/수정 접근 시 조건부 로드. 이미 로드된 규칙이 다른 파일로 이동한다고 즉시 사라지는 것은 아님.
| Glob | 대상 |
|---|---|
| **/*.test.ts | TS 테스트 |
| src/**/*.py | src 아래 Python |
| docs/**/*.md | docs 아래 Markdown |
| **/*.sql | SQL |
| **/*.{ts,tsx} | TS/TSX |

실습: brightness.test.ts → 공통+testing+typescript; brightness.ts → 공통+typescript; docs/guide.md → 공통+documentation; database/schema.sql → 공통+database. 신규 파일 접근 기준.
Directory CLAUDE.md는 특정 패키지 전체, paths는 여러 경로의 특정 유형, root는 전체 공통, import는 기존 문서 재사용. Use glob-based path-specific rules for conventions that span multiple directories.
채점 보충: audio/CLAUDE.md에 @../standards/audio.md, image/CLAUDE.md에 @../standards/image.md. 관련 패키지에서 필요한 표준만 재사용.

## 5. Custom Slash Commands

Project .claude/commands/, User ~/.claude/commands/. 기존 방식 지원, 현재 Skills와 통합 방향.
.claude/commands/review-changes.md:
```markdown
Review the current code changes.
1. Inspect the Git diff.
2. Identify potential functional regressions.
3. Check for missing tests.
4. Report actionable findings with file references.
5. Do not modify source files.
```
/review-changes 호출. generate-tests.md, document-module.md 예시. /generate-release-notes는 project command 또는 같은 이름의 project skill 중 하나면 됨.

## 6. Agent Skills

A skill packages reusable instructions and supporting resources for a specific task or domain.
전자책 변환 프로그램 validate-ebook, check-accessibility, generate-metadata, review-conversion. 공통 규칙과 전문 절차 분리.
```text
.claude/skills/validate-ebook/
  SKILL.md
  references/validation-guide.md
  templates/report.md
  scripts/validate.py
```
Progressive Disclosure: name/description 발견 → SKILL.md 호출 → 필요 참고자료/템플릿/스크립트 사용.
```markdown
---
name: validate-ebook
description: Validate ebook structure and metadata.
argument-hint: "[ebook-file]"
disable-model-invocation: true
---
Validate the ebook specified in $ARGUMENTS.
1. Inspect the ebook structure.
2. Check metadata completeness.
3. Identify invalid references.
4. Return a validation report.
```
/validate-ebook novel.epub. argument-hint는 안내, 실제 검증 아님. 사용자 직접 호출도 내부 모든 고위험 작업 승인 의미 아님.
| Frontmatter | 역할 |
|---|---|
| name / description | 식별 / 선택 기준 |
| argument-hint / $ARGUMENTS | 인자 안내 / 전달 인자 |
| allowed-tools | 지정 도구 사전 허용 |
| disallowed-tools | 지원 버전에서 제한 |
| disable-model-invocation | 모델 자동 호출 방지 |
| user-invocable | 사용자 명령 목록 노출 |
| context: fork | 독립 서브에이전트 문맥 |
| agent / model | 에이전트 유형 / 모델 |

### Forked Skill & Context Passing
건축 설계 프로그램 조사 사례:
```markdown
---
name: inspect-rendering
description: Investigate the rendering subsystem.
context: fork
agent: Explore
argument-hint: "[component]"
---
Investigate the rendering component specified in $ARGUMENTS.
- Locate relevant source files.
- Trace dependencies and call paths.
- Identify architectural constraints.
- Return concise findings with file references.
- Do not modify application files.
```
```mermaid
flowchart LR
    A[Main context] -->|Objective / inputs / deliverables| B[Forked context]
    B --> C[Verbose searches and analysis]
    C -->|Concise findings and references| A
```
"Analyze the issue we discussed earlier"는 독립 에이전트가 이전 대화를 자동 상속하지 않으므로 불충분. 필요한 목표, 입력, 근거, 산출물 명시. Skill context fork와 Conversation Fork 구분. 문맥 격리는 파일시스템/권한 격리 아님.
### allowed-tools
allowed-tools: Read, Grep, Glob은 최신 제품 문서에서 사전 허용이지 목록 외 모든 도구 차단 보장 아님. 시험 가이드의 도구 범위 표현과 실제 제품 동작 구분. 엄격한 제한에는 deny, 실제 도구 제한, PreToolUse, OS 권한, 서버 인가 필요. CLAUDE.md는 보편 지침, Rules는 주제/경로, Skill은 전문 절차 및 참고자료.
채점 보충: accessibility-audit/SKILL.md, references/, templates/, scripts/로 반복 감사 구성.

## 7. Subagents

Explore=코드 탐색, Plan=설계 조사, General-purpose=일반 복합 업무, Custom=전문 역할. 종류/도구 버전 차이.
Project .claude/agents/, User ~/.claude/agents/.
가상 기상 시뮬레이션 수치 검증:
```markdown
---
name: numerical-reviewer
description: Review numerical algorithms for precision and stability.
tools: Read, Grep, Glob
model: sonnet
---
You are a numerical software reviewer.
Review the assigned algorithms for:
- Floating-point precision errors
- Boundary conditions
- Numerical instability
- Incorrect mathematical assumptions
Return findings with:
- File and function references
- Evidence
- Severity
- Suggested corrections
```
description=누구를 언제 선택; 본문=어떻게 수행; tools=사용 도구; Task/Agent=실행 위임. 시험 가이드 Task, 최신 제품 Agent 명칭 가능. Read는 파일 읽기. Skill은 절차, Subagent는 실행 주체. Q07에서 선택과 호출 모두 정답.

## 8. Hooks & Deterministic Enforcement

A hook is an event-driven handler that executes predefined logic at specific points in an agent's lifecycle.
| Event | 시점/목적 |
|---|---|
| SessionStart | 세션 시작, 환경/문맥 |
| UserPromptSubmit | 요청 제출, 검증/문맥 |
| PreToolUse | 실행 전, 차단/검증 |
| PermissionRequest | 권한 요청 |
| PostToolUse | 성공 후, 포맷팅/로그 |
| PostToolUseFailure | 실패 후 |
| SubagentStart / SubagentStop | 전문 에이전트 시작/종료 |
| Stop | 메인 턴 종료 시도, 완료 조건 |
| PreCompact | 압축 전 |
| SessionEnd | 세션 종료 |

```mermaid
flowchart TD
    S[SessionStart] --> U[UserPromptSubmit]
    U --> P[PreToolUse]
    P -->|Blocked| X[Reject]
    P -->|Not blocked; permissions satisfied| T[Tool execution]
    T --> Q[PostToolUse]
    Q --> F[Stop]
    F -->|More work| P
    F -->|Complete| E[Turn complete]
```
Stop은 턴 종료, SessionEnd는 세션 종료. PreToolUse는 예방, PostToolUse는 이미 발생한 변경 감지 및 후처리. Mandatory policies should be enforced programmatically, rather than relying solely on probabilistic model compliance.

가상 의료기기 시뮬레이션 보호 설정 파일. .claude/settings.json:
```json
{"hooks":{"PreToolUse":[{"matcher":"Edit|Write","hooks":[{"type":"command","command":"python \"$CLAUDE_PROJECT_DIR/.claude/hooks/protect_files.py\""}]}]}}
```
.claude/hooks/protect_files.py:
```python
import json
import os
import sys
from pathlib import Path
try:
    event = json.load(sys.stdin)
    project = Path(os.environ["CLAUDE_PROJECT_DIR"]).resolve()
    raw_path = Path(event["tool_input"]["file_path"])
    target = (raw_path if raw_path.is_absolute() else project / raw_path).resolve()
    protected = (project / "certified-config").resolve()
    if target.is_relative_to(protected):
        print("Modification of certified configuration files is prohibited.", file=sys.stderr)
        sys.exit(2)
except Exception:
    print("Unable to validate the requested file operation.", file=sys.stderr)
    sys.exit(2)
sys.exit(0)
```
Python 3.9+. 표준 입력 JSON, matcher 대상 Edit/Write. exit 0 다음 권한 평가 등 진행, exit 2 차단 가능한 이벤트에서 차단, 기타 이벤트별 오류 처리. PostToolUse로 원래 실행을 되돌릴 수 없음. Bash/MCP/별도 프로세스/경로 경합 등까지 완전 통제하는 코드는 아님. OS 파일 권한, 샌드박스, 제한 계정, 기타 경로 검사 및 Hook 실패 처리 확인. 실행 미검증.
실습: 보호 대상이고 모델이 규칙을 무시하면 prompt만 사용 시 변경 가능, PreToolUse 정상 차단, PostToolUse 변경 후 발견. 보호 대상이 아니거나 모델이 스스로 요청하지 않으면 해당 위반 없음. Hook 정상 설치 및 대상 변경 경로 검사 가정.

## 9. Permission Management

| 파일 | 목적 |
|---|---|
| CLAUDE.md | 모델 지침 |
| settings.json | 권한/Hook/실행 설정 |
| .mcp.json | 프로젝트 MCP |
| SKILL.md | 업무 절차 |
| .claude/agents/*.md | 에이전트 정의 |

Managed 정책, 명령행 설정, Local .claude/settings.local.json, Project .claude/settings.json, User ~/.claude/settings.json 순으로 일반적인 높은 우선순위. 설정별 병합 방식 및 deny 규칙 확인.
```json
{"permissions":{"allow":["Read","Grep","Glob","Bash(pytest *)"],"ask":["Bash(git push *)"],"deny":["Read(./.env)","Read(./secrets/**)","Edit(./certified-config/**)"]}}
```
예시 일부 규칙만 포함. 다른 접근 경로 제한 추가.
| Mode | 기능 |
|---|---|
| default | 일반 권한 평가 |
| acceptEdits | 일정 파일 수정 자동 허용 |
| plan | 읽기 중심 계획 |
| dontAsk | 대화형 권한 요청 없이 기존 정책 |
| bypassPermissions | 일반 권한 확인 우회, 고위험 |

도구 사전 허용, deny, PreToolUse 검사, OS sandbox, backend authorization, parameter-specific approval은 별개 계층. CI 편의를 위해 무제한 권한을 부여하지 않음.

## 10. Secret Management

가상 악보 판매 서비스 공통 .mcp.json:
```json
{"mcpServers":{"score-catalog":{"type":"http","url":"https://example.com/mcp","headers":{"Authorization":"Bearer ${SCORE_TOKEN}"}}}}
```
공통 Git에는 서버 이름, endpoint, transport, credential reference, 공통 지침/정책. 개인 환경에는 실제 토큰, API key, private key, client secret, 개인 설정. CI는 적절히 제한된 전용 자격증명/비밀 저장소, 운영 배포는 별도 권한/승인.
```gitignore
.env
.env.local
.claude/settings.local.json
CLAUDE.local.md
secrets/
```
.gitignore는 이미 추적/커밋된 비밀 제거 아님. 노출된 토큰 폐기/교체, 추적 제거, 적절한 이력 정리.
### 집중 보충: Q13
가상 박물관 exhibition 서버. 잘못된 방식 1: Authorization: Bearer shared-token을 Git에 커밋. 잘못된 방식 2: {"developer_tokens":{"alice":"alice-private-token","bob":"bob-private-token","charlie":"charlie-private-token"}}를 Git에 저장. 둘 다 실제 비밀 노출, 두 번째는 개별 토큰 조건만 충족.
올바른 방식:
```json
{"mcpServers":{"exhibition":{"type":"http","url":"https://example.com/mcp","headers":{"Authorization":"Bearer ${EXHIBITION_TOKEN}"}}}}
```
```bash
# Developer A의 개인 실행 환경
export EXHIBITION_TOKEN="alice-private-token"
# Developer B의 별도 환경
export EXHIBITION_TOKEN="bob-private-token"
```
가상 토큰/URL. 실제 운영에서는 안전한 비밀 저장소 활용.
```mermaid
flowchart TD
    G[Shared .mcp.json: reference only] --> A[Developer A]
    G --> B[Developer B]
    G --> C[Developer C]
    A --> TA[Private token A]
    B --> TB[Private token B]
    C --> TC[Private token C]
    TA --> M[Same MCP server]
    TB --> M
    TC --> M
```
| 구성 | 공통 설정 | 개인 인증 | 실제 비밀 Git 외부 |
|---|---|---|---|
| 공유 설정 + 개인 환경변수/secret store | O | O | O |
| 공유 설정 + 개별 평문 Git 저장 | O | O | X |
| 공유 설정 + 공통 토큰 Git 저장 | O | X | X |
| 공유 설정 + 공통 토큰 Git 외부 | O | X | O |
| 독립 개인 설정 | 일관성 보장 어려움 | 가능 | 가능 |

실습에서 공유 설정/개별 인증/저장 위치를 바꿔 세 조건 모두 참인지 확인. Valid = SharedConfig AND IndividualCredentials AND NoSecretsInGit.
03강 최초 Q12는 환경변수 정답이나 공통 설정 누락, 03강 재시험 Q04는 공유 설정 정답이나 공통 토큰 커밋, 04강 Q13은 개별 평문 Git 저장 선택. 모든 조건을 함께 충족해야 한다. 영어 separate, plaintext, version-controlled, prohibits, satisfies all requirements 주의. 원인을 영어 독해로만 단정할 수 없음.
Share configuration, not credentials. Individual credentials must remain outside source control. A partially satisfied security requirement is not sufficient.

## 11. Plan Mode vs Direct Execution

Plan mode enables Claude Code to investigate a codebase and develop an implementation strategy before making source changes.
가상 교육 수학 프로그램 라이브러리 교체 60개 파일: 의존성, 결과/예외, 공개 인터페이스, 테스트, 전략 비교, 계획 검토 후 구현. 복잡도/불확실성/아키텍처 영향이 크면 Plan.
Direct execution is appropriate for well-understood tasks with a clear and limited scope.
```python
# Before
def calculate_average(values):
    return sum(values) / len(values)

# After: 요구사항상 빈 배열은 None
def calculate_average(values):
    if not values:
        return None
    return sum(values) / len(values)
```
단일 재현 오류/오타는 직접 수정하고 회귀 테스트. 대규모 데이터 모델 및 공개 인터페이스 개편은 Plan.
```mermaid
flowchart TD
    A[Main agent in Plan Mode] --> B[Explore dependencies]
    A --> C[Explore public interfaces]
    A --> D[Explore test coverage]
    B --> E[Consolidate findings]
    C --> E
    D --> E
    E --> F[Implementation plan]
    F --> G[Developer review]
    G --> H[Execute reviewed plan]
```
독립 조사 위임 시 명시적 입력/산출물 전달. Q08 70개 파일 직렬화 변경은 Plan, Q09 명확한 null 단일 함수 오류는 direct+regression. 가장 단순한 적합한 설계.

## 12. Iterative Refinement

Concrete Input/Output Examples: 가상 자막 시간 변환 "readable time" 대신 65→00:01:05, 3600→01:00:00, 0→00:00:00, 음수 ValueError. 90000→25:00:00 (24시간 순환 금지).
```python
import pytest
from formatter import format_duration
@pytest.mark.parametrize("seconds, expected", [
    (0,"00:00:00"),(65,"00:01:05"),(3600,"01:00:00"),
    (86399,"23:59:59"),(90000,"25:00:00")])
def test_format_duration(seconds, expected):
    assert format_duration(seconds) == expected
def test_negative_duration():
    with pytest.raises(ValueError):
        format_duration(-1)
```
최초 구현:
```python
def format_duration(seconds):
    hours=(seconds//3600)%24
    minutes=(seconds%3600)//60
    remaining=seconds%60
    return f"{hours:02d}:{minutes:02d}:{remaining:02d}"
```
예상 실패 90000 expected 25:00:00 actual 01:00:00; negative expected ValueError, no exception.
개선:
```python
def format_duration(seconds):
    if seconds < 0:
        raise ValueError("Duration cannot be negative")
    hours,remainder=divmod(seconds,3600)
    minutes,remaining=divmod(remainder,60)
    return f"{hours:02d}:{minutes:02d}:{remaining:02d}"
```
실제 pytest 실행 미검증. Test-driven iteration uses executable test cases and failure feedback to guide progressive implementation improvements.
```mermaid
flowchart LR
    A[Expected behavior] --> B[Implement]
    B --> C[Run tests]
    C -->|Fail / feedback| B
    C -->|Pass| D[Verified result]
```
보충 숫자 파일명: 1→0001, 42→0042, 9999→9999, 10000→ValueError. pytest parametrize 세 정상 케이스, test_overflow with pytest.raises(ValueError): format_number(10000). 예제 함수 미구현/실행 미검증.
### Interview Pattern
가상 영상 캐시 요구사항: cache key(해상도/인코딩), expiration, invalidation(원본 변경), capacity, concurrency, failure mode.
```text
Before implementing the video processing cache, interview me about the requirements.
Identify decisions concerning cache invalidation, capacity limits, concurrent requests,
failure handling, and performance expectations.
Do not begin implementation until the major requirements and trade-offs are clarified.
```
Interview는 미정 요구사항 발견, Plan은 구현 전략 조사.
### Interacting vs Independent Issues
전자 대출 시스템의 대출 기간/연체료/반납 시간은 날짜 공통 로직 의존, 함께 분석 및 조정. 화면 오타/검색 정렬/보고서 확장자는 독립, 순차 수정 및 개별 검증 유리. 작업 공간 분리 및 통합 검증 가능하면 병렬화 가능. 필수 검사를 제거하는 최적화는 잘못.

## 13. Context & Session Management

| 명령 | 용도 |
|---|---|
| /memory | 지침 확인 |
| /context | 문맥 사용 |
| /compact | 요약 압축 |
| /clear | 새 문맥 |
| /permissions | 권한 |
| /agents | 전문 에이전트 |
| /hooks | 훅 |
| /mcp | 연결 |

Resume=기존 업무 이어가기, Clear=무관한 새 업무, Compact=현재 업무 문맥 공간, Conversation Fork=같은 대화에서 대안 분기, Subagent/Skill Fork=탐색 문맥 격리. 버전별 기능 확인.
압축이 모든 세부사항 보존 보장 아님. CLAUDE.md에 지속 지침, docs/implementation-plan.md, design-decisions.md, progress.md에 중요 상태/결정 기록. 대화 지속과 업무 성공 별개. 06강에서 상세 복습.

## 14. CI/CD Integration

Interactive claude vs non-interactive claude -p / --print. -p 자체로 권한 문제가 해결되는 것은 아님.
```bash
claude -p "Review the proposed changes." --output-format json \
  --json-schema "$(cat review-schema.json)"
```
--output-format json은 CLI 응답 형식, --json-schema는 업무 결과 제약. structured_output 존재 및 실제 결과 확인. --max-turns, --max-budget-usd는 지원 환경 보호 한도. 정상 실행과 실제 업무 성공 별개.
가상 디지털 지도 편집 프로그램 review-schema.json:
```json
{"type":"object","properties":{"findings":{"type":"array","items":{"type":"object","properties":{"file":{"type":"string"},"line":{"type":"integer","minimum":1},"severity":{"type":"string","enum":["critical","high","medium","low"]},"message":{"type":"string"},"suggested_fix":{"type":"string"}},"required":["file","line","severity","message","suggested_fix"],"additionalProperties":false}}},"required":["findings"],"additionalProperties":false}
```
JSON 형식이 맞아도 실제 파일/라인/문제 근거 별도 검증. No findings와 review failed 구분.
### Independent Review
구현 세션에서 자기 검토 시 기존 판단의 영향 가능. 새 독립 리뷰 세션에 변경 코드, 요구사항, 표준, 테스트 결과 전달. 독립 세션은 문맥을 전혀 주지 않는다는 의미 아님.
### Duplicate Findings
첫 커밋 R001 입력 검증, R002 파일 처리, R003 테스트 누락. 두 번째 R001/R002 수정, R003 남음, R004 신규. 이전 결과와 현재 diff로 해결/미해결/신규 판정, 안정 ID로 댓글 갱신/신규 생성. 최신 결과에서 사라졌다는 이유만으로 해결 확정 금지. 채점 추가 사례 ISSUE-001 resolved, ISSUE-002/003 unresolved, ISSUE-004 new.
```text
Review the latest code changes.
Previous review findings are provided as context.
- Determine which previous findings remain unresolved.
- Report genuinely new findings.
- Do not report resolved findings as active issues.
- Include the previous finding ID when applicable.
```
### Test Generation
달력 테스트 기존 일반 날짜/윤년/잘못된 월 입력, 누락 연도 변경/시간대 변경. 기존 테스트 및 fixture를 검사하고 미검증 경계, 실패, 중요 업무 규칙 우선. 중복 피하고 외부 관찰 동작을 테스트. CLAUDE.md에 테스트 표준.
```mermaid
flowchart TD
    A[Pull request] --> B[Checkout and collect diff]
    B --> C[Load trusted project instructions]
    C --> D[Fresh review session]
    D --> E[Structured JSON findings]
    E --> F{Valid output?}
    F -->|No| G[Automation failure]
    F -->|Yes| H[Validate evidence and deduplicate]
    H --> I[Post findings]
    B --> J[Automated tests]
    I --> K[Human review and branch policy]
    J --> K
    K --> L[Authorized merge]
```
review.sh 예제:
```bash
#!/usr/bin/env bash
set -euo pipefail
BASE_SHA="${1:?Base commit SHA is required}"
git diff "$BASE_SHA" HEAD > review-diff.txt
claude -p \
  "Review review-diff.txt and the relevant source files.
   Follow the project review standards in CLAUDE.md.
   Report evidence-backed defects, not style preferences.
   Do not modify any files." \
  --allowedTools "Read,Grep,Glob" \
  --permission-mode dontAsk \
  --output-format json \
  --json-schema "$(cat review-schema.json)" \
  --max-turns 20 \
  --max-budget-usd 2 \
  > review-response.json
jq -e '
  .structured_output
  | select(type == "object")
  | select(.findings | type == "array")
' review-response.json > review-findings.json
```
allowedTools만으로 읽기 전용 보장 아님. 쓰기/네트워크/토큰/샌드박스 제한, 전체 schema 및 근거 검증 추가.
강의의 GitHub Actions 개념 예시(운영 사용 전 보안 검토 필수):
```yaml
name: AI Code Review
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  contents: read
jobs:
  review:
    runs-on: self-hosted
    timeout-minutes: 15
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Run independent review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          BASE_SHA: ${{ github.event.pull_request.base.sha }}
        run: |
          bash ./scripts/review.sh "$BASE_SHA"
```
Claude Code 설치 및 인증 준비 가정. 위 예시를 신뢰하지 않는 PR에서 그대로 실행하면 PR 스크립트/Hook/Skill/설정이 비밀정보를 가진 Runner에서 실행될 위험. 신뢰된 실행기/스크립트와 격리된 환경을 사용하고 게시 권한은 검증된 산출물 전용 단계로 분리. self-hosted runner와 PR 코드를 그대로 결합하는 것은 운영 권장 아님. 실제 실행 검증하지 않음.
| 상태 | 의미 |
|---|---|
| Review Success | 검토 기능 결과 생성 |
| No Findings | 설정 범위 내 발견 없음 |
| Findings Detected | 문제 발견 |
| Review Failed | 검토 기능 실패 |
| Budget Exhausted | 시간/턴/비용 한도 |
| Merge Approved | 실제 병합 조건 충족 |

## 15. Integrated Scenario

가상 철도 시뮬레이션 프로그램:
```text
railway-simulator/
  CLAUDE.md
  CLAUDE.local.md
  .mcp.json
  .gitignore
  .claude/
    settings.json
    settings.local.json
    rules/testing.md
    rules/documentation.md
    commands/review-changes.md
    skills/validate-route/SKILL.md
    skills/validate-route/references/calculation-guide.md
    agents/numerical-reviewer.md
    agents/test-reviewer.md
    hooks/protect-files.py
    hooks/format-source.sh
  src/routing/CLAUDE.md
  src/simulation/CLAUDE.md
  certified-models/
  tests/
  scripts/review.sh
  .github/workflows/review.yml
```
공통/경로별 규칙, 반복 검증 Skill, 방대한 탐색 Explore/Fork, 수학 검토 Subagent, 인증 모델 데이터 보호 PreToolUse+권한, 포맷팅 PostToolUse, 시간표 MCP, 개인 토큰, 엔진 개편 Plan, 단순 오류 direct, 독립 CI+structured result. 모든 파일 필수 아님.
```mermaid
flowchart TD
    A[Development request] --> B[Coordinator with instructions and skills]
    B --> C[Explore]
    B --> D[Plan]
    B --> E[Specialist review]
    C --> F[Execution policy]
    D --> F
    E --> F
    F --> G[Implement / Test / Refine]
    G --> H[Independent CI review]
    H --> I[Validated delivery]
```

## 16. Common Confusions & Trade-offs

| A / B | 차이 |
|---|---|
| User / Project / Directory CLAUDE.md | 개인 / 팀 / 관련 경로 |
| Import / paths | 문서 포함 / 조건부 로드 |
| CLAUDE.md / settings.json | 모델 지침 / 실행 설정 |
| Rules / Skills | 공통 규칙 / 전문 절차 |
| Slash command / Skill | 재사용 명령 / 지원 자료 포함 전문 기능 |
| Skill / Subagent | 업무 지식 / 실행 주체 |
| Context Fork / Conversation Fork | 독립 작업 / 대화 분기 |
| argument-hint / validation | 안내 / 실제 검증 |
| allowed-tools / deny | 사전 허용 / 차단 |
| PreToolUse / PostToolUse | 사전 예방 / 사후 처리 |
| Hook / prompt | 이벤트 실행 / 자연어 지시 |
| Plan / Direct | 불확실 복잡 / 명확 제한 |
| Interview / Plan | 요구사항 발견 / 구현 전략 |
| Resume / Compact / Clear | 재개 / 압축 / 초기화 |
| -p / --json-schema | 비대화형 / 출력 계약 |
| JSON output / schema | CLI 형식 / 내부 구조 |
| Independent / same-session review | 독립 검토 / 구현 문맥 연속 |
| Shared configuration / credentials | 공통 설정 / 인증 정보 |

Anti-pattern: 개인 지침에 팀 규칙, 모든 전문 업무를 CLAUDE.md에 넣기, import로 자동 문맥 감소 가정, 디렉터리 규칙 중복, fork가 모든 과거 대화를 안다고 가정, 필수 정책 자연어만, 사후 Hook으로 사전 차단, 모든 작업 Plan, CI 무제한 권한, 중복 댓글, 토큰 Git 커밋.

## 17. Bilingual Practice & Answer Analysis

[영어 원문·한국어 번역·전 선택지·답안·해설](../questions/04-claude-code-practice.md).
최초 14/15=93.3%, Q13 B→D 유일 오답, 단일 9/10, 복수 5/5. 8개 학습 영역 중 7개 만점, Secret Management 0/1. 재시험 4문항 미응시, 정답 미공개, 성적 제외.
Q01 팀 공통 지침 범위, Q02 선택 import, Q03 Skill, Q04 context:fork와 명시적 전달, Q05 paths, Q06 PreToolUse, Q07 description과 Task, Q08 Plan, Q09 direct+test, Q10 concrete example+executable tests, Q11 -p+JSON Schema, Q12 independent review+dedup, Q13 credentials, Q14 allowed-tools 실제 동작, Q15 project command. 문항별 보충 예시를 해당 섹션에 포함.
Context Passing과 Task 직접 개선 확인, Deterministic Control 개선 유지, Project Scope 및 복수 선택형 개선. Authorization/Approval 관련 구분 정확하나 직접 재검증과 구분. Conversation History, Stopping Conditions, Multiple Tool Calls 직접 재검증 필요. 특히 assistant tool-use + user tool-result 모두 보존 후 다음 호출; end_turn 정상 턴 종료와 최대 반복/시간/비용 보호 한도, 실제 업무 완료는 별개. Secret Management 반복 오답: 03강부터 공통 설정/개인 인증/비밀 커밋 금지 조건 일부만 충족. 04강 14/15는 실제 시험 합격 확률 아님.
누적: 01강 7/15, 4/8, 4/8, 18/20; 02강 12/15; 03강 13/15, 3/4; 04강 14/15. 총 75/100=75%, 한영 60/69=87.0%, 영어 전용 15/31=48.4%. 시험 난이도/범위/반복 여부 다름; 영어 독해 향상 별도 측정 필요. 복수 선택형 02강 1/3, 03강 최초 3/4, 재시험 1/2, 04강 5/5.

## 18. Key Takeaways

Store shared development standards at the project level. Load path-specific conventions when relevant files are accessed. Use skills for reusable task-specific procedures. Isolate verbose discovery but pass required context explicitly. Enforce mandatory policies before prohibited actions execute. Plan complex changes, directly execute well-scoped tasks. Use concrete examples and test feedback. Independent review and structured output in CI. Share configuration, not credentials.

## 19. Important Keywords

| English | 한국어 | 핵심 의미 및 시험 포인트 |
|---|---|---|
| Persistent Instructions / CLAUDE.md | 지속 지침 / 지침 파일 | 공통 규칙 전달 |
| Auto Memory | 자동 메모리 | 발견 정보 축적 |
| Configuration Hierarchy / Managed Settings | 설정 계층 / 관리 정책 | 범위·우선순위 |
| User / Project / Directory / Local Instructions | 사용자 / 프로젝트 / 경로 / 개인 지침 | 적용 범위 구분 |
| Modular Configuration / Selective Import / @path | 설정 모듈화 / 선택 참조 | 재사용 및 관련 지침 |
| Monolithic Configuration / Context Dilution | 대형 단일 설정 / 문맥 희석 | 불필요한 정보 |
| Path-specific Rules / YAML Frontmatter / Glob Pattern | 경로 규칙 / YAML 메타데이터 / 패턴 | 조건부 로드 |
| Conditional Loading / /memory | 조건부 로딩 / 메모리 확인 | 설정 진단 |
| Custom Slash Command / Agent Skill / SKILL.md | 사용자 명령 / 스킬 / 정의 파일 | 반복 전문 업무 |
| Progressive Disclosure / On-demand Invocation | 점진 정보 공개 / 필요시 호출 | 필요한 자료만 |
| description / argument-hint / $ARGUMENTS | 설명 / 인자 안내 / 전달 인자 | 선택 및 입력 |
| allowed-tools / disallowed-tools | 사전 허용 / 제한 도구 | 허용과 차단 구분 |
| disable-model-invocation | 자동 호출 비활성화 | 사용자 시작 |
| context: fork / Context Isolation / Explicit Context Passing | 독립 실행 / 문맥 격리 / 명시 전달 | 필요한 정보 전달 |
| Explore / Plan / Custom Subagent | 탐색 / 계획 / 전문 에이전트 | 역할 분리 |
| Task / Agent Tool | 위임 도구 | 서브에이전트 호출 |
| Lifecycle Hook / Event-driven Handler / Matcher | 생명주기 훅 / 이벤트 처리 / 일치 조건 | 이벤트 기반 실행 |
| PreToolUse / PostToolUse / PostToolUseFailure | 실행 전 / 후 / 실패 후 훅 | 예방 / 처리 / 오류 |
| Stop Hook / Exit Code | 턴 종료 훅 / 종료 코드 | 완료 조건 |
| Deterministic Enforcement / Probabilistic Compliance | 결정론적 강제 / 확률적 준수 | 실제 정책 vs 모델 지시 |
| Permission Rule / Allow / Ask / Deny / Permission Mode | 권한 규칙 / 허용 / 확인 / 차단 / 모드 | 통제 |
| Pre-approval / Sandboxing / Least Privilege / Fail-closed | 사전 허용 / 격리 / 최소 권한 / 실패 시 차단 | 안전한 실행 |
| Secret Management / Individual Credentials / Shared Configuration | 비밀 관리 / 개별 인증 / 공유 설정 | 분리 |
| Credential Reference / Plaintext Secret / Version Control | 인증 참조 / 평문 비밀 / 버전 관리 | 실제 값 커밋 금지 |
| Credential Rotation / Revocation | 인증 교체 / 폐기 | 노출 대응 |
| Mandatory Constraint | 필수 제약조건 | 모두 충족 |
| Plan Mode / Direct Execution | 계획 / 직접 실행 | 복잡도 판단 |
| Architectural Implications / Backward Compatibility | 아키텍처 영향 / 하위 호환성 | 계획 단서 |
| Iterative Refinement / Concrete Input/Output Examples | 반복 개선 / 구체 입출력 | 명확화 |
| Test-driven Iteration / Boundary Condition / Regression Test | 테스트 반복 / 경계 / 회귀 | 정확성 검증 |
| Interview Pattern / Interacting Issues / Independent Issues | 요구사항 인터뷰 / 상호 영향 / 독립 문제 | 분석 범위 |
| Session Resumption / Context Compaction | 세션 재개 / 문맥 압축 | 업무 지속 |
| Non-interactive Execution / -p / --print | 비대화형 실행 | CI |
| --output-format json / --json-schema | JSON 출력 / 스키마 | 실행 형식과 업무 계약 |
| Independent Review / Review Finding | 독립 검토 / 발견 사항 | 근거 기반 |
| Stable Identifier / Deduplication / Unresolved Finding | 안정 ID / 중복 제거 / 미해결 문제 | 결과 상태 관리 |
| Test Coverage Gap / Execution Budget | 테스트 누락 / 실행 예산 | 개선과 보호 한도 |

다음 05강 Prompt Engineering & Structured Output. 기존 일정 변경 없음.
