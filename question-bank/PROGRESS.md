# 첨부 문제은행 169문항 — 순차 풀이 결과

- 원본: [문제은행 안내](README.md)
- 시작 예정일: 2026-12-12
- **현재 답안 기록: 122/169 — 정답 75, 오답 47 (61.5%)**
- **다음 문제 번호: 123**
- 진도 기준: 사용자가 실제 답안을 제출하고 채점한 문제만 완료로 기록
- 표의 `—`는 미응시, `O`는 정답, `X`는 오답

## 일별 누적 현황

| 날짜 | 대상 번호 | 목표 문항 | 실제 완료 | 상태 |
|---|---|---:|---:|---|
| 12/12 (토) | 1~40 | 40 | 40 | 완료 (12/13) |
| 12/13 (일) | 41~105 | 65 | 65 | 완료 (12/15) |
| 12/14 (월) | 106~169 | 64 | 17 | 진행 중 |

## 원본 문제별 풀이 이력

> 답안을 기록할 때마다 사용자 선택, 채점 결과, 오답 핵심, 영단어를 업데이트한다. 문제 원문이나 정답표를 이 파일에 미리 노출하지 않는다.

| 원본 No. | 사용자 답 | O/X | 오답 원인·개념 | 핵심 영단어 |
|---:|:---:|:---:|---|---|
| 1 | A | O | Durable State Recovery: structured export + coordinator manifest | crash, resume processing, information fidelity, persist, structured export, manifest, inject relevant state |
| 2 | A | O | Parallel Agent Tool Calls: single response, independent concurrent execution | production monitoring, invoke, independent, concurrently, emit, conversation turn, simultaneously, artificial dependency, aggregate, latency |
| 3 | A | O | Path-scoped Rules: YAML paths and glob patterns | accelerate, infrastructure-as-code, convention, unnecessarily, guidance, reorganize, path-scoping, matching files, YAML frontmatter, glob pattern, modularly, readability |
| 4 | A | O | Structured Error Metadata: category, retryability, safe failure details | high-ambiguity, billing dispute, first-contact resolution, inconsistent, wasteful, premature, inappropriate, uniform, distinguish, transient, retryable, exponential backoff, exhausted, authoritative source |
| 5 | C | O | Turn-limited agentic review: just-in-time repository search and cross-file verification | actionable feedback, false positive, static prompt, diff, unchanged files, cross-file bug, caller, argument order, account for, originate from, dependency graph, dependency hop, turn-limited, follow references, direct dependants, deduplicate, consolidation pass |
| 6 | B | X | 정답 C. Batch API Selection: latency tolerance and actionable delayed feedback are adoption criteria; custom_id result correlation is an implementation concern | approximately, security-focused, synchronous, asynchronous, non-blocking, merge, follow-up commit, cost reduction, per-review latency, near-instant, appropriate, determines, remains actionable, multi-turn refinement, latency tolerance, trade-off |
| 7 | D | X | 정답 B. Explicit Instructions vs Few-shot: enumerate every conditional branch and exception path, verify corresponding assertions; direct procedural instruction preserves single-call pipeline | corresponding, implementation, untested code path, conditional branch, error-handling path, lack coverage, branch-level, gap detection, overcomplicate, interleave, enumerate, exception path, assertion, cross-reference, uncovered branch |
| 8 | B | O | Tool Consolidation: eliminate semantic overlap via action parameter and optional tracking flag | semantically overlapping, structurally eliminates, consolidate, compensation, fold into, optional flag, deferred loading |
| 9 | B | X | 정답 A. Segmented Evaluation before threshold optimization: aggregate accuracy masks weak document types/fields; 06강 Q09 개선 유지 재검증 필요 | aggregate, across all segments, consistently, optimal cutoff, threshold, reviewer workload, most critical |
| 10 | A | O | Custom Slash Command/Skill: reusable task-specific on-demand checklist | checklist, extensively, paste, invoked, dedicated, embedded, reusable, task-specific, on-demand |
| 11 | B | O | Structured Source Metadata and Provenance: preserve explicit claim-source mapping through agent handoffs | synthesis, consolidated summary, factual claim, source attribution, provenance, relocate, raw output, embed inline, traceability, grounding |
| 12 | D | X | 정답 A. Session Forking vs Structured State Export: preserve existing session context while independently exploring alternatives; export may lose details | independently, trade-offs, resume, fork, fresh session, export key findings, before committing to one |
| 13 | D | X | 정답 B. Selective Delegation vs Prompt Caching: direct coordinator handling for straightforward summaries with existing context; eliminate unnecessary subagent call rather than optimize it | follow-up query, accumulated findings, spawn, straightforward, reserve for, on demand, pre-generate, granularity, overhead, delegation |
| 14 | A | O | Independent Review: implementation context and prior assumptions may bias same-session review; fresh context for independent verification | discrepancy, retain, prior decisions, challenge assumptions, underlying, necessarily, must have used |
| 15 | A | X | 정답 B. Holdout Evaluation & Prompt Overfitting: independent labeled data not used for prompt refinement or example selection; development improvement does not establish generalization | handwritten, repeatedly inspected, refine, revised prompt, reliable, labeled holdout set, overfitting, generalization, unseen data |
| 16 | C | O | Iterative Feedback Loop: structured evidence gaps, targeted search, re-analysis, coverage criteria and bounded stopping conditions | evidence gap, lack depth, actionable, targeted search, coverage criteria, invoke again, iterative refinement |
| 17 | A | O | Path-scoped Rules; Q003 동일 문항, 원본 주석에 B-D 복원 명시. 독립 신규 문항 검증과 구분 | convention, unnecessarily, relevant guidance, path-scoping, matching files, glob pattern, modular rules, conditionally |
| 18 | D | O | Architecture-first Progressive Exploration: imports and class hierarchy, base interface, targeted invalidation implementations | caching layer, invalidation, trigger, span, class hierarchy, base class, context constraints, progressive exploration |
| 19 | A | X | 정답 B. System Prompt Replacement vs Extension: append-system-prompt preserves default code navigation guidance; tool permission is distinct from behavior guidance | invocation, piped diff, broader context, non-interactive, overwrite, append, built-in guidance, incompatible, standard input |
| 20 | A | X | 정답 D. Persistent Project Context vs Post-processing: CLAUDE.md supplies accepted conventions before review; keyword filters suppress already generated findings and may hide real defects | intentionally, established architecture, internally maintained, deprecated, dismiss, false positive, suppress, post-processing, in the first place, persistent context |
| 21 | A | O | Independent Review & Context Bias; Q014 유사 문항, writer-reviewer independence | discrepancy, prior reasoning, retain context, question its own decisions, tailored to, thorough analysis |
| 22 | A | X | 정답 D. Deterministic Policy Enforcement vs Probabilistic Guidance: intercept and block refunds exceeding $500, invoke automatic human escalation; backend defense in depth | compliance, exceeding, model discretion, guaranteed compliance, intercept, threshold, escalate |
| 23 | C | O | Two-stage Detection and Verification: optimize recall in candidate finding, verify evidence and threshold in second stage to manage precision | precision, recall, slip through undetected, err on the side of, comprehensive coverage, severity, threshold |
| 24 | A | X | 정답 B. Schema Validation vs Semantic Consistency: few-shot examples resolve compound phrases, explicit mention criteria and granularity; metadata schema does not define extraction semantics | compound phrase, implied but unstated, explicit mention criteria, granularity, consistency, enrich schema, canonical taxonomy |
| 25 | A | O | Role-Tool Alignment: restrict tool access to subagent specialization; number alone does not establish reliable selection threshold | specialization, primary cause, conflict with, misrouted tasks, decision complexity, least privilege |
| 26 | D | X | 정답 A. Goal-oriented Delegation vs Procedural Instructions: specify goals and quality criteria while allowing adaptive search strategy; classification adds complexity without directly resolving rigidity | adaptability, pre-specified, emerging topics, tangential sources, coverage breadth, source diversity, recency, fallback directives |
| 27 | B | O | Parallel Agent Tool Calls: emit independent Agent calls in one response; runtime must execute concurrently; fan-out/fan-in and branch-specific recovery | concurrently, independent, neither, emit, conversation turns, asynchronous, aggregate, fan-out/fan-in |
| 28 | B | X | 정답 C. Data Representation vs Output Presentation: render financial data as tables, news as prose, technology as lists; preserve provenance independently | executive briefing, revenue, margin, prose, tabular clarity, narrative flow, render, intermediate representation |
| 29 | C | O | Bare Mode + Explicit System Prompt Extension: skip automatic discovery while explicitly appending root CLAUDE.md; Q019 related concept improvement | initialize, profiling, automatically discovering, nested, startup time, bypass, prompt assembly, explicitly load |
| 30 | A | X | 정답 C. Symbol-aware Exploration: Read library and wrappers to identify aliases/re-exports, then Grep all exposed names; verify indirect and dynamic references | caller, core library, wrapper module, exposed names, domain-specific, alias, re-export |
| 31 | B | X | 정답 C. Immediate Human Escalation: explicit request overrides optional account investigation; handoff with conversation history | frustrating, real person, immediately, escalate, handoff, gather account context, targeted question |
| 32 | B | O | Latency-aware Hybrid Processing: standard reports via Batch API, urgent reports via real-time Messages API, shared schema; Q006 improvement signal | archived, urgent exception reports, within 30 minutes of receipt, latency requirements, expedited handling, priority-based routing |
| 33 | C | O | Sectioning: separate focused review prompts for competing objectives, consolidate and deduplicate findings; evaluate each pass and merged results | trade-off, business-logic correctness, edge cases, focused prompts, dedicated examples, consolidate findings, competing objectives |
| 34 | C | O | Batch API Selection: delayed feedback remains actionable; Q006 near-duplicate, reordered options, improvement signal with Q032 | non-blocking, follow-up commits, remain actionable, synchronous, asynchronous, determining factor, multi-turn refinement |
| 35 | D | X | 정답 B. Provenance-aware Schema Design: preserve multiple contract values with source locations and effective dates; manual review flags are complementary, not root-cause fix | amendment, original terms, superseded, effective date, source location, provenance, flag for manual review |
| 36 | B | X | 정답 D. System Prompt Extension vs Tool Permissions: append default prompt and explicitly request repository exploration; non-interactive mode does not disable filesystem tools | invocation, piped diff, checked-out repository, broader context, non-interactive, incompatible, append |
| 37 | B | O | Structured Handoff: preserve verified customer/order details, identified issue, completed checks and required approval at authorization boundary | billing dispute, promotional pricing error, authorization level, mid-process escalation, structured handoff, compile, persist |
| 38 | B | O | Adaptive Task Decomposition: map structure using Glob/Grep, prioritize high-impact modules, revise plan as dependencies emerge | open-ended task, decompose, comprehensive tests, heavily-coupled modules, high-impact areas, prioritized plan |
| 39 | C | X | 정답 A. Managed Code Review configuration: REVIEW.md for scoped skip rules and evidence requirements; distinguish general CLAUDE.md and custom GitHub Actions | managed code review, unwanted noise, generated code, intentional conventions, verification requirement, preserve detection |
| 40 | B | X | 정답 C. Session Resumption with Updated Context: preserve transcript and inform agent of renamed functions; verify current references | resume, transcript, interrupted, renamed functions, prior findings, stale context |
| 41 | C | O | Plan Mode for Complex Migration: explore usage and dependencies, map affected code paths, plan before implementation and validate | security audit, migration guide, breaking changes, deprecated methods, restructured fields, affected code paths, direct execution |
| 42 | C | O | Structured Context Handoff: preserve decision-critical customer and transaction identifiers, verified cause, refund amount, attempted actions and next action | duplicate charges, authorization limit, verified root cause, transcript, verbatim, attempted actions, recommended next action |
| 43 | B | O | Message Batches API per-token cost optimization with unchanged model/prompts and unique custom_id; 12h deadline not guaranteed by 24h processing window | release notes, acceptable latency, per-token cost, retaining, concurrently, concatenate, satisfy all constraints |
| 44 | A | X | 정답 C. Deterministic Post-loop Outcome Validation: host verifies resolved/escalated state after every termination and invokes idempotent fallback; tool calls are not turns | exhaust, loop termination, regardless of, orchestration layer, accumulated context, programmatically, guarantee |
| 45 | C | O | Persistent Project Instructions: CLAUDE.md testing standards, fixtures and meaningful examples guide generation before output; distinguish post-filtering and line coverage | low-value tests, trivial assertions, fixture conventions, behavioural tests, post-generation, in the first place |
| 46 | A | O | Explicit Inclusion/Exclusion Criteria: report bugs/security defects, skip minor style and accepted patterns; confidence differs from actionability | dismissed, not worth addressing, technically accurate, minor style preferences, explicit criteria, infrastructure complexity, genuine issues |
| 47 | D | X | 정답 C. Dependency-aware Incremental Iteration: fix column widths then date formatting then page breaks, verify each change; example output alone does not address dependencies | content truncation, page break, interact, depend on, iterate, upfront, testing after each change |
| 48 | A | X | 정답 C. Explicit Null Handling / Source Grounding: existing nullable schema supports absent values; instruct return null unless directly supported by source; model upgrade does not address missing extraction rule | nullable fields, plausible but incorrect, hallucination, directly stated, verifiable data, false extraction, source grounding |
| 49 | A | O | Explicit Tool Dependencies and Parameter Provenance: require verified order_id from prior lookup_order in tool description; server validation is complementary and necessary for enforcement | fabricated value, plausible-looking, populate, prior tool call, root cause, parameter provenance |
| 50 | D | O | Unique Context Matching: extend Edit old_string with distinctive surrounding context until exactly one match; minimize changes rather than overwrite file | insert, repetitive patterns, distinctive, surrounding context, intended insertion point, exactly once, overwrite |
| 51 | C | X | 정답 A. Dynamic Agentic Loop: append tool_result and model reasons over context, policies and tool definitions; distinguish fixed decision tree and deterministic enforcement | agentic loop, determine, reason about, automatically routes, pre-configured, decision tree, order attributes |
| 52 | C | O | Dependency-aware Incremental Iteration: width then date format then page breaks, verify each step; Q047 near-duplicate, recall improvement not independent mastery | incremental iteration, dependency-aware, specific measurements, content height, acceptance criteria, regression testing |
| 53 | C | O | Explicit User Confirmation / Approval Gate: gather missing details, present exact proposed change, obtain explicit approval, then execute; schema flag alone is not authorization | confirmation flag, explicit confirmation, unintended update, gather missing details, proposed change, only then |
| 54 | C | X | 정답 B. Diverse Few-shot Examples: representative source/output examples for varied document layouts; retain schema, evaluate on holdout; regex postprocessing is supplementary | empty arrays, spot-checking, varied structures, inline citations, bibliographies, methodology, embedded |
| 55 | A | O | Session Forking: preserve common analysis context and independently explore alternatives; conversation forks do not isolate filesystem changes | distinct approaches, in-place refactoring, explore in depth, fork session, recreate context, conversation thread |
| 56 | D | X | 정답 C. Test-driven Iteration: executable test suite before implementation covering behavior, edge cases and performance; iterate using objective test failures and regression checks rather than manual review | graph traversal, disconnected nodes, weighted edges, iterative refinement, progressive improvement, test suite, descriptive feedback |
| 57 | A | O | MCP Tool Error Handling: return tool result content with isError=true, actionable sanitized error; distinguish execution from protocol errors | tool-result content, error flag, temporary failure, throw exception, actionable error, protocol-level error |
| 58 | D | O | Few-shot Prompting / Semantic Normalization: representative complete input-output pairs standardize material extraction, retain source evidence and missing-value policy; temperature zero does not guarantee determinism | well-defined schema, inconsistently, omitting, extraction consistency, standardized format, input-output pairs, semantic normalization |
| 59 | B | O | Targeted Few-shot from Production Feedback: preserve informal measurements verbatim without inventing quantities or omitting; evaluate on independent holdout | recurring pattern, informal measurements, verbatim, invent specific amounts, accounting for, human reviewers, production feedback |
| 60 | C | X | 정답 A. Structured Uncertainty Reporting: separate established and contested findings, preserve source attribution and methodology; do not average incompatible uncertainty estimates | conflicting findings, nuance, over-hedge, contested, peer-reviewed, confidence interval, corroborated |
| 61 | B | X | 정답 A. Flexible Schema and Post-extraction Normalization: open domain, preserve raw string and normalize independently. D other+detail also defensible depending on downstream constraints; bank key A retained | enum, free-form string, uncommon property types, normalization, open vocabulary, forward compatibility |
| 62 | C | X | 정답 D. Pre-generation Project Guidance: CLAUDE.md testing standards, fixtures and meaningful behavioral tests; Q045 near duplicate with reordered options, recurring weakness | in the first place, low-value tests, trivial assertions, fixture conventions, acceptance rates, substantial editing |
| 63 | C | O | Strict Tool Use / Schema-constrained Output: define input_schema and strict true to constrain tool inputs; distinguish structural validity from semantic accuracy | malformed output, schema-compliant, constrain, strict tool use, surrounding text, downstream processing, valid JSON |
| 64 | A | X | 정답 B. Optional Fields / Schema Design: allow omission of potentially absent values; required nullable is alternative if keys must exist. Q048 already nullable needs prompt instruction instead | fabricate, plausible-sounding, satisfy required fields, optional, omit, placeholder text, schema design change |
| 65 | D | O | Cross-field Validation / Human Review: preserve stated total, calculate total independently with deterministic decimal arithmetic including applicable taxes/discounts, flag discrepancies without inventing corrections | invoice, line items, subtotal, grand total, reconcile discrepancies, proportionally, flag for human review |
| 66 | D | O | Context Window Budget / Tool Definition Overhead: count document, tool definitions, system instructions, messages and output headroom; chunk/retrieve as needed; near-limit degradation is not proof of truncation | context window, consume input tokens, overhead, context limit, degradation, final third, token budget |
| 67 | A | O | Coordinator-mediated Context Passing: receive search results and explicitly include relevant sources, findings and analysis task in next subagent invocation; no automatic full context inheritance | specialized subagents, information flow, coordinator, invoke, discovered sources, context handoff, shared memory store |
| 68 | C | O | Grep / Content-based Code Search: search source contents for import patterns, distinguish Glob paths and Read inspection; dependency declaration is not actual usage | monorepo, built-in tool, dependency declaration, import-statement pattern, file contents, trace dependencies |
| 69 | B | O | Structured State Export / Coordinator Manifest: durable validated artifacts, committed completion manifest, restore relevant state and skip completed work; Q001 near duplicate | information fidelity, context efficiency, persist, structured export, manifest, on resumption, inject relevant state |
| 70 | A | O | Explicit Tool Dependencies / Parameter Provenance: require prior lookup_order result in process_refund description; Q049 near duplicate; server authorization and validation complementary | fabricated value, populate, prior tool call, root cause, parameter provenance, tool dependency |
| 71 | A | O | Purpose-specific Tools / Explicit Contracts: split overloaded generic tool into extraction, summary, verification with independent input/output contracts; distinguish Q008 consolidation of overlapping tools | generic tool, purpose-specific tool, input and output contracts, free-text instruction, narrative summary, overloaded interface, clarified instructions |
| 72 | B | O | Strict Schema + Format Normalization Rules: constrain structure and types, explicitly map equivalent representations using source context; do not infer unknown icon meaning or currency | inconsistent formatting, dietary tags, format normalization, as-is, post-processing, strict output schema |
| 73 | B | O | Grep / Regular Expression Content Search: search source content for dangerous function patterns, then Read to verify context and false positives; whitespace and indirect calls require broader analysis | occurrence, dangerous function, security scanning, regular expression, content searching, recursively, matching files |
| 74 | A | X | 정답 C. Explicit Source Precedence Rules: historical detailed-table accuracy 90%, retain single-value schema and specify precedence; A defensible for provenance/audit, not bank key; contrast Q035 | take precedence, conflicting values, detailed specifications, historical analysis, retain, single-value schema, source location |
| 75 | C | O | Message Batches API: same model/prompts, 50% token discount per bank, unique custom_id; Q043 near duplicate; 12h strict SLA not guaranteed with up-to-24h batch window | acceptable latency, per-token cost, concurrent connections, concatenate, asynchronous processing, satisfy constraints |
| 76 | C | X | 정답 B. Explicit Context Passing: include relevant findings in synthesis prompt, preserve sources; no automatic context inheritance; large artifacts can be explicitly referenced | spawn, synthesize findings, context inheritance, rely on, reference identifiers, isolated context |
| 77 | D | X | 정답 B. Explicit Context Passing: subagents do not automatically inherit coordinator context; Q076 near duplicate, repeated misconception; explicit findings and source metadata | isolated context, context inheritance, relevant findings, explicitly, synthesis |
| 78 | B | O | Context Engineering / Claim-level Provenance: synthesis draft + structured source index mapping claims to URLs and excerpts; retain evidence while reducing token overhead | raw content, key insights, coherent narrative draft, proper source citations, completeness, efficiency, structured source index, map claims, relevant excerpts, accumulated context |
| 79 | A | O | Structured Output Contract / Source Provenance: preserve claim-evidence mapping across summaries and validate citation fields | consolidated summary, factual claims, source attribution, metadata was lost, structured data, embed, inline, relocate, provenance |
| 80 | C | O | Tool Scoping / Role Alignment: role prompts conflict with unrestricted tool access; use role-specific allowlists and least privilege; no universal numerical selection threshold | specialized, complete set of tools, outside their specialization, primary cause, insufficient, decision complexity, reliable selection thresholds, conflict with, role description, capability, misrouted tasks, tool allowlist, least privilege |
| 81 | B | O | Detection vs Enforcement: report findings with confidence and severity tags, defer filtering to deterministic downstream policy; remove suppression instruction | genuine bugs, actionable feedback, false positives, flag, critical issues, definitely, uncertain, chose not to report, suppressed findings, confidence, severity, defer, downstream filtering, preserve |
| 82 | A | X | 정답 D. Prompt Caching / Extended TTL: late batch cache misses suggest expiry of shared prefix; extend TTL to 1h, keep shared breakpoint. A sequential batches violate no-added-latency constraint; B prewarming alone does not prevent expiry; C variable prefix reduces reuse | approximately, shared system prompt, followed by, breakpoint, cache-hit rate, misses concentrated among, batch window, root cause, without adding, sequential, latency, cache prewarming, extended, TTL, default |
| 83 | C | O | Tool Description Optimization: specify purpose, when preferable to Write/Bash, inputs, outputs and constraints; distinguish Q080 tool scoping | unfamiliar codebase, legacy systems, boilerplate code, repetitive tasks, refactoring, text manipulation, connected and healthy, minimal description, adoption, enhance, preferable to, clarify, expected inputs and outputs, syntax-aware |
| 84 | B | X | 정답 D. Dynamic Task Decomposition / Adaptive Exploration: use intermediate evidence to choose next investigation tasks; fixed sequence regardless of findings is inappropriate for unknown error paths; parallel exploration useful only for sufficiently independent tasks | investigate, intermittently, components involved, trace, task decomposition, comprehensive plan, fixed sequence, upfront, regardless of, intermediate findings, simultaneously, originate, dynamically, adapt, emerge |
| 85 | C | O | Content-aware Formatting: preserve information structure by rendering financial data as tables, news as prose, patent areas as structured lists; distinguish Q079 source provenance from final presentation | expand beyond, revenue, margins, growth rates, prose, executive briefing, bullet points, tabular clarity, narrative flow, standardize, intermediate representation, render, appropriately |
| 86 | A | X | 정답 B. Detection vs Filtering: remove suppressive reporting instruction; preserve confidence and severity tags and defer filtering. Extended thinking does not remove reporting restrictions. Q081 near duplicate, prior correct now incorrect; review priority | genuine logic errors, investigated, chose not to report, suppressed findings, remain structured, both A and B, extended thinking, confidence, severity, defer filtering, recall, enforcement |
| 87 | C | X | 정답 A. Validation Feedback Loop / Error-informed Retry: send previous output and specific Pydantic error with correction instructions, revalidate with bounded retries; preprocessing is preventive, not direct recovery; preserve semantic accuracy and explicit range rules | structured data extraction, unstructured documents, validate, edge cases, gracefully, expected float, without modification, identical failures, recover from, follow-up request, eliminate variability, pre-process, reprocess, larger model tier, bounded retry |
| 88 | D | O | Structured Error Handling / Retryability: return machine-readable retriable=false and customer-friendly explanation for permanent business errors; bounded retry for transient errors, idempotency for side effects | high-ambiguity, billing disputes, first-contact resolution, transient, permanent, exceed, return window, already refunded, wasted retries, plain text message, retriable, distinguish A from B, eligibility, customer-friendly, customer-facing |
| 89 | A | O | Turn-limited Agentic Review / Just-in-Time Context Retrieval: search symbols and read unchanged callers, verify cross-file findings from actual evidence; fixed dependency hops and prompt-only reasoning less effective; Q005 near duplicate | static prompt, diff, unchanged files, asynchronously, cross-file interactions, rename parameters, caller, account for, production incidents, turn-limited, follow references, dependency graph, dependency hops, direct dependents, aggregate, deduplicate, just-in-time retrieval |
| 90 | D | O | Session Management / Named Resume: --resume auth-deep-dive restores specific named session; --continue latest conversation in current directory; --session-id assigns UUID; external file state not automatically restored | authentication flows, legacy monolith, build up context, significant, specific investigation, since then, resume, pick up where left off, most recent, transcript, start fresh, by name |
| 91 | D | O | Project-scoped Skills: .claude/skills/migrate-component/SKILL.md committed to version control; team shares slash-invoked workflow; distinguish personal skills, CLAUDE.md and settings.json | accelerate, frequently, migrate, step-by-step workflow, invoke, stay in sync, iterate on, each developer's machine, instruction block, project root, committed to version control, project-scoped |
| 92 | B | O | Bare Mode / System Prompt Extension: skip automatic discovery with --bare and explicitly append root CLAUDE.md using --append-system-prompt-file; preserve default system instructions; distinguish replace, cache reuse and manual duplication | initialize, profiling, automatically discovering, nested, monorepo, startup time, while ensuring, enforce, root-level, replace, bypass, bare, append, explicitly, invocation, cache reuse |
| 93 | C | O | Coordinator-managed Parallelization / Orchestrator-Worker: distribute independent precedent subsets to parallel workers, track status and failures centrally, aggregate before synthesis; avoid unnecessary recursive delegation or queue infrastructure | precedent, landmark case, cite, sequentially, latency, while preserving, monitor, debug, worker pool, subset, aggregate, recursive hierarchy, subdivide, granularity, fan-out, fan-in |
| 94 | A | O | Iterative Research Loop / Gap-driven Redelegation: coordinator evaluates synthesis gaps, redelegates targeted queries to specialist agents, re-synthesizes before report generation; preserve roles and bounded stopping criteria | initial pass, flag, remain unanswered, relevant information, subtopics, proceed directly to, incomplete coverage, completeness, evaluate for gaps, redelegate, targeted queries, breadth, probability, autonomously, fill knowledge gaps, stopping criteria |
| 95 | D | O | Structured State Persistence / Context Management: persist per-issue identifiers, amounts, statuses, completed actions and pending tasks outside conversation history; retrieve active issue state; refresh backend data when needed | raise an issue, separate issues, refund inquiry, subscription, payment method, approaching context limits, throughout the session, narrative description, preserving, sliding window, retain, re-fetch, on demand, extract, persist, separate context layer |
| 96 | B | X | 정답 A. Requirements Discovery / Interview-driven Development: elicit missing requirements (invalidation, consistency, failure modes) before plan mode and implementation; distinguish what to build from how to build | caching layer, speed up, rough idea, production caching, considerations, robust implementation, iterative workflow, interview, surface, invalidation strategies, consistency guarantees, failure modes, minimal request, specification, TBD, uncertain areas, requirements elicitation |
| 97 | C | X | 정답 B. Idempotency Key / Ambiguous Outcome Recovery: check status associated with the original idempotency key before retrying; prevent duplicate refunds, do not claim unverified success or rely on reconciliation; distinguish Q088 transient errors from ambiguous side-effecting operations | time out, determine whether, naive retry, issue a refund, duplicate refund, unnecessarily, ambiguous outcome, idempotency, retrieve the status, associated with, reconciliation, transient failure, side effect, escalate |
| 98 | A | O | Confidence Calibration / Risk-based Human Review: field-level confidence scores calibrated on labeled validation data; allocate limited 20% review capacity to highest estimated error risk; distinguish schema validity from semantic accuracy | semantic errors, structural validity, semantic accuracy, duration, ingredient quantity, reviewer capacity, allocate, field-level, confidence score, calibrate, threshold, labeled validation set, formatting anomalies, randomly sample, prioritize, explicitly marked |
| 99 | A | O | Context Isolation / Subagent Delegation: focused investigations in separate context windows, return concise evidence with file paths and untested branches; main agent coordinates and preserves high-level understanding; resets and selective retrieval are complementary | untested code paths, legacy payment processing, spanning, noticeably, less accurate, previously discussed, trace, spawn subagents, coordinate findings, high-level understanding, selectively, scratchpad, context reset, sole reference, context isolation, concise findings |
| 100 | A | O | MCP Tool Discovery / Multi-server Integration: tools from configured servers available in unified environment subject to permissions; discovery and tool invocation distinct; server namespace and least privilege; simultaneous availability not necessarily parallel execution | configured, git operations, ticket management, across servers, discovered, connection time, available simultaneously, sequentially, routing, tool name prefix, most relevant, specify, at a time, least privilege, tool discovery |
| 101 | A | X | 정답 C. Subagent Invocation / Tool Permissions: AgentDefinition registers subagents but actual delegation requires Agent (formerly Task) tool access; correct reasoning with no execution indicates missing invocation capability; verify tool calls and results | AgentDefinition, tool restrictions, correctly reasons, delegate, execution, ever occurs, proceed as if, explicitly list, context forwarding, invocation, spawn, formerly named, truncated, allowed tools, most likely cause |
| 102 | B | X | 정답 A. Requirements Discovery / Interview-driven Development: identical Q096 repeated incorrect B→A; interview before plan mode when requirements unclear; WHAT vs HOW; priority review | rough idea, considerations, robust implementation, surface requirements, invalidation strategies, consistency guarantees, failure modes, requirements elicitation, specification, uncertain areas, iterative workflow, TBD, before implementing |
| 103 | A | O | Indirect Prompt Injection / Trust Boundary: label retrieved documents as untrusted reference data, use as evidence not instructions or tool authorization; least privilege and authorization as defense in depth | knowledge assistant, retrieved document, embedded instruction, legitimate, historical material, untrusted reference material, evidence, authority, unrelated tool use, imperative sentence, conflict with, independently verify, prompt injection, trust boundary |
| 104 | A | X | 정답 D. Stratified Random Sampling: weekly representative review of high-confidence outputs to measure residual error rates and discover novel patterns; repeated extraction can share correlated errors; Q098 risk-based review vs ongoing quality audit | quarterly audit, high-confidence extraction, plausible-but-incorrect, competitor specs, appendices, product variants, ambiguous phrasing, misinterpret, sustainable strategy, error rate, verification pass, heuristic rules, regardless of, stratified random sampling, fixed percentage, novel pattern detection, correlated errors, regression detection |
| 105 | A | O | Tool Description Optimization / Parameter Grounding: require verified order_id from successful lookup_order before process_refund; explicitly forbid assumption, inference and fabrication; server validation complementary | immediately invokes, populate, required parameter, plausible-looking, fabricated value, invented identifier, root cause, explicitly, assume, infer, server-side validation, authoritative source, parameter grounding, tool dependency |
| 106 | C | X | 정답 B. Subagent Invocation / Tool Permissions: repeated Q101 concept with reordered options; Agent (formerly Task) invocation permission required; context isolation does not prevent task prompt transfer; prioritize review | coordinator, specialized subagent, correctly reasons, delegate, proceed as if, invocation, spawn, allowed tools, older SDK releases, context isolation, context forwarding, prevent, unless, truncated, silent failure |
| 107 | A | O | Batch Processing / Output Token Limit Management: split changed files into bounded batches, validate complete tool outputs, merge and deduplicate findings; max_tokens indicates incomplete output; retry failed batches with smaller sizes; preserve severity coverage | automated review, pull request, finding objects, severity, reach the limit, truncated, parser failure, subset, split, merge, resulting arrays, retry logic, batch processing, output token limit, deduplication, single point of failure, output budget |
| 108 | C | O | Graceful Degradation / Partial Resolution: preserve verified customer and billing information, explain refund eligibility, acknowledge timeout and unverified transaction status, offer escalation or safe bounded retry; distinguish Q097 idempotent recovery | first-contact resolution, high-ambiguity requests, billing dispute, retrieve, refund eligibility, verify, due to, backend failure, balance, appropriate error handling, exponential backoff, acknowledge, immediate processing, escalation, graceful degradation, partial resolution, bounded retry |
| 109 | C | O | Uncertainty Representation / Nullable Schema Design: preserve original time expression, optional normalized timestamp and resolution status; clarification before calendar creation; avoid fabricating missing timezone/date; distinguish structural validity and factual accuracy | structured extraction, downstream system, unambiguous, timestamp, time zone, intended, non-null, invent, relative date, unsupported, unresolved, normalized timestamp, optional, resolution status, trigger clarification, absent, infer, nullable field |
| 110 | A | X | 정답 B. Few-shot Prompting / Generalization: annotated contrastive examples of acceptable and genuine issues per category teach decision boundaries and generalization to unseen patterns; keyword filtering risks false negatives | false positive, false negative, flagged findings, consistent patterns, contradict, team conventions, deployment context, degrade, genuine issues, generalize, novel patterns, annotated snippets, distinguish, acceptable patterns, post-processing, keyword matching, trade-off, decision boundary, few-shot prompting |
| 111 | A | O | Batch Processing / Structured Output Management: Q107 repeated concept both correct; split files into bounded batches, validate stop reasons and complete JSON, merge and deduplicate findings, preserve coverage and cross-file context | continuous integration, continuous deployment, actionable feedback, minimize false positives, finding objects, truncated, parser failure, subset, merge, hard upper limit, stop reason, bounded batch, structured output, deterministic aggregation, deduplication, output budget, scalability |
| 112 | D | X | 정답 B. Stateless API / Conversation History Management: pass relevant accumulated user, assistant and tool messages or maintain SDK sessions; no default two-turn memory limit; sensitive verification state enforced by backend | stateless, stateful, conversation history, subsequent requests, multi-step process, verification, identity verification, as if, earlier exchange, memory retention, by default, explicit configuration, accumulated history, application state, auditability |
| 113 | A | O | Outcome-oriented Delegation / Subagent Autonomy: specify research objectives and measurable quality criteria, allow adaptable search strategies within scope and permissions; avoid over-prescriptive procedures and vague delegation | step-by-step instructions, specify, insufficient results, alternative approaches, emerging topics, tangential sources, surface, adaptability, research objectives, quality criteria, coverage breadth, source diversity, recency, rather than, prescribe, procedural steps, fallback directives, predetermined, exploratory, autonomy |
| 114 | B | X | 정답 D. MCP Prompts / Slash Commands: MCP prompts exposed as user-invoked /mcp__server__prompt commands with arguments; distinguish model-controlled tools, application-controlled resources and user-controlled prompts | expose, in addition to, accessible, prepended, system-level context, tool registry, invoke automatically, surfaced, @-mentionable, fetched, slash command, arguments, workflow template, namespace, user-controlled, model-controlled |
| 115 | B | O | Iterative Research / Gap-driven Re-delegation: coordinator evaluates synthesis gaps, delegates targeted follow-up research to specialized agents, repeats synthesis before reporting; bounded rounds, completion criteria and traceability; Q094 same concept correct | synthesis, initial pass, flag, remain unanswered, relevant information, subtopics, proceed directly to, incomplete coverage, research completeness, initial breadth, evaluate for gaps, re-delegate, targeted queries, invoke again, autonomously, fill knowledge gaps, iterative refinement, completion criteria, traceability |
| 116 | D | O | Existing MCP Integration vs Custom MCP Development: reuse existing Jira MCP for standard ticket data, discoverable tools and current authoritative source; validate capabilities and least-privilege read access; custom integration only when specialized requirements justify it | cross-reference, acceptance criteria, recent comments, manually, copying and pasting, standard ticket data, directly, authentication headers, wrapping an API, specifically designed, existing integration, expose, discoverable tools, metadata, authoritative source, least privilege, maintenance overhead |
| 117 | B | O | Semantic Escalation Criteria / Human-in-the-loop: escalate on explicit human request, required policy exception, or inability to make meaningful progress; fixed retry counts and sentiment are supplementary signals, not sufficient decision criteria | escalation logic, trigger, reliably, genuinely, human intervention, rules engine, customer segments, judgment calls, policy exceptions, meaningful progress, consecutive, resolve, reasonable attempt, sentiment analysis, frustration indicators, exclamation marks, exceed a threshold, human-in-the-loop |
| 118 | B | X | 정답 A. Targeted File References vs Persistent Project Instructions: use @ references for known authoritative code examples in a one-off task; avoid unnecessary CLAUDE.md changes, natural language summaries and redundant exploration | established patterns, database transactions, audit logging, exemplify, identified, one-off, well-documented, additional, project-level, concrete code examples, convention, directly, persistent instructions, targeted context, explore |
| 119 | A | X | 정답 D. Deterministic Enforcement vs Probabilistic Instructions: PostToolUse command hook with Edit/Write matcher automatically runs Prettier; skills, CLAUDE.md, path-scoped rules and prompt checks rely on model compliance; surface formatter failures | indentation, formatting, despite this, inconsistent, trailing comma, emphasis, violation, eliminate, ensure, consistently, dedicated skill, prompt-based check, path-scoped, matcher, modify, deterministic, probabilistic, enforcement |
| 120 | A | X | 정답 C. Prompt Chaining / Fixed Task Decomposition: predefined sequential review stages with distinct responsibilities and final synthesis; distinguish dynamic orchestrator-workers, routing and independent parallelization; Q084 contrast | task decomposition, compliance, potential issues, completeness, aspect, comprehensive, simultaneously, dynamically, determine, identified subtask, sequential steps, prompt chaining, final synthesis, routing, classify, predetermined workflow |
| 121 | A | O | Forced Tool Selection / Tool Execution Ordering: named tool_choice forces extract_metadata first; validate DOI and pass tool results to subsequent requests for enrichment; auto and any do not enforce specific tool; do not force extraction every turn | structured data extraction, unstructured documents, metadata, enrichment, citation, DOI, edge cases, subsequent turns, reorder, prioritize, forced tool selection, tool dependency, prerequisite, execution ordering, staged orchestration |
| 122 | B | O | Instructive Error Messages / Context-aware Recovery: preserve is_error true, explain specific failure cause and actionable next steps; distinguish transient retry from alternative lookup or escalation; avoid blind retry and premature escalation | instructive, generic error, catch exceptions, failure mode, identical call, turn limit, alternative tools, recovery action, error-type-specific, transient error, infrastructure error, transparently, surface an error, intercept, hardcoded, blind retry, premature escalation |
| 123 | — | — | — | — |
| 124 | — | — | — | — |
| 125 | — | — | — | — |
| 126 | — | — | — | — |
| 127 | — | — | — | — |
| 128 | — | — | — | — |
| 129 | — | — | — | — |
| 130 | — | — | — | — |
| 131 | — | — | — | — |
| 132 | — | — | — | — |
| 133 | — | — | — | — |
| 134 | — | — | — | — |
| 135 | — | — | — | — |
| 136 | — | — | — | — |
| 137 | — | — | — | — |
| 138 | — | — | — | — |
| 139 | — | — | — | — |
| 140 | — | — | — | — |
| 141 | — | — | — | — |
| 142 | — | — | — | — |
| 143 | — | — | — | — |
| 144 | — | — | — | — |
| 145 | — | — | — | — |
| 146 | — | — | — | — |
| 147 | — | — | — | — |
| 148 | — | — | — | — |
| 149 | — | — | — | — |
| 150 | — | — | — | — |
| 151 | — | — | — | — |
| 152 | — | — | — | — |
| 153 | — | — | — | — |
| 154 | — | — | — | — |
| 155 | — | — | — | — |
| 156 | — | — | — | — |
| 157 | — | — | — | — |
| 158 | — | — | — | — |
| 159 | — | — | — | — |
| 160 | — | — | — | — |
| 161 | — | — | — | — |
| 162 | — | — | — | — |
| 163 | — | — | — | — |
| 164 | — | — | — | — |
| 165 | — | — | — | — |
| 166 | — | — | — | — |
| 167 | — | — | — | — |
| 168 | — | — | — | — |
| 169 | — | — | — | — |

