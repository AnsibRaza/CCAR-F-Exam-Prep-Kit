---
description: Stage, check, and commit changes in this repo with a standardized message format
argument-hint: [optional message override]
arguments: [message]
---

Commit the current changes in this repository. Follow this exact sequence — do not skip steps, and do not use `git add -A` / `git add .`.

## 0. Repo sanity check

Run `git status`. If it fails with "not a git repository", stop and tell the user — offer to run `git init` but do not run it yourself without confirmation, since initializing version control is a decision they should make explicitly (this project currently has none).

## 1. Gather state (run in parallel)

- `git status`
- `git diff` (unstaged) and `git diff --staged` (already-staged)
- `git log --oneline -10` (match this repo's existing message style if commits already exist)

## 2. Pre-commit checks — all must pass before staging

Reject and report if any of these fail; ask the user how to proceed rather than working around them silently.

1. **No secrets.** Scan changed/new files for API keys, tokens, passwords, or credential-shaped strings. `.env` / `*.env` are already gitignored — if one shows up in `git status` as untracked-but-about-to-be-added anyway, stop and flag it.
2. **Personal logistics and generated exam content stay local.** Per `CLAUDE.md`, `CLAUDE.local.md`, `CCAF_Certification_Portable_Context.md`, `MY_LOGISTICS.md`, and everything under `practice_exams/` except `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md` must stay out of version control (already in `.gitignore`). If `git status` shows any of these as trackable/staged, stop and flag it rather than committing them.
3. **No unsourced factual claims in new/changed study material.** This project's prime directive (`CLAUDE.md`) is that every factual claim must be sourced, dated, or explicitly labelled `[Inferred]`/`[Needs verification]`. If the diff touches `domains/D1_*.md`–`domains/D5_*.md`, `reference/00_OFFICIAL_EXAM_BLUEPRINT.md`, or `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md` and adds prose without a nearby source link or label, flag it back to the user before committing — don't silently commit unsourced content.
4. **File map is in sync.** If the diff adds, removes, or repurposes a file at the project root, in `reference/`, `domains/`, `archive/`, or in `.claude/commands/`, confirm `CLAUDE.md`'s File map table reflects it (per `CLAUDE.md`'s own sync rule). If it doesn't, stop and update `CLAUDE.md` in the same commit rather than committing a stale map.
5. **Diff review.** Read through the actual diff content (not just filenames) for anything that looks like accidental inclusion — editor swap files, OS cruft, large binaries, or debug output.

If all checks pass, state that plainly in one line before moving on (e.g. "Checks passed: no secrets, no personal files staged, sources present, file map in sync").

## 3. Stage

Stage only the files relevant to this change, by name (e.g. `git add path/to/file.md`). Never use `git add -A` or `git add .`. If `git status` shows unrelated pending changes, leave them unstaged and mention them to the user.

## 4. Write the commit message

**Format** — Conventional Commits, adapted for a study-content repo:

```
<type>(<scope>): <summary, imperative mood, ≤72 chars>

<body — the *why*, wrapped at ~72 chars, 1-3 sentences or bullets>

<footer — optional: sources touched, file map updates, breaking notes>
```

**Types** (pick the one that matches the primary change):

| Type | Use for |
|---|---|
| `content` | New or corrected study material (domain guides, blueprint, source register) |
| `exam` | Practice exam questions, keys, or the exam-generator command |
| `docs` | `CLAUDE.md`, study plan, how-to-run guides |
| `fix` | Correcting a factual error, broken link, or stale reference |
| `chore` | `.gitignore`, tooling, `.claude/` config, non-content housekeeping |
| `refactor` | Reorganizing files/structure without changing factual content |

**Scope** — the domain or file family touched, e.g. `d1`, `d3`, `blueprint`, `practice-exam-b`, `commands`. Omit if the change is repo-wide.

**Body rules:**
- State *why*, not a restatement of the diff — the diff already shows *what*.
- If the commit adds or corrects a factual claim, name the source it was verified against.
- If the commit was prompted by an audit finding or a known limitation (e.g. the Form A length-tell issue), reference it briefly.

**If `$message` was supplied as an argument**, use it as the summary line verbatim (still pick an appropriate `type(scope):` prefix) rather than drafting one, but still write a body per the rules above unless the user's message already covers the why.

## 5. Confirm before committing

Show the user the exact staged file list and the drafted commit message. This project's session rules require explicit confirmation before commits that touch shared history — wait for a clear go-ahead before running `git commit`.

## 6. Commit

```
git commit -m "$(cat <<'EOF'
<type>(<scope>): <summary>

<body>
EOF
)"
```

Then run `git status` to confirm a clean tree, and report the resulting commit hash and message back to the user.

## 7. Do not push

Never run `git push` as part of this command. If the user wants to push, they'll ask separately.
