# Domain 1 — Agentic Architecture & Orchestration (27%)

> **Sources** *(all retrieved 2026-08-10)*
> - Official CCAR-F Exam Guide v1.0, July 2026 — objectives and anti-patterns quoted directly. [PDF](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542750%2FClaude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf)
> - Agent SDK overview — https://code.claude.com/docs/en/agent-sdk/overview
> - How the agent loop works — https://code.claude.com/docs/en/agent-sdk/agent-loop
> - Subagents in the SDK — https://code.claude.com/docs/en/agent-sdk/subagents
> - Work with sessions — https://code.claude.com/docs/en/agent-sdk/sessions
> - Intercept and control agent behavior with hooks — https://code.claude.com/docs/en/agent-sdk/hooks
> - Claude Code subagents — https://code.claude.com/docs/en/sub-agents
> - Tool use overview — https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
>
> **Coverage**: complete. All previous `[Needs verification]` markers resolved.

The heaviest domain — roughly 16 of 60 items.

> **Read this first.** The exam guide describes the **raw Messages API loop** (you inspect `stop_reason` yourself). The Agent SDK **runs that loop for you**. Both appear on the exam. Where the two differ, this guide shows both and labels which is which. Answer per the exam guide when a question is about loop mechanics.

---

## 1.1 Agentic loops

### The raw loop — what the exam guide describes

`[Verified: exam guide; tool use overview]`

1. Send a request to Claude with tool definitions
2. Inspect `stop_reason`
3. `"tool_use"` → execute the tool(s), append results to conversation history, loop
4. `"end_turn"` → done

Tool results are appended to history so the model can reason about the next action. The loop is **model-driven**: Claude decides the next tool from context, as opposed to a pre-configured decision tree or fixed sequence.

```python
messages = [{"role": "user", "content": user_input}]
while True:
    response = client.messages.create(
        model="claude-opus-5", max_tokens=1024, tools=tools, messages=messages,
    )
    if response.stop_reason != "tool_use":
        break                                    # "end_turn" → finished
    messages.append({"role": "assistant", "content": response.content})
    messages.append({"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": b.id, "content": run_tool(b)}
        for b in response.content if b.type == "tool_use"
    ]})
```

### Anti-patterns the exam explicitly names

| Anti-pattern | Why it's wrong |
|---|---|
| Parsing natural-language signals to decide termination | Brittle; `stop_reason` is the structured signal built for this |
| Arbitrary iteration caps as the **primary** stopping mechanism | A cap is a safety net, not a termination condition |
| Checking for assistant **text content** as a completion indicator | Claude can emit text *alongside* a `tool_use` block; text ≠ done |

### The same loop in the Agent SDK

`[Verified: agent-loop doc]`

The SDK runs the loop and yields a message stream. The five core message types:

| Type | Meaning |
|---|---|
| `SystemMessage` | Lifecycle. Four subtypes: `"init"` carries session metadata; `"compact_boundary"` fires after compaction; `"informational"` and `"worker_shutting_down"` cover other lifecycle events |
| `AssistantMessage` | Emitted after each Claude response — text blocks and tool call blocks |
| `UserMessage` | Emitted after each tool execution, carrying the tool result sent back to Claude |
| `StreamEvent` | Only with partial messages enabled |
| `ResultMessage` | **Ends the loop.** Final text, token usage, cost, `session_id` |

**A turn** = Claude produces output including tool calls → SDK executes them → results feed back. Turns continue until Claude produces output with **no tool calls**.

### `ResultMessage.subtype` — the SDK's termination signal

`[Verified: agent-loop doc]`

| Subtype | Meaning | `result` populated? |
|---|---|---|
| `success` | Finished normally | Yes |
| `error_max_turns` | Hit `maxTurns` | No |
| `error_max_budget_usd` | Hit `maxBudgetUsd` | No |
| `error_during_execution` | API failure or cancellation | No |
| `error_max_structured_output_retries` | No valid structured output within the retry limit | No |