## 학습 중 발견한 반복 오답·어휘

추가 응시 후 기록.

## 기록 주의사항

- 학습 세션이 바뀌더라도 다음 번호와 이전 정답 여부를 유지한다.
- GitHub에 저장되지 않은 대화 속 풀이가 있을 경우 완료한 것으로 추정하지 않고 세션에서 확인한다.
- 전체 169문항 완료 여부는 본 파일과 [상위 PROGRESS.md](../PROGRESS.md)에서 일치하도록 관리한다.

- Q001~040 1차 구간 완료 (12/13 KST, 기존 12/12 계획 구간 유지): 22/40 (55.0%), 오답 6,7,9,12,13,15,19,20,22,24,26,28,30,31,35,36,39,40. 10문항별 7/10,5/10,5/10,5/10. Q040 B→C: 세션 재개와 변경된 외부 상태 반영 동시 필요. 오답 자체 분류: Multi-Agent/Session 4, Claude Code Configuration 4, Prompt/Structured Output 4, Evaluation 2, Policy/Escalation 2, Batch 1, Exploration 1. Q006→Q032/Q034 개선 징후, Q019→Q029→Q036 재오답. Q017 정확 중복 제외 21/39 (53.8%); Q021/Q034 유사 중복. 한영 이론 91/105 (86.7%)와 영어 문제은행 55% 차이는 난이도 차이도 고려. 다음 Q041, 일정 변경 없음.

