# CCAR-F — Official Exam Blueprint (Authoritative)

> **Source**: *Claude Certified Architect – Foundations Exam Guide*, Version 1.0, Effective July 2026, Exam code **CCAR-F**. Published by Anthropic on the Anthropic Partner Academy.
> **Retrieved**: 2026-08-10. Full guide read end-to-end (all 1,230 lines of extracted text).
> **PDF**: [Claude Certified Architect – Foundations Exam Guide](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542750%2FClaude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf)
> **Cert page**: https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification
> **Delivery partner**: https://www.pearsonvue.com/us/en/anthropic.html
>
> The guide states: *"This guide is the authoritative reference for candidates preparing to sit the exam."* Everything on this page is quoted or closely paraphrased from it. It also states the guide "is subject to change without notice" — re-download before exam day.

---

## ⚠️ Corrections to earlier project assumptions

| Earlier assumption | Official fact |
|---|---|
| Exam code "CCA-F" | Exam code is **CCAR-F** |
| Domains = models, prompting, tool use, context, caching, API | See the 5 official domains below — **entirely different emphasis** |
| Prompt caching is a major topic | **Out of scope** "beyond knowing it exists" |
| Vision/multimodal is tested | **Explicitly out of scope** |
| Streaming is tested | **Explicitly out of scope** |
| Pricing/rate-limit calculations tested | **Explicitly out of scope** |
| Model comparison (Fable/Opus/Sonnet/Haiku specs) is core | **"Performance benchmarking or model comparison metrics" is out of scope** |
| Target "96%" | Scoring is a **scaled score 100–1,000, cut score 720** — percent-correct is reported per domain but does not determine pass/fail |

---

## 1. Exam details at a glance

| Item | Value |
|---|---|
| Credential | Claude Certified Architect – Foundations |
| Exam code | **CCAR-F** |
| Number of items | **60** |
| Item format | Multiple-choice and multiple-response; each item states how many responses to select |
| Exam structure | **4 scenarios drawn from a bank of 6** |
| Time limit | **120 minutes** |
| Delivery | Proctored — online proctored and/or test center, per program policy (Pearson VUE / OnVUE) |
| Passing score | **Scaled score of 720** on a scale of 100–1,000 |
| Exam fee | **$125 USD** |
| Validity period | **12 months** from award date |
| Result reporting | Pass/fail with scaled score, plus percent-correct by domain |

**Access note**: The Pearson VUE program page states certification "is open to organizations in the Claude Partner Network and counts toward partner program standing." Preparation training is available to Claude Partner Network members via Anthropic Partner Academy.

---

## 2. Content outline (blueprint) with weights

| # | Domain | Weight |
|---|---|---|
| 1 | **Agentic Architecture & Orchestration** | **27%** |
| 2 | **Tool Design & MCP Integration** | **18%** |
| 3 | **Claude Code Configuration & Workflows** | **20%** |
| 4 | **Prompt Engineering & Structured Output** | **20%** |
| 5 | **Context Management & Reliability** | **15%** |
| | Total | 100% |

Study time should be allocated roughly to these weights. Domain 1 alone is more than a quarter of the exam.

---

## 3. Intended audience

A solution architect who designs and implements production applications with Claude, typically with **6+ months** hands-on experience across Claude APIs, Agent SDK, Claude Code, and MCP. Expected hands-on experience:

- Building agentic applications with the Agent SDK: multi-agent orchestration, subagent delegation, tool integration, lifecycle hooks
- Configuring Claude Code for team workflows: CLAUDE.md files, Agent Skills, MCP server integrations, plan mode
- Designing MCP tool and resource interfaces for backend integration
- Engineering prompts for reliable structured output: JSON schemas, few-shot examples, extraction patterns
- Managing context across long documents, multi-turn conversations, multi-agent handoffs
- Integrating Claude Code into CI/CD for code review, test generation, PR feedback
- Escalation and reliability decisions: error handling, human-in-the-loop, self-evaluation