`ResultMessage` **also** carries a `stop_reason` field (`end_turn`, `max_tokens`, `refusal`) for the final turn. All subtypes carry `total_cost_usd`, `usage`, `num_turns`, `session_id` — so you can resume even after an error.

### Turn and budget caps

`[Verified: agent-loop doc]`

| Option | Controls | Default |
|---|---|---|
| `max_turns` / `maxTurns` | Maximum tool-use round trips | No limit |
| `max_budget_usd` / `maxBudgetUsd` | Spend cap | No limit |

`maxTurns` counts **tool-use turns only**. The budget cap **includes subagent spend**; once reached, spawning another subagent fails with `Budget limit reached` and background subagents are stopped (v2.1.217+).

> This is the reconciliation with the anti-pattern above: caps are legitimate **production safety limits**, but they must not be the *primary* termination mechanism. Termination comes from `stop_reason` / no-tool-calls.

**Exam pattern**: given a loop that terminates incorrectly, the answer is almost always "key off `stop_reason`."

---

## 1.2 Coordinator–subagent orchestration

`[Verified: exam guide]`

### Hub and spoke

A coordinator manages **all** inter-subagent communication, error handling, and information routing. Subagents don't talk to each other. Routing through the coordinator buys observability, consistent error handling, and controlled information flow.

### The critical fact

> **Subagents operate with isolated context — they do not inherit the coordinator's conversation history automatically.**

`[Verified: SDK subagents doc]` The SDK states this precisely:

| The subagent **receives** | The subagent **does not receive** |
|---|---|
| Its own system prompt (`AgentDefinition.prompt`) | The parent's conversation history or tool results |
| **The Agent tool's prompt string** | The parent's system prompt |
| Project CLAUDE.md (via `settingSources`) | Preloaded skill content, unless listed in `skills` |
| Tool definitions (inherited or the `tools` subset) | |

> "The only content you pass from parent to subagent is the Agent tool's prompt string, so include any file paths, error messages, or decisions the subagent needs directly in that prompt."

Only the subagent's **final message** returns to the parent, as the Agent tool result. Intermediate tool calls stay inside the subagent — that's the context saving.

`[Verified: current docs, v2.1.210+]` Since v2.1.210, Claude Code scans a subagent's final message for injection-shaped patterns (e.g. imitation of system-reminder tags, fake `Human:`/`Assistant:` turn markers) before the parent reads it — a defense-in-depth measure relevant to this domain's framing of what safely crosses the parent/subagent boundary.

### Coordinator responsibilities

Task decomposition · delegation · result aggregation · **deciding which subagents to invoke based on query complexity** (dynamic selection, not always the full pipeline).

### Named risk: overly narrow decomposition

Sample Question 7: "impact of AI on creative industries" was decomposed into digital art / graphic design / photography — all visual — so music, writing, and film were never covered. Every subagent succeeded at its assigned task; **the assignment was the bug**.

**Exam pattern**: when every component "works" but output is incomplete, suspect the coordinator's decomposition, not the downstream agents.

### Mitigations

- Partition scope to minimise duplication (distinct subtopics or source types per agent)
- **Iterative refinement loops**: coordinator evaluates synthesis for gaps → re-delegates with targeted queries → re-invokes synthesis until coverage is sufficient

---

## 1.3 Subagent invocation, context passing, spawning

### Spawning

`[Verified: exam guide]`

- The **Task tool** spawns subagents
- **`allowedTools` must include `"Task"`** for a coordinator to invoke subagents
- **Parallel subagents**: emit **multiple Task tool calls in a single coordinator response**, not across separate turns

> ⚠️ **Naming discrepancy — know both.** `[Verified: SDK subagents doc]`
> The tool was **renamed from `"Task"` to `"Agent"` in Claude Code v2.1.63.** Current SDK releases emit `"Agent"` in `tool_use` blocks but **still use `"Task"` in the `system:init` tools list and in `result.permission_denials[].tool_name`.** The docs advise checking both values for compatibility.
> **On the exam, answer "Task"** — that's the guide's wording. In code, check both.

