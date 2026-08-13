---
description: Push committed changes to the remote, with pre-push safety checks. Optional branch name argument; defaults to the current local branch.
argument-hint: [optional branch name]
arguments: [branch]
---

Push the current repository's commits to its remote. Follow this exact sequence — do not skip steps, and do not force-push unless the user explicitly asks for it in this conversation.

## 0. Repo sanity check

Run `git status`. If it fails with "not a git repository", stop and tell the user — offer to run `git init` but do not run it yourself without confirmation.

Run `git remote -v`. If no remote is configured (e.g. no `origin`), stop and tell the user there's nothing to push to — ask them how they'd like to add one rather than guessing a URL.

## 1. Gather state (run in parallel)

- `git status`
- `git branch --show-current` (current local branch)
- `git log --oneline @{u}..HEAD` if the branch has an upstream, otherwise skip
- `git fetch --dry-run` or `git fetch` (to know if the remote has moved since last sync — do not merge/rebase, just fetch)

## 2. Determine target branch

- If `$branch` was supplied as an argument, that is the target branch to push to.
- Otherwise, use the current local branch from step 1.

If `$branch` was supplied and differs from the current local branch, confirm with the user whether to push the current branch's commits to that remote branch name (`git push origin HEAD:$branch`) rather than silently assuming — this is a less common operation and worth a one-line confirmation.

## 3. Pre-push checks — all must pass before pushing

Reject and report if any of these fail; ask the user how to proceed rather than working around them silently.

1. **Working tree state.** If `git status` shows uncommitted changes (staged or unstaged), stop and tell the user — point them at `/commit` or ask whether to leave those changes uncommitted and push only what's already committed. Do not commit on their behalf as part of this command.
2. **Nothing to push.** If the branch has an upstream and `git log --oneline @{u}..HEAD` is empty, tell the user there's nothing new to push and stop.
3. **No secrets in outgoing commits.** Run `git log -p @{u}..HEAD` (or `git log -p` on the commits about to be pushed if there's no upstream yet) and scan for API keys, tokens, passwords, or credential-shaped strings that may have slipped into a prior commit. If found, stop — do not push. This is a repo containing exam-prep content, not code, but scan anyway since personal logistics files are meant to stay local per `CLAUDE.md`.
4. **Personal logistics and generated exam files not committed.** Per `CLAUDE.md`, `CLAUDE.local.md`, `CCAF_Certification_Portable_Context.md`, `MY_LOGISTICS.md`, and everything under `practice_exams/` except `practice_exams/PRACTICE_EXAM_HOW_TO_RUN.md` must stay out of version control. If any of these appear in the commits about to be pushed (check `git log --stat @{u}..HEAD` or the full commit list if no upstream), stop and flag it — these should never reach the remote.
5. **Diverged from remote.** After `git fetch`, compare local and remote branch tips. If the remote branch has commits the local branch doesn't (i.e. a non-fast-forward push would be required), stop and tell the user — they need to pull/rebase/merge first. Do not pass `--force` or `--force-with-lease` to resolve this without the user explicitly asking for it in this conversation.
6. **No upstream set yet.** If the local branch has no upstream tracking branch, note that the push will need `-u`/`--set-upstream` and confirm the remote name (default `origin`) and branch name with the user if ambiguous.

If all checks pass, state that plainly in one line before moving on (e.g. "Checks passed: clean tree, 3 commits ahead, no secrets, not diverged").

## 4. Confirm before pushing

Show the user:
- The remote and branch being pushed to (e.g. `origin` → `main`)
- The commits that will be pushed (`git log --oneline @{u}..HEAD` or equivalent)

Pushing is a shared-state action — wait for a clear go-ahead before running `git push`.

## 5. Push

- If the branch already has an upstream: `git push origin <branch>`
- If it doesn't: `git push -u origin <branch>` (after confirming the remote/branch name per check 6)

Never add `--force` or `--force-with-lease` unless the user explicitly requested a force-push in this conversation for this specific push — a prior approval does not carry over to future runs of this command.

## 6. Report result

Show the push output and confirm success (or report the failure and stop — do not retry with `--force` on your own).