- Q050 정답 D: Unique Context Matching, Edit old_string에 구별되는 주변 코드 포함하여 정확히 1회 매칭, 전체 파일 덮어쓰기보다 최소 변경. Q001~050 중간점검 29/50(58.0%), 오답 21. 10문항별 7/10,5/10,5/10,5/10,7/10. 2차 구간 7/10(70%), 오답 Q044/Q047/Q048. Batch API/Structured Handoff/사전 프로젝트 지침 개선 징후, 결정론적 제어와 구조화 데이터 추출 우선 복습 유지. 다음 Q051. 일정 변경 없음.

- 문제은행 Q060 오답(C→A): Structured Uncertainty Reporting. 입증된 결과와 이견 있는 결과를 구분하고 출처별 추정치/방법론/신뢰구간 보존. 서로 다른 불확실성을 임의 확률로 정규화하거나 가중평균하지 않음. Q011 및 06강 Q011 정답과 대비해 복습 추가. Q001~060 중간점검 35/60(58.3%), 오답 25, 10문항별 7/10,5/10,5/10,5/10,7/10,6/10. 2차 구간 13/20(65%), 1차 22/40(55%) 대비 +10%p, 중복 복습 포함. 주요 복습 Structured Output, Deterministic Enforcement, Agentic Loop, Test-driven Iteration, Uncertainty Reporting. 다음 Q061. 12/13 23:25 KST 응답, 일정 변경 없음.

