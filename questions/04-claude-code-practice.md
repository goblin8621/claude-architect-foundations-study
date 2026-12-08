# 04강 예상문제 및 해설 | Claude Code

- 최초 한영 병기 14/15 (93.3%), 단일 9/10, 복수 5/5. Q13 오답. 재시험 4문항 미응시.
- 학습용 창작 문제이며 실제 기출이 아님. 복수 선택 완전 일치 기준. 영어 원문과 한국어 번역 및 해설을 Markdown으로 정리(번역/해설 일부 재구성).
- [강의](../lessons/04-claude-code.md)

## 최초 시험 (15문항)

### Q01

A software team discovers that experienced developers receive the correct project-specific testing instructions in Claude Code, but newly onboarded developers do not. The instructions are currently stored in each experienced developer's ~/.claude/CLAUDE.md file. Which change BEST addresses the root cause?

개발팀의 기존 개발자에게는 프로젝트별 테스트 지침이 적용되지만 신규 개발자에게는 적용되지 않습니다. 지침은 기존 개발자의 ~/.claude/CLAUDE.md에 있습니다. 근본 원인을 가장 잘 해결하는 변경은?

- A. Increase the context window for newly onboarded developers.
  - 신규 개발자의 컨텍스트 윈도우를 늘린다.
- B. Require every developer to independently maintain a different personal instruction file.
  - 모든 개발자가 서로 다른 개인 지침 파일을 독립 관리한다.
- C. Move the shared testing instructions into a version-controlled project-level CLAUDE.md file.
  - 공통 테스트 지침을 버전 관리되는 프로젝트 수준 CLAUDE.md로 이동한다.
- D. Create a new MCP server to replace all project instructions.
  - 프로젝트 지침을 대체할 새 MCP 서버를 만든다.

제출: C / 정답: C / **정답**

- A (오답): 문맥 크기 문제가 아님
- B (오답): 공통 지침 불일치
- C (정답): 팀 공유 범위로 이동하여 근본 해결
- D (오답): 외부 연동은 불필요

### Q02

A repository contains separate audio-processing, image-processing, and document-processing packages. Each package has distinct engineering standards documented in existing Markdown files. The team wants maintainers to reuse relevant standards without importing every package's standards into every task. Which approach is MOST appropriate?

저장소에 오디오, 이미지, 문서 처리 패키지가 각각 존재하며 기존 Markdown 개발 표준이 서로 다릅니다. 모든 작업에 모든 표준을 불러오지 않고 관련 표준을 재사용하는 가장 적합한 방법은?

- A. Use package-level CLAUDE.md files that selectively import the relevant standards with @path references.
  - 관련 표준을 @path로 선택적으로 가져오는 패키지 수준 CLAUDE.md를 사용한다.
- B. Import every available standards document into the root CLAUDE.md regardless of relevance.
  - 관련성과 무관하게 모든 표준 문서를 루트 CLAUDE.md에 가져온다.
- C. Delete the existing standards and ask Claude to infer them from the package names.
  - 기존 표준을 삭제하고 패키지 이름에서 추론하도록 한다.
- D. Duplicate every standards document in every developer's personal settings directory.
  - 모든 표준을 각 개발자의 개인 설정 디렉터리에 복제한다.

제출: A / 정답: A / **정답**

- A (정답): 관련 범위만 참조, 재사용과 문맥 효율
- B (오답): 무관한 문맥 로드
- C (오답): 실제 규칙 추론 불가
- D (오답): 중복 및 불일치

### Q03

A team frequently performs accessibility audits that require a detailed, reusable procedure and supporting reference documents. The procedure is unnecessary for most ordinary development tasks. Which configuration BEST supports this requirement?

개발팀은 상세하고 재사용 가능한 절차 및 참고 문서가 필요한 접근성 감사를 자주 수행합니다. 일반 업무 대부분에는 불필요합니다. 가장 적합한 설정은?

