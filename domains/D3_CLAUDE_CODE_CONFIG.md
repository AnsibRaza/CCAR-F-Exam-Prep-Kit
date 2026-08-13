# Domain 3 — Claude Code Configuration & Workflows (20%)

> **Sources**
> - Official CCAR-F Exam Guide v1.0, July 2026 *(retrieved 2026-08-10)*. [PDF](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542750%2FClaude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf)
> - How Claude remembers your project (CLAUDE.md, rules, memory) — https://code.claude.com/docs/en/memory *(re-verified 2026-08-13)*
> - Extend Claude with skills — https://code.claude.com/docs/en/skills *(re-verified 2026-08-13; `/docs/en/slash-commands` still redirects here)*
> - Choose a permission mode — https://code.claude.com/docs/en/permission-modes *(re-verified 2026-08-13)*
> - CLI reference — https://code.claude.com/docs/en/cli-reference *(re-verified 2026-08-13)*
> - Claude Code subagents — https://code.claude.com/docs/en/sub-agents *(re-verified 2026-08-13)*
>
> **Coverage**: complete. All previous `[Needs verification]` markers resolved. **Two exam-guide-vs-docs conflicts found — see the boxed warnings in 3.2.** Both conflicts were re-checked on 2026-08-13 and **still stand**.

Roughly 12 of 60 items.

---

## 3.1 CLAUDE.md hierarchy and organisation

`[Verified: exam guide + memory doc]`

### The hierarchy

The exam guide names three levels (user, project, directory). The live docs give the full picture, in **load order from broadest to most specific**:

| Scope | Location | Shared with |
|---|---|---|
| Managed policy | `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) · `/etc/claude-code/CLAUDE.md` (Linux/WSL) · `C:\Program Files\ClaudeCode\CLAUDE.md` (Windows) | All users in org |
| **User** | `~/.claude/CLAUDE.md` | **Just you, all projects** |
| **Project** | `./CLAUDE.md` **or** `./.claude/CLAUDE.md` | **Team, via source control** |
| Local | `./CLAUDE.local.md` (gitignore it) | Just you, this project |

### The fact the exam tests

> **User-level settings apply only to that user — instructions in `~/.claude/CLAUDE.md` are NOT shared with teammates via version control.**

The guide names the diagnostic scenario explicitly: *"a new team member not receiving instructions because they're in user-level rather than project-level configuration."* **If a question describes inconsistent behaviour across a team, check the scope first.**

`[Verified: memory doc, 2026-08-13]` For diagnosing this in practice, the docs name three tools, in escalating detail: `/context` (which memory files actually loaded), `/memory` (list and open them), and the **`InstructionsLoaded` hook**, which logs exactly which instruction files loaded, when, and why — useful for path-scoped rules and lazily-loaded subdirectory files. The hook isn't in the exam guide; `/memory` remains the answer there (see below).

### How loading actually works

`[Verified: memory doc]`

- Claude Code **walks up the directory tree** from cwd, collecting `CLAUDE.md` and `CLAUDE.local.md` at each level
- All discovered files are **concatenated, not overridden**
- Ordered root → cwd, so **instructions closer to where you launched are read last**
- Within a directory, `CLAUDE.local.md` is appended **after** `CLAUDE.md`
- Files in **subdirectories below** cwd load **on demand**, when Claude reads a file in that subdirectory

### `@import`

`@path/to/import` keeps CLAUDE.md modular. Verified details:

- Relative paths resolve **relative to the file containing the import**, not cwd
- Max recursion depth **4 hops**
- Parsing **skips code spans and fenced blocks** — backtick a path to mention it without importing (`` `@README` `` stays literal)
- **Imported files still load at launch** — imports help *organisation*, not token count
- An import resolving **outside** the working directory triggers a one-time approval dialog (project-scope only; user-scope imports load without it)

Exam-relevant use: selectively include relevant standards files in each package's CLAUDE.md based on maintainer domain knowledge.

### `/memory` and `/context`

`[Verified: exam guide + memory doc]`

| Command | Does |
|---|---|
| **`/memory`** | Lists CLAUDE.md / CLAUDE.local.md locations across user and project scope; opens files for editing; toggles auto memory |
| `/context` | Shows which files **actually loaded** in the current session, under **Memory files** |

The exam guide says use `/memory` to verify which memory files are loaded and diagnose inconsistent behaviour. The docs are more precise: `/memory` lists and edits, `/context` verifies what loaded. **Answer `/memory` on the exam** — it's the guide's wording and the exam predates this distinction being emphasised.

### Size guidance

Target **under 200 lines** per CLAUDE.md. Longer files consume more context and **reduce adherence**. Growing large → use path-scoped rules, not imports (imports don't reduce context).

### Compaction behaviour

`[Verified: memory doc]`

| Survives `/compact`? | What |
|---|---|
| ✅ Yes | **Project-root CLAUDE.md** — re-read from disk and re-injected |
| ❌ No | Nested subdirectory CLAUDE.md — reloads next time Claude reads a matching file |
| ❌ No | `paths:`-scoped rules — reload on next match |
| ❌ No | Instructions given **only in conversation** |

*Exam link*: this is why "add it to CLAUDE.md" beats "tell Claude in chat" for anything that must persist.

### CLAUDE.md is context, not enforcement

> *"Claude treats them as context, not enforced configuration. To block an action regardless of what Claude decides, use a PreToolUse hook instead."*

Direct tie to Domain 1 TS 1.4/1.5.

---

## 3.2 Slash commands and skills

### ⚠️ Conflict 1: commands have merged into skills

`[Verified: skills doc, 2026-08-13]` The docs state:

> **"Custom commands have been merged into skills."** A file at `.claude/commands/deploy.md` and a skill at `.claude/skills/deploy/SKILL.md` both create `/deploy` and work the same way. *"Your existing `.claude/commands/` files keep working. Skills add optional features: a directory for supporting files, frontmatter to control whether you or Claude invokes them, and the ability for Claude to load them automatically when relevant."*
>
> If a skill and a command share the same name, **the skill takes precedence.**

> **Wording drift (2026-08-13).** This page previously said commands "support the same frontmatter" and that "skills are recommended." Current wording drops both, framing skills as *additive* (supporting-file directories, invocation-control frontmatter, automatic loading) rather than as the recommended replacement. **The exam answer is unaffected** — `.claude/commands/` still works and is still the guide's answer.

**The exam guide treats them as separate mechanisms.** Sample Question 4's answer — put a team-wide `/review` command in **`.claude/commands/`** — is still correct and still works. **Answer `.claude/commands/` on the exam.** Just don't be surprised if a real-world doc points you at skills.

### ⚠️ Conflict 2: what `allowed-tools` actually does

**This one could cost you a mark. Read carefully.**

| Source | Claim |
|---|---|
| **Exam guide** (TS 3.2) | *"Configuring `allowed-tools` in skill frontmatter to **restrict tool access** during skill execution (e.g., limiting to file write operations to prevent destructive actions)"* |
| **Current docs** | `allowed-tools` **pre-approves** tools — grants permission so Claude can use them **without prompting**. *"It does not restrict which tools are available: every tool remains callable."* The field that **removes** tools is **`disallowed-tools`**. |

So the guide describes `allowed-tools` as a *restriction*; the docs describe it as a *pre-approval*.

**Exam strategy**: if an item asks which frontmatter field constrains a skill's tool access, `allowed-tools` is the guide's intended answer. If an item contrasts `allowed-tools` with `disallowed-tools`, use the real semantics. Given the guide's own appendix lists only `context: fork`, `allowed-tools`, and `argument-hint`, `disallowed-tools` is unlikely to be a correct option.

`[Verified: skills doc]` Further detail: an `allowed-tools` grant applies **only to the turn that invokes the skill** and **clears when you send your next message**, even though the skill content stays in context. For project skills it takes effect only after accepting the workspace trust dialog.

### Where skills live — note the precedence

`[Verified: skills doc]`

| Location | Path | Applies to |
|---|---|---|
| Enterprise | managed settings dir | Whole organisation |
| **Personal** | `~/.claude/skills/<name>/SKILL.md` | All your projects |
| **Project** | `.claude/skills/<name>/SKILL.md` | This project only |
| Plugin | `<plugin>/skills/<name>/SKILL.md` | Where plugin enabled |

> **Precedence: enterprise > personal > project.** Note this is the **opposite** of the "more specific wins" intuition — a personal skill **overrides** a project skill of the same name. Contrast with CLAUDE.md, where project-level content is read *after* user-level. Plugin skills are namespaced `plugin-name:skill-name` and can't conflict.

The exam guide's advice — create personal variants in `~/.claude/skills/` **with different names** to avoid affecting teammates — is consistent with this: same name would silently shadow the team's skill *for you*.

`[Verified: skills doc, 2026-08-13]` Two further resolution rules, below the three named levels — background, not guide material:

- A skill at **any** of the three levels also overrides a **bundled** skill of the same name (a project `code-review` skill replaces the built-in `/code-review`), and any of them overrides a skill **synced from your claude.ai account**.
- Skills also load from **nested `.claude/skills/` directories below cwd**. A nested skill sharing a name with a root one doesn't shadow it — both stay available, the nested one under a directory-qualified name (`/apps/web:deploy`). Requires v2.1.203+.

### SKILL.md frontmatter — the three the guide names

| Field | Effect |
|---|---|
| **`context: fork`** | Run in a forked subagent context, isolating output from the main conversation |
| **`allowed-tools`** | (See conflict box above) |
| **`argument-hint`** | Hint shown during autocomplete for expected arguments, e.g. `[issue-number]` or `[filename] [format]` |

### Fuller frontmatter reference

`[Verified: skills doc]` — background; the guide only tests the three above.

| Field | Purpose |
|---|---|
| `name` | Display name; defaults to directory name |
| `description` | What it does and when to use it — Claude matches on this. Combined with `when_to_use`, **truncated at 1,536 characters** |
| `when_to_use` | Extra trigger context; counts toward the 1,536 cap |
| `argument-hint` | Autocomplete hint |
| `arguments` | Named positional args for `$name` substitution |
| `disable-model-invocation` | `true` → only *you* can invoke it |
| `user-invocable` | `false` → only *Claude* can invoke it |
| `allowed-tools` | Pre-approve tools for the invoking turn |
| `disallowed-tools` | Remove tools from the pool while active |
| `model` / `effort` | Override for the turn |
| `context: fork` | Run in a forked subagent |
| `agent` | Which subagent type when forking |
| `background` | With `context: fork`, `false` waits for the result (default `true`) |
| `hooks` | Hooks scoped to this skill's lifecycle |
| `paths` | Glob patterns limiting when the skill auto-activates |
| `shell` | Shell for inline `` !`command` `` blocks — `bash` (default) or `powershell` |
| `metadata` | Free-form YAML map for your own tooling; Claude Code doesn't act on it |
| `license` | Agent Skills spec field; accepted but not acted on |
| `compatibility` | Agent Skills spec field, ≤500 chars; accepted but not acted on |

`[Verified: skills doc, 2026-08-13]` Boolean fields accept `yes`/`no`/`on`/`off`/`1`/`0` as well as `true`/`false` (v2.1.218+).

> **Outside Claude Code, the accepted field list is much smaller.** claude.ai skill uploads, the Skills API, and `package_skill.py` accept only `name`, `description`, `license`, `compatibility`, `metadata`, and `allowed-tools` — **`argument-hint` and `context` are rejected with a hard error**, not ignored. Irrelevant to the exam (skill distribution isn't in the blueprint), but it explains why the guide's three fields aren't portable.

### Who can invoke a skill

`[Verified: skills doc]`

| Frontmatter | You | Claude | Context loading |
|---|---|---|---|
| (default) | ✅ | ✅ | Description always in context; full content on invoke |
| `disable-model-invocation: true` | ✅ | ❌ | **Description not in context**; full content when you invoke |
| `user-invocable: false` | ❌ | ✅ | Description always in context; full content on invoke |

Use `disable-model-invocation` for side-effecting workflows — `/commit`, `/deploy`, `/send-slack-message`. *"You don't want Claude deciding to deploy because your code looks ready."*

### `context: fork` — verified mechanics

`[Verified: skills doc]`

- **The skill content becomes the prompt that drives the subagent.** It has **no access to your conversation history**
- Runs in the **background by default** — you keep working, the result arrives when it completes. `background: false` waits within the invoking turn
- Claude Code waits regardless in: non-interactive mode (`-p` / Agent SDK), when `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`, when a prior invocation of the same skill is still running, or when a scheduled task fires it
- A backgrounded fork gets the **narrower background-subagent tool set** — set `background: false` if your skill needs a tool outside it
- Background-fork edits fall **outside session checkpoints**, so `/rewind` won't undo them; use git

> ⚠️ **`context: fork` only makes sense for skills with explicit instructions.** A skill containing guidelines like "use these API conventions" with no task gives the subagent no actionable prompt and returns nothing useful.

**Exam use**: isolate skills producing verbose output (codebase analysis) or exploratory context (brainstorming alternatives).

### Skill content lifecycle

`[Verified: skills doc]` Invoked skill content enters the conversation as a **single message and stays for the rest of the session**. Claude Code doesn't re-read the file on later turns. Re-invoking with identical rendered content adds only a short "already loaded" note.

### Skills vs CLAUDE.md — the decision rule

> **Skills** = on-demand invocation for task-specific workflows.
> **CLAUDE.md** = always-loaded universal standards.

The memory doc agrees: if an entry is a multi-step procedure, or only matters for part of the codebase, move it out of CLAUDE.md into a skill or a path-scoped rule.

---

## 3.3 Path-specific rules

`[Verified: exam guide + memory doc]`

`.claude/rules/` files carry YAML frontmatter with a `paths` field of glob patterns.

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API Development Rules
- All API endpoints must include input validation
- Use the standard error response format
```