- 문제은행 Q070 정답 A: Explicit Tool Dependencies / Parameter Provenance. Q049 사실상 동일 문항 모두 정답. 선행 lookup_order 결과만 process_refund 입력으로 사용하도록 도구 설명에 명시, 서버 권한/소유권 검증 별도. Q065~070 6연속 정답. Q001~070 중간점검 42/70(60.0%), 오답 28. 10문항별 7/10,5/10,5/10,5/10,7/10,6/10,7/10. 1차 22/40(55%), 2차 20/30(66.7%), +11.7%p, 중복 복습 포함. 스키마 설계/생성 전 프로젝트 지침/결정론적 제어 우선 복습 유지. 다음 Q071. 일정 변경 없음.


## 오답 재복습 기록 (2026-12-14)

- Q076 복습: 사용자 B / O (정답 B), 기존 C 오답 기록 유지. Explicit Context Passing: 독립 컨텍스트, 코디네이터가 조사 결과와 출처를 명시적으로 전달; 자동 상속 오해 개선. Keywords: coordinator, delegate, spawn, synthesize findings, directly, rely on, automatic context inheritance, deposit results, isolated context. 복습 1/2 완료, 다음 복습 Q077, 다음 신규 Q078. 기존 누적 46/77 (59.7%) 유지.