- A. Include the complete audit procedure in every user-level CLAUDE.md file.
  - 모든 개인 CLAUDE.md에 전체 감사 절차를 포함한다.
- B. Add the entire procedure to an always-loaded rule without path scoping.
  - 경로 범위 없이 항상 로드되는 규칙에 전체 절차를 넣는다.
- C. Require developers to rewrite the full audit prompt manually for every invocation.
  - 매번 전체 감사 프롬프트를 직접 작성한다.
- D. Create a project-scoped skill with a SKILL.md file and supporting reference materials.
  - SKILL.md 및 참고자료를 갖춘 프로젝트 범위 Skill을 만든다.

제출: D / 정답: D / **정답**

- A (오답): 개인 범위 및 불필요한 문맥
- B (오답): 항상 로드되어 비효율
- C (오답): 재사용 불가
- D (정답): 필요시 전문 업무와 지원 자료 활용

### Q04

A reusable codebase investigation skill performs extensive searches and produces large intermediate tool outputs. The team wants these outputs isolated from the main conversation while ensuring the investigation agent receives enough information to perform the requested task. Which TWO practices are appropriate? (Select TWO.)

코드베이스 조사 Skill이 광범위한 검색과 많은 중간 결과를 생성합니다. 메인 대화에서 격리하면서 조사에 충분한 정보를 전달하려면? (두 개 선택)

- A. Configure the skill with context: fork to execute in an isolated subagent context.
  - context: fork로 독립 서브에이전트 문맥에서 실행한다.
- B. Assume that the forked skill automatically receives the complete main conversation history.
  - 메인 대화 이력 전체가 자동 전달된다고 가정한다.
- C. Explicitly include the investigation objective, relevant inputs, and expected deliverables in the skill's task instructions.
  - 조사 목표, 관련 입력, 기대 산출물을 명시적으로 포함한다.
- D. Copy every intermediate search result into the main conversation before allowing the investigation to continue.
  - 조사를 계속하기 전에 모든 중간 결과를 메인 대화에 복사한다.

제출: AC / 정답: AC / **정답**

- A (정답): 중간 결과 격리
- B (오답): 전체 상속 가정 금지
- C (정답): 필요 정보 명시 전달
- D (오답): 격리 목적 위반

### Q05

A monorepo stores test files alongside implementation files across dozens of unrelated directories. The team wants a single testing convention to load when Claude works on matching test files, without loading it for unrelated source files. Which solution is MOST appropriate?

모노레포 여러 디렉터리에 구현 및 테스트 파일이 함께 존재합니다. 일치하는 테스트 파일 작업 때만 공통 테스트 규칙을 로드하려면?

- A. Place a complete copy of the testing convention in every directory-level CLAUDE.md file.
  - 모든 디렉터리 CLAUDE.md에 테스트 규칙 전체 복사본을 넣는다.
- B. Create a rule in .claude/rules/ with YAML paths frontmatter matching test files across the repository.
  - 저장소 테스트 파일에 일치하는 YAML paths를 .claude/rules/에 정의한다.
- C. Load the testing convention in every session through a user-level CLAUDE.md file.
  - 사용자 CLAUDE.md를 통해 모든 세션에 로드한다.
- D. Require a separate MCP server for each directory containing test files.
  - 테스트 파일이 있는 디렉터리마다 MCP 서버를 만든다.

제출: B / 정답: B / **정답**

- A (오답): 중복 및 무관 파일 로드
- B (정답): 패턴 기반 조건부 규칙
- C (오답): 관련 없는 프로젝트에도 적용
- D (오답): 외부 연동 불필요

### Q06

A development team must prevent Claude Code from modifying protected configuration files through Edit and Write operations. A previous natural language instruction in CLAUDE.md was occasionally ignored. Which mechanism BEST prevents the prohibited tool operations before they occur?