- Path-scoped rules load **only when Claude works with matching files** → less irrelevant context, lower token usage
- Rules **without** `paths` load unconditionally, at the same priority as `.claude/CLAUDE.md`
- All `.md` files discovered **recursively**, so you can organise into subdirectories
- **User-level rules (`~/.claude/rules/`) load before project rules**, giving project rules higher priority
- Brace expansion works: `src/**/*.{ts,tsx}`
- Rules trigger when Claude **reads a matching file**, not on every tool use

| Pattern | Matches |
|---|---|
| `**/*.ts` | All TypeScript files anywhere |
| `src/**/*` | Everything under `src/` |
| `*.md` | Markdown in project root only |
| `src/components/*.tsx` | Components in one directory |

### The discriminator

> Glob-pattern rules beat directory-level CLAUDE.md **when conventions span multiple directories** — e.g. test files spread throughout a codebase.

Sample Question 6: test files sit next to the code they test (`Button.test.tsx` beside `Button.tsx`) and all tests must follow the same conventions regardless of location. Answer: `.claude/rules/` with a `**/*.test.tsx` glob.

Why the others fail:
- Root CLAUDE.md with headers → relies on **inference** rather than explicit matching
- Skills → require invocation or Claude choosing to load them, contradicting "automatic"
- Per-subdirectory CLAUDE.md → **directory-bound**; can't handle files spread across many directories

