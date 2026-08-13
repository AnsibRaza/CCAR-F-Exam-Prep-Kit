# Domain 5 — Context Management & Reliability (15%)

> **Sources** *(all retrieved 2026-08-10)*
> - Official CCAR-F Exam Guide v1.0, July 2026. [PDF](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542750%2FClaude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf)
> - Effective context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
> - Compaction — https://platform.claude.com/docs/en/build-with-claude/compaction
> - Context editing — https://platform.claude.com/docs/en/build-with-claude/context-editing
> - Context windows — https://platform.claude.com/docs/en/build-with-claude/context-windows
> - Claude Code memory — https://code.claude.com/docs/en/memory
> - Agent SDK agent loop — https://code.claude.com/docs/en/agent-sdk/agent-loop
>
> **Coverage**: complete. All previous `[Needs verification]` markers resolved.

Roughly 9 of 60 items — the smallest domain, but it appears as a **secondary domain in five of the six scenarios**, so it's disproportionately present.

---

## The governing principle

`[Verified: effective context engineering]`

> **"Good context engineering means finding the *smallest possible* set of high-signal tokens that maximize the likelihood of some desired outcome."**

Why it matters, in the post's own terms:

- **Context rot** — as tokens in the context window increase, the model's ability to accurately recall information from that context **decreases**. This emerges across all models, some more gently than others
- **Attention budget** — LLMs have a finite budget; *"every new token introduced depletes this budget by some amount"*
- **Architectural cause** — transformers create **n² pairwise relationships** for n tokens; as context grows, capacity to capture them is stretched thin. Training data also skews short, so models have *"fewer specialized parameters for context-wide dependencies"*
- It's a **"performance gradient rather than a hard cliff"** — models stay capable at long context but lose precision on retrieval and long-range reasoning

**Exam translation**: whenever an option offers "use a bigger context window," it's almost certainly wrong. Restructure the work instead.

---

## 5.1 Preserving critical information across long interactions

`[Verified: exam guide]`

### Progressive summarisation risk

> Condensing **numerical values, percentages, dates, and customer-stated expectations** into vague summaries.

Summarisation destroys exactly the facts that matter transactionally.

### The fix: a case-facts layer

> Extract transactional facts (amounts, dates, order numbers, statuses) into a **persistent "case facts" block included in each prompt, outside summarised history.**

For multi-issue sessions, extract and persist structured issue data (order IDs, amounts, statuses) into a **separate context layer**.

The pattern: don't trust the summary to carry hard facts. Carry them separately, verbatim.

### "Lost in the middle"

> Models reliably process information at the **beginning and end** of long inputs but **may omit findings from middle sections.**

Mitigations:
- Place **key findings summaries at the beginning** of aggregated inputs
- Organise detailed results with **explicit section headers**

`[Verified: prompting best practices, via D4]` The quantified companion: put longform data above your query — *"queries at the end can improve response quality by up to 30 percent in tests."*

### Tool output bloat

> Tool results accumulate and consume tokens **disproportionately to their relevance** — e.g. 40+ fields per order lookup when only 5 are relevant.

**Trim verbose tool outputs to only relevant fields before they accumulate.**

`[Verified: Claude Code MCP, via D2]` Claude Code's own guardrails: warning above **10,000 tokens** of MCP tool output, default cap **25,000** (`MAX_MCP_OUTPUT_TOKENS`).

### Structured handoffs between agents

- Require subagents to include **metadata** (dates, source locations, methodological context) in structured outputs
- Modify **upstream** agents to return **structured data** (key facts, citations, relevance scores) instead of verbose content and reasoning chains when **downstream agents have limited context budgets**

### Conversation coherence

Pass **complete conversation history** in subsequent requests. The Messages API is stateless; each request carries the full thread.

### Just-in-time context

`[Verified: effective context engineering]` — the strategic frame behind the above:

> Rather than pre-processing all relevant data up front, agents maintain **lightweight identifiers** (file paths, stored queries, web links) and **load data into context at runtime** using tools.

*"This approach mirrors human cognition: we generally don't memorize entire corpuses of information, but rather introduce external organization and indexing systems."*

