---
name: modernize
description: Bring an old PR or branch up to date with its base — and decide whether it should still exist. Rebases when the idea still fits, proposes a rework when the base moved under it, recommends closing when it's obsolete.
argument-hint: "[PR-id or branch — defaults to the current branch's PR]"
---

PR or branch to modernize: `$ARGUMENTS` (if empty, the current branch's PR via `gh pr view --json number -q .number`, or the current branch if there's no PR).

A clean rebase proves the text still applies, not that the change still makes sense. Modernize the idea, not just the branch.

## Guardrails

- If the current checkout has uncommitted changes or is in use, work in a disposable worktree (`git worktree add`), and remove it when you're done.
- This skill authorizes rebasing the branch and pushing it with `--force-with-lease` against the pre-rebase head SHA. Nothing else: never merge, close, retarget the PR or post comments unless I ask.

## 1. Read the intent and what moved

`git fetch origin`, then record the pre-rebase head SHA. Read the PR's goal, its review threads and the full diff against the merge base. Then look at what landed on the base since the branch diverged (`git log <merge-base>..origin/<base>`, merged PRs touching the same files):

- Was the problem already solved, or the code replaced?
- Did the APIs, types, schemas or ownership the PR relies on change?
- Was the code it touches deleted, moved or deliberately simplified?
- Would landing it bring back old behavior, or add a second way to do the same thing?

## 2. Choose before you push

- **MODERNIZE** — the goal and the shape still fit. Rebase onto `origin/<base>`, resolving conflicts in favor of the PR's intent *and* the newer invariants on the base; if a conflict shows an architecture clash, go back and reconsider REWORK. Check `git range-diff <old-base>..<pre-rebase-head> origin/<base>..HEAD` and the final diff, run the checks for the touched area, then push with `--force-with-lease=<branch>:<pre-rebase-head>`.
- **REWORK** — the goal still holds but a mechanical rebase would keep a design that no longer fits. Describe the smallest rewrite that would get there and stop before pushing, unless I asked for the rework.
- **CLOSE** — superseded, obsolete or no longer worth it. Cite the evidence (the commit or PR that made it obsolete) and stop. Don't close it yourself.

## 3. Report

Lead with `MODERNIZE`, `REWORK` or `CLOSE` and the reason in one line. Then: the PR link, the base changes that mattered, the rebase/push and check results, and the decision or unverified gap left for me.