> Note: skills also accept a `paths` field now. That doesn't change the exam answer — rules remain the mechanism the guide names for automatic, path-conditional conventions.

---

## 3.4 Plan mode vs direct execution

`[Verified: exam guide + permission-modes doc]`

### Plan mode, precisely

> *"Plan mode tells Claude to research and propose changes without making them. Claude reads files, runs shell commands to explore, and writes a plan, but does not edit your source. Edits stay blocked until you approve the plan."*

**Entering it**: `Shift+Tab` to cycle · prefix a single prompt with `/plan` · `claude --permission-mode plan` · set `"permissions": {"defaultMode": "plan"}` in `.claude/settings.json`

**Approving** — Claude presents the plan and offers:
- **Yes, and use auto mode** (reads "Yes, auto-accept edits" when auto mode is unavailable; "Yes, and bypass permissions" in sessions started with bypass permissions)
- **Yes, manually approve edits**
- **No, keep planning**

Approving **exits plan mode** and switches the session to the corresponding permission mode. `Ctrl+G` opens the plan in your editor first. Accepting a plan also **auto-names the session** from the plan content.

### All permission modes

`[Verified: permission-modes doc]` — context for where plan mode sits.

| Mode | Runs without asking | Best for |
|---|---|---|
| `default` (UI label: **Manual**) | Reads only | Getting started, sensitive work |
| `acceptEdits` | Reads, file edits, common filesystem commands (`mkdir`, `touch`, `mv`, `cp`) | Iterating on code you're reviewing |
| **`plan`** | Reads, plus classifier-approved commands when auto mode is available | **Exploring a codebase before changing it** |
| `auto` | Everything, with background classifier safety checks | Long tasks, reducing prompt fatigue |
| `dontAsk` | Only pre-approved tools | Locked-down CI and scripts |
| `bypassPermissions` | Everything | Isolated containers and VMs only |

