---
description: Re-fetch authoritative sources and refresh study material for anything that changed
argument-hint: [scope]
arguments: [scope]
model: sonnet
effort: high
---

Re-verify this project's factual claims against the current state of the authoritative sources, and update whatever has drifted. This command exists because the prime directive in `CLAUDE.md` is currency, not just correctness-at-write-time: Claude Code and the Claude docs change continuously, and a fact that was true on the retrieval date stamped in a domain file's Sources block may not be true today.

This command **updates existing material in place** — it does not regenerate practice exams (`/generate-practice-exam` does that) and does not rewrite the blueprint transcription unless the exam guide PDF itself changed.

## Arguments

- `$scope` — what to re-check. Default **all**. Accepts:
  - `all` — every source in `CLAUDE.md`'s Authoritative sources list, all five domain files, the blueprint, and the Source Register
  - `blueprint` — only the exam guide PDF and certification page (exam facts, format, scenario list)
  - one or more of `D1`–`D5` (comma- or space-separated) — only the sources cited in that domain file's Sources block
  - a bare URL or doc name fragment (e.g. `hooks`, `mcp`) — resolve to the matching source(s) via `reference/00_SOURCE_REGISTER.md`'s fetched-sources table and re-check just those

State the resolved scope back to the user in one line before fetching anything (e.g. "Checking scope: all — 5 domains, blueprint, 38 tracked sources").

## Steps

1. **Load current state.** Read `CLAUDE.md` (Authoritative sources list, in-scope surface, domain weights), `reference/00_SOURCE_REGISTER.md` (what's tracked, last-updated date, known discrepancies), `reference/00_OFFICIAL_EXAM_BLUEPRINT.md`, and the domain file(s) in scope.

2. **Re-fetch in scope, most-likely-to-move first.** Use `WebFetch` for each URL in scope. Prioritize pages the Source Register already flags as fast-moving (CLI reference, permission modes, hooks, skills, MCP) over stable ones (MCP spec, prompt-engineering best practices). If `blueprint` is in scope, also re-fetch the exam guide PDF from the certification page (per `CLAUDE.md`'s warning that the saved PDF link can go stale — always re-resolve it from https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification first, don't reuse the old link blindly).

3. **Diff, don't rewrite wholesale.** For each re-fetched source, compare against the specific claims in the domain file(s)/register that cite it — not a full re-read-and-regenerate. Classify each difference as:
   - **Changed fact** — a claim in a domain file no longer matches current docs (renamed flag, changed default, deprecated feature, new field)
   - **New material** — the source now documents something in-scope that no domain file mentions yet
   - **Resolved discrepancy** — an item in the Source Register's "Known discrepancies to watch" list has since been fixed upstream (e.g. exam guide and docs now agree)
   - **No change** — note it took no action, don't pad the report with it

4. **Apply updates following the prime directive exactly.**
   - Every changed or new claim gets `[Verified: <url>]` with today's retrieval date in that section's Sources block — never leave a claim unsourced.
   - If a domain file's top-of-file Sources block already lists the URL, update the retrieval date; if it's a new source, add it to that block.
   - If a discrepancy between the exam guide and current docs is **new** (not already tracked), add it to `reference/00_SOURCE_REGISTER.md`'s "Known discrepancies to watch" list, numbered after the existing entries, following the existing entry format (what the guide says vs. what docs say vs. which one to answer on the exam).
   - If a **tracked** discrepancy has resolved (guide and docs now agree, or the guide's version has been superseded by a dated errata), update its entry to say so rather than deleting it — keep the history legible.
   - Never silently delete a claim that turns out to be unverifiable in this pass — mark it `[Needs verification]` and say so in the report, per `CLAUDE.md`'s "flag when uncertain" rule.

5. **Update `reference/00_SOURCE_REGISTER.md`.**
   - Bump the "Last updated" line at the top with today's date and a one-line summary of this pass (matching the existing style, e.g. "eighth pass — re-checked D3/D2 fast-movers, one new discrepancy found").
   - Add any newly-fetched sources to the "Fetched and read in full" table.
   - Do not touch the "Superseded files" section (that's archive bookkeeping, unrelated to currency).

6. **Check exam logistics facts if `blueprint` or `all` is in scope.** Confirm the exam facts table in `CLAUDE.md` (fee, item count, passing score, retake windows, delivery method) still matches the certification page and Pearson VUE program page. These change rarely but silently, and nothing else in this project would catch it.

7. **Do not touch personal files.** `CLAUDE.local.md`, `MY_LOGISTICS.md`, `CCAF_Certification_Portable_Context.md`, and anything under `practice_exams/` are out of scope for this command — it updates shared, versioned study material only.

8. **Report a change log, not a wall of text.** For each domain/file touched, one line per actual change: what claim changed, old vs. new, source. Explicitly list anything flagged `[Needs verification]` this pass and why it couldn't be resolved (fetch failed, source ambiguous, conflicts with the exam guide with no clear resolution). If nothing in scope changed, say so plainly — don't invent busywork.

9. **Suggest a commit, don't make one.** This command only edits files. If changes were made, tell the user to review them and run `/commit` when ready — per this project's confirm-before-commit rule, don't commit as part of this command.

Now resolve `$scope` and begin. Scope received: $scope
