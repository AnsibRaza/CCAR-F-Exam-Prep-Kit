# CCAR-F Exam Prep Kit

A sourced, self-verifying study kit for the **Claude Certified Architect – Foundations (CCAR-F)** exam, delivered by Pearson VUE for Anthropic. Built for [Claude Code](https://code.claude.com/docs/en/overview) — the domain guides, source register, and slash commands are meant to be used from inside a Claude Code session in this folder.

> **This is not official Anthropic material.** It's a personal/team study kit: every factual claim is either sourced to current Anthropic documentation or explicitly labelled as inference. It ships with no real exam questions — practice exams are generated locally per person, never distributed.

---

## What this is (and isn't)

**Is:**
- Five domain guides (`D1`–`D5`) covering the official exam blueprint, each claim tagged `[Verified: url]`, `[Inferred]`, or `[Needs verification]`
- A transcription of the official exam guide ([00_OFFICIAL_EXAM_BLUEPRINT.md](00_OFFICIAL_EXAM_BLUEPRINT.md)) kept as the single source of truth
- An honesty ledger ([00_SOURCE_REGISTER.md](00_SOURCE_REGISTER.md)) of what's been checked against live docs, including tracked discrepancies between the guide and current product behavior
- Claude Code slash commands to generate a custom-sized practice exam and sit it interactively under proctoring-style rules

**Isn't:**
- Official Anthropic or Pearson VUE material, or a substitute for the real [exam guide PDF](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)
- A source of real exam questions — practice exams here are LLM-generated study aids, not leaked or memorized content
- Complete out of the box — you fill in your own target date and registration details before using it (see [Quick start](#quick-start))

---

## Exam at a glance

| | |
|---|---|
| Credential | Claude Certified Architect – Foundations |
| Exam code | **CCAR-F** *(not to be confused with CCAO-F Associate, CCDV-F Developer, or CCAR-P Architect Professional)* |
| Items | 60, multiple-choice and multiple-response |
| Structure | 4 scenarios drawn from a bank of 6 |
| Time limit | 120 minutes |
| Passing score | Scaled **720** on a 100–1,000 scale |
| Fee | $125 USD |
| Validity | 12 months |
| Delivery | Pearson VUE, online proctored or test center |
| Retakes | 14 / 30 / 90 day waits; max 4 per rolling 12 months |

Full detail, all six scenarios, and the 12 official sample questions live in [00_OFFICIAL_EXAM_BLUEPRINT.md](00_OFFICIAL_EXAM_BLUEPRINT.md).

---

## Quick start

```bash
git init
```

*(Only if you want version control — this folder isn't a git repo by default. Skip if you're just reading the files.)*

1. **Set your own logistics.** Create `CLAUDE.local.md` (or `MY_LOGISTICS.md`) at the project root for your target exam date and registration email — both are gitignored and loaded automatically by Claude Code alongside [CLAUDE.md](CLAUDE.md).
2. **Confirm your registration path.** Certification is delivered via the Claude Partner Network through Pearson VUE — check your organization's eligibility before booking a slot.
3. **Re-download the exam guide** from the [certification page](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) and diff it against [00_OFFICIAL_EXAM_BLUEPRINT.md](00_OFFICIAL_EXAM_BLUEPRINT.md) — Anthropic states it's "subject to change without notice."
4. **Read the blueprint end to end**, then work through the domain guides in weight order (see [Domain map](#domain-map) below) using [00_STUDY_PLAN.md](00_STUDY_PLAN.md) as a day-by-day template.
5. **Generate a practice exam:**
   ```bash
   /generate-practice-exam 60 weighted
   ```
6. **Sit it interactively:**
   ```bash
   /take-exam
   ```

---

## Domain map

Study time should track exam weight — Domain 1 alone is more than a quarter of the exam.

| # | Domain | Weight | Guide |
|---|---|---|---|
| 1 | Agentic Architecture & Orchestration | **27%** | [D1_AGENTIC_ARCHITECTURE.md](D1_AGENTIC_ARCHITECTURE.md) |
| 3 | Claude Code Configuration & Workflows | 20% | [D3_CLAUDE_CODE_CONFIG.md](D3_CLAUDE_CODE_CONFIG.md) |
| 4 | Prompt Engineering & Structured Output | 20% | [D4_PROMPTING_AND_STRUCTURED_OUTPUT.md](D4_PROMPTING_AND_STRUCTURED_OUTPUT.md) |
| 2 | Tool Design & MCP Integration | 18% | [D2_TOOL_DESIGN_AND_MCP.md](D2_TOOL_DESIGN_AND_MCP.md) |
| 5 | Context Management & Reliability | 15% | [D5_CONTEXT_AND_RELIABILITY.md](D5_CONTEXT_AND_RELIABILITY.md) |

Each guide ends with cross-cutting judgement patterns and a self-test. The exam tests **architectural judgement under tradeoffs**, not API trivia — recurring patterns worth internalizing:

- Deterministic enforcement (hooks, prerequisite gates) beats prompt instructions when compliance must be guaranteed
- Fix the root cause with the lowest-effort intervention first — better tool descriptions before few-shot before routing layers before re-architecture
- Self-reported confidence and sentiment are unreliable signals
- Independent review instances beat self-review
- Attention dilutes across many files — split into focused passes rather than reaching for a bigger context window

---

## Practice exams

Nothing pre-built ships in this repo — `practice_exams/` is gitignored except the how-to guide, so every generated form, key, and result stays local to whoever runs it.

| Command | What it does |
|---|---|
| `/generate-practice-exam [count] [domain]` | Generates a new form under `practice_exams/PRACTICE_EXAM_<LETTER>/` (letter auto-assigned). `weighted` (default) proportions items across all five domains by official weight; a domain name/code pulls from just that domain. |
| `/take-exam [exam name or letter]` | Runs a generated form as an interactive proctored test — one question at a time, shuffled options, no feedback until a full graded report at the end. Run bare to pick from a list. |

See [practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md](practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md) for the manual launch prompt and score interpretation.

> **Known limitation:** an audit of an earlier generated form found its correct answers ran ~32% longer than distractors on average — a pattern a candidate could exploit without knowing the material. Newer generations are instructed to avoid this and are checked per-item; see the how-to guide for details before trusting a high score at face value.

---

## Repository layout

```
CLAUDE.md                          Project rules for Claude Code sessions
00_OFFICIAL_EXAM_BLUEPRINT.md      Authoritative transcription of the exam guide
00_SOURCE_REGISTER.md              What's verified, what isn't, tracked discrepancies
00_STUDY_PLAN.md                   Day-by-day study plan template
D1_AGENTIC_ARCHITECTURE.md         Domain 1 guide (27%)
D2_TOOL_DESIGN_AND_MCP.md          Domain 2 guide (18%)
D3_CLAUDE_CODE_CONFIG.md           Domain 3 guide (20%)
D4_PROMPTING_AND_STRUCTURED_OUTPUT.md  Domain 4 guide (20%)
D5_CONTEXT_AND_RELIABILITY.md      Domain 5 guide (15%)
practice_exams/                    Gitignored except the how-to guide; generated per person
  PRACTICE_EXAM_HOW_TO_RUN.md      Tracked — launch prompt, scoring, known limitations
.claude/commands/                  Slash commands (see below)

00_EXAM_STUDY_GUIDE_INDEX.md       SUPERSEDED — written against an incorrect blueprint
01_CLAUDE_MODELS_AND_CAPABILITIES.md   SUPERSEDED
02_PROMPT_ENGINEERING_FUNDAMENTALS.md  SUPERSEDED
03_TOOL_USE_AND_AGENTS.md              SUPERSEDED
04_CONTEXT_MANAGEMENT_AND_CACHING.md   SUPERSEDED
05_API_FUNDAMENTALS.md                 SUPERSEDED
```

The `00_` index and `01_`–`05_` files are the project's first iteration, written before the real blueprint was retrieved — they cover some topics that are explicitly out of scope and contain unsourced recall. Each is banner-marked at the top; use the `D1`–`D5` guides instead. See [00_SOURCE_REGISTER.md](00_SOURCE_REGISTER.md) for the per-file verdict.

---

## Slash commands

| Command | Arguments | Purpose |
|---|---|---|
| `/generate-practice-exam` | `[count] [domain]` | Generate a new practice exam form (questions + key) |
| `/take-exam` | `[exam name or form letter]` | Run a generated form as an interactive proctored test |
| `/commit` | `[message]` | Stage, run pre-commit checks (secrets, gitignored personal files, unsourced claims, file-map sync), and commit |
| `/push` | `[branch]` | Run pre-push safety checks and push to the current or specified branch |

---

## How this kit stays correct

The project's prime directive: **correctness and currency over everything else.** Every factual claim must be traceable to official Anthropic documentation, checked against current docs rather than recalled from training data, and labelled when it's inference or interpretation. An unsourced but plausible-sounding sentence is treated as worse than no sentence, because it will be studied and believed.

In practice:
- Every domain guide file marks each section `[Verified: <url>]`, `[Inferred]`, or `[Needs verification]`
- [00_SOURCE_REGISTER.md](00_SOURCE_REGISTER.md) tracks what's been fetched and read in full, what's partially read, and known guide-vs-docs discrepancies
- Third-party courses, blog posts, and practice-test sites are never treated as authoritative

Authoritative sources, in order of authority: the [official exam guide PDF](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) → the certification page → [Claude Code docs](https://code.claude.com/docs/en/overview) → [Claude Platform docs](https://platform.claude.com/docs) → [Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/overview) → [MCP spec](https://modelcontextprotocol.io) → [Pearson VUE program page](https://www.pearsonvue.com/us/en/anthropic.html) → [Anthropic Engineering blog](https://www.anthropic.com/engineering).

---

## Out of scope

The official guide explicitly excludes these from the exam — this kit does not generate study material for them:

Fine-tuning · API authentication/billing · MCP server hosting and infrastructure · Claude's internal architecture or training · Constitutional AI / RLHF · embeddings and vector DBs · computer use · vision and image analysis · streaming / SSE · rate limits, quotas, pricing calculations · OAuth and key rotation · cloud provider configs · model comparison and benchmarking · prompt caching internals beyond knowing it exists · token counting algorithms

---

## Making it your own

This kit ships with no personal target date, organization details, or generated exam content baked in:

- Keep personal logistics (target date, registration email, confirmation numbers) in `CLAUDE.local.md`, `MY_LOGISTICS.md`, or `CCAF_Certification_Portable_Context.md` — all gitignored
- Generate your own practice exams locally; nothing pre-built is committed
- When adding or changing material, source every claim or delete it — see [CLAUDE.md](CLAUDE.md) for the full editing rules, including keeping the file map in sync whenever a file is added, removed, or repurposed

---

## Disclaimer

This project is unofficial and not affiliated with, endorsed by, or reviewed by Anthropic or Pearson VUE. The exam guide it's built from is "subject to change without notice" — always verify against the current [certification page](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) before relying on any claim here, especially close to exam day.

---

**Blueprint version tracked**: Exam Guide v1.0, effective July 2026
**Last updated**: 2026-08-13