Edit 및 Write로 보호 설정 파일을 변경하지 못하게 해야 합니다. CLAUDE.md 자연어 지시는 간혹 무시되었습니다. 실행 전 차단 방법은?

- A. Add a longer natural language reminder to CLAUDE.md.
  - CLAUDE.md에 더 긴 자연어 경고를 넣는다.
- B. Use a PostToolUse hook to detect changes after the files have already been modified.
  - 변경 후 PostToolUse로 감지한다.
- C. Increase the model's reasoning effort and trust its confidence assessment.
  - 추론 능력을 높이고 확신도를 신뢰한다.
- D. Implement a PreToolUse hook that validates the target path and blocks prohibited Edit or Write calls.
  - 대상 경로 검사 및 금지된 Edit/Write를 차단하는 PreToolUse를 구현한다.

제출: D / 정답: D / **정답**

- A (오답): 확률적 지시
- B (오답): 사후 감지
- C (오답): 성능은 정책 강제 아님
- D (정답): 실행 전 실제 차단

### Q07

A developer registers a specialized numerical-analysis subagent and wants the coordinator to reliably select and invoke it. According to the Agent SDK terminology used in the exam guide, which TWO configurations directly support these requirements? (Select TWO.)

전문 수치 분석 서브에이전트를 등록하고 코디네이터가 정확하게 선택하고 호출하기를 원합니다. 시험 가이드 Agent SDK 용어 기준 적합한 설정 두 가지는? (두 개 선택)

- A. Use Read as the tool responsible for spawning specialized subagents.
  - Read로 전문 서브에이전트를 생성한다.
- B. Provide a clear agent description specifying when numerical analysis is required.
  - 수치 분석이 필요한 상황을 설명하는 명확한 description을 제공한다.
- C. Give every specialized agent an identical description to simplify routing.
  - 모든 전문 에이전트에 동일 description을 부여한다.
- D. Configure the coordinator to invoke registered subagents through the Task tool.
  - Task로 등록된 서브에이전트를 호출하도록 구성한다.

제출: BD / 정답: BD / **정답**

- A (오답): Read는 파일 읽기
- B (정답): 라우팅 선택 기준
- C (오답): 역할 경계 혼동
- D (정답): 시험 가이드상 업무 위임

### Q08

A developer needs to replace a serialization library used by 70 source files. Several migration approaches are possible, and the choice could affect public interfaces, backward compatibility, and existing tests. Which development workflow is MOST appropriate?

70개 파일에서 사용하는 직렬화 라이브러리를 교체해야 합니다. 여러 전략이 가능하며 공개 인터페이스, 하위 호환성, 테스트에 영향이 있습니다. 적합한 워크플로는?

- A. Begin with plan mode to investigate dependencies and compare migration strategies, then implement the reviewed plan.
  - Plan Mode로 의존성과 전략을 조사·비교한 뒤 검토된 계획을 구현한다.
- B. Immediately rewrite all affected files without investigating compatibility requirements.
  - 호환성 조사 없이 모든 파일을 즉시 재작성한다.
- C. Use direct execution for every file independently without coordinating shared interface changes.
  - 공통 인터페이스 조정 없이 파일별 독립 직접 수정한다.
- D. Remove the existing tests before migration to reduce implementation complexity.
  - 복잡도 감소를 위해 기존 테스트를 제거한다.

제출: A / 정답: A / **정답**

- A (정답): 복잡한 변경 사전 조사
- B (오답): 재작업 및 호환성 위험
- C (오답): 공통 의존성 위반
- D (오답): 검증 수단 제거

### Q09

A production bug has been traced to a single function that fails when an optional input value is null. The expected behavior is documented, and a reproducible failing test is available. Which approach is MOST efficient while preserving correctness?

운영 오류의 원인이 null 선택 입력에 실패하는 단일 함수로 확인되었습니다. 기대 동작 문서 및 재현 테스트가 있습니다. 정확성을 유지하는 효율적 방법은?