Metadata itself carries signal — a `test_utils.py` in `tests/` implies something different from the same filename in `src/core_logic/`. Folder hierarchies, naming conventions, and timestamps are all cues. This enables **progressive disclosure**: the agent assembles understanding layer by layer, keeping only what's needed in working memory.

**Claude Code is the hybrid**: CLAUDE.md is dropped into context up front, while glob and grep retrieve files just in time. *Ties directly to D2 §2.5's "Grep for entry points, then Read to follow imports."*

---

## 5.2 Escalation and ambiguity resolution

`[Verified: exam guide]`

### Valid escalation triggers

1. **Customer explicitly requests a human**
2. **Policy exceptions or gaps** — not merely "complex cases"
3. **Inability to make meaningful progress**

Note the precision: *policy gaps*, not *difficulty*. An agent that escalates because something is hard is miscalibrated.

### Unreliable signals — explicitly named

> **Sentiment-based escalation** and **self-reported confidence scores** are unreliable proxies for actual case complexity.

Sample Question 3: an agent at 55% first-contact resolution escalates straightforward cases while attempting complex policy-exception ones. Answer: **explicit escalation criteria with few-shot examples**.

Why the others fail, per the guide:
- Self-reported confidence → *"LLM self-reported confidence is poorly calibrated — the agent is already incorrectly confident on hard cases"*
- Trained classifier → over-engineered; needs labeled data and ML infrastructure *"when prompt optimization hasn't been tried"*
- Sentiment analysis → *"sentiment doesn't correlate with case complexity, which is the actual issue"*

### Behavioural rules

| Situation | Correct behaviour |
|---|---|
| Customer explicitly demands a human | **Escalate immediately, without first attempting investigation** |
| Customer frustrated, issue within capability | **Acknowledge frustration while offering resolution**; escalate only if they reiterate |
| Policy ambiguous or silent (e.g. competitor price matching when policy covers only own-site adjustments) | **Escalate** |
| Tool returns **multiple customer matches** | **Ask for additional identifiers** — never select heuristically |

---

## 5.3 Error propagation across multi-agent systems

`[Verified: exam guide]`

### What a subagent should return on failure

> Structured error context: **failure type, attempted query, partial results, alternative approaches** — enabling intelligent coordinator recovery decisions.

Sample Question 8: a web search subagent times out. Correct answer is structured error context, because it lets the coordinator retry with a modified query, try an alternative, or proceed with partial results.

### Anti-patterns, all named explicitly

| Anti-pattern | Why it fails |
|---|---|
| Generic status ("search unavailable") | **Hides valuable context** from the coordinator |
| Silently suppressing errors — empty results marked as success | **Prevents any recovery**; risks incomplete output presented as complete |
| Terminating the whole workflow on one failure | Unnecessary when recovery strategies could succeed |
| Retry-with-backoff internally, then a generic status | Loses context even though the retry itself was reasonable |

### Local recovery, then propagate

Subagents implement **local recovery for transient failures** and propagate only what they can't resolve — **including what was attempted and any partial results**.

### The recurring distinction

> **Access failures** (timeouts needing retry decisions) vs **valid empty results** (successful queries with no matches).

Same distinction as D2 §2.2 — appearing in two domains makes it likely tested.

`[Verified: MCP spec, via D2]` The protocol backs this: Tool Execution Errors (`isError: true`) carry *"actionable feedback that language models can use to self-correct"*, and clients **SHOULD** pass them to the model.

### Coverage annotations

Structure synthesis output with **coverage annotations** showing which findings are well-supported and which topic areas have gaps from unavailable sources. **Partial results must be labelled partial.**

---

## 5.4 Context management in large codebase exploration

`[Verified: exam guide + effective context engineering]`

### Context degradation symptom

> Models start giving **inconsistent answers** and referencing **"typical patterns" rather than specific classes discovered earlier.**

A useful tell: when the agent slips into generalities about code it previously described concretely, context has degraded.

### The three long-horizon techniques

`[Verified: effective context engineering]` The post names exactly three, with a selection rule:

| Technique | Best for |
|---|---|
| **Compaction** | Tasks requiring **extensive back-and-forth** — maintains conversational flow |
| **Structured note-taking** | **Iterative development with clear milestones** |
| **Multi-agent architectures** | **Complex research and analysis where parallel exploration pays dividends** |

