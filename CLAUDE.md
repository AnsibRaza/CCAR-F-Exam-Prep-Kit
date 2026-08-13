# CCAR-F Certification Exam Preparation

## What this project is

Preparation for the **Claude Certified Architect – Foundations** exam, exam code **CCAR-F**, delivered by Pearson VUE for Anthropic. This is a general-purpose study kit — anyone preparing for CCAR-F can clone it and use it as-is.

**Blueprint source of truth**: `reference/00_OFFICIAL_EXAM_BLUEPRINT.md`, transcribed from the official Anthropic Exam Guide v1.0 (July 2026).

> **Naming note**: earlier versions of this project called the exam "CCA-F". The official code is **CCAR-F**. `CCAO-F` is the Associate, `CCDV-F` the Developer, `CCAR-P` the Architect Professional. Don't confuse them.

## The prime directive

**IMPORTANT: Correctness and currency over everything else.** This project fails if it teaches something that is wrong or out of date.

Every factual claim in a response or a file must be:

- Traceable to official Anthropic documentation, with the link inline
- Checked against the current docs, not recalled from training data
- Labelled when it is inference, interpretation, or an example rather than documented fact
- Flagged when uncertain — say "I need to verify this" rather than guessing

**YOU MUST** either source a claim or delete it — never leave it unsourced. An unsourced plausible-sounding sentence is worse than no sentence, because it will be studied and believed.

## Exam facts (from the official guide)

| | |
|---|---|
| Exam code | CCAR-F |
| Items | 60, multiple-choice and multiple-response |
| Structure | 4 scenarios drawn from a bank of 6 |
| Time | 120 minutes |
| Passing score | Scaled **720** on a 100–1,000 scale |
| Fee | $125 USD |
| Validity | 12 months |
| Delivery | Pearson VUE, online proctored or test center |
| Retakes | 14 / 30 / 90 day waits; max 4 per rolling 12 months |

**On the "96%" goal**: the exam reports a *scaled* score, not a percentage, and pass/fail is determined solely by the total scaled score against the 720 cut. Percent-correct per domain appears on the report but does not affect the result. Treat "96%" as shorthand for "comfortably above the cut in every domain" rather than a literal target, and prioritise eliminating weak domains over perfecting strong ones.

## Using this for your own attempt

This project ships with no personal target date or organization details baked in — fill those in for yourself before you start:

- **Set your own target date.** Work backward from it using `reference/00_STUDY_PLAN.md` as a template (it's written as a 10-day plan; compress or stretch the day-by-day breakdown to fit your timeline).
- **Check your registration path.** Certification is delivered through the Claude Partner Network via Pearson VUE — confirm your organization's eligibility and which email you should register with before booking a slot.
- **Keep personal logistics (target date, registration email, confirmation numbers) out of version control.** Use `CLAUDE.local.md` at the project root — Claude Code loads it automatically alongside this file, and it's gitignored by convention ([docs](https://code.claude.com/docs/en/memory#choose-where-to-put-claude-md-files)). `MY_LOGISTICS.md` and `CCAF_Certification_Portable_Context.md` are also gitignored for the same reason if you prefer separate files. That keeps this repo reusable for the next person who clones it.
- **Generate your own practice exams — nothing pre-built ships in this repo.** Run `/generate-practice-exam [count] [domain]` to produce a form under `practice_exams/` (create it with `/generate-practice-exam 60 weighted` for a full 60-item Form A, matched to the official blueprint). Everything under `practice_exams/` is gitignored except the how-to guide, so each person's generated questions, keys, and results stay local and never get committed. Take one interactively with `/take-exam` (run it bare to pick from a list of everything you've generated) — see `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md` for details and the manual fallback.

> ⚠️ **Exam-guide PDF URLs can go stale.** Always re-fetch the current one from the [certification page](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) rather than trusting a saved link — Anthropic states the guide is "subject to change without notice." Diff it against `reference/00_OFFICIAL_EXAM_BLUEPRINT.md` before you rely on the blueprint.