- A. Create a full architectural redesign of the application before changing the function.
  - 함수 수정 전에 전체 아키텍처를 재설계한다.
- B. Spawn several independent agents to rewrite every module that imports the function.
  - 함수 참조 모듈을 모두 재작성하도록 여러 에이전트를 생성한다.
- C. Use direct execution to make the targeted fix and run the relevant regression tests.
  - 직접 실행으로 표적 수정하고 관련 회귀 테스트를 실행한다.
- D. Remove the failing test and treat the absence of test failures as successful resolution.
  - 실패 테스트를 제거하고 실패가 없다는 것을 해결로 간주한다.

제출: C / 정답: C / **정답**

- A (오답): 과도한 설계
- B (오답): 불필요 변경
- C (정답): 범위 명확, 검증 유지
- D (오답): 오류 해결이 아님

### Q10

A data-formatting function produces inconsistent results when Claude receives only a prose description of the desired transformation. The developer also needs reliable handling of boundary conditions. Which TWO practices BEST support iterative refinement? (Select TWO.)

자연어 설명만 제공하면 데이터 변환 함수가 일관되지 않고 경계 조건도 정확히 처리해야 합니다. 반복 개선에 적합한 두 가지 방법은? (두 개 선택)

- A. Provide additional vague instructions without specifying expected outputs.
  - 기대 출력 없이 모호한 지시를 더한다.
- B. Provide concrete input/output examples that clarify the expected transformation.
  - 기대 변환을 명확히 하는 구체적 입출력 예시를 제공한다.
- C. Remove boundary-condition tests to simplify the implementation.
  - 구현 단순화를 위해 경계 테스트를 제거한다.
- D. Create executable tests for normal and boundary cases and use failure feedback to refine the implementation.
  - 정상/경계 실행 테스트를 작성하고 실패 피드백으로 개선한다.

제출: BD / 정답: BD / **정답**

- A (오답): 모호성 유지
- B (정답): 기대 결과 명확
- C (오답): 필수 검증 포기
- D (정답): 실제 동작 검증 및 개선

### Q11

A team wants Claude Code to run an automated pull request review in CI without requiring interactive input. The review results must conform to a predefined structure for automated processing. Which TWO CLI practices are appropriate? (Select TWO.)

CI에서 대화형 입력 없이 PR 검토를 수행하고 자동 처리를 위한 사전 정의 구조를 충족해야 합니다. 적절한 CLI 방법 두 가지는? (두 개 선택)

- A. Use the -p or --print flag to run Claude Code non-interactively.
  - -p 또는 --print로 비대화형 실행한다.
- B. Use only interactive mode and wait for a developer to answer each prompt.
  - 대화형 모드만 사용하고 개발자 응답을 기다린다.
- C. Request an unrestricted natural language response and parse it using ad hoc string matching.
  - 제한 없는 자연어를 임의 문자열 일치로 파싱한다.
- D. Use --output-format json together with --json-schema to obtain structured review results.
  - --output-format json과 --json-schema를 함께 사용한다.

제출: AD / 정답: AD / **정답**

- A (정답): 비대화형 실행
- B (오답): 자동화 요구 위반
- C (오답): 파싱 불안정
- D (정답): JSON 형식 및 업무 구조 제약

### Q12

A CI review system runs after every new commit. It currently reviews code in the same conversation that originally generated the implementation and repeatedly posts findings that were already resolved or previously reported. Which TWO changes BEST address these problems? (Select TWO.)

CI 검토는 새 커밋마다 실행됩니다. 구현을 생성한 동일 대화에서 검토하고 해결되었거나 보고된 문제를 반복 게시합니다. 두 문제 해결 방법은? (두 개 선택)

- A. Increase the number of reviews within the original implementation conversation without changing its context.
  - 기존 구현 대화 문맥을 유지한 채 검토 횟수를 늘린다.