- Q077 복습: 사용자 B / O (정답 B), 기존 D 오답 기록 유지. Explicit Context Passing: 서브에이전트 독립 컨텍스트, 자동 상속 없음, 코디네이터가 관련 결과와 출처를 명시적으로 전달. 공유 저장소 방식은 필요 시 명시적 파일/데이터 인계로 활용 가능. Keywords: complete their tasks, spawn, synthesize the findings, reference identifiers, shared memory store, read access, brief task description, automatic context inheritance, explicitly supply. Q076~077 복습 2/2 정답 (100%), 유사 중복 문항이므로 독립 숙달로 과대 해석하지 않음. 기존 누적 46/77 (59.7%) 유지. 복습 완료, 다음 신규 Q078.

- 12/14 신규 Q078 완료: B 정답, 누적 47/78 (60.3%), 다음 신규 Q079. 문제 표시 형식 개선: 영어 원문 보존, 문단/선택지 간격 및 질문 강조, 번역은 요청 시.

- 12/14 Q079 신규 오답 D→A: Structured Provenance, 출처 재검색보다 모든 인계 단계에서 주장-출처 매핑을 구조화하여 보존. Q078 정답과 구분하여 복습. 누적 47/79 (59.5%), 다음 Q080.

- Q079 기록 정정: 직전 D/X 기록은 선택 UI 상태와 명시 제출 답안 불일치로 발생한 기록 오류. 사용자가 제출한 메시지 A를 기준으로 A/O로 정정. 이전 오류 기록은 위에 감사 이력으로 유지하며 성적에는 미반영. 누적 48/79 (60.8%), 다음 Q080.

