---
description: Generate a new CCAR-F practice exam (questions + answer key) at a custom size and domain focus
argument-hint: [count] [domain]
arguments: [count, domain]
model: opus
effort: high
---

Generate a new CCAR-F practice exam form in this project, sized and scoped by the arguments below. This command produces a self-contained pair of files (questions + key), not a modification of Form A.

**Each generated form lives in its own subdirectory under `practice_exams/`**, not the project root — e.g. Form A's files go in `practice_exams/PRACTICE_EXAM_A/`. That whole tree is gitignored (except the how-to-run guide) — generated exam content is local-only, regenerated per person, never committed. Create the form's subdirectory if it doesn't exist yet.

## Arguments

- `$count` — number of items. Default **20** if omitted. Must be a positive integer.
- `$domain` — which domain(s) to draw from. Default **weighted** (all five domains, proportioned by the weights below). Accepts:
  - `weighted` or `all` — proportion items across D1–D5 using the official weights
  - one or more of `D1`, `D2`, `D3`, `D4`, `D5` (comma- or space-separated) — pull only from those domains, split evenly (largest-remainder rounding) across the ones named
  - a domain name fragment (e.g. `tool design`, `context`) — resolve it to the matching D-number via the table below
- `$form` — **not a user argument.** Always auto-detected: scan `practice_exams/` for existing `PRACTICE_EXAM_*/PRACTICE_EXAM_*_QUESTIONS.md` files and use the next unused letter (if none exist yet, generate `A` — nothing ships pre-generated).

Domain lookup table (from `CLAUDE.md`):

| Code | Domain | Weight |
|---|---|---|
| D1 | Agentic Architecture & Orchestration | 27% |
| D2 | Tool Design & MCP Integration | 18% |
| D3 | Claude Code Configuration & Workflows | 20% |
| D4 | Prompt Engineering & Structured Output | 20% |
| D5 | Context Management & Reliability | 15% |

If `$count` is small enough that weighted rounding would zero out a domain, give every included domain at least 1 item and take the rest from largest weight first.

## Steps

1. **Resolve arguments.** Parse `$count` and `$domain` per the rules above, then auto-detect `$form` by scanning `practice_exams/` for existing `PRACTICE_EXAM_*/PRACTICE_EXAM_*_QUESTIONS.md` files and picking the next unused letter. State the resolved plan back to the user in one line before generating (e.g. "Generating Form C: 15 items — D1×4, D2×3, D3×3, D4×3, D5×2") so a bad parse is caught early.

2. **Ground every item in sources.** Read the relevant domain guide(s) (`D1_AGENTIC_ARCHITECTURE.md` … `D5_CONTEXT_AND_RELIABILITY.md`) for the domains in scope, plus `00_OFFICIAL_EXAM_BLUEPRINT.md` for task-statement wording. Do not invent facts — every question must test a judgement pattern or task statement that traces to those files or the authoritative sources list in `CLAUDE.md`. Follow the prime directive in `CLAUDE.md`: correctness over completeness.

3. **Write new items, don't reuse old ones.** If `practice_exams/PRACTICE_EXAM_A/PRACTICE_EXAM_A_QUESTIONS.md` exists, you may reuse its established scenario personas/setups (Scenario 1 Customer Support, Scenario 2 Code Generation, Scenario 3 Multi-Agent Research, Scenario 4 Developer Productivity, Scenario 5 CI, Scenario 6 Structured Data Extraction) when a generated item lands in the same domain, for continuity — but write fresh stems, options, and rationale. Do not copy an existing question verbatim. If Form A doesn't exist yet (nothing generated in this project so far) or the requested domain mix needs a scenario it doesn't cover well, invent new scenario preambles grounded in the domain guides and blueprint.

4. **Match Form A's item structure:**
   - Group items under a scenario preamble (short realistic setup), shown once per scenario.
   - Single-answer items: stem + four options A–D.
   - Multiple-response items (use sparingly, similar ratio to Form A): stem states "Select TWO" (or however many), five options.
   - Store the correct answer as option **A** for every item in the written file — this matches the existing convention (see `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md`), which shuffles options at interactive-run time rather than at generation time. Don't pre-shuffle in the file itself.

5. **Apply the anti-tell rules in `CLAUDE.md`** (`## When generating practice exam questions`) to every item as you write it, not just on a final pass: length parity (~15%), no absolute-language tell, no hedging tell, no specificity tell, no grammatical-agreement tell.

6. **Self-audit before finalizing.** For every item, compare the character length of option A (the correct answer, per step 4) against the average length of the three (or four) distractors. Flag and rewrite any item where A is more than ~15% longer than that average — rewrite the distractors to match, not the correct answer. Report the audit result (pass/fail count) to the user the same way the Form A "Known limitation" note documents it.

7. **Write two files under `practice_exams/PRACTICE_EXAM_<FORM>/`** (create the subdirectory first if it doesn't exist):
   - `practice_exams/PRACTICE_EXAM_<FORM>/PRACTICE_EXAM_<FORM>_QUESTIONS.md` — same structure as Form A's questions file: title, item count/time/domain-breakdown table, scenario sections, items.
   - `practice_exams/PRACTICE_EXAM_<FORM>/PRACTICE_EXAM_<FORM>_KEY.md` — same structure as Form A's key: a "do not read before finishing" warning, per-item answer + domain/task-statement tag + why-correct + why-each-distractor-fails.
   - Put a **Sources** block at the top of both files per `CLAUDE.md`'s material-creation rules, listing the domain guide(s) and blueprint file used, with today's date.
   - These files are gitignored (`practice_exams/*` in `.gitignore`) — that's expected, don't try to work around it.

8. **Update `CLAUDE.md`'s File map table** only if this run changes what's *shipped* (e.g. you touched `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md` or this command file itself). The generated `_QUESTIONS.md`/`_KEY.md` files are gitignored per-person output, not tracked project structure, so they don't get their own File map row.

9. **Finish by telling the user the exam is ready and how to start it — don't print the raw launch prompt.** `/take-exam` discovers generated forms under `practice_exams/` itself, so just say the new form is ready and that running `/take-exam` (bare, to pick from a list) or `/take-exam Form <FORM>` will start it. Name the two files you just wrote in case the user wants to open them directly instead.

Now resolve the arguments and begin. Arguments received: count=$count domain=$domain (form letter auto-detected, not passed in)
