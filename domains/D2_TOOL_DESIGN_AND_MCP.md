# Domain 2 — Tool Design & MCP Integration (18%)

> **Sources** *(all retrieved 2026-08-10)*
> - Official CCAR-F Exam Guide v1.0, July 2026. [PDF](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542750%2FClaude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf)
> - Connect Claude Code to tools via MCP — https://code.claude.com/docs/en/mcp
> - MCP specification — Tools — https://modelcontextprotocol.io/specification/2026-07-28/server/tools
> - Understanding MCP servers — https://modelcontextprotocol.io/docs/learn/server-concepts
> - Tool use overview — https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
> - Strict tool use — https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use
> - Claude Code subagents — https://code.claude.com/docs/en/sub-agents
>
> **Coverage**: complete. All previous `[Needs verification]` markers resolved. **One exam-guide-vs-docs conflict on MCP scopes — see 2.4.**

Roughly 11 of 60 items.

---

## The MCP mental model

`[Verified: MCP server concepts]` Before the task statements — this table settles most "tool or resource?" questions:

| Primitive | What it is | **Who controls it** | Examples |
|---|---|---|---|
| **Tools** | Functions the model **actively calls**. Can write to databases, call APIs, modify files, trigger logic | **Model** | Search flights, send messages, create events |
| **Resources** | **Passive, read-only** data sources providing context | **Application** | File contents, database schemas, API docs |
| **Prompts** | Pre-built instruction templates | **User** | "Plan a vacation", "Summarize my meetings" |

The exam guide compresses this to **"resources for content catalogs, tools for actions."** The control axis — model / application / user — is the deeper version.

**Protocol operations**: `tools/list`, `tools/call` · `resources/list`, `resources/templates/list`, `resources/read` · `prompts/list`, `prompts/get`.

---

## 2.1 Tool interface design

`[Verified: exam guide]`

### The foundational claim

> **Tool descriptions are the primary mechanism LLMs use for tool selection.**

Minimal descriptions → unreliable selection among similar tools. This is the root cause the exam returns to repeatedly.

### What a good description contains

- Input formats it handles
- Example queries
- Edge cases
- **Boundaries** — when to use it *versus* similar alternatives

### Failure mode: overlapping descriptions

`analyze_content` vs `analyze_document` with near-identical descriptions causes misrouting. Fixes:

- **Rename + re-describe** to eliminate overlap — e.g. `analyze_content` → `extract_web_results` with a web-specific description
- **Split generic tools** into purpose-specific ones with defined I/O contracts — `analyze_document` → `extract_data_points`, `summarize_content`, `verify_claim_against_source`

### System prompt interference

> The impact of system prompt wording on tool selection: **keyword-sensitive instructions can create unintended tool associations.**

Review system prompts for keywords that might override well-written tool descriptions.

### Tool naming rules

`[Verified: MCP spec]`

- 1–128 characters, **case-sensitive**
- Allowed: `A-Z a-z 0-9 _ - .` — **no spaces, commas, or other special characters**
- **Unique within a server**
- Valid examples: `getUser`, `DATA_EXPORT_v2`, `admin.tools.list`

> **Uniqueness is scoped to a single server.** Clients aggregating multiple servers may hit collisions (two servers each exposing `search`) and **SHOULD prefix with a server identifier**. That's exactly why Claude Code exposes MCP tools as `mcp__<server>__<tool>`.

`[Verified: Claude Code MCP]` Plugin-bundled servers use the longer form `mcp__plugin_<plugin-name>_<server-name>__<tool-name>`. A hook matcher or permission rule written against the bare server key (`mcp__database-tools__.*`) **never fires** for a plugin-bundled server.

### Schema shape

`[Verified: MCP spec]`

- `inputSchema` **MUST** be a valid JSON Schema object (not `null`), defaulting to draft 2020-12
- For no-parameter tools, prefer `{"type": "object", "additionalProperties": false}`
- `outputSchema` is optional. If present, servers **MUST** conform and clients **SHOULD** validate
- `annotations` — clients **MUST treat as untrusted** unless from trusted servers

### Deterministic tool ordering

`[Verified: MCP spec]` Servers **SHOULD** return tools in a deterministic order — it lets clients cache the tool list and **improves LLM prompt-cache hit rates**, since tools sit at the front of the cached prefix.

### Exam pattern

Sample Question 2: two tools with minimal descriptions (`"Retrieves customer information"` / `"Retrieves order details"`) and similar identifier formats cause misrouting. Correct answer: **expand the descriptions** — *"a low-effort, high-leverage fix"* addressing the root cause.