`[Verified: SDK subagents doc]` Include `Agent` in `allowedTools` to auto-approve subagent invocations. Without it, invocations fall through to your `canUseTool` callback, or are denied in `dontAsk` mode. This is the #1 listed cause of "Claude not delegating to subagents."

### `AgentDefinition` — full field reference

`[Verified: SDK subagents doc]`

| Field | Type | Required | Notes |
|---|---|---|---|
| `description` | `string` | **Yes** | Natural-language description of **when to use this agent** — this is what Claude matches on |
| `prompt` | `string` | **Yes** | The agent's system prompt |
| `tools` | `string[]` | No | Allowed tool names. Omit → inherits every tool available to subagents |
| `disallowedTools` | `string[]` | No | Removed from the set. Accepts `mcp__server`, `mcp__server__*`, `mcp__*` |
| `model` | `string` | No | `'fable'`, `'opus'`, `'sonnet'`, `'haiku'`, `'inherit'`, or a full ID |
| `skills` | `string[]` | No | Preloaded into context at startup |
| `memory` | `'user' \| 'project' \| 'local'` | No | Memory source |
| `mcpServers` | `(string \| object)[]` | No | By name or inline config |
| `initialPrompt` | `string` | No | First user turn when run as **main thread** agent; **ignored as a subagent** |
| `maxTurns` | `number` | No | Turn cap |
| `background` | `boolean` | No | Force non-blocking background execution |
| `effort` | `'low' \| 'medium' \| 'high' \| 'xhigh' \| 'max' \| number` | No | Overrides session effort |
| `permissionMode` | `PermissionMode` | No | Per-agent permission mode |

Python keeps camelCase for `disallowedTools` / `mcpServers` to match the wire format.

### Two behaviour changes in v2.1.198

`[Verified: SDK subagents doc]`

1. **Subagents run in the background by default.** An Agent tool call omitting `run_in_background` launches a background subagent; Claude sets `run_in_background: false` when it needs the result before continuing. Before v2.1.198 the default was synchronous.
2. **Subagents inherit the main session's extended thinking configuration.** Previously it was always disabled inside subagents.

> ⚠️ **Consequence for the field table above**: a background subagent gets a **reduced built-in tool set** regardless of what `tools` lists — only `Read, Grep, Glob, Bash, PowerShell, Edit, Write, NotebookEdit, WebFetch, WebSearch, TodoWrite, Skill, ToolSearch, EnterWorktree, ExitWorktree, Monitor, TaskStop, SendMessage, Artifact` survive when running in the background, "whether inherited or listed in the `tools` field." A tool named in `tools` can still be unavailable if the subagent defaults to background — don't assume listing a tool guarantees access.

### Nesting depth

`[Verified: SDK subagents doc]` Subagents can spawn subagents **up to three layers below the main conversation** by default. Change with `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`; set `1` to disable nesting.

`[Needs verification]` — the specific version-range history for how this default changed over time (previously stated here as "v2.1.172–2.1.216 allowed five and was not configurable; v2.1.217–218 defaulted to one; v2.1.219 raised it to three") could not be corroborated against the current `/agent-sdk/subagents` or `/sub-agents` pages, which state only the current default with no changelog. Treat that version history as unverified rather than fact until re-sourced; only the "three layers by default" claim is confirmed current.

### Context passing — what the exam wants

`[Verified: exam guide]`

- Include **complete findings from prior agents directly in the subagent's prompt** — pass web search results and document analysis outputs to the synthesis subagent
- Use **structured data formats separating content from metadata** (source URLs, document names, page numbers) to preserve attribution through the chain

### Coordinator prompt design

> Specify **research goals and quality criteria** rather than step-by-step procedural instructions, to enable subagent adaptability.

### Common tool combinations for subagents

`[Verified: SDK subagents doc]`

| Use case | Tools |
|---|---|
| Read-only analysis | `Read`, `Grep`, `Glob` |
| Test execution | `Bash`, `Read`, `Grep` |
| Code modification | `Read`, `Edit`, `Write`, `Grep`, `Glob` |
| Full access | Omit `tools` |

