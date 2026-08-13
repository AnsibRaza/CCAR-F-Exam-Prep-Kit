# Source Register

Honest accounting of what has been verified against official sources and what has not. Update this whenever material is added.

**Last updated**: 2026-08-13 (eighth pass — D3-only currency re-check via `/update-sources D3`. All five D3 live-doc sources re-fetched; both D3 conflicts (items 3 and 4) still stand; one wording drift and three additions patched into `../domains/D3_CLAUDE_CODE_CONFIG.md`; item 13's auto-mode rollout confirmed for **2026-08-14**. D1/D2/D4/D5 not re-checked this pass.)

---

## ✅ Fetched and read in full

| Source | URL | Used for |
|---|---|---|
| **CCAR-F Exam Guide v1.0 (PDF)** | [link](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542750%2FClaude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf) | `00_OFFICIAL_EXAM_BLUEPRINT.md` — entire file. Read end to end. |
| Certification page | [skilljar](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) | Exam scope statement, price, linked policy PDFs |
| Pearson VUE Anthropic program | [pearsonvue.com](https://www.pearsonvue.com/us/en/anthropic.html) | Cert codes (CCAO-F / CCAR-F / CCAR-P / CCDV-F), retake policy, partner-network gating |
| Claude Code — memory / CLAUDE.md | [code.claude.com](https://code.claude.com/docs/en/memory) | D3: CLAUDE.md hierarchy, `.claude/rules/` + `paths:` frontmatter, `@import`, `/memory`, compaction behaviour |
| Claude Code — subagents (partial, ~460 of 1255 lines) | [code.claude.com](https://code.claude.com/docs/en/sub-agents) | D1/D3: subagent scoping, frontmatter fields, tool filters, Agent-vs-Task naming, built-in Explore/Plan agents |
| **Agent SDK — overview** | [code.claude.com](https://code.claude.com/docs/en/agent-sdk/overview) | D1: SDK vs CLI vs Client SDK vs Managed Agents; capability map |
| **Agent SDK — agent loop** | [code.claude.com](https://code.claude.com/docs/en/agent-sdk/agent-loop) | D1 TS 1.1: message types, turns, `ResultMessage` subtypes, `maxTurns`/`maxBudgetUsd`, effort levels, permission modes, compaction |
| **Agent SDK — subagents** | [code.claude.com](https://code.claude.com/docs/en/agent-sdk/subagents) | D1 TS 1.2/1.3: full `AgentDefinition` field table, what subagents inherit, spawn depth, background default, subagent resume via `agentId` |
| **Agent SDK — sessions** | [code.claude.com](https://code.claude.com/docs/en/agent-sdk/sessions) | D1 TS 1.7: continue vs resume vs fork, session ID capture, storage paths, cross-host guidance |
| **Agent SDK — hooks** | [code.claude.com](https://code.claude.com/docs/en/agent-sdk/hooks) | D1 TS 1.5: full event table, `permissionDecision` values, `updatedInput`, `updatedToolOutput`, `additionalContext`, deny>defer>ask>allow precedence, async limitations |
| **Claude Code — skills** | [code.claude.com](https://code.claude.com/docs/en/skills) | D3 TS 3.2: full SKILL.md frontmatter table, skill locations + precedence, `context: fork` mechanics, `allowed-tools` semantics, invocation-control matrix, content lifecycle. **`/docs/en/slash-commands` redirects here** |
| **Claude Code — permission modes** | [code.claude.com](https://code.claude.com/docs/en/permission-modes) | D3 TS 3.4: all six modes, plan-mode entry/approval flow, `defaultMode` setting |
| **Claude Code — CLI reference** | [code.claude.com](https://code.claude.com/docs/en/cli-reference) | D3 TS 3.6: verbatim `-p`/`--print`, `--output-format`, `--json-schema`, `--resume`, `--continue`, `--permission-mode`, `--agents` |
| **Prompting best practices** | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | D4: example count and quality criteria, `<example>` tags, XML structuring, long-context ordering (+30% figure), self-correction chaining, grounding-against-hallucination prompt |
| **Claude Code — MCP** | [code.claude.com](https://code.claude.com/docs/en/mcp) | D2 TS 2.4: three-scope model + precedence, env var expansion, project-server approval gap in `-p`/SDK, resources via `@server:proto://path`, tool search defaults, output limits, plugin tool naming |
| **MCP spec — Tools** | [modelcontextprotocol.io](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | D2 TS 2.1/2.2: `isError` semantics, Protocol vs Tool Execution errors, tool naming rules, input/output schema requirements, stateful-tool handles |
| **MCP — server concepts** | [modelcontextprotocol.io](https://modelcontextprotocol.io/docs/learn/server-concepts) | D2: tools/resources/prompts control model (model / application / user), protocol operations, resource templates |
| **Effective context engineering** (Anthropic Engineering) | [anthropic.com](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | D5: context rot + attention budget, smallest-high-signal-set principle, just-in-time context, the three long-horizon techniques and when to use each, subagent 1–2k summary figure |
| **Compaction** | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/compaction) | D5 TS 5.4: `compact_20260112`, trigger minimum 50k, compaction blocks, `pause_after_compaction`, tool-call failure mode, `usage.iterations` billing |
| **Context editing** | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/context-editing) | D5 TS 5.4: tool-result and thinking-block clearing, config defaults, cache interaction, memory-tool pairing, strategy ordering |
| **Strict tool use** | [platform.claude.com](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use) | D4 TS 4.3: `strict: true`, grammar-constrained sampling, guarantees, PHI/schema-caching caveat |
| Models overview | [platform.claude.com](https://platform.claude.com/docs/en/about-claude/models/overview) | Background only — **largely out of scope** |
| Tool use overview | [platform.claude.com](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | D2: client vs server tools, `tool_choice`, tool-use loop |
| Batch processing | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/batch-processing) | D4 TS 4.5: 50% savings, 24h window, `custom_id`, limits |
| Structured outputs | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) | D4 TS 4.3: JSON schemas, strict mode, schema limits |
| Context windows | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/context-windows) | D5: context rot, compaction, context awareness |
| Prompt caching | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | **Out of scope** — retained only as background |
| Streaming | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/streaming) | **Out of scope** |
| Vision | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/vision) | **Out of scope** |
| Token counting | [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/token-counting) | **Out of scope** |

---

## ⚠️ Fetched but only partially read

| Source | Status |
|---|---|
| Claude Code — subagents | Read lines 1–460 of ~1255 directly. **The remaining material is covered by the Agent SDK subagents page, which was read in full** — resume via `agentId`, spawn depth, background default, what subagents inherit. Residual unread: persistent subagent memory, agent teams, worktree isolation. None are named in the blueprint. |
| Platform — thinking | Fetched, **not read**. Largely out of scope. |

---

## ✅ Domain coverage — all five closed

Ordered by exam weight. Every domain guide is now fully sourced with no `[Needs verification]` markers.

### Domain 1 — Agentic Architecture (27%) — ✅ **CLOSED**
All primary sources fetched and read; `../domains/D1_AGENTIC_ARCHITECTURE.md` has no remaining `[Needs verification]` markers.

Optional depth, not required by the blueprint:
- Claude Code shell-command hooks reference — https://code.claude.com/docs/en/hooks *(the SDK hooks page covers the callback API; this covers the settings-file form)*
- Dynamic workflows / `Workflow` tool — https://code.claude.com/docs/en/workflows *(not named in the exam guide)*
- Python / TypeScript SDK type references — https://code.claude.com/docs/en/agent-sdk/python, `/typescript`

### Domain 2 — Tool Design & MCP (18%) — ✅ **CLOSED**
All primary sources fetched and read; `../domains/D2_TOOL_DESIGN_AND_MCP.md` has no remaining `[Needs verification]` markers.

Optional depth, not required by the blueprint:
- MCP connector (API-side) — https://platform.claude.com/docs/en/agents-and-tools/mcp-connector
- Remote MCP servers — https://platform.claude.com/docs/en/agents-and-tools/remote-mcp-servers
- Define tools — https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
- Tools reference — https://code.claude.com/docs/en/tools-reference
- MCP spec: Resources and Prompts pages

### Domain 3 — Claude Code Config (20%) — ✅ **CLOSED**
All primary sources fetched and read; `../domains/D3_CLAUDE_CODE_CONFIG.md` has no remaining `[Needs verification]` markers.

Optional depth, not required by the blueprint:
- Headless mode — https://code.claude.com/docs/en/headless
- Settings reference — https://code.claude.com/docs/en/settings
- Commands reference (built-in commands) — https://code.claude.com/docs/en/commands

### Domain 4 — Prompting & Structured Output (20%) — ✅ **CLOSED**
All primary sources fetched and read; `../domains/D4_PROMPTING_AND_STRUCTURED_OUTPUT.md` has no remaining `[Needs verification]` markers.

Optional depth, not required by the blueprint:
- Handle tool calls — https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
- Define tools — https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools *(also listed under D2)*
- Agent SDK structured outputs — https://code.claude.com/docs/en/agent-sdk/structured-outputs

### Domain 5 — Context & Reliability (15%) — ✅ **CLOSED**
All primary sources fetched and read; `../domains/D5_CONTEXT_AND_RELIABILITY.md` has no remaining `[Needs verification]` markers.

Optional depth, not required by the blueprint:
- Effective harnesses for long-running agents — https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Claude Code context window page — https://code.claude.com/docs/en/context-window
- Memory tool — https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool

---

## 🗑️ Superseded files

These were written in the project's first iteration against an **incorrect** understanding of the blueprint. They contain a mix of sourced fact, unsourced recall, and material that is now known to be **out of scope**. Do not study them as-is.

| File | Verdict |
|---|---|
| `../archive/00_EXAM_STUDY_GUIDE_INDEX.md` | Superseded by `00_OFFICIAL_EXAM_BLUEPRINT.md`. Domain list was wrong. |
| `../archive/01_CLAUDE_MODELS_AND_CAPABILITIES.md` | Mostly out of scope (model comparison / benchmarking / pricing). Facts are accurate per the models doc, but not tested. |
| `../archive/02_PROMPT_ENGINEERING_FUNDAMENTALS.md` | Largely **unsourced recall**. Generic prompting advice, not the exam's judgement-under-tradeoffs framing. Rewrite as `D4_`. |
| `../archive/03_TOOL_USE_AND_AGENTS.md` | Partly sourced from the tool-use overview; missing all MCP and Agent SDK content, which is where the exam actually lives. Rewrite as `D1_`/`D2_`. |
| `../archive/04_CONTEXT_MANAGEMENT_AND_CACHING.md` | Context section is usable; **the entire caching half is out of scope**. |
| `../archive/05_API_FUNDAMENTALS.md` | Streaming, vision, rate limits, pricing all out of scope. Only `tool_use`/`tool_choice`/`stop_reason`/batch survive. |

**Recommendation**: keep them for now, clearly marked, and delete once the `../domains/D1`–`D5` guides are complete.

---

## Known discrepancies to watch

1. **Task tool vs Agent tool.** The exam guide (July 2026) says subagents are spawned via the **Task tool** and that `allowedTools` must include `"Task"`. The tool was **renamed to `Agent` in Claude Code v2.1.63**. Current SDK releases emit `"Agent"` in `tool_use` blocks but **still use `"Task"` in the `system:init` tools list and in `result.permission_denials[].tool_name`** — the docs recommend checking both. *For the exam, answer `Task`.* Verified at https://code.claude.com/docs/en/agent-sdk/subagents and https://code.claude.com/docs/en/sub-agents.

2. **Subagent execution default flipped.** Since v2.1.198 subagents run in the **background** by default and inherit the main session's extended thinking config. The exam guide doesn't mention either. Unlikely to be tested, but don't be thrown by it.

3. **🔴 `allowed-tools` — restrict or pre-approve?** The most consequential conflict found so far.
   - **Exam guide, TS 3.2**: *"Configuring `allowed-tools` in skill frontmatter to **restrict tool access** during skill execution (e.g., limiting to file write operations to prevent destructive actions)."*
   - **Current docs**: `allowed-tools` **pre-approves** tools so Claude can use them without prompting. *"It does not restrict which tools are available: every tool remains callable."* The field that removes tools is **`disallowed-tools`**.
   - **Exam strategy**: `allowed-tools` is the guide's intended answer for "which field constrains a skill's tools." The guide's appendix lists only `context: fork`, `allowed-tools`, and `argument-hint`, so `disallowed-tools` is unlikely to appear as a correct option. Detail in `../domains/D3_CLAUDE_CODE_CONFIG.md` §3.2.
   - **Re-checked 2026-08-13 — unchanged.** The docs still say verbatim: *"It does not restrict which tools are available: every tool remains callable."*
   - Verified at https://code.claude.com/docs/en/skills

4. **Custom commands have merged into skills.** `.claude/commands/deploy.md` and `.claude/skills/deploy/SKILL.md` both produce `/deploy`; `.claude/commands/` keeps working; **skills take precedence on a name clash**. The exam guide treats them as separate mechanisms, and Sample Question 4's answer (`.claude/commands/` for a shared `/review`) remains correct. **Re-checked 2026-08-13 — the conflict stands, but the docs' framing drifted**: the page no longer says commands "support the same frontmatter" or that skills are "recommended," instead presenting skills as *additive* (supporting-file directory, invocation-control frontmatter, automatic loading). No effect on the exam answer. Verified at https://code.claude.com/docs/en/skills

5. **Skill precedence is enterprise > personal > project** — a *personal* skill overrides a *project* skill of the same name. This is the opposite of the "more specific wins" intuition and the opposite of how CLAUDE.md layering reads. Verified at https://code.claude.com/docs/en/skills

6. **Few-shot example count: 2–4 vs 3–5.** The exam guide says *"2–4 targeted few-shot examples for ambiguous scenarios"*; the platform docs say *"Include 3–5 examples for best results."* They overlap at 3–4. **Answer per the exam guide (2–4)**; if options straddle both ranges, prefer 3–4. Verified at https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

7. **MCP scopes: two or three?** The exam guide names two — project (`.mcp.json`, shared) vs user (`~/.claude.json`, personal). Current docs define **three**: **local** (default; `~/.claude.json`, current project only), **project** (`.mcp.json`, shared via version control), and **user** (`~/.claude.json`, all projects). The guide collapses local and user, which share a file. **Answer per the guide** — `.mcp.json` = team, `~/.claude.json` = personal. Precedence: local > project > user > plugin > claude.ai connectors, and **entries are not merged across scopes**. Verified at https://code.claude.com/docs/en/mcp

8. **Project MCP servers load unprompted in headless mode.** Interactive sessions prompt for approval before using project-scoped `.mcp.json` servers; **`claude -p`, Agent SDK, and cloud sessions cannot show that prompt and load them without asking.** Block with `disabledMcpjsonServers` or `--setting-sources`. Not in the exam guide, but a real CI security consideration. Verified at https://code.claude.com/docs/en/mcp

9. **`/memory` vs `/context`.** The guide says use `/memory` to verify which memory files are loaded. Current docs split this: `/memory` lists and edits memory files; `/context` shows what actually loaded this session. **Answer `/memory`** on the exam.

10. **Exam guide vs live docs generally.** The guide is v1.0 effective July 2026; Claude Code ships continuously. Where they conflict, the exam is written against the guide. Note both.

11. **Partner Network gating.** Pearson VUE states certification "is open to organizations in the Claude Partner Network." Confirm your eligibility path before paying.

12. **Edit-tool fallback: Read+Write vs. add-context/replace_all.** The exam guide (blueprint line 190) says: *"When Edit fails on non-unique matches → Read + Write fallback."* Current Claude Code tool documentation instead instructs Claude to supply more surrounding context to make `old_string` unique, or set `replace_all: true` — Read+Write isn't the documented current mechanism. **Answer per the guide (Read + Write) on the exam.** Detail in `../domains/D2_TOOL_DESIGN_AND_MCP.md` §2.5.

13. **Auto mode default rollout (post-dates the guide).** `auto` becomes the default permission mode for new sessions on Pro/Max/Team plans starting **August 14, 2026** — after the July 2026 exam guide was written. Also, as of v2.1.200, `default` mode is UI-labeled **"Manual"**, though its **config value remains `default`** (what hooks and SDK integrations use), with `manual` accepted as an alias. Neither is in the guide; low risk of appearing on the exam, but don't be thrown by a "Manual" mode reference. **Re-checked 2026-08-13 — both confirmed live; the auto-mode switch takes effect tomorrow, so your own sessions will start in `auto` from 2026-08-14.** Verified at https://code.claude.com/docs/en/permission-modes.