`[Verified: permission-modes doc, 2026-08-13 — but post-dates the guide]` Two rollout changes later than the July 2026 exam guide. Both confirmed present in the live docs on 2026-08-13:

- **`auto` becomes the default permission mode for new sessions on Pro, Max, and Team plans starting August 14, 2026** — i.e. **tomorrow** as of this check. A default you set yourself stays in place unless you accept the one-time switch prompt, and an org-managed default is unchanged. Expect your own sessions to start in `auto` from now on; the *exam* still answers per the guide.
- As of v2.1.200, `default` mode is UI-labeled **"Manual"** in the CLI status bar, `claude --help`, the VS Code/JetBrains extensions, and the desktop app. Its **config value is still `default`** — that's what hooks and SDK integrations use — and `manual` is accepted as an alias wherever you type the value. If a question's options name a mode called "Manual," it refers to this mode.

### When to use which

| Plan mode | Direct execution |
|---|---|
| Large-scale changes | Simple, well-scoped changes |
| Multiple valid approaches | One obvious approach |
| Architectural decisions | No architectural implications |
| Multi-file modifications | Single-file edits |

**Guide's worked examples** — plan mode: microservice restructuring; library migrations affecting 45+ files; choosing between integration approaches with different infrastructure requirements. Direct execution: single-file bug fix with a clear stack trace; adding a date validation conditional.

Sample Question 5: monolith → microservices, dozens of files, service boundary decisions → plan mode. Note the reasoning against "start direct, switch if complexity appears": *"the complexity is already stated in the requirements, not something that might emerge later."*

### The Explore subagent

`[Verified: exam guide + subagents doc]`

> The **Explore subagent** isolates verbose discovery output and returns summaries to preserve main conversation context.

- **Read-only** — Write and Edit are denied
- **Skips CLAUDE.md and the parent session's git status** to keep research fast and cheap
- Inherits the main conversation's model, **capped at Opus** on the Claude API
- Claude specifies a thoroughness level: **quick**, **medium**, or **very thorough**
- **One-shot** — returns no `agentId`, so it can't be resumed
- A user or project subagent named `Explore` overrides the built-in

There's also a built-in **Plan** subagent used *during* plan mode to gather context — also read-only, also skips CLAUDE.md.

Use Explore for verbose discovery phases to prevent context exhaustion during multi-phase tasks.

### Combining

Plan mode for investigation, then direct execution for implementation — e.g. plan a library migration, then execute the planned approach.

---

## 3.5 Iterative refinement

`[Verified: exam guide]`

| Technique | When |
|---|---|
| **Concrete input/output examples (2–3)** | Prose descriptions being interpreted inconsistently. The guide calls this *the most effective way* to communicate expected transformations |
| **Test-driven iteration** | Write test suites first covering expected behaviour, edge cases, and performance; iterate by sharing test failures |
| **Interview pattern** | Unfamiliar domain — have Claude ask questions to surface considerations you hadn't anticipated (cache invalidation strategies, failure modes) *before* implementing |

### Batching fixes