Rejected alternatives, with the guide's reasoning:
- Few-shot examples → *"add token overhead without fixing the underlying issue"*
- Routing layer → *"over-engineered and bypasses the LLM's natural language understanding"*
- Consolidating tools → *"a valid architectural choice but requires more effort than a 'first step' warrants"*

**The lesson is proportionality.** When a question says "first step," pick the cheapest fix that addresses the actual root cause.

---

## 2.2 Structured error responses for MCP tools

`[Verified: exam guide + MCP spec]`

### Two error mechanisms — the spec is explicit

| | **Protocol Errors** | **Tool Execution Errors** |
|---|---|---|
| Shape | Standard JSON-RPC `error` object | Tool result with **`isError: true`** |
| Causes | Unknown tool, malformed request, server errors | API failures, input validation, business logic |
| Model can self-correct? | *"less likely to be able to fix"* | *"actionable feedback that language models can use to self-correct and retry with adjusted parameters"* |
| Client behaviour | **MAY** provide to the model | **SHOULD** provide to the model |

```json
{
  "jsonrpc": "2.0", "id": 4,
  "result": {
    "resultType": "complete",
    "content": [{ "type": "text",
      "text": "Invalid departure date: must be in the future. Current date is 08/08/2025." }],
    "isError": true
  }
}
```

Note the spec's own example: it names the field, states the constraint, **and supplies the current date** — everything the model needs to retry correctly. That is the standard the exam's "structured error metadata" is pointing at.

### Error taxonomy — memorise this

`[Verified: exam guide]`

| Category | Examples | Retryable? |
|---|---|---|
| **Transient** | Timeouts, service unavailability | Usually yes |
| **Validation** | Invalid input | No — input must change |
| **Business** | Policy violations | No |
| **Permission** | Insufficient access | No |

All four are **Tool Execution Errors** in spec terms — they belong in `isError: true` results, not JSON-RPC errors.

### Why uniform errors fail

> Uniform error responses (generic "Operation failed") **prevent the agent from making appropriate recovery decisions.**

Structured metadata prevents wasted retry attempts:

```json
{
  "isError": true,
  "errorCategory": "transient",
  "isRetryable": true,
  "message": "Order service timed out after 5s"
}
```

For business rule violations, include `retriable: false` **plus a customer-friendly explanation** so the agent can communicate rather than silently retry.

### Local recovery before escalation

Subagents implement local recovery for transient failures, propagating to the coordinator **only errors they can't resolve** — with **partial results and what was attempted**.

### The distinction that gets tested

> **Access failures** (needing retry decisions) vs **valid empty results** (successful queries with no matches).

A search that legitimately found nothing is not a failure; a timeout is not an empty result set. Same distinction appears in D5 §5.3 — so it's likely tested.

### Stateful tools

`[Verified: MCP spec]` *"MCP has no protocol-level session."* Servers needing state across calls return an **explicit handle** from a creation tool and accept it as an argument later. Handles should be opaque, authorisation-checked on every call, and have a stated lifetime in the tool description. **An expired handle should return a tool execution error saying so**, so the model can recover by creating a new one.

---

## 2.3 Tool distribution and `tool_choice`

`[Verified: exam guide + tool use overview]`

### Tool count degrades selection

> Giving an agent access to too many tools — **e.g. 18 instead of 4–5** — degrades tool selection reliability by increasing decision complexity.

Agents with tools outside their specialisation tend to misuse them (a synthesis agent attempting web searches).

**Scoped tool access**: give each agent only the tools its role needs, with limited cross-role tools for high-frequency needs.

### Sample Question 9 — the scoping pattern

A synthesis agent needs verification; 85% are simple fact-checks, 15% need deep investigation. Round-tripping everything through the coordinator adds 40% latency.

Correct: a **scoped `verify_fact` tool** for the common case, complex verifications still via the coordinator. **Least privilege** — enough for the 85%, without over-provisioning.