Prioritise by weight regardless of your timeline: Domain 1 (27%) and the two 20% domains first, and complete the four hands-on preparation exercises in the guide — the exam tests practical judgement, and the exercises map directly onto the scenarios.

## Domain weights — allocate study time to these

| # | Domain | Weight |
|---|---|---|
| 1 | Agentic Architecture & Orchestration | **27%** |
| 2 | Tool Design & MCP Integration | 18% |
| 3 | Claude Code Configuration & Workflows | 20% |
| 4 | Prompt Engineering & Structured Output | 20% |
| 5 | Context Management & Reliability | 15% |

The exam is about **architectural judgement and tradeoffs in production**, not API trivia. Questions present a realistic failure mode and ask for the most effective fix. Recurring judgement patterns worth internalising:

- **Deterministic enforcement (hooks, prerequisite gates) beats prompt instructions** when compliance must be guaranteed
- **Fix the root cause with the proportionate, lowest-effort intervention first** — better tool descriptions before few-shot examples before routing layers before re-architecture
- **Self-reported confidence and sentiment are unreliable signals**
- **Independent review instances beat self-review**
- **Attention dilutes across many files** — split into focused passes rather than reaching for a bigger context window

## ❌ Do not study these — explicitly out of scope

**IMPORTANT:** the official guide lists these as not appearing on the exam. Do not generate study material for them, and push back if asked to:

Fine-tuning · API authentication/billing · MCP server hosting and infrastructure · Claude's internal architecture or training · Constitutional AI / RLHF · embeddings and vector DBs · computer use · **vision and image analysis** · **streaming / SSE** · **rate limits, quotas, pricing calculations** · OAuth and key rotation · cloud provider configs · **model comparison and benchmarking** · **prompt caching internals beyond knowing it exists** · **token counting algorithms**

If a session drifts into these, say so and redirect.

## In-scope technology surface