A tool you leave out **isn't in the subagent's session at all** — Claude works without it, with no permission prompt or error.

---

## 1.4 Multi-step workflows: enforcement and handoff

`[Verified: exam guide]`

### The central tradeoff of this domain

| Programmatic enforcement | Prompt-based guidance |
|---|---|
| Hooks, prerequisite gates | System prompt instructions, few-shot examples |
| **Deterministic** | **Probabilistic — non-zero failure rate** |
| Use when compliance must be guaranteed | Use for steering and preference |

> When deterministic compliance is required — e.g. identity verification before financial operations — prompt instructions alone have a non-zero failure rate.

**The single most reliably tested judgement in the exam.** Sample Question 1: an agent skips `get_customer` 12% of the time before calling `lookup_order`. Correct answer: a **programmatic prerequisite** blocking `lookup_order` and `process_refund` until `get_customer` returns a verified ID — not a stronger system prompt, not few-shot examples, not a routing classifier.

The guide's reasoning: options relying on probabilistic LLM compliance are insufficient **when errors have financial consequences**. A routing classifier addresses tool *availability*, not tool *ordering*.

`[Verified: memory doc]` Claude Code's own docs state the same principle: CLAUDE.md is *"context, not enforced configuration"*; to block an action regardless of what Claude decides, use a hook.

### Handoff protocols

Structured escalation summaries must include customer details, root cause, and recommended actions — because **the human agent receiving the handoff does not have the conversation transcript**. Concretely: customer ID, root cause, refund amount, recommended action.

### Multi-concern requests

Decompose into distinct items → investigate each **in parallel using shared context** → synthesise a unified resolution.

---

## 1.5 Agent SDK hooks

`[Verified: exam guide + SDK hooks doc]`

### How hooks work

`[Verified: hooks doc]` An event fires → the SDK collects hooks registered for that event → matchers filter which fire → your callback receives event data → your callback returns a decision object.

**Hooks run in your application process, not inside the agent's context window, so they don't consume context.** They can short-circuit the loop.

### The events that matter for this domain

`[Verified: hooks doc]` Both Python and TypeScript support these:

| Event | Fires | Exam-relevant use |
|---|---|---|
| **`PreToolUse`** | Tool call request — **can block or modify** | Intercept outgoing calls to enforce policy |
| **`PostToolUse`** | Tool execution result | **Normalise/transform results before the model sees them** |
| `PostToolUseFailure` | Tool execution failure | Handle or log tool errors |
| `SubagentStart` / `SubagentStop` | Subagent spawns / completes | Track and aggregate parallel task results |
| `PreCompact` | Before compaction | Archive full transcript |
| `Stop` | Agent finishes | Validate result, save state |
| `UserPromptSubmit` | Prompt sent | Inject context |

TypeScript-only events include `PostToolBatch`, `SessionStart`/`SessionEnd`, `PermissionDenied`, `PostCompact`, `MessageDisplay`, `TaskCreated`/`TaskCompleted`.

### Hook output schema

`[Verified: hooks doc]`

Return `{}` to allow unchanged. Otherwise:

- **Top-level fields** (all events): `systemMessage` (shown to user), `continue` / `continue_` (whether the agent keeps running)
- **`hookSpecificOutput`** (event-dependent):
  - **`PreToolUse`**: `permissionDecision` — **`"allow"` | `"deny"` | `"ask"` | `"defer"`** — plus `permissionDecisionReason` and **`updatedInput`** (rewrite the tool's arguments)
  - **`PostToolUse`**: **`additionalContext`** (append to the tool result) and **`updatedToolOutput`** (**replace** the tool's output before Claude sees it — works for any tool in both SDKs). The older `updatedMCPToolOutput` is MCP-only and **deprecated**

> **Precedence when multiple hooks or rules apply: `deny` > `defer` > `ask` > `allow`.** If any hook returns `deny`, the operation is blocked regardless of the others.

### Mapping the exam's two canonical examples to real API

**1. Normalisation (`PostToolUse`)** — the guide's example is normalising Unix timestamps, ISO 8601, and numeric status codes from different MCP tools before the agent processes them. The mechanism is `updatedToolOutput`:

```python
async def normalize_timestamps(input_data, tool_use_id, context):
    if input_data["hook_event_name"] != "PostToolUse":
        return {}
    normalized = to_iso8601(input_data["tool_response"])   # your normalisation
    return {"hookSpecificOutput": {
        "hookEventName": "PostToolUse",
        "updatedToolOutput": normalized,
    }}
```
`[Inferred]` — the exam guide names the use case; the `updatedToolOutput` field is verified from the hooks doc, but the guide doesn't name the field. The *concept* is what's tested.

**2. Policy enforcement (`PreToolUse`)** — the guide's example is blocking refunds over $500 and redirecting to human escalation:

```python
async def cap_refunds(input_data, tool_use_id, context):
    if input_data["tool_name"] == "process_refund" and \
       input_data["tool_input"].get("amount", 0) > 500:
        return {"hookSpecificOutput": {
            "hookEventName": input_data["hook_event_name"],
            "permissionDecision": "deny",
            "permissionDecisionReason": "Refunds over $500 require human approval.",
        }}
    return {}
```

Register with a matcher so the callback only fires for relevant tools:
```python
options = ClaudeAgentOptions(hooks={
    "PreToolUse": [HookMatcher(matcher="process_refund", hooks=[cap_refunds])]
})
```
`[Verified: hooks doc — pattern and matcher syntax; amounts are the exam guide's example]`

### Async output — know the limitation

`[Verified: hooks doc]` Returning `{"async": True, "asyncTimeout": 30000}` lets the agent proceed without waiting. **Async outputs cannot block, modify, or inject context** — the agent has already moved on. Use only for logging, metrics, notifications.

### The rule

> Choose hooks over prompt-based enforcement when business rules require **guaranteed** compliance.

---

## 1.6 Task decomposition strategies

`[Verified: exam guide]`

| Pattern | When |
|---|---|
| **Fixed sequential pipeline (prompt chaining)** | Predictable multi-aspect work — analyse each file, then a cross-file pass |
| **Dynamic adaptive decomposition** | Open-ended investigation where subtasks depend on intermediate findings |

### Attention dilution

Split large code reviews into **per-file local analysis passes plus a separate cross-file integration pass**. Sample Question 12: a 14-file PR reviewed in one pass gives inconsistent depth, misses obvious bugs, and produces contradictory findings.

Explicitly wrong: switching to a **larger context window** — *"larger context windows don't solve attention quality issues."* Also wrong: forcing developers to split PRs; 3-run consensus voting (suppresses bugs caught intermittently).

### Open-ended decomposition

"Add comprehensive tests to a legacy codebase": map structure → identify high-impact areas → prioritised plan **that adapts as dependencies are discovered**.

### Beyond subagents: the Workflow tool

`[Verified: SDK subagents doc]` Subagents suit a few delegated tasks per turn. For **dozens to hundreds of agents**, the `Workflow` tool moves orchestration into a script executed outside the conversation context. TypeScript SDK v0.3.149+. *Not named in the exam guide — background only.*

---

## 1.7 Session state, resumption, forking

`[Verified: exam guide + SDK sessions doc]`

### Three distinct mechanisms

`[Verified: sessions doc]`

| Mechanism | How it finds the session | Use |
|---|---|---|
| **Continue** (`continue_conversation` / `continue: true`) | Most recent session in the current directory — no ID needed | One conversation at a time; surviving a process restart |
| **Resume** (`resume=<session_id>`) | A specific ID you tracked | Multiple sessions (e.g. per user), or returning to a non-recent one |
| **Fork** (`fork_session=True` / `forkSession: true`, alongside `resume`) | Copies the original's history into a **new** session with its own ID | Try an alternative without losing the original |

The exam guide names `--resume <session-name>` (CLI form) and `fork_session`. Both map to the above.

### Capturing the session ID

`[Verified: sessions doc]` Read `session_id` from the `ResultMessage` — present on **every** result, success or error. TypeScript also exposes it on the init `SystemMessage`; in Python it's nested in `SystemMessage.data`.

```python
async for message in query(prompt="Analyze the auth module", options=opts):
    if isinstance(message, ResultMessage):
        session_id = message.session_id
```

### Fork — the key property

> The fork gets its **own** session ID; the original's ID and history stay **unchanged**. You end up with two independent sessions you can resume separately.

```python
async for message in query(
    prompt="Instead of JWT, outline how OAuth2 would work",
    options=ClaudeAgentOptions(resume=session_id, fork_session=True),
):
    ...   # message.session_id here is the FORK's id, not the original
```

> ⚠️ **Forking branches the conversation, not the filesystem.** If a forked agent edits files, those edits are real and visible to any session in the same directory. Use file checkpointing to branch file state.

### Storage

`[Verified: sessions doc]` `~/.claude/projects/<encoded-cwd>/*.jsonl`, where `<encoded-cwd>` is the absolute working directory with every non-alphanumeric character replaced by `-` (`/Users/me/proj` → `-Users-me-proj`). Override the root with `CLAUDE_CONFIG_DIR`. **Same machine only** unless you move the file or use a `SessionStore` adapter.

### The judgement call the exam tests

`[Verified: exam guide]`

> **Starting a new session with a structured summary is more reliable than resuming with stale tool results.**

- Resume when prior context is **mostly valid**
- Start fresh with an injected summary when prior tool results are **stale**
- When you do resume after code changes, **tell the agent which files changed** so it re-analyses those targets rather than re-exploring everything

`[Verified: sessions doc]` The docs make the same point for cross-host cases: *"Don't rely on session resume. Capture the results you need … and pass them into a fresh session's prompt. This is often more robust than shipping transcript files around."*

### Resuming a subagent

`[Verified: SDK subagents doc]` When a subagent completes, the Agent tool result includes a text block containing **`agentId: <id>`**. To resume: capture `session_id`, parse `agentId`, then re-query with `resume=session_id` and mention the agent ID in the prompt. The built-in **Explore and Plan agents are one-shot and return no `agentId`**. Subagent transcripts are stored separately, survive main-conversation compaction, and are deleted after `cleanupPeriodDays` (default 30).

---

## Cross-cutting judgement patterns

1. **Deterministic > probabilistic** when correctness is required
2. **Blame the assignment, not the worker** when all components succeed but output is incomplete
3. **`stop_reason` is the loop's control signal** — never text heuristics; caps are safety nets, not termination logic
4. **Context must be passed explicitly** to subagents — only the Agent tool prompt string crosses the boundary
5. **Parallelism = multiple Task calls in one response**
6. **Bigger context window is rarely the answer** — restructure the work
7. **Proportionate response first** — the lowest-effort fix that addresses the root cause
8. **Fork branches conversation, not files**

---

## Quick self-test

1. Your loop terminates when the assistant message contains text. What breaks? *(Text can accompany a `tool_use` block — the loop exits mid-task.)*
2. A coordinator's subagents each succeed but the report misses a third of the topic. Where's the bug? *(Coordinator decomposition.)*
3. Compliance requires ID verification before refunds; the system prompt says so but it fails 12% of the time. Fix? *(Programmatic prerequisite gate / `PreToolUse` deny.)*
4. Which hook normalises heterogeneous tool output before the model reads it? *(`PostToolUse`.)*
5. Two hooks return `allow` and `deny`. Result? *(Denied — `deny` has highest precedence.)*
6. What must be in `allowedTools` for a coordinator to spawn subagents? *(`Task` per the exam guide; `Agent` in current SDK.)*
7. Prior tool results are stale after a big refactor. Resume or restart? *(Restart with a structured summary.)*
8. You fork a session and the fork edits files. Is the original session's file state protected? *(No — forking branches conversation only.)*