**Compaction** — summarise a conversation nearing the limit and reinitiate with the summary. In Claude Code the model *"preserves architectural decisions, unresolved bugs, and implementation details while discarding redundant tool outputs or messages,"* then continues with the compressed context **plus the five most recently accessed files**.

> *"The art of compaction lies in the selection of what to keep versus what to discard, as overly aggressive compaction can result in the loss of subtle but critical context whose importance only becomes apparent later."*

Tuning advice: **maximise recall first**, then iterate to improve precision by eliminating superfluous content.

> **Tool result clearing is "one of the safest lightest touch forms of compaction."**

**Structured note-taking (agentic memory)** — the agent writes notes persisted *outside* the context window (a `NOTES.md`, a to-do list) and pulls them back later. This is the exam guide's **scratchpad files**.

**Sub-agent architectures** — each subagent may burn tens of thousands of tokens exploring but returns *"only a condensed, distilled summary of its work (often **1,000–2,000 tokens**)."* Detailed search context stays isolated; the lead agent synthesises.

### The exam guide's techniques, mapped

| Guide's technique | Purpose |
|---|---|
| **Scratchpad files** | Persist key findings across context boundaries |
| **Subagent delegation** | Isolate verbose exploration; main agent coordinates |
| **Phase summarisation** | Summarise one phase before spawning subagents for the next; inject the summary into their initial context |
| **`/compact`** | Reduce context during extended exploration |
| **Structured state persistence** | Crash recovery — each agent exports state to a known location; the coordinator loads a **manifest** on resume and injects it into agent prompts |

### Server-side compaction — the API mechanism

`[Verified: compaction doc]` **The recommended strategy** for long-running conversations. Beta header `compact-2026-01-12`.

| Parameter | Default | Notes |
|---|---|---|
| `type` | required | `"compact_20260112"` |
| `trigger` | `{"type": "input_tokens", "value": 150000}` | `input_tokens` is the only trigger type; **minimum 50,000** |
| `pause_after_compaction` | `false` | Pause after the summary so you can insert content before continuing |
| `instructions` | `null` | Custom prompt — **completely replaces** the default, doesn't supplement |

How it works: the API detects the threshold → generates a summary → creates a **compaction block** → continues. **You must pass the compaction block back**; the API then **drops all content blocks before it**.

Two gotchas worth knowing:

- **Compaction can fail when tools are defined** — the model sometimes calls a tool during the internal summarisation step instead of writing a summary, yielding `content: null`. Fix: set `instructions` telling it explicitly not to call tools
- **Billing changes shape** — compaction is an extra sampling step. Top-level `input_tokens`/`output_tokens` **exclude** the compaction iteration; sum across `usage.iterations` for the true total

Caching interaction: put a `cache_control` breakpoint **at the end of your system prompt** so the system prompt stays cached separately and only the new summary needs writing.

### Context editing — finer-grained control

`[Verified: context editing doc]` Beta header `context-management-2025-06-27`. Two server-side strategies:

| Strategy | What it clears |
|---|---|
| **`clear_tool_uses_20250919`** | Oldest tool **results** first, replaced with placeholder text so Claude knows they were removed. `clear_tool_inputs: true` also clears the calls |
| **`clear_thinking_20251015`** | Thinking blocks, with `keep: {thinking_turns: N}` or `"all"` |

Tool-result-clearing options: `trigger` (default 100,000 input tokens), `keep` (default 3 tool uses), `clear_at_least`, `exclude_tools`, `clear_tool_inputs`.

**Applied server-side** — your client keeps the full unmodified history; no state syncing needed.

**Cache interaction**: tool result clearing **invalidates cached prefixes**, so use `clear_at_least` to make each clear worth the cache write. Thinking-block clearing preserves the cache when blocks are kept.

**Pairs with the memory tool**: as context nears the clearing threshold, Claude gets an automatic warning to preserve important information — so it can write tool results to memory files *before* they're cleared. That is structured note-taking, implemented.

> When combining strategies, **`clear_thinking_20251015` must be listed first** in the `edits` array.

### Claude Code specifics

`[Verified: memory doc]` After `/compact`: project-root CLAUDE.md is **re-read from disk and re-injected**. Nested CLAUDE.md files and `paths:`-scoped rules are **not** re-injected until Claude next touches a matching file. Instructions given only in conversation **do not survive**.