> **Interacting** problems → all issues in a **single detailed message**.
> **Independent** problems → fix **sequentially**.

---

## 3.6 CI/CD integration

`[Verified: exam guide + CLI reference]`

### The flags — now verified verbatim

| Flag | Official description |
|---|---|
| **`--print`, `-p`** | *"Print response without interactive mode"* |
| **`--output-format`** | *"Specify output format for print mode (options: `text`, `json`, `stream-json`)"* |
| **`--json-schema`** | *"Get validated JSON output matching a JSON Schema after the agent completes its workflow (**print mode only**)."* Claude Code **exits with an error on an invalid schema** and accepts the `format` keyword as an annotation without client-side validation |
| `--resume`, `-r` | Resume a specific session by ID or name, or show an interactive picker |
| `--continue`, `-c` | Load the most recent conversation in the current directory |
| `--permission-mode` | Start in a given mode: `default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions` — plus `manual` as an alias for `default` (v2.1.200+). Overrides `defaultMode` from settings files |
| `--append-system-prompt` | Append text to the end of the default system prompt |
| `--agents` | Define subagents inline as JSON for the session |

```bash
claude -p "Review this PR for security issues" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"findings":{"type":"array"}}}'
```

Sample Question 10: `claude "Analyze this PR..."` hangs waiting for input → **`-p`**. The distractors `CLAUDE_HEADLESS=true` and `--batch` **do not exist**; redirecting stdin from `/dev/null` is a workaround that doesn't address the command syntax.

> **Fabricated flags and config files are a recurring distractor type.** `--batch`, `CLAUDE_HEADLESS`, `.claude/config.json` with a commands array — all invented. If an option names a mechanism you've never seen in the docs, be suspicious.

### CLAUDE.md as CI context

Provides testing standards, fixture conventions, and review criteria to CI-invoked Claude Code. Documenting these **improves test generation quality and reduces low-value test output**.

### Session context isolation

> The same Claude session that generated code is **less effective at reviewing its own changes** than an independent review instance.

Ties to Domain 4 TS 4.6.

### Avoiding duplicate output

- **Re-running reviews after new commits**: include prior findings in context and instruct Claude to report only **new or still-unaddressed** issues
- **Test generation**: provide existing test files so it avoids duplicating covered scenarios

---

## Cross-cutting judgement patterns

1. **Scope determines sharing** — project = team via git; user = just you. Most "teammate didn't get it" questions are scope questions
2. **Automatic + path-dependent → `.claude/rules/` globs**; on-demand + procedural → skills; universal + always → CLAUDE.md
3. **Complexity stated up front → plan mode**, don't wait for it to "emerge"
4. **Isolate verbose output** — `context: fork` for skills, Explore subagent for discovery
5. **Independent instance for review**, never the generating session
6. **Distrust plausible-sounding flags** that don't exist
7. **CLAUDE.md is context, not enforcement** — hooks enforce

---

## Quick self-test

1. A new teammate isn't getting your coding standards. First thing to check? *(Whether they're in `~/.claude/CLAUDE.md` instead of project-level.)*
2. Test files are scattered across the repo and all need the same conventions, applied automatically. Mechanism? *(`.claude/rules/` with `paths: ["**/*.test.tsx"]`.)*
3. Where does a team-wide `/review` command go? *(`.claude/commands/` in the repo — per the exam guide.)*
4. Which frontmatter field isolates a verbose skill from the main conversation? *(`context: fork`.)*
5. Your CI job hangs waiting for input. Fix? *(`-p` / `--print`.)*
6. You need machine-parseable CI findings with a guaranteed shape. Flags? *(`--output-format json` plus `--json-schema`, print mode only.)*
7. Monolith → microservices across dozens of files. Plan mode or direct? *(Plan mode — complexity is stated up front.)*
8. Which built-in subagent is read-only, skips CLAUDE.md, and can't be resumed? *(Explore.)*
9. Does a project-root CLAUDE.md survive `/compact`? *(Yes — re-read from disk. Nested files and path-scoped rules don't.)*
10. Personal and project skill share a name. Which wins? *(Personal — enterprise > personal > project.)*