- B. Use a fresh, independent review session with the relevant code changes and project requirements.
  - 관련 변경 및 요구사항을 제공한 새 독립 리뷰 세션을 사용한다.
- C. Provide previous findings, identify unresolved or new issues, and deduplicate review comments using stable identifiers.
  - 이전 발견 사항을 제공하고 미해결/신규 문제를 식별해 안정 ID로 댓글 중복을 제거한다.
- D. Treat all previously reported findings as new issues after every commit.
  - 매 커밋마다 모든 이전 문제를 신규로 처리한다.

제출: BC / 정답: BC / **정답**

- A (오답): 기존 판단의 영향 유지
- B (정답): 독립 검토 및 필요한 문맥
- C (정답): 상태 확인과 중복 방지
- D (오답): 중복 악화

### Q13

A team uses a shared MCP server configuration for a project. Security policy requires a different access token for each developer and prohibits actual credentials from being committed to Git. Which approach satisfies these requirements?

팀은 공유 MCP 설정을 사용합니다. 정책은 개발자별 다른 토큰을 요구하고 실제 인증 정보 Git 커밋을 금지합니다. 요구사항 충족 방식은?

- A. Commit one shared administrator token in the project's .mcp.json so every developer has identical access.
  - 공통 관리자 토큰을 프로젝트 .mcp.json에 커밋한다.
- B. Store separate plaintext tokens for every developer in a version-controlled configuration file.
  - 개발자별 개별 평문 토큰을 버전 관리 설정 파일에 저장한다.
- C. Require each developer to use unrelated server endpoints instead of managing shared configuration.
  - 공유 설정 대신 개발자마다 서로 관련 없는 엔드포인트를 사용한다.
- D. Version-control the shared .mcp.json with credential references and resolve each developer's token through their private environment or secret store.
  - 인증 정보 참조가 포함된 공유 .mcp.json을 버전 관리하고 개인 환경 또는 비밀 저장소에서 각 토큰을 가져온다.

제출: B / 정답: D / **오답**

- A (오답): 개별 인증과 비밀 보호 모두 위반
- B (오답): 개별 토큰은 충족하나 실제 값 Git 저장 금지 위반
- C (오답): 공통 서버 설정과 인증 혼동
- D (정답): 세 조건 모두 충족

### Q14

A developer configures a skill with allowed-tools: Read, Grep, Glob and assumes that this setting alone guarantees that no other tool can ever execute during the skill. According to the current Claude Code product documentation, which statement is MOST accurate?

Skill의 allowed-tools: Read, Grep, Glob만으로 다른 도구 실행을 모두 차단할 수 있다고 가정합니다. 강의 당시 제품 문서 기준 가장 정확한 설명은?

- A. The setting automatically creates an operating-system sandbox that prevents all file writes.
  - 모든 파일 쓰기를 차단하는 OS 샌드박스를 자동 생성한다.
- B. The setting pre-approves the listed tools; other tools may still be governed by normal permissions, so strict restrictions require additional controls.
  - 지정 도구 사전 허용이며 다른 도구에는 일반 권한 정책이 적용될 수 있어 엄격한 제한에는 추가 통제가 필요하다.
- C. The setting grants administrator privileges to all listed tools and disables existing deny rules.
  - 관리자 권한을 부여하고 기존 deny를 비활성화한다.
- D. The setting guarantees that every operation initiated by the skill has received parameter-specific human approval.
  - 모든 작업의 파라미터별 인간 승인을 보장한다.

제출: B / 정답: B / **정답**

- A (오답): OS 격리와 다름
- B (정답): 사전 허용과 엄격 제한 구분
- C (오답): 관리자 권한/deny 무효 아님
- D (오답): 도구 허용과 실제 승인 별개

### Q15

A team wants a reusable project command named /generate-release-notes to be available to every contributor through version control. The command should not become a universal instruction that loads as part of every unrelated development task. Which configuration is MOST appropriate?

