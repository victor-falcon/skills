---
name: ship-it
description: Implement a task and finalize it (reviews and QA sized to the risk of the change — browser + video for UI, otherwise the way it's actually used — a PR, and watching it with pr-ci until CI is green and review feedback is handled)
argument-hint: <task description>
---

Your task: $ARGUMENTS

## 0. Clean starting point (before writing any code)

Check `git status` and `git log --oneline @{u}..` / the diff against the base branch:

- **Uncommitted or stashed changes that aren't part of this task**: stop and ask me what to do with them (keep, stash, discard). Don't build on top of them.
- **The branch already has commits that aren't part of this task**: stop and ask whether to branch off the base instead.
- **The branch is behind the base branch**: update it (rebase or merge onto the latest base) before starting.
- **You're on the base branch itself**: create a new branch from the up-to-date base.

Only start implementing from a clean, up-to-date starting point.

Implement it. Once the implementation is ready, run this wrap-up in order:

## 1. Reviews, sized to the risk

Pick the level from the finished diff and say in one line which one and why. If you're torn between two, take the higher one.

- **Small**: a few lines with one obvious effect and nothing from the high-risk list (copy, a style, a config value, a one-spot fix). Run one review, the one below that fits best, and the tests for what you changed, once.
- **Normal**: everything else. Run the reviews below and the QA in step 2.
- **High risk**: migrations, deleting or backfilling data, money, auth or permissions, a public API or contract, a bug that's hard to reproduce. Same as normal, and check as much as you need to.

Launch the reviews **in parallel** (in the same message) over the diff, each in its own fresh subagent (`subagent_type: "review-runner"` if that agent exists) running one of these skills:

1. **`technical-review`**: code architecture, bad patterns, consistency with existing conventions and components, and the Fowler code smells.
2. **`product-review`**: side-effects and bugs (what could break) plus whether the change is correct and sensible for the user.
3. **`ux-review`**, only when the change touches something a user sees (screens, copy, emails): what a first-time user without your context would find unclear or hard to use. Run it in report mode; you apply its findings here, following its fix rules (blockers and majors in the change, one-line minors, pre-existing ones only reported).

Those skills only report by default; here you **do** act on them: apply the changes you consider reasonable from their findings — use judgment, not every finding warrants a change — and briefly explain what you apply and what you drop, and why.

Keep the change small while you do it:

- Make the smallest fix for each finding you accept. Prefer deleting or narrowing code over adding helpers, options, guards or tests.
- Nits, rare edge cases and bare "add a test" asks are dropped unless the reviewer names a realistic regression that existing checks miss.
- Compare `git diff --shortstat <base>` before and after. If the review fixes grew the change meaningfully (new files, new abstractions, a different approach), stop and check with me before going on.

## 2. QA

For a **small** change, the tests from step 1 are the QA; add a before/after screenshot if the change is visible, and go to step 3.

Otherwise run the **`qa-change`** skill before creating the PR: it decides whether browser QA makes sense, does real browser QA + a recorded video for UI surfaces, or QAs a backend change the way it's actually used (run the command, hit the endpoint, check DB/logs/tests). Any browser it launches runs **headless** unless the test genuinely can't.

## 3. PR

- **Before creating it, review the full diff against the base branch** (`git diff <base>...HEAD`) file by file: every file and hunk must belong to this task. If something unrelated slipped in (leftovers from a previous session, debug prints, formatting churn, generated files, an unrelated fix), revert it or move it to its own branch — and tell me what you removed. Don't open a PR with unrelated changes in it.
- Check there isn't already a PR for this branch (`gh pr view`); update it instead of opening a second one.
- Create the PR (title and description **in English**), ready for review rather than draft unless the repo or I say otherwise, so CI and review bots run in full.
  - **Title**: follow the repo's conventions (look at recently merged PRs). Say why the change matters, not just which mechanism changed — `cut websocket frames by 70% with compression` beats `negotiate permessage-deflate`.
  - **Description**: open with the problem in plain words, then the fix in a sentence or two. Don't lead with an inventory of files and functions; the diff already shows that.
  - **Verification** section: how you proved it works (the QA from step 2, commands run and their result, before/after). If no permanent test was worth keeping, say `Tests kept: none` and show the proof instead.
  - Check title and body for secrets and private details before submitting.
- **Only if QA captured evidence:** reference each file in the body file where it belongs (a video as its bare local path on its own line, a screenshot as `![alt](<local path>)` under its Before/After heading) and pass one `--attach` per file — `gh` replaces each path with the uploaded URL in place:

  ```sh
  gh pr create --title "..." --body-file <body.md> \
    --attach '<before.png>' --attach '<after.png>' --attach '<demo.mp4>'
  ```

  Then check the media actually landed (`gh pr view --json body`). If the upload fails, leave a placeholder and tell me the exact paths so I can drag them in.

## 4. Watch the PR until it's ready

After the PR is created, don't stop at "PR created": run the **`pr-ci`** skill on it. It watches CI (fixes failures the change caused, retries flakes, flags main-branch breakage), handles review comments and bots, and rebases when the PR falls behind its base.

- Sometimes, depending on the repo, if the PR is not ready to review, the CI is partially run. Make sure to run the full CI.
- Only report the task as done once the PR is ready: every required check green (skipped/optional non-required checks are fine), no unresolved review thread you could act on, and up to date with the base. Anything waiting on a human reviewer, say so.
