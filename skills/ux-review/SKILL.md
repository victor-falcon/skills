---
name: ux-review
description: UX review through the eyes of a first-time user who lacks the developer's context — walks the real UI and flags what is unclear, ambiguous or hard to use (Krug, Norman, Nielsen, Cooper). Reports by default; with `fix` it applies the fixes that matter, and ship-it (so every orchestrate agent) applies them on its own
argument-hint: "[fix] [PR, ref, or screen/URL to review — defaults to your working changes]"
---

The developer can't see their own UX problems: they know what every name means, where every action hides and what every number counts. This review finds the places where a **new user, with none of that context**, would hesitate, guess wrong or give up.

## 0. Scope and mode

**What to review.** By default, the screens and flows your uncommitted changes plus the commits on this branch (vs the base branch) touch. If `$ARGUMENTS` names a PR or ref, review that diff; if it names a screen, route or URL, review that screen as a whole.

**Mode.**

- **Report** (default): find and report. Don't change any file.
- **Fix**: `$ARGUMENTS` starts with `fix`, or you are an `orchestrate` worktree agent told to run this skill on your task. Find, then fix what matters (step 4), then report what you changed and what you left.

When `ship-it` launches you as one of its reviewers, stay in report mode: it applies your findings with the rules in step 4.

**Skip it** when the change has nothing a user sees (pure backend, refactor, infra, tests). Say so in one line and stop.

## 1. Build the user's context, not yours

Write down, in a few lines, **who meets these screens and what they know at that moment**: a brand-new account, a user who arrives from an email or a link, someone who has used the app for a month but never this feature. Take it from the product (landing page, onboarding, README), not from the task or the code.

Then list the **tasks** that user would come to do on these screens, in their own words ("see how much I spent on food this month"), not feature names.

## 2. Fresh-eyes walkthrough

Run it in a **fresh subagent** that hasn't seen the diff, the task or this conversation: that is the point. Brief it only with the app URL, how to log in (a seeded or new account; prefer an empty one so the first-use states show up), the user from step 1 and their tasks. Tell it to:

- Drive the real running app in a **headless** browser (Playwright), desktop and a mobile viewport.
- Attempt each task **without help**, thinking aloud: on every screen, before acting, write what it thinks the screen is for, what it would click and what it expects to happen; after acting, whether that is what happened.
- Do the **5-second test** on each new screen: from one screenshot, what is this and what do I do next?
- Log every **hesitation, wrong guess, dead end, unknown word and surprise**, with a screenshot (save to the scratchpad dir, not the repo).
- Not read the code.

If the app can't run (no seed data, no env), fall back to reading the templates/components and the copy, and say in the report that the review is from code only.

## 3. Review against the checklist

Take the walkthrough log, then go through the screens yourself with the diff in hand (now you may read the code) and check each point. Only report what you can tie to a concrete screen, element or string.

**Understanding: does the user know what this is and what to do?**

1. **Purpose in 5 seconds** — each screen says what it is and what the next step is.
2. **User's words, not the system's** — no internal names, model/table names, jargon, or concepts the developer coined without explaining them.
3. **User's mental model, not the implementation's** — the UI doesn't make the user understand how the backend works to get their task done.
4. **First use and empty states** — an empty screen explains what goes there, why it's useful, and offers the action to start. Not a bare "No data".
5. **Recognition over recall** — nothing to remember from another screen; no hidden gestures, shortcuts or features only the developer knows about.

**Action: does the user know how to do it?**

6. **Affordances and signifiers** — clickable looks clickable and vice versa; key actions aren't behind hover-only, unlabeled icons, swipes or `⋯` menus.
7. **One clear primary action per screen** — visual hierarchy picks it; no row of equal-weight buttons.
8. **Labels that say what happens** — "Save budget", not "OK", "Submit" or "Continue". The user can predict the result before clicking.
9. **Progressive disclosure** — advanced options and configuration stay out of the beginner's path; no long form before the user has seen any value.
10. **Consistency and standards** — the same thing has the same name and behaviour everywhere, and works like the apps the user already knows.

**Feedback: does the user know what happened?**

11. **System status** — every action shows it worked, is in progress or failed; background work (imports, syncs, jobs) is visible.
12. **Helpful errors** — what happened, why, how to fix it, next to where it happened. Not "Something went wrong".
13. **Error prevention and escape hatches** — undo or cancel, confirmation for destructive actions, sane defaults, inline validation.
14. **Numbers with context** — every figure, chart or percentage has its unit, period and what it includes or excludes.

**Orientation: does the user know where they are?**

15. **Where am I?** — clear screen title, active section marked, an obvious way back; a deep link lands somewhere understandable.
16. **Scannable** — clear headings, the important thing first, no wall of text. Halve the words, then halve them again.
17. **Cognitive load** — few choices and decisions at once; complexity the system can absorb isn't pushed to the user.
18. **Help where the doubt arises** — a hint next to the field, an example in the placeholder, a tooltip on the unfamiliar term. Not a separate manual or a tour nobody remembers.

Also cover, where the diff touches it: loading states, long and very short content, slow network, the mobile viewport, keyboard use, and basic accessibility (labels, contrast, focus).

**Grade every finding:**

- **Blocker** — the user can't finish the task, misreads data in a way that matters (money, dates, totals), or can lose work.
- **Major** — the user hesitates, guesses, or needs to try twice; most new users would trip on it.
- **Minor** — polish; noticeable, but it doesn't change whether or how fast the task gets done.

Mark each one **in the change** (introduced or touched by the diff, or on the screen you were asked to review) or **pre-existing** (elsewhere, already there).

## 4. Fix (fix mode only)

Fix every **blocker** and **major** that is **in the change**. Fix a **minor** only when it is a one-line change (a label, a string, a missing unit). Leave pre-existing findings unfixed: report them, so this PR stays about its task.

How to decide the fix:

- **Smallest change that removes the confusion**, in this order of preference: better wording, then a visual-hierarchy change, then showing something that was hidden, then adding a hint. A new component, step or flow is the last resort.
- **Reuse the app's own patterns and components** (its empty states, toasts, confirmations, button styles, copy tone and language). Fix in the design system's terms, never with one-off styles.
- **Copy follows the app's language and i18n setup**: change every locale the app ships, or add the keys the way the repo does it.
- **Don't change product decisions** (what the feature does, which data it shows, pricing, permissions) and don't add features. When the right fix is one of those, report it as a proposal instead.
- **Keep the diff small.** Check `git diff --shortstat` before and after; if the UX fixes grew the change meaningfully, stop and report instead of going on (inside `orchestrate`, ask with your status line).
- **Verify each fix in the browser**: re-run the step of the walkthrough that failed, headless, and keep a before/after screenshot of each visible fix for the PR.

## 5. Report

Lead with a one-line verdict: could a new user complete the tasks from step 1 without help?

Then the findings, blockers first, each with:

- **Where**: screen or route, and `file:line` when you know it.
- **What the new user sees and thinks**, in their words (from the walkthrough when it came from there).
- **Why it's a problem**: the checklist point.
- **Fix**: what you changed (fix mode), or what you propose.
- Severity, and in the change or pre-existing.

End with what you deliberately left alone and why, the proposals that need a product decision, and the screenshot paths. In fix mode, also list the files you changed.