---

## 4. The 6 exam scenarios (4 presented at random)

| # | Scenario | Primary domains |
|---|---|---|
| 1 | **Customer Support Resolution Agent** — Agent SDK agent handling returns/billing/account issues via MCP tools (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`); target 80%+ first-contact resolution | 1, 2, 5 |
| 2 | **Code Generation with Claude Code** — team use for generation, refactoring, debugging, docs; custom slash commands, CLAUDE.md, plan mode vs direct execution | 3, 5 |
| 3 | **Multi-Agent Research System** — coordinator delegating to search / document-analysis / synthesis / report subagents, producing cited reports | 1, 2, 5 |
| 4 | **Developer Productivity with Claude** — Agent SDK agent exploring codebases using built-in tools (Read, Write, Bash, Grep, Glob) + MCP servers | 2, 3, 1 |
| 5 | **Claude Code for Continuous Integration** — CI/CD automated review, test generation, PR feedback; prompts that minimize false positives | 3, 4 |
| 6 | **Structured Data Extraction** — extraction from unstructured docs, JSON schema validation, edge-case handling, downstream integration | 4, 5 |

---

## 5. Detailed objectives by domain

### Domain 1 — Agentic Architecture & Orchestration (27%)

**1.1 Design and implement agentic loops for autonomous task execution**
- Agentic loop lifecycle: send request → inspect `stop_reason` (`"tool_use"` vs `"end_turn"`) → execute tools → return results for next iteration
- Tool results appended to conversation history so the model can reason about the next action
- Model-driven decision-making vs pre-configured decision trees / fixed tool sequences
- Continue when `stop_reason == "tool_use"`; terminate when `"end_turn"`
- **Anti-patterns**: parsing natural-language signals to decide termination; arbitrary iteration caps as the *primary* stopping mechanism; checking for assistant text content as a completion indicator

**1.2 Orchestrate multi-agent systems with coordinator-subagent patterns**
- Hub-and-spoke: coordinator manages all inter-subagent communication, error handling, information routing
- Subagents operate with **isolated context** — they do not inherit the coordinator's conversation history automatically
- Coordinator role: task decomposition, delegation, result aggregation, deciding which subagents to invoke by query complexity
- Risk: overly narrow task decomposition → incomplete coverage of broad topics
- Dynamically select subagents rather than always running the full pipeline
- Partition scope across subagents to minimize duplication
- Iterative refinement loops: coordinator evaluates synthesis for gaps, re-delegates with targeted queries, re-invokes synthesis
- Route all subagent communication through the coordinator for observability and consistent error handling

**1.3 Configure subagent invocation, context passing, and spawning**
- The **Task tool** spawns subagents; `allowedTools` must include `"Task"` for a coordinator to invoke subagents
- Subagent context must be **explicitly provided in the prompt** — no automatic inheritance, no shared memory between invocations
- `AgentDefinition` config: descriptions, system prompts, tool restrictions per subagent type
- **Fork-based session management** for exploring divergent approaches from a shared baseline
- Include complete prior-agent findings directly in the subagent prompt
- Use structured data formats separating content from metadata (source URLs, doc names, page numbers) to preserve attribution
- **Spawn parallel subagents by emitting multiple Task tool calls in a single coordinator response**, not across separate turns
- Coordinator prompts should specify goals and quality criteria, not step-by-step procedures

**1.4 Implement multi-step workflows with enforcement and handoff patterns**
- **Programmatic enforcement (hooks, prerequisite gates) vs prompt-based guidance**
- When deterministic compliance is required (e.g. identity verification before financial ops), prompt instructions alone have a non-zero failure rate
- Structured handoff protocols for escalation: customer details, root cause, recommended actions
- Block downstream tool calls until prerequisites complete (e.g. block `process_refund` until `get_customer` returns a verified ID)
- Decompose multi-concern requests, investigate in parallel with shared context, synthesize a unified resolution
- Compile structured handoff summaries for human agents who lack the transcript

**1.5 Apply Agent SDK hooks for tool call interception and data normalization**
- `PostToolUse` hooks intercept tool *results* for transformation before the model sees them
- Hooks intercepting *outgoing* tool calls enforce compliance rules (e.g. block refunds above a threshold)
- Hooks = deterministic guarantees; prompts = probabilistic compliance
- Normalize heterogeneous formats (Unix timestamps, ISO 8601, numeric status codes) from different MCP tools
- Block policy-violating actions (e.g. refunds > $500) and redirect to human escalation

**1.6 Design task decomposition strategies for complex workflows**
- Fixed sequential pipelines (prompt chaining) vs dynamic adaptive decomposition based on intermediate findings
- Prompt chaining: analyze each file individually, then a cross-file integration pass
- Adaptive investigation plans that generate subtasks from what's discovered
- Split large code reviews into per-file local passes + separate cross-file integration pass to avoid **attention dilution**
- Open-ended tasks: map structure → identify high-impact areas → prioritized plan that adapts

**1.7 Manage session state, resumption, and forking**
- Named session resumption via `--resume <session-name>`
- `fork_session` for independent branches from a shared analysis baseline
- Inform the agent about changes to previously analyzed files when resuming after modifications
- Starting a new session with a **structured summary** is more reliable than resuming with **stale tool results**

---

### Domain 2 — Tool Design & MCP Integration (18%)

**2.1 Design effective tool interfaces with clear descriptions and boundaries**
- **Tool descriptions are the primary mechanism LLMs use for tool selection**; minimal descriptions → unreliable selection among similar tools
- Include input formats, example queries, edge cases, boundary explanations
- Ambiguous/overlapping descriptions cause misrouting (e.g. `analyze_content` vs `analyze_document`)
- System prompt wording affects tool selection: keyword-sensitive instructions can create unintended associations
- Rename tools + update descriptions to remove functional overlap
- Split generic tools into purpose-specific tools with defined I/O contracts

**2.2 Implement structured error responses for MCP tools**
- The MCP **`isError` flag** pattern for communicating failures to the agent
- Error taxonomy: **transient** (timeouts, unavailability), **validation** (invalid input), **business** (policy violations), **permission**
- Uniform generic errors ("Operation failed") prevent appropriate recovery decisions
- Return structured metadata: `errorCategory` (transient/validation/permission), `isRetryable` boolean, human-readable description
- `retriable: false` + customer-friendly explanations for business rule violations
- Subagents handle transient failures locally; propagate to coordinator only what can't be resolved, with partial results and what was attempted
- Distinguish **access failures** from **valid empty results**

**2.3 Distribute tools appropriately across agents and configure tool choice**
- Too many tools (e.g. 18 instead of 4–5) degrades tool selection reliability
- Agents with out-of-specialization tools tend to misuse them
- Scoped tool access per role, with limited cross-role tools for high-frequency needs
- `tool_choice` options: `"auto"`, `"any"`, forced (`{"type": "tool", "name": "..."}`)
- Replace generic tools with constrained alternatives (e.g. `fetch_url` → `load_document` with URL validation)
- Forced selection to ensure a specific tool runs first; `"any"` to guarantee a tool call rather than conversational text

**2.4 Integrate MCP servers into Claude Code and agent workflows**
- Scoping: **project-level `.mcp.json`** (shared team tooling) vs **user-level `~/.claude.json`** (personal/experimental)
- **Environment variable expansion** in `.mcp.json` (e.g. `${GITHUB_TOKEN}`) for credentials without committing secrets
- Tools from all configured MCP servers are discovered at connection time and available simultaneously
- **MCP resources** expose content catalogs (issue summaries, doc hierarchies, DB schemas) to reduce exploratory tool calls
- Enhance MCP tool descriptions so the agent doesn't prefer built-in tools (like Grep) over more capable MCP tools
- Prefer existing community MCP servers for standard integrations (e.g. Jira); reserve custom servers for team-specific workflows

**2.5 Select and apply built-in tools (Read, Write, Edit, Bash, Grep, Glob)**
- **Grep** = content search (function names, error messages, imports)
- **Glob** = file path pattern matching (e.g. `**/*.test.tsx`)
- **Read/Write** = full file operations; **Edit** = targeted modification via unique text matching
- When Edit fails on non-unique matches → Read + Write fallback
- Build understanding incrementally: Grep for entry points, then Read to follow imports and trace flows, rather than reading all files upfront

---

### Domain 3 — Claude Code Configuration & Workflows (20%)

**3.1 Configure CLAUDE.md hierarchy, scoping, and modular organization**
- Hierarchy: user-level `~/.claude/CLAUDE.md`, project-level `.claude/CLAUDE.md` or root `CLAUDE.md`, directory-level subdirectory files
- **User-level settings are not shared with teammates via version control** — a classic diagnosis question
- `@import` syntax for referencing external files to keep CLAUDE.md modular
- `.claude/rules/` directory as an alternative to a monolithic CLAUDE.md
- Use `/memory` to verify which memory files are loaded and diagnose inconsistent behavior

**3.2 Create and configure custom slash commands and skills**
- Project-scoped `.claude/commands/` (shared via version control) vs user-scoped `~/.claude/commands/` (personal)
- Skills in `.claude/skills/` with `SKILL.md` frontmatter: **`context: fork`**, **`allowed-tools`**, **`argument-hint`**
- `context: fork` runs a skill in an isolated sub-agent context, preventing output from polluting the main conversation
- Personal skill variants in `~/.claude/skills/` with different names to avoid affecting teammates
- **Skills = on-demand, task-specific; CLAUDE.md = always-loaded universal standards**

**3.3 Apply path-specific rules for conditional convention loading**
- `.claude/rules/` files with YAML frontmatter `paths:` containing glob patterns
- Path-scoped rules load only when editing matching files → less irrelevant context, lower token usage
- Glob-pattern rules beat directory-level CLAUDE.md when conventions span multiple directories (e.g. `**/*.test.tsx` for test files spread throughout)

**3.4 Determine when to use plan mode vs direct execution**
- **Plan mode**: large-scale changes, multiple valid approaches, architectural decisions, multi-file modifications
- **Direct execution**: simple, well-scoped changes (single validation check, single-file bug fix with a clear stack trace)
- Plan mode enables safe exploration and design before committing, preventing costly rework
- The **Explore subagent** isolates verbose discovery output and returns summaries to preserve main context
- Combining: plan mode for investigation, direct execution for implementation

**3.5 Apply iterative refinement techniques**
- **Concrete input/output examples** are the most effective way to communicate expected transformations when prose is interpreted inconsistently (use 2–3)
- **Test-driven iteration**: write test suites first, iterate by sharing test failures
- **Interview pattern**: have Claude ask questions to surface unanticipated considerations before implementing
- Single message for **interacting** problems; sequential fixes for **independent** problems

**3.6 Integrate Claude Code into CI/CD pipelines**
- **`-p` / `--print`** flag for non-interactive mode (prevents pipeline hangs waiting on input)
- **`--output-format json`** and **`--json-schema`** CLI flags for structured CI output
- CLAUDE.md provides project context (testing standards, fixture conventions, review criteria) to CI-invoked Claude Code
- **Session context isolation**: the same session that generated code is less effective at reviewing its own changes than an independent review instance
- Include prior review findings when re-running after new commits; instruct Claude to report only new/unaddressed issues
- Provide existing test files so test generation avoids duplicates

---

### Domain 4 — Prompt Engineering & Structured Output (20%)

**4.1 Design prompts with explicit criteria to reduce false positives**
- Explicit criteria beat vague instructions — "flag comments only when claimed behavior contradicts actual code behavior" vs "check that comments are accurate"
- **"Be conservative" / "only report high-confidence findings" do NOT improve precision** compared with specific categorical criteria
- High false-positive categories undermine developer trust in the accurate categories
- Temporarily disable high-FP categories to restore trust while improving those prompts
- Define explicit severity criteria with concrete code examples per level

**4.2 Apply few-shot prompting**
- Few-shot examples = the most effective technique for consistently formatted, actionable output when detailed instructions alone are inconsistent
- Use **2–4 targeted examples** for ambiguous scenarios showing *why* one action was chosen over plausible alternatives
- Few-shot enables generalization to novel patterns, not just matching pre-specified cases
- Effective for reducing hallucination in extraction (informal measurements, varied document structures)

**4.3 Enforce structured output using tool use and JSON schemas**
- **`tool_use` with JSON schemas is the most reliable approach for guaranteed schema-compliant output**, eliminating JSON syntax errors
- `tool_choice`: `"auto"` (may return text), `"any"` (must call some tool), forced (must call a named tool)
- **Strict schemas eliminate syntax errors but NOT semantic errors** (line items that don't sum, values in wrong fields)
- Schema design: required vs optional, enum + `"other"` + detail string for extensible categories
- Make fields **optional/nullable** when source docs may lack the info — prevents fabrication to satisfy required fields
- Add enum values like `"unclear"` for ambiguous cases
- Include format normalization rules in the prompt alongside strict schemas

**4.4 Implement validation, retry, and feedback loops**
- **Retry-with-error-feedback**: append specific validation errors to the retry prompt
- **Retries are ineffective when required information is simply absent from the source** (vs format/structural errors, which retry can fix)
- `detected_pattern` fields to enable analysis of false-positive dismissal patterns
- Semantic validation errors vs schema syntax errors (the latter eliminated by tool use)
- Self-correction flows: extract `calculated_total` alongside `stated_total` to flag discrepancies; `conflict_detected` booleans

**4.5 Design efficient batch processing strategies**
- Message Batches API: **50% cost savings, up to 24-hour processing window, no guaranteed latency SLA**
- Appropriate for non-blocking, latency-tolerant workloads (overnight reports, weekly audits); **inappropriate for blocking workflows** (pre-merge checks)
- **The batch API does not support multi-turn tool calling within a single request**
- **`custom_id`** correlates request/response pairs
- Calculate submission frequency from SLA constraints (e.g. 4-hour windows to guarantee a 30-hour SLA with 24-hour processing)
- Resubmit only failed documents by `custom_id`, with modifications (e.g. chunking oversized docs)
- Refine prompts on a sample set before batch-processing large volumes

**4.6 Design multi-instance and multi-pass review architectures**
- **Self-review limitation**: a model retains reasoning context from generation, making it less likely to question its own decisions in the same session
- **Independent review instances are more effective than self-review instructions or extended thinking**
- Multi-pass: per-file local analysis + cross-file integration passes to avoid attention dilution and contradictory findings
- Verification passes where the model self-reports confidence for calibrated review routing

---

### Domain 5 — Context Management & Reliability (15%)

**5.1 Manage conversation context across long interactions**
- **Progressive summarization risk**: condensing numerical values, percentages, dates, customer-stated expectations into vague summaries
- **"Lost in the middle"**: models reliably process the beginning and end of long inputs but may omit middle sections
- Tool results accumulate and consume tokens disproportionately to relevance (40+ fields per order lookup when 5 matter)
- Pass complete conversation history in subsequent requests for coherence
- Extract transactional facts into a persistent **"case facts" block** included in each prompt, outside summarized history
- Trim verbose tool outputs to relevant fields before they accumulate
- Place key findings **at the beginning** of aggregated inputs; use explicit section headers to mitigate position effects
- Have upstream agents return structured data instead of verbose content when downstream agents have limited budgets

**5.2 Design escalation and ambiguity resolution patterns**
- Appropriate triggers: customer requests a human, **policy exceptions/gaps** (not just complex cases), inability to make meaningful progress
- **Sentiment-based escalation and self-reported confidence scores are unreliable proxies for case complexity**
- Multiple customer matches → request additional identifiers, don't select heuristically
- Honor explicit human-agent requests immediately without first investigating
- Acknowledge frustration while offering resolution if within capability; escalate if the customer reiterates

**5.3 Implement error propagation across multi-agent systems**
- Structured error context (failure type, attempted query, partial results, alternatives) enables intelligent coordinator recovery
- Distinguish access failures from valid empty results
- Generic statuses ("search unavailable") hide context from the coordinator
- **Anti-patterns**: silently suppressing errors (returning empty as success); terminating the whole workflow on a single failure
- Structure synthesis output with **coverage annotations** for well-supported vs gapped areas

**5.4 Manage context in large codebase exploration**
- Context degradation in extended sessions: inconsistent answers, referencing "typical patterns" rather than specific classes discovered earlier
- **Scratchpad files** persist key findings across context boundaries
- Subagent delegation isolates verbose exploration while the main agent coordinates
- **Structured state persistence for crash recovery**: each agent exports state to a known location; the coordinator loads a manifest on resume
- Summarize findings from one phase before spawning subagents for the next
- **`/compact`** reduces context usage during extended exploration

**5.5 Design human review workflows and confidence calibration**
- Aggregate accuracy (e.g. 97%) can mask poor performance on specific document types or fields
- **Stratified random sampling** measures error rates in high-confidence extractions and detects novel error patterns
- Field-level confidence scores **calibrated using labeled validation sets**
- Validate accuracy by document type and field segment before automating high-confidence extractions

**5.6 Preserve provenance and handle uncertainty in multi-source synthesis**
- Source attribution is lost during summarization when findings are compressed without claim-source mappings
- Require structured **claim-source mappings** that synthesis must preserve and merge
- Conflicting statistics from credible sources → **annotate conflicts with source attribution**, don't arbitrarily select
- Require **publication/collection dates** so temporal differences aren't misread as contradictions
- Render content types appropriately (financial data as tables, news as prose, technical findings as structured lists)

---

## 6. Appendix — Technologies and concepts that may appear

- **Claude Agent SDK** — agent definitions, agentic loops, `stop_reason` handling, hooks (PostToolUse, tool call interception), subagent spawning via Task tool, `allowedTools`
- **MCP** — servers, tools, resources, `isError` flag, tool descriptions, tool distribution, `.mcp.json`, env var expansion
- **Claude Code** — CLAUDE.md hierarchy (user/project/directory), `.claude/rules/` with YAML path-scoping, `.claude/commands/`, `.claude/skills/` with SKILL.md frontmatter (`context: fork`, `allowed-tools`, `argument-hint`), plan mode, direct execution, `/memory`, `/compact`, `--resume`, `fork_session`, Explore subagent
- **Claude Code CLI** — `-p` / `--print`, `--output-format json`, `--json-schema`
- **Claude API** — `tool_use` with JSON schemas, `tool_choice` options, `stop_reason` values, `max_tokens`, system prompts
- **Message Batches API** — 50% savings, 24-hour window, `custom_id`, polling, no multi-turn tool calling
- **JSON Schema** — required vs optional, enums, nullable, `"other"` + detail patterns, strict mode
- **Pydantic** — schema validation, semantic validation errors, validation-retry loops
- **Built-in tools** — Read, Write, Edit, Bash, Grep, Glob
- **Few-shot prompting**, **prompt chaining**
- **Context window management** — token budgets, progressive summarization, lost-in-the-middle, context extraction, scratchpad files
- **Session management** — resumption, `fork_session`, named sessions, session context isolation
- **Confidence scoring** — field-level confidence, calibration with labeled validation sets, stratified sampling

---

## 7. ❌ Explicitly OUT OF SCOPE

Do not spend study time here:

- Fine-tuning Claude models or training custom models
- Claude API authentication, billing, or account management
- Detailed implementation of specific programming languages/frameworks beyond tool and schema configuration
- Deploying or hosting MCP servers (infrastructure, networking, container orchestration)
- Claude's internal architecture, training process, or model weights
- Constitutional AI, RLHF, or safety training methodologies
- Embedding models or vector database implementation details
- Computer use (browser automation, desktop interaction)
- **Vision / image analysis capabilities**
- **Streaming API implementation or server-sent events**
- **Rate limiting, quotas, or API pricing calculations**
- OAuth, API key rotation, or authentication protocol details
- Specific cloud provider configurations (AWS, GCP, Azure)
- **Performance benchmarking or model comparison metrics**
- **Prompt caching implementation details (beyond knowing it exists)**
- **Token counting algorithms or tokenization specifics**

---

## 8. How the exam is scored

Criterion-referenced: measured against a fixed standard, not a curve. The cut score of 720 (on 100–1,000) was set through a formal standard-setting study with trained SMEs judging minimally-qualified-candidate performance. Scaled scoring equates across forms of differing difficulty.

Score reports show percent-correct per domain, but **section percentages do not determine pass/fail** — only the total scaled score does.

---

## 9. Preparation exercises recommended by the guide

1. **Build a Multi-Tool Agent with Escalation Logic** — 3–4 MCP tools with differentiating descriptions (including two deliberately similar), agentic loop on `stop_reason`, structured errors with `errorCategory`/`isRetryable`, a hook enforcing a business rule, multi-concern message decomposition. *(Domains 1, 2, 5)*
2. **Configure Claude Code for a Team Development Workflow** — project CLAUDE.md, `.claude/rules/` with glob frontmatter, a skill with `context: fork` + `allowed-tools`, `.mcp.json` with env var expansion plus a personal server in `~/.claude.json`, plan mode vs direct execution comparison. *(Domains 3, 2)*
3. **Build a Structured Data Extraction Pipeline** — extraction tool with required/optional/nullable fields and enum+other, validation-retry loop, few-shot for varied formats, batch of 100 docs with `custom_id` failure handling and SLA math, confidence-based human review routing. *(Domains 4, 5)*
4. **Design and Debug a Multi-Agent Research Pipeline** — coordinator with `allowedTools` including Task, parallel Task calls in one response, structured subagent output with claim/evidence/source/date, simulated timeout with structured error context, conflicting-source handling. *(Domains 1, 2, 5)*

---

## 10. Logistics, policies, and recertification

- **Registration**: via Anthropic Partner Academy → checkout → Pearson VUE account → schedule
- **Cancel/reschedule**: up to 24 hours before; changes inside 24 hours forfeit the fee
- **Retakes**: 14 days after 1st fail, 30 after 2nd, 90 after 3rd; **max 4 attempts per rolling 12 months**; fee applies each attempt
- **ID**: valid, unexpired, government-issued photo ID; name must match registration exactly. Name corrections → certifications-support@anthropic.com
- **Accommodations**: request and get approval from Pearson VUE *before* scheduling
- **Rules**: stay in webcam view (online), clear workspace, no communication, no capturing exam content. Prohibited: phones, smart watches, headphones, study materials, recording devices
- **NDA**: must accept a confidentiality agreement before starting; declining ends the session with no refund
- **Recertification**: valid 12 months. On-time renewal = free, non-proctored assessment on Partner Academy covering what changed. Lapsed = retake the full exam at full fee. Anthropic may require a full retake if content changes significantly
- **Appeals**: within 14 days, via Pearson VUE support. Standard-setting outcomes and individual item content are not appealable

---

## 11. Document control (from the guide)

| Version | Change | Date |
|---|---|---|
| 1.0 | Formatting and layout updates | July 2026 |
| 0.2 | Draft revision | June 2026 |
| 0.1 | Initial draft | February 2026 |

**Re-download the guide before your exam** — it is subject to change without notice.