모든 기여자가 버전 관리로 /generate-release-notes 명령을 공유하고 관련 없는 업무에서는 보편 지침으로 로드하지 않기를 원합니다. 적합한 설정은?

- A. Add the full release-note procedure to every developer's ~/.claude/CLAUDE.md file.
  - 모든 개발자의 ~/.claude/CLAUDE.md에 전체 절차를 넣는다.
- B. Create an always-loaded root-level rule requiring release notes for every user request.
  - 모든 요청마다 릴리즈 노트를 요구하는 상시 루트 규칙을 만든다.
- C. Define a project-scoped command in .claude/commands/ or an equivalent project skill invoked on demand.
  - .claude/commands/의 프로젝트 명령 또는 필요시 호출되는 동등한 프로젝트 Skill을 정의한다.
- D. Create a different personal command name for each developer and exclude all definitions from version control.
  - 개인별 다른 명령 이름을 만들고 버전 관리에서 제외한다.

제출: C / 정답: C / **정답**

- A (오답): 개인 범위
- B (오답): 관계없는 업무에 로드
- C (정답): 공유 및 필요시 호출
- D (오답): 팀 일관성 없음

## 오답 확인 재시험 (4문항, 미응시)

종료 요청에 따라 미응시로 기록. 정답 및 해설은 공개하지 않으며 성적에 반영하지 않음.

### R01

A team developing a digital art application uses the same remote MCP server. Company policy requires separate access tokens for every developer and prohibits storing actual tokens in version-controlled files. Which configuration satisfies all requirements?

디지털 미술 애플리케이션 개발팀이 동일한 원격 MCP 서버를 사용합니다. 회사 정책은 개발자별 개별 액세스 토큰을 요구하고 실제 토큰을 버전 관리되는 파일에 저장하는 것을 금지합니다. 모든 요구사항을 충족하는 구성은 무엇입니까?

- A. Store every developer's separate access token in the shared project configuration.
  - 각 개발자의 개별 액세스 토큰을 공유 프로젝트 설정에 저장한다.
- B. Maintain a shared project configuration containing credential references and resolve each developer's token from a private environment.
  - 인증 정보 참조를 포함한 공유 프로젝트 설정을 관리하고 각 개발자의 토큰을 개인 환경에서 가져온다.
- C. Use one common access token stored outside Git for all developers.
  - 모든 개발자가 Git 외부에 저장된 하나의 공통 액세스 토큰을 사용한다.
- D. Commit encrypted token files together with their decryption key in the same repository.
  - 암호화된 토큰 파일을 복호화 키와 함께 동일한 저장소에 커밋한다.

### R02

A laboratory software team requires identical MCP server definitions across the project, individual developer credentials, and no actual secrets in source control. Which TWO practices should the team implement? (Select TWO.)

실험실 소프트웨어 개발팀은 프로젝트 전체에서 동일한 MCP 서버 정의, 개발자별 개별 인증 정보, 소스 버전 관리에 실제 비밀정보가 포함되지 않을 것을 요구합니다. 어떤 두 가지 방법을 적용해야 합니까? (두 개 선택)

- A. Version-control a project-scoped MCP configuration containing server endpoints and environment variable references.
  - 서버 엔드포인트와 환경변수 참조가 포함된 프로젝트 범위 MCP 설정을 버전 관리한다.
- B. Commit separate plaintext access tokens for each developer to ensure individual authentication.
  - 개별 인증을 보장하기 위해 개발자별 평문 액세스 토큰을 커밋한다.
- C. Distribute one common administrator token to every developer through a private messaging service.
  - 개인 메시지 서비스를 통해 모든 개발자에게 하나의 공통 관리자 토큰을 배포한다.
- D. Provision individual credentials through private environments or an appropriate secret-management system.
  - 개인 실행 환경 또는 적절한 비밀정보 관리 시스템을 통해 개별 인증 정보를 제공한다.

