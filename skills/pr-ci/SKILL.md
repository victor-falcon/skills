---
name: pr-ci
description: Watch the current PR until it's ready — fix CI failures it caused, retry flakes, warn on main-branch issues, handle review comments and bots, and keep it up to date with its base
argument-hint: "[PR-id]"
---
Watch PR `$ARGUMENTS` (if empty, use current branch's PR via `gh pr view --json number -q .number`) until it's **ready**: required checks green, review feedback handled, and up to date with its base.

## Loop

Repeat until ready, blocked on something that isn't yours, or fix attempts exhausted:

1. **CI**: run `gh pr checks $ARGUMENTS --watch --fail-fast` (omit arg if empty). On failure, identify failing job(s) and fetch logs with `gh run view <run-id> --log-failed` or `gh run view --job <job-id> --log-failed`. Classify root cause:
   - **Related to PR changes**: code/test/lint/type errors caused by this PR's diff. → Fix autonomously: reproduce locally if possible, patch, commit, push, then re-run watch. No confirmation needed.
   - **Flaky** (timeout, network blip, transient infra error, known-flaky test, no logical link to diff): re-run with `gh run rerun <run-id> --failed`. Then re-watch.
   - **Unrelated / main-branch breakage** (failure exists on `main` independent of PR diff): do NOT fix. Warn user clearly: state which job, why it's unrelated, suggest rebasing on fixed main or filing an issue.
2. **Reviews**: read comments, reviews and unresolved threads (`gh pr view --json comments,reviews`, and `gh api graphql` for `reviewThreads` with `isResolved`). Act only on what's newer than the latest push. Wait for review bots that run on this repo (Greptile, Macroscope, Copilot, …) to finish on the current head; CodeRabbit is advisory, never wait for it.
   - Verify every finding against the code before changing anything — bots are often wrong.
   - **Real bug** → smallest fix, prove it, push.
   - **False positive or low-value ask** → reply with the concrete reason (`file:line`, test, output), then resolve the thread.
   - **Human reviewer asking for a change, or a product/design decision** → don't guess: report it to me.
3. **Base branch**: `git fetch origin` and check `gh pr view --json mergeStateStatus`. If `BEHIND` or `DIRTY` (or new base commits touch this PR's files), rebase onto `origin/<base>`, re-run the relevant checks locally, and push with `--force-with-lease`.

Batch fixes into one push where you can: every push restarts CI and the bots.

## Scope

If fixing review findings starts growing the PR meaningfully (new files, new helpers, a change in approach), stop and check with me before pushing. Prefer deleting or narrowing code over adding guards, options or tests just to satisfy a reviewer.

## Rules

- Don't force-push, except with `--force-with-lease` after rebasing onto the origin base branch. Never merge.
- Push fix commits without confirmation when failure is clearly related to PR diff.
- Cite log evidence when classifying.
- Use clear commit messages (e.g. `fix: <ci failure summary>`).

## Report

Final status concisely: checks, threads fixed / dismissed (with why) / waiting on a human, base state, and anything you need from me.