- 12/14 Q080 신규 정답 C (명시 제출 및 UI 일치): Tool Scoping / Role Alignment, 역할과 도구 접근 범위 충돌, 최소 권한 및 도구 허용 목록. 18개 도구라는 숫자 자체가 보편적인 임계값은 아님. 누적 49/80 (61.3%), 다음 Q081.
- Q001~080 중간점검: 49/80 (61.3%), 오답 31. 10문항별 7/10, 5/10, 5/10, 5/10, 7/10, 6/10, 7/10, 7/10. 71~80 오답 Q074, Q076, Q077; Q076~077 별도 복습 2/2 정답. Q078~080 신규 3연속 정답. 2차 구간 27/40 (67.5%), 1차 22/40 (55.0%). 남은 신규 89문항. 다음 Q081.

- 12/14 Q081 신규 정답 B: Detection vs Enforcement, 과도한 보고 제한 제거, 신뢰도와 심각도 태그를 독립적으로 보존하고 후속 결정론적 정책에 필터링 위임. 신규 Q078~081 4연속 정답, 복습 포함 6연속. 누적 50/81 (61.7%), 다음 Q082. 남은 88문항.

- 12/14 Q082 신규 오답 A→D: Prompt Caching / Extended TTL. 배치 후반의 캐시 미스는 공유 접두부 캐시 만료가 주원인으로 제시되며 1h TTL로 개선. 순차 배치 분할은 without adding sequential-processing latency 조건 위반, prewarming만으로 만료 해결 불가. 공유 접두부 위치 유지, cache_read_input_tokens 모니터링. 실제 적중률 보장 없음. 신규 4연속 정답 종료. 누적 50/82 (61.0%), 다음 Q083, 남은 87문항.

- 12/14 Q083 신규 정답 C: Tool Description Optimization. 정상 연결된 전문 MCP 도구의 설명에 목적, 사용 시점, 범용 도구 대비 적합성, 입출력 및 제약을 명시. 불필요한 분류기나 범용 도구 제거보다 직접적인 개선. Q080 역할별 도구 범위 제한과 구분. 누적 51/83 (61.4%), 다음 Q084, 남은 86문항.

- 12/14 Q084 신규 오답 B→D: Dynamic Task Decomposition / Adaptive Exploration. 간헐적 500 오류의 미확인 실행 경로를 중간 발견 근거에 따라 동적으로 추적. B의 regardless of intermediate findings는 고정 절차의 한계. 체계적 계획 자체가 문제가 아니라 새 근거에 따라 수정하지 않는 점이 문제. 병렬 조사는 독립 작업에 보완적으로 활용 가능. Q038 사전 탐색 및 적응형 계획 정답 이후 관련 개념 복습 필요. 누적 51/84 (60.7%), 다음 Q085, 남은 85문항.

- 12/14 Q085 신규 정답 C: Content-aware Formatting. 재무 지표는 표, 뉴스는 서술형, 특허 분야는 구조화된 목록으로 표현하여 각 콘텐츠의 정보 구조와 전달 목적 보존. Q079 에이전트 간 출처 보존과 최종 출력 형식 구분. 누적 52/85 (61.2%), 다음 Q086, 남은 84문항.

- 12/14 Q086 신규 오답 A→B: Detection vs Filtering / Enforcement. 이미 조사한 실제 버그를 보고하지 말라는 제약이 원인. Extended Thinking은 보고 제한을 제거하지 못함. 모든 발견 사항에 confidence/severity 태그를 부여하고 downstream filtering 수행. Q081 유사 문항 정답 후 재오답 발생, 최종 복습 우선 대상 추가. 누적 52/86 (60.5%), 다음 Q087, 남은 83문항.

- 12/14 Q087 신규 오답 C→A: Validation Feedback Loop / Error-informed Retry. 구체적 Pydantic 검증 오류와 기존 출력을 전달하고 수정 요청, 재검증 및 제한적 재시도. 전처리는 예방이며 이미 발생한 검증 실패의 직접 복구가 아님. 범위 값을 임의 단일 수치로 변환하지 않고 명시적 업무 규칙 또는 스키마 개선 필요. recover from, without modification, identical failures 표현 복습. 누적 52/87 (59.8%), 다음 Q088, 남은 82문항.

- 12/14 Q088 신규 정답 D: Structured Error Handling / Retryability. 영구적 비즈니스 오류에 retriable=false 및 고객용 설명 제공, 일시적 기술 오류는 제한적 재시도와 backoff, 상태 변경 작업의 멱등성 고려. 자연어 오류 추론보다 명시적 구조화 신호가 적합. Q087 검증 오류 피드백과 구분. 누적 53/88 (60.2%), 다음 Q089, 남은 81문항.

- 12/14 Q089 신규 정답 A: Turn-limited Agentic Review / Just-in-Time Context Retrieval. 변경 파일만 제공하는 정적 프롬프트의 근거 부족을 해결하기 위해 Grep/Read 등으로 변경되지 않은 호출부와 관련 참조를 동적으로 탐색 및 검증. 턴 한도로 비용·지연 관리. 고정 dependency hops/병렬 직접 의존성 분석은 보완책, 추론 강화만으로 미제공 근거 확인 불가. Q005 유사 문항 정답 유지, Q084 동적 작업 분해 오답과 연계 복습. 누적 54/89 (60.7%), 다음 Q090, 남은 80문항.

- 12/15 Q090 신규 정답 D: Session Management / Named Resume. 특정 과거 세션은 --resume 이름/ID, 현재 디렉터리 최신 대화는 --continue, --session-id는 UUID 지정. 컨텍스트 복원과 외부 파일 상태 복원 구분. Q088~090 신규 3연속 정답. 누적 55/90 (61.1%), 다음 Q091, 남은 79문항.
- Q001~090 중간점검: 55/90 (61.1%), 오답 35. 10문항별 7/10,5/10,5/10,5/10,7/10,6/10,7/10,7/10,6/10. Q081~090 오답 Q082 (Cache TTL), Q084 (Dynamic Task Decomposition), Q086 (Detection vs Filtering; Q081 유사 문항 재오답), Q087 (Validation Feedback Loop). 2차 구간 Q041~090 33/50 (66.0%), 1차 22/40 (55.0%). Q076~077 복습 2/2 별도 유지. 12/14 순차 풀이 완료 목표 미달, 12/15 현재 순차 풀이 지속, 예정된 모의시험 미응시; 일정 변경은 사용자 지시에 따름.

- 12/15 Q091 신규 정답 D: Project-scoped Skills. 팀 공유 워크플로는 프로젝트 루트 .claude/skills/migrate-component/SKILL.md에 저장하고 Git 커밋하여 /migrate-component로 호출. 개인 ~/.claude/skills, 일반 CLAUDE.md 지침, settings.json 설정과 구분. 명시 호출만 필요한 경우 disable-model-invocation 설정 고려. Q088~091 신규 4연속 정답. 누적 56/91 (61.5%), 다음 Q092, 남은 78문항.

- 12/15 Q092 신규 정답 B: Bare Mode / System Prompt Extension. --bare로 자동 탐색 초기화 부담 감소, --append-system-prompt-file ./CLAUDE.md로 루트 표준 명시적 추가 및 기본 시스템 지침 유지. 교체 옵션, 지침 반복 작성, 캐시 재사용과 구분. 프롬프트 지침만으로 강제 준수 보장되지 않으며 필요한 확장 기능은 별도 구성. Q088~092 신규 5연속 정답. 누적 57/92 (62.0%), 다음 Q093, 남은 77문항.