### R03

A developer accidentally commits an active API token to a Git repository. The developer then adds the token file to .gitignore. Which action BEST addresses the existing exposure?

개발자가 실수로 유효한 API 토큰을 Git 저장소에 커밋했습니다. 이후 해당 토큰 파일을 .gitignore에 추가했습니다. 이미 발생한 비밀정보 노출을 가장 적절하게 해결하는 조치는 무엇입니까?

- A. Assume the previous token is safe because the file is now listed in .gitignore.
  - 파일이 이제 .gitignore에 포함되었으므로 기존 토큰이 안전하다고 가정한다.
- B. Rename the token file without changing or revoking the token.
  - 토큰을 변경하거나 폐기하지 않고 파일 이름만 변경한다.
- C. Revoke or rotate the exposed token, remove it from tracked configuration, and perform appropriate repository history remediation.
  - 노출된 토큰을 폐기하거나 교체하고 Git 추적 설정에서 제거하며 적절한 저장소 이력 정리 절차를 수행한다.
- D. Copy the same token into another version-controlled configuration file.
  - 동일한 토큰을 다른 버전 관리 설정 파일에 복사한다.

### R04

An organization permits developers to use a common MCP server configuration but requires individual identities for auditing. Its CI workflow must also operate without interactive authentication, and credentials must never be committed to Git. Which TWO design choices satisfy these requirements? (Select TWO.)

조직은 개발자가 공통 MCP 서버 설정을 사용하는 것을 허용하지만 감사 추적을 위해 개별 신원을 요구합니다. CI 워크플로는 대화형 인증 없이 작동해야 하고 인증 정보를 Git에 커밋해서는 안 됩니다. 어떤 두 가지 설계가 이러한 요구사항을 충족합니까? (두 개 선택)

- A. Commit a universal administrator token that both developers and CI can reuse.
  - 개발자와 CI가 모두 재사용할 수 있는 공통 관리자 토큰을 커밋한다.
- B. Use separate developer credentials resolved from private environments while sharing only non-secret project configuration.
  - 비밀정보가 아닌 프로젝트 설정만 공유하고 개인 실행 환경에서 개발자별 인증 정보를 가져온다.
- C. Inject a dedicated, appropriately scoped CI credential from a protected automation secret store.
  - 보호된 자동화 비밀정보 저장소에서 적절한 권한 범위를 가진 전용 CI 인증 정보를 주입한다.
- D. Disable server authentication for CI and developer requests to avoid managing credentials.
  - 인증 정보 관리를 피하기 위해 CI 및 개발자 요청에 대한 서버 인증을 비활성화한다.

## 평가 및 키워드

- Q13: separate tokens만 충족해도 plaintext tokens in version control이면 오답. 03강 최초, 재시험부터 이어진 복합 제약조건 오답. Shared configuration AND individual credentials AND no secrets in Git.
- Context Passing(Q04), Task Tool(Q07), Deterministic Control(Q06), Project Scope(Q01/02/15), 복수 선택형(Q04/07/10/11/12) 개선 확인. Conversation History, Stopping Conditions, Multiple Tool Calls 직접 재검증 필요.
- 누적 75/100 (75%), 한영 60/69 (87.0%), 영어 전용 15/31 (48.4%). 시험 조건과 난이도 차이로 공식 점수/영어 독해 능력 직접 환산 불가.
- 키워드: Project-level Instructions, Selective Import, Path-specific Rules, Progressive Disclosure, Context Fork, Explicit Context Passing, Task Tool, PreToolUse, Deterministic Enforcement, Plan Mode, Direct Execution, Iterative Refinement, Non-interactive Execution, Independent Review, Deduplication, Shared Configuration, Individual Credentials, Credential Reference, Plaintext Secret, Credential Rotation, Revocation, Mandatory Constraint.