Rejected: batching verifications (blocking dependencies — later synthesis steps may depend on earlier verified facts); full web search access (over-provisions, breaks separation of concerns); speculative caching (can't predict needs).

### `tool_choice`

| Value | Behaviour |
|---|---|
| `{"type": "auto"}` | Default. Claude decides whether to call a tool |
| `{"type": "any"}` | Must call **some** tool — guarantees a tool call rather than conversational text |
| `{"type": "tool", "name": "x"}` | Must call **that specific** tool |
| `{"type": "none"}` | No tool calls |

Plus `disable_parallel_tool_use: true` to restrict to one call per turn.

**Exam uses**: force a specific tool to run **first** (e.g. `extract_metadata` before enrichment), then continue in follow-up turns; `"any"` to **guarantee structured output** when several extraction schemas exist and the document type is unknown (see D4 §4.3).

### Constraining tools

Replace generic tools with constrained alternatives — e.g. `fetch_url` → `load_document` that validates document URLs.

---

## 2.4 MCP server integration

### ⚠️ Conflict: how many scopes are there?

| Source | Claim |
|---|---|
| **Exam guide, TS 2.4** | Two scopes: *"project-level (`.mcp.json`) for shared team tooling vs user-level (`~/.claude.json`) for personal/experimental servers"* |
| **Current docs** | **Three** scopes: **local**, **project**, **user** — and **local is the default** |

`[Verified: Claude Code MCP]`

| Scope | Loads in | Shared with team | Stored in |
|---|---|---|---|
| **Local** *(default)* | Current project only | No | `~/.claude.json` |
| **Project** | Current project only | **Yes, via version control** | **`.mcp.json`** in project root |
| **User** | **All your projects** | No | `~/.claude.json` |

The guide's framing isn't wrong so much as compressed: both personal scopes live in `~/.claude.json`, and the guide collapses them. **On the exam, answer per the guide** — `.mcp.json` = shared/team, `~/.claude.json` = personal. Just know that "personal" splits into *this project only* (local, the default) and *all projects* (user).

**Precedence when the same server is defined more than once** — the whole entry from the highest-precedence source wins; **fields are not merged**:

1. Local → 2. Project → 3. User → 4. Plugin-provided → 5. claude.ai connectors

The three scopes match duplicates **by name**; plugins and connectors match **by endpoint**.

### Environment variable expansion

`[Verified: Claude Code MCP]`

| Syntax | Meaning |
|---|---|
| `${VAR}` | Value of `VAR` |
| `${VAR:-default}` | `VAR` if set, otherwise `default` |

Expandable in: **`command`, `args`, `env`, `url`, `headers`**.

```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": { "Authorization": "Bearer ${API_KEY}" }
    }
  }
}
```

> If a referenced variable isn't set and has no default, **the config still loads** — Claude Code warns in `claude mcp list` and uses the literal `${VAR}` text. It does not fail loudly. Set the variable or add a `:-default`.

### Project-server approval — a CI gotcha

`[Verified: Claude Code MCP]` Claude Code **prompts for approval** in interactive sessions before using project-scoped servers from `.mcp.json`. But **`claude -p`, Agent SDK sessions, and cloud sessions can't show that prompt and load project-scoped servers without asking.**

To block one anyway: `disabledMcpjsonServers` (blocks in every mode), or exclude project settings with `--setting-sources` / the SDK's `settingSources`. Reset interactive choices with `claude mcp reset-project-choices`.

*Crossover with D3 §3.6 — CI runs have a different trust posture than interactive ones.*

### Discovery

> Tools from **all** configured MCP servers are discovered at connection time and available **simultaneously**.

`[Verified: Claude Code MCP]` Claude Code supports `list_changed` notifications, so servers can update tools/prompts/resources without a reconnect. Discovery requests (`tools/list`, `prompts/list`, `resources/list`) retry transient errors up to three times; auth errors, 4xx, and timeouts are not retried. A failed refresh keeps the previously discovered set.

### MCP resources

> **MCP resources** expose **content catalogs** — issue summaries, documentation hierarchies, database schemas — to **reduce exploratory tool calls.**

`[Verified: MCP spec + Claude Code MCP]`

- Each resource has a unique **URI** (`file:///path/to/doc.md`) and declares a **MIME type**
- Two discovery patterns: **Direct Resources** (fixed URIs, e.g. `calendar://events/2024`) and **Resource Templates** (parameterised, e.g. `travel://activities/{city}/{category}`)
- In Claude Code, reference them with **`@server:protocol://resource/path`**, e.g. `@github:issue://123`. Type `@` to browse; they appear alongside files in autocomplete
- Resources are fetched and included as attachments when referenced

### Description quality drives adoption

> Enhance MCP tool descriptions to explain capabilities and outputs in detail, **preventing the agent from preferring built-in tools (like Grep) over more capable MCP tools.**

`[Verified: Claude Code MCP]` Claude Code **truncates tool descriptions and server instructions at 2 KB each** — keep them concise and put critical details near the start.

### Build vs adopt

Choose **existing community MCP servers** for standard integrations (e.g. Jira). Reserve **custom servers** for team-specific workflows.

### Context cost controls

`[Verified: Claude Code MCP]` — background, not named in the blueprint:

- **MCP tool search** is **on by default**: tool definitions are deferred and discovered on demand, so only tools Claude actually uses enter context. `ENABLE_TOOL_SEARCH=auto` instead loads schemas upfront when they fit within 10% of the context window
- **Output limits**: warning above **10,000 tokens**; default maximum **25,000 tokens**, tunable via `MAX_MCP_OUTPUT_TOKENS`

*Connects to D5 §5.1 — trimming verbose tool output before it accumulates.*

### Subagent-scoped MCP

`[Verified: subagents doc]` A subagent's `mcpServers` frontmatter takes either a name reference to an already-configured server or an inline definition. **Defining a server inline there keeps it out of the main conversation**, so its tool descriptions don't consume parent context. Inline servers connect when the subagent starts and disconnect when it finishes.

---

## 2.5 Built-in tools

`[Verified: exam guide]`

| Tool | Purpose |
|---|---|
| **Grep** | **Content** search — file contents for patterns: function names, error messages, import statements |
| **Glob** | **File path** pattern matching — finding files by name or extension (`**/*.test.tsx`) |
| **Read** / **Write** | Full file operations |
| **Edit** | Targeted modification using **unique text matching** |
| **Bash** | Shell commands |

### The Edit fallback

> When Edit fails due to **non-unique text matches**, use **Read + Write** as a fallback.

`[Discrepancy — see ../reference/00_SOURCE_REGISTER.md #12]` This is the exam guide's own stated fallback (blueprint line 190), but current Claude Code tool documentation instead directs Claude to supply more surrounding context to make `old_string` unique, or set `replace_all: true` — not to fall back to Read+Write. **Answer per the guide (Read + Write) on the exam.**

### Incremental exploration

> Start with **Grep** to find entry points, then use **Read** to follow imports and trace flows, **rather than reading all files upfront.**

To trace function usage across wrapper modules: first identify all exported names, then search for each name across the codebase.

**Grep vs Glob is the classic discriminator**: searching *inside* files → Grep. Finding files *by name* → Glob.

`[Verified: agent-loop doc]` Read-only tools (`Read`, `Glob`, `Grep`) can run **concurrently**; state-modifying tools (`Edit`, `Write`, `Bash`) run **sequentially** to avoid conflicts.

---

## Cross-cutting judgement patterns

1. **Descriptions are the selection mechanism** — most tool-selection bugs are description bugs
2. **Proportionality** — cheapest root-cause fix first, especially when the question says "first step"
3. **Least privilege** — scope tools to roles; add narrow cross-role tools for high-frequency cases
4. **Structured errors enable recovery**; generic errors destroy it
5. **Access failure ≠ empty result**
6. **`.mcp.json` = team, `~/.claude.json` = personal**
7. **Resources for catalogs (application-controlled), tools for actions (model-controlled)**
8. **Silent-degradation defaults** — unset env vars warn rather than fail; CI loads project servers without prompting

---

## Quick self-test

1. Two similar tools keep getting confused. Cheapest effective first step? *(Expand both descriptions with inputs, examples, edge cases, and boundaries.)*
2. Which MCP field reports a business-rule violation to the agent? *(`isError: true` in the tool result — a Tool Execution Error, not a JSON-RPC error.)*
3. A search returns zero matches. `isError`? *(No — that's a valid empty result, not an access failure.)*
4. Where does a team-shared MCP server config live? *(`.mcp.json` in the project root, committed.)*
5. `${API_KEY}` isn't set and has no default. What happens? *(Config still loads; warning in `claude mcp list`; the literal `${API_KEY}` is used.)*
6. An agent has 18 tools and picks wrong ones. Principle? *(Scoped tool access — restrict to role, 4–5 tools.)*
7. Model-controlled or application-controlled: resources? *(Application. Tools are model-controlled, prompts user-controlled.)*
8. You need a specific tool called before any others. Mechanism? *(`tool_choice: {"type": "tool", "name": "..."}`, then continue in follow-up turns.)*
9. Finding all `*.test.tsx` files vs finding every caller of `processRefund`? *(Glob; then Grep.)*
10. Why might a hook matcher `mcp__github__.*` fail to fire? *(The server is plugin-bundled — the real name is `mcp__plugin_<plugin>_<server>__<tool>`.)*