- 12/15 Q093 신규 정답 C: Coordinator-managed Parallelization / Orchestrator-Worker. 독립 판례를 부분 집합으로 나눠 병렬 분석하고 코디네이터가 작업 범위·상태·실패·재시도·출처 및 결과를 중앙 관리, 종합 전 취합. 메시지 큐와 재귀 위임은 불필요한 복잡성을 추가할 수 있음. Q088~093 신규 6연속 정답. 누적 58/93 (62.4%), 다음 Q094, 남은 76문항.

- 12/15 Q094 신규 정답 A: Iterative Research Loop / Gap-driven Redelegation. 종합 결과를 품질 관리 체크포인트로 사용하고, 코디네이터가 정보 공백 평가 후 전문 검색·문서 분석 에이전트에 목표를 좁혀 재위임, 재종합 후 보고서 생성. 역할 분리와 중단 기준 유지. 초기 검색 범위 확대 및 한계 공개는 보완책. Q088~094 신규 7연속 정답. 누적 59/94 (62.8%), 다음 Q095, 남은 75문항.

- 12/15 Q095 신규 정답 D: Structured State Persistence / Context Management. 다중 이슈 장기 세션의 주문 ID, 금액, 상태, 완료·대기 작업을 별도 구조화 컨텍스트 계층에 저장하고 필요 시 해당 이슈 조회. 슬라이딩 윈도와 자연어 요약의 정보 손실, MCP 재조회만으로 이전 대화 약속 복원 불가와 구분. 최신 백엔드 상태는 필요 시 재검증. Q088~095 신규 8연속 정답. 누적 60/95 (63.2%), 다음 Q096, 남은 74문항.

- 12/15 Q096 신규 오답 B→A: Requirements Discovery / Interview-driven Development. 운영 캐싱 경험 부족과 요구사항 불명확이 핵심이므로 사용자 인터뷰로 무효화·일관성·장애 대응 등 누락 요구사항 발굴 후 명세, plan mode, 구현 순서로 진행. 무엇을 구현할지와 어떻게 구현할지 구분. Q088~095 8연속 정답 이후 오답. 누적 60/96 (62.5%), 다음 Q097, 남은 73문항.

- 12/15 Q097 신규 오답 C→B: Idempotency Key / Ambiguous Outcome Recovery. 환불 요청 수신 이후 timeout은 실패를 확정하지 못하므로 동일 멱등성 키 기반 상태 조회 후 안전하게 재시도. 중복 환불 사후 대사보다 예방 우선, 미확인 처리 결과를 고객에게 확정 안내하지 않음. Q088 일시적 오류 재시도와 상태 변경 작업의 안전성 구분. 누적 60/97 (61.9%), 다음 Q098, 남은 72문항.

- 12/15 Q098 신규 정답 A: Confidence Calibration / Risk-based Human Review. JSON Schema 통과 후 의미적 오류를 필드별 신뢰도 및 labeled validation set 보정으로 선별, 20% 검토 역량을 위험도 높은 결과에 집중. 모델 자기보고 신뢰도와 실제 정확도 구분, 정기 재보정. Q087 구조적 검증 실패 및 Q086 confidence/severity 태그와 구분. 누적 61/98 (62.2%), 다음 Q099, 남은 71문항.

- 12/15 Q099 신규 정답 A: Context Isolation / Subagent Delegation. 45개 파일 조사 중 컨텍스트 품질 저하를 해결하기 위해 테스트 파일 탐색, 환불 의존성 추적, 미검증 분기 분석을 독립 컨텍스트 서브에이전트에 위임. 파일 경로·심볼·분기·근거 등 간결한 결과 반환, 메인 에이전트는 전체 이해와 결과 조율 유지. Q089 동적 검색, Q093 병렬 처리, Q095 구조화 상태 저장과 구분. 누적 62/99 (62.6%), 다음 Q100, 남은 70문항.

- 12/15 Q100 신규 오답 C→A: MCP Tool Discovery / Cross-server Tool Access. 여러 연결 서버의 허용 도구를 동일 워크플로에서 활용 가능. 도구 탐색과 선택, 동시 사용 가능성과 동시 실행 구분. 권한·필터링·지연 로딩에 따라 실제 모델 노출 범위 달라질 수 있음. 최소 권한 적용. 누적 62/100 (62.0%), 다음 Q101, 남은 69문항.
- Q001~100 중간점검: 62/100 (62.0%), 오답 38. 10문항별 7/10,5/10,5/10,5/10,7/10,6/10,7/10,7/10,6/10,7/10. Q091~100 오답 Q096 (Requirements Discovery), Q097 (Idempotency Key), Q100 (MCP Tool Discovery). Q041~100 40/60 (66.7%), Q001~040 22/40 (55.0%). Q076~077 복습 2/2 별도 유지. 순차 풀이 계속 진행, 모의시험 미응시, 기존 일정 변경 없음.

- 12/15 Q100 신규 정답 A: MCP Tool Discovery / Multi-server Integration. 연결된 여러 MCP 서버의 도구를 권한 범위 안에서 통합 사용, 서버별 네임스페이스와 최소 권한 적용. 동시에 사용 가능함과 실제 병렬 호출 구분. Q098~100 3연속 정답. 누적 63/100 (63.0%), 다음 Q101, 남은 69문항.
- Q001~100 중간점검: 정답 63, 오답 37, 정답률 63.0%. 10문항별 7/10,5/10,5/10,5/10,7/10,6/10,7/10,7/10,6/10,8/10. Q091~100 오답 Q096 (Requirements Discovery vs Plan Mode), Q097 (Idempotency Key / Ambiguous Outcome Recovery). Q001~040 22/40 (55.0%), Q041~100 41/60 (68.3%). Q076~077 복습 2/2 별도. 순차 풀이 100/169 진행 중, 모의시험 일정은 사용자 지시에 따름.

- 12/15 Q101 신규 오답 A→C: Subagent Invocation / Tool Permissions. AgentDefinition 등록과 실제 Agent(구 Task) 도구 호출 권한 구분. 위임 판단은 정상이나 실행이 전혀 없으므로 프롬프트 설명 부족보다 allowedTools의 Agent 누락이 문제은행 기준 정답. 실제 환경에서는 권한 모드 및 도구 호출/결과 로그 확인. 누적 63/101 (62.4%), 다음 Q102, 남은 68문항.

- 12/15 Q102 신규 오답 B→A: Requirements Discovery / Interview-driven Development. Q096과 동일 지문 및 선택지, 동일 오답 반복. 요구사항 자체가 불명확하므로 인터뷰로 캐싱 정책·무효화·일관성·장애 대응을 먼저 발굴. WHAT 불명확→Interview, HOW 불명확→Plan Mode, 둘 다 명확한 단순 작업→Direct Execution. 반복 오답 최우선 복습 대상으로 기록. 누적 63/102 (61.8%), 다음 Q103, 남은 67문항.

- 12/15 Q103 신규 정답 A: Indirect Prompt Injection / Trust Boundary. 검색 문서는 신뢰할 수 없는 참고 데이터로 명시하고 관련 근거로만 사용, 내부 명령을 실행 지시나 무관한 도구 호출 권한으로 해석하지 않음. 최소 권한, 인가, 승인 및 감사는 심층 방어로 적용. 누적 64/103 (62.1%), 다음 Q104, 남은 66문항.

- 12/15 Q104 신규 오답 A→D: Stratified Random Sampling. 고신뢰 추출 결과를 문서 유형 등으로 층화하고 매주 일정 비율을 무작위 사람 검토하여 실제 잔여 오류율·새로운 패턴·개선 효과 측정. 반복 추출은 상관된 오류를 놓칠 수 있음. C는 85% 미만 검토 기준을 70%로 낮추면 검토량 감소. Q098 Confidence Calibration의 위험 기반 검토와 Q104 지속 품질 감사 구분. 누적 64/104 (61.5%), 다음 Q105, 남은 65문항.

- 12/15 Q105 신규 정답 A: Tool Description Optimization / Parameter Grounding. process_refund의 order_id는 성공한 lookup_order 결과에서 가져와야 하며 가정·추론·임의 생성 금지. 도구 설명에 데이터 출처 및 호출 의존성 명시로 근본 원인 해결, 서버 측 검증과 권한 통제는 보완책. 누적 65/105 (61.9%), 다음 Q106, 남은 64문항.
- Q041~105 구간 완료: 43/65 (66.2%), Q001~040 22/40 (55.0%). Q076~077 복습 2/2 별도 유지. Q106~169 순차 풀이로 전환, 기존 모의시험 일정 임의 변경하지 않음.

- 12/15 Q106 신규 오답 C→B: Subagent Invocation / Tool Permissions. Q101과 동일 개념 반복 오답(선택지 순서 변경). 위임 판단은 정상이나 실제 실행이 없으므로 Agent(구 Task) 호출 권한 누락이 문제은행 기준 근본 원인. Context Isolation은 작업 프롬프트 전달을 차단하지 않음. Q101·106 우선 복습 등록. 누적 65/106 (61.3%), 다음 Q107, 남은 63문항.

- 12/15 Q107 신규 정답 A: Batch Processing / Output Token Limit Management. 대규모 PR의 구조화된 tool_use JSON이 max_tokens로 잘리면 불완전한 결과를 정상 처리하지 않고 변경 파일을 작은 배치로 분할, 개별 검증 및 결과 배열 병합·중복 제거. 실패한 배치만 더 작게 재시도하고 모든 심각도의 발견 사항을 보존. 파일 간 의존성은 별도 통합 검토로 보완 가능. 누적 66/107 (61.7%), 다음 Q108, 남은 62문항.