---

## 5.5 Human review workflows and confidence calibration

`[Verified: exam guide]`

### The trap

> Aggregate accuracy metrics (e.g. **97% overall**) may **mask poor performance on specific document types or fields.**

Before reducing human review, **analyse accuracy by document type and by field** to verify consistency across all segments.

### Stratified random sampling

Sample **high-confidence extractions** on an ongoing basis to:
- Measure the error rate *within* the high-confidence population
- Detect **novel error patterns**

You cannot learn the high-confidence error rate by reviewing only low-confidence items.

### Calibrated confidence

> **Field-level** confidence scores **calibrated using labeled validation sets** for routing review attention.

Route to human review: low model confidence, and ambiguous or contradictory source documents. The goal is prioritising limited reviewer capacity.

**Contrast with 5.2**: raw self-reported confidence as an *escalation trigger* is unreliable. Field-level confidence *calibrated against labeled data* and used for *review routing* is sound. The difference is calibration and purpose.

---

## 5.6 Provenance and uncertainty in multi-source synthesis

`[Verified: exam guide]`

### How attribution gets lost

> Source attribution is lost during **summarisation steps** when findings are compressed **without preserving claim-source mappings.**

### The fix

Require subagents to output **structured claim-source mappings** — source URLs, document names, relevant excerpts — that downstream agents **preserve through synthesis**.

### Conflicting sources

> Handle conflicting statistics from credible sources by **annotating conflicts with source attribution rather than arbitrarily selecting one value.**

Document analysis should complete **with conflicting values included and explicitly annotated**, letting the **coordinator** decide how to reconcile before passing to synthesis. **Don't resolve conflicts silently at the wrong layer.**

Structure reports with explicit sections distinguishing **well-established** from **contested** findings, preserving original source characterisations and methodological context.

### Temporal data

> Require **publication or data collection dates** in structured outputs to prevent temporal differences being misinterpreted as contradictions.

Two "conflicting" figures may simply be from different years.

### Rendering

Render content types appropriately — **financial data as tables, news as prose, technical findings as structured lists** — rather than converting everything to a uniform format.

---

## Cross-cutting judgement patterns

1. **Smallest set of high-signal tokens** — the governing principle
2. **Hard facts live outside the summary** — case-facts blocks, claim-source mappings, scratchpad files
3. **Beginning and end are reliable; the middle is not** — order inputs accordingly
4. **Trim tool output at the source**, before it accumulates
5. **Escalate on policy gaps and explicit requests** — not on difficulty, sentiment, or raw confidence
6. **Structured errors with partial results** beat generic statuses and silent suppression
7. **Aggregate metrics hide segment failures** — segment before automating
8. **Annotate conflicts, don't resolve them silently**; preserve dates
9. **A bigger context window is not a context strategy**

---

## Quick self-test

1. Why doesn't a 1M-token window solve long-horizon tasks? *(Context rot — recall degrades as tokens grow; attention is a finite budget.)*
2. Summarisation keeps losing the refund amount and order date. Fix? *(A persistent "case facts" block outside the summarised history.)*
3. Where do key findings go in a long aggregated input? *(At the beginning — "lost in the middle.")*
4. A customer says "just get me a human." Investigate first? *(No — escalate immediately.)*
5. Policy is silent on the customer's specific request. Escalate or decide? *(Escalate — policy gaps are a valid trigger.)*
6. A subagent times out. What should it return? *(Structured error context: failure type, attempted query, partial results, alternatives.)*
7. A search returns nothing. Report as failure? *(No — valid empty result, distinct from an access failure.)*
8. Extraction is 97% accurate overall. Safe to cut human review? *(Not yet — segment accuracy by document type and field first.)*
9. Two credible sources give different figures. What does synthesis output? *(Both, annotated with source attribution — and check publication dates.)*
10. Which of compaction / note-taking / multi-agent suits iterative development with clear milestones? *(Note-taking.)*
11. Which context-editing strategy must come first when combining? *(`clear_thinking_20251015`.)*
12. Compaction returns `content: null` when tools are defined. Fix? *(Set `instructions` telling the model not to call tools during summarisation.)*