- **Claude Agent SDK** — agent definitions, agentic loops, `stop_reason` handling, hooks (PostToolUse, tool-call interception), subagent spawning via the Task tool, `allowedTools`
- **MCP** — servers, tools, resources, `isError`, tool descriptions, tool distribution, `.mcp.json`, env var expansion
- **Claude Code** — CLAUDE.md hierarchy, `.claude/rules/` with `paths:` frontmatter, `.claude/commands/`, `.claude/skills/` with `context: fork` / `allowed-tools` / `argument-hint`, plan mode, `/memory`, `/compact`, `--resume`, `fork_session`, Explore subagent
- **Auto memory** (`MEMORY.md`, `~/.claude/projects/<project>/memory/`, `/memory` toggle) — real feature per [current docs](https://code.claude.com/docs/en/memory#auto-memory), but not named in `reference/00_OFFICIAL_EXAM_BLUEPRINT.md`'s in-scope or out-of-scope lists. **[Needs verification]** against the latest exam guide before treating it as covered — see pre-exam checklist.
- **Claude Code CLI** — `-p`/`--print`, `--output-format json`, `--json-schema`
- **Claude API** — `tool_use` with JSON schemas, `tool_choice` (`auto`/`any`/forced), `stop_reason`, `max_tokens`, system prompts
- **Message Batches API** — 50% savings, 24h window, `custom_id`, no multi-turn tool calling
- **JSON Schema & Pydantic** — required/optional/nullable, enums, `"other"`+detail, validation-retry loops
- **Built-in tools** — Read, Write, Edit, Bash, Grep, Glob

## Authoritative sources

Verify against these, in this order of authority:

1. **Official exam guide PDF** — [Claude Certified Architect – Foundations Exam Guide](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542750%2FClaude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf) — re-download before exam day; it is "subject to change without notice"
2. **Certification page** — https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification
3. **Claude Code docs** — https://code.claude.com/docs/en/overview (index at https://code.claude.com/docs/llms.txt)
4. **Claude Platform docs** — https://platform.claude.com/docs
5. **Agent SDK docs** — https://code.claude.com/docs/en/agent-sdk/overview
6. **MCP spec** — https://modelcontextprotocol.io
7. **Pearson VUE program page** — https://www.pearsonvue.com/us/en/anthropic.html
8. **Anthropic Engineering blog** — https://www.anthropic.com/engineering (context engineering, long-running agents)

Third-party courses, Medium posts, and practice-test sites are **not** authoritative. If used at all, label them as unverified.

## How to work in this project

### When answering a question

1. Name the domain and task statement it maps to (e.g. "Domain 1, TS 1.4")
2. Give the answer with an inline documentation link
3. Explain the *why* — the tradeoff being tested, not just the fact
4. Note the distractor pattern: what wrong answer would look plausible and why it fails
5. Flag anything you could not verify

### When creating or editing study material

- Put a **Sources** block at the top of every file listing the URLs it was built from and the retrieval date
- Mark each section as `[Verified: <url>]`, `[Inferred]`, or `[Needs verification]`
- Never pad a file to look complete. A short sourced file beats a long unsourced one
- Cross-reference the blueprint file rather than restating it
- Prefer the exam guide's own wording for objectives — it is what items are written against

### When generating practice exam questions

**IMPORTANT:** distractors that are systematically shorter, vaguer, or otherwise textually distinct from the correct answer let a candidate pattern-match without knowing the material. Avoid this in every generated form (A, B, C, ...) and every single question:

- **No length tell.** Correct option's character length must be within ~15% of the average distractor length. Check this per item after generating, not just on average across the form.
- **No absolute-language tell.** Don't make "always"/"never"/"only"/"must" appear exclusively in wrong answers (or exclusively in the right one) — real exam distractors use the same register as the correct answer.
- **No hedging tell.** Don't make the correct answer the only option with a qualifier/exception clause, and don't make distractors the only ones that are bluntly unqualified.
- **No specificity tell.** Distractors should be as technically precise and concrete as the correct answer, not vague strawmen the correct answer obviously outclasses.
- **No grammatical agreement tell.** Check the stem doesn't grammatically telegraph the answer (e.g., "an ___" ruling out consonant-starting distractors).
- **Shuffle option order** so position isn't a signal (already done for Form A at launch time).
- **Verify after writing**, not just while writing: reread each item as a pattern-matcher would — could you pick the right answer without reading the question? If yes, rewrite the distractors, not the correct answer.

### When you are uncertain

Say so plainly, point at the doc page that would settle it, and offer to fetch it. Do not produce a confident-sounding guess.

### Keep this file and its cross-references in sync

**IMPORTANT:** whenever a file is added, removed, or its purpose materially changes, update `CLAUDE.md` (especially the **File map** below) and any other file that references it, in the same turn — don't defer it to a later cleanup pass.

- **Update for:** a file being added or deleted, a file's purpose/scope changing, a domain or section being restructured, the authoritative-sources list changing
- **Skip for:** typo fixes, wording tweaks, small in-file factual corrections, formatting — anything that doesn't change what a file *is* or *contains* at the level this file describes it
- Before considering the change done, search the project for the old filename or reference and remove/update every hit — not just the File map entry
- Bump **Last updated** in the footer whenever you touch this file

## File map

| File | Purpose |
|---|---|
| `README.md` | Project overview for a first-time reader — exam facts, quick start, domain map, repo layout, sourcing philosophy |
| `CLAUDE.md` | This file — project rules for Claude sessions |
| `reference/00_OFFICIAL_EXAM_BLUEPRINT.md` | **Authoritative** transcription of the official exam guide |
| `reference/00_SOURCE_REGISTER.md` | What has been fetched and verified, plus the tracked guide-vs-docs discrepancies |
| `reference/00_STUDY_PLAN.md` | Day-by-day plan to the 20 August target, judgement patterns, distractor types |
| `domains/D1_...md` – `domains/D5_...md` | One file per domain, numbered to match `reference/00_OFFICIAL_EXAM_BLUEPRINT.md` — see the domain weights table above for names/weights |
| `archive/` | **Superseded.** The project's first iteration (`00_EXAM_STUDY_GUIDE_INDEX.md`, `01_`–`05_` files), written against an incorrect blueprint. See `reference/00_SOURCE_REGISTER.md` for their status. |
| `practice_exams/` | **Gitignored except the how-to guide.** Holds all generated practice exam content — nothing pre-built ships in the repo; each person generates their own forms locally via `/generate-practice-exam` and takes them there. See below and `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md`. |
| `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md` | **Tracked** (the one file in `practice_exams/` not gitignored). Launch prompt for running a generated practice exam interactively, one question at a time, plus score interpretation guidance. |
| `practice_exams/PRACTICE_EXAM_<FORM>/PRACTICE_EXAM_<FORM>_QUESTIONS.md` | **Gitignored.** Generated via `/generate-practice-exam [count] [domain]` into its own per-form subdirectory; letter auto-assigned (A, B, C, ...). Not real exam content — self-generated and sourced against the domain guides. |
| `practice_exams/PRACTICE_EXAM_<FORM>/PRACTICE_EXAM_<FORM>_KEY.md` | **Gitignored.** Answer key for the matching form, with per-distractor rationale. Don't open until after attempting the exam. |
| `practice_exams/PRACTICE_EXAM_<FORM>/PRACTICE_EXAM_<FORM>_RESULTS.md` | **Gitignored.** Your own graded run of a form — personal scores, never shared. |
| `.claude/commands/generate-practice-exam.md` | Slash command `/generate-practice-exam [count] [domain] [form-letter]` — generates a new practice exam form (questions + key) under `practice_exams/` at a custom size and domain mix, following the anti-tell rules below |
| `.claude/commands/take-exam.md` | Slash command `/take-exam [exam name or form letter]` — starts an interactive proctored run of a generated form; run bare to pick from a discovered list (via AskUserQuestion) instead of remembering filenames. Scripted equivalent of the manual prompt in `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md`. |
| `.claude/commands/commit.md` | Slash command `/commit [message]` — stages, runs pre-commit checks (secrets, gitignored personal files, unsourced claims, file map sync), and commits with a Conventional-Commits-style message |
| `.claude/commands/push.md` | Slash command `/push [branch]` — runs pre-push checks (clean tree, no secrets, no personal files, not diverged from remote) and pushes to the current or specified branch. Never force-pushes without explicit in-conversation request. |
| `.claude/commands/update-sources.md` | Slash command `/update-sources [scope]` — re-fetches authoritative sources (`all`, `blueprint`, `D1`–`D5`, or a URL/name fragment), diffs against domain files and `reference/00_SOURCE_REGISTER.md`, updates changed/new facts with fresh `[Verified: url]` dates, logs new discrepancies, and reports a change log. Edits files only; does not commit. |

## Pre-exam checklist

- [ ] Re-download the exam guide and diff it against `reference/00_OFFICIAL_EXAM_BLUEPRINT.md`
- [ ] Confirm Claude Partner Network access / registration path for your organization
- [ ] Complete all four preparation exercises in the guide hands-on
- [ ] Self-test on all six scenarios, including a full run of a generated 60-item Form A (`practice_exams/PRACTICE_EXAM_A/PRACTICE_EXAM_A_QUESTIONS.md` — generate it first with `/generate-practice-exam 60 weighted` if it doesn't exist yet, then run `/take-exam`)
- [ ] Re-verify Claude Code CLI flags and frontmatter fields against current docs (these change often)
- [ ] Confirm ID name matches registration exactly
- [ ] Run the Pearson OnVUE system test if testing online
- [ ] Check whether auto memory (`MEMORY.md`) has been added to the exam guide's in-scope or out-of-scope list since v1.0

---

**Last updated**: 2026-08-13 (added `/update-sources` slash command for re-checking authoritative sources and refreshing study material for drift; File map updated to match)
**Blueprint version tracked**: Exam Guide v1.0, effective July 2026