- 12/15 Q108 신규 정답 C: Graceful Degradation / Partial Resolution. 고객·주문 조회 성공 결과를 활용하여 청구 내역 및 환불 자격 설명, timeout으로 환불 완료 미확인 상태 투명하게 전달, 상담원 이관 또는 안전한 제한적 재시도 제안. Q097 멱등성 기반 거래 복구와 고객 대응 목적 구분. Q107~108 2연속 정답. 누적 67/108 (62.0%), 다음 Q109, 남은 61문항.

- 12/15 Q109 신규 정답 C: Uncertainty Representation / Nullable Schema Design. 원본 시간 표현 보존, optional normalized timestamp 및 resolution status로 미확정 일정 정보를 명시하고 필요한 날짜·시간대 등을 추가 확인한 후 일정 생성. 강제 non-null 필드와 재시도는 부족한 근거를 해결하지 못함. Q105 데이터 출처 지정과 Q109 불확실성 표현 구분. Q107~109 3연속 정답. 누적 68/109 (62.4%), 다음 Q110, 남은 60문항.

- 12/15 Q110 신규 오답 A→B: Few-shot Prompting / Generalization. 정상·실제 문제를 대비하는 주석 달린 범주별 코드 예시로 판단 경계를 전달하고 새로운 패턴에 일반화. 키워드 후처리는 판단 능력 개선이 아니며 미탐 위험. 추상적인 보수적 지시 및 모든 예외의 문서화보다 구체적 예시가 적합. 누적 68/110 (61.8%), 다음 Q111, 남은 59문항.
- Q001~110 중간점검: 정답 68, 오답 42, 정답률 61.8%. 10문항별 7,5,5,5,7,6,7,7,6,8,5 정답. Q101~110 오답 Q101·106(Subagent Invocation/Agent Tool Permissions), Q102(Requirements Discovery), Q104(Stratified Random Sampling), Q110(Few-shot Generalization). 반복 오답 Q096·102 및 Q101·106 우선 복습. Q001~040 22/40(55.0%), Q041~110 46/70(65.7%). Q076~077 복습 2/2 별도. 순차 풀이 계속, 모의시험 일정 임의 변경 없음.

- 12/15 Q111 신규 정답 A: Batch Processing / Structured Output Management. max_tokens로 잘린 JSON은 불완전한 결과로 처리하고 변경 파일을 제한된 배치로 분할, 각 결과 검증·병합·중복 제거, 전체 심각도 및 필요한 파일 간 공통 컨텍스트 보존. Q107·111 동일 개념 모두 정답. 누적 69/111 (62.2%), 다음 Q112, 남은 58문항.

- 12/15 Q112 신규 오답 D→B: Stateless API / Conversation History Management. Messages API는 무상태이며 이후 요청에 관련 누적 대화 및 도구 결과를 전달하거나 SDK 세션을 유지해야 함. 기본 2턴 기억 제한은 없음. 민감한 인증 진행 상태와 권한은 백엔드에서 별도로 관리. 컨텍스트 윈도 크기 제한과 구분. 누적 69/112 (61.6%), 다음 Q113, 남은 57문항.

- 12/15 Q113 신규 정답 A: Outcome-oriented Delegation / Subagent Autonomy. 상세 검색 절차 강제 대신 연구 목표·커버리지·출처 다양성·최신성 등 평가 가능한 품질 기준을 정의하고 서브에이전트가 전략을 적응적으로 결정하도록 위임. 모호한 목표만 제공하거나 고정된 fallback을 추가하는 방식과 구분. 작업 범위와 권한 제약 유지. 누적 70/113 (61.9%), 다음 Q114, 남은 56문항.

- 12/15 Q114 신규 오답 B→D: MCP Prompts / Slash Commands. 문제은행 기준 MCP Prompts는 /mcp__server__prompt 형태의 사용자 호출 명령으로 제공되고 인자 전달 가능. Tools는 model-controlled tool calls, Resources는 application-controlled 참고 데이터 및 @ 참조, Prompts는 user-controlled 재사용 템플릿. 프롬프트와 도구 등록 목록 혼동 주의. 누적 70/114 (61.4%), 다음 Q115, 남은 55문항.

- 12/15 Q115 신규 정답 B: Iterative Research / Gap-driven Re-delegation. 코디네이터가 종합 결과를 요구사항과 비교하여 정보 공백 식별, 전문 검색·문서 분석 에이전트에 목표를 좁힌 추가 조사 재위임, 재종합 후 보고서 생성. 역할 경계와 추적성 유지, 완료 기준·반복 횟수·비용 제한 적용. Q094 동일 개념 모두 정답. Q113 개별 자율성과 Q115 전체 조사 조율 구분. 누적 71/115 (61.7%), 다음 Q116, 남은 54문항.

- 12/15 Q116 신규 정답 D: Existing MCP Integration vs Custom MCP Development. 표준 Jira 티켓·인수 기준·댓글 조회에는 기존 MCP 서버를 재사용하여 최신 원본 데이터와 탐색 가능한 도구 인터페이스 활용. 기능·인증·최소 권한 검증 필요. 특수 요구사항이 있을 때만 커스텀 MCP 개발 고려. 누적 72/116 (62.1%), 다음 Q117, 남은 53문항.

- 12/15 Q117 신규 정답 B: Semantic Escalation Criteria / Human-in-the-loop. 고객의 명시적 상담원 요청, 정책 예외 필요, 의미 있는 해결 진전 불가능의 세 조건을 중심으로 이관 판단. 고정 도구 호출 실패 횟수 및 감정 분석은 보조 지표이며 단독 기준으로 부족. Q108 부분 해결과 연계. Q115~117 3연속 정답. 누적 73/117 (62.4%), 다음 Q118, 남은 52문항.

- 12/15 Q118 신규 오답 B→A: Targeted File References vs Persistent Project Instructions. 이미 확인된 구현 파일을 일회성 작업에 @ 참조로 직접 제공. 기존 규칙은 위키에 문서화되어 영구 CLAUDE.md 수정 불필요. 자연어 요약은 세부사항 누락 가능, 추가 탐색은 불필요. one-off, identified, no additional project-level documentation 단서 우선 확인. 누적 73/118 (61.9%), 다음 Q119, 남은 51문항.

- 12/15 Q119 신규 오답 A→D: Deterministic Enforcement vs Probabilistic Instructions. Edit|Write 매처를 사용하는 PostToolUse command hook으로 파일 생성·수정 직후 Prettier 자동 실행. CLAUDE.md, Skills, path-scoped rules, prompt-based Stop hook은 모델 판단·준수에 의존. ensure/all/eliminate 단서에 주목. 포매터 실패는 명시적으로 처리하며 CI 검증도 보완 가능. 누적 73/119 (61.3%), 다음 Q120, 남은 50문항.

- 12/15 Q120 신규 오답 A→C: Prompt Chaining / Fixed Task Decomposition. 모든 PR에 동일한 사전 정의 분석 단계를 개별 호출로 수행 후 최종 종합. 동적 작업 분해 Orchestrator-workers, 분류 기반 Routing과 구분. 독립 작업은 실제로 병렬화 가능하나 이번 선택지에는 없음. Q084와 비교 복습. Q118~120 3연속 오답. 누적 73/120 (60.8%), 다음 Q121, 남은 49문항.
- Q001~120 중간점검: 정답 73, 오답 47, 정답률 60.8%. 10문항별 7,5,5,5,7,6,7,7,6,8,5,5 정답. Q111~120 오답 Q112(Stateless API), Q114(MCP Prompts), Q118(Targeted File Reference), Q119(Deterministic Hooks), Q120(Prompt Chaining). Q001~040 22/40(55.0%), Q041~120 51/80(63.8%). 최근 20문항 10/20(50%). 반복 오답 Q096·102 및 Q101·106과 함께 우선 복습. 순차 풀이 계속, 기존 모의시험 일정 변경 없음.

- 12/15 Q121 신규 정답 A: Forced Tool Selection / Tool Execution Ordering. 첫 요청에서 named tool_choice로 extract_metadata 호출 강제, DOI 검증 및 도구 결과 전달 후 후속 요청에서 enrichment 도구 허용. auto/any 및 도구 배열 순서는 특정 도구 호출 보장 불가. 매 요청 동일 도구 강제는 후속 작업 차단. 누적 74/121 (61.2%), 다음 Q122, 남은 48문항.

- 12/15 Q122 신규 정답 B: Instructive Error Messages / Context-aware Recovery. is_error true 유지, 구체적 오류 원인 및 실행 가능한 다음 행동 전달. 데이터 오류는 대체 조회, 일시적 인프라 오류는 제한된 재시도, 복구 불가 시 이관. generic error로 인한 blind retry 및 premature escalation 방지. Q088 관련 개념 모두 정답. Q121~122 2연속 정답. 누적 75/122 (61.5%), 다음 Q123, 남은 47문항.
