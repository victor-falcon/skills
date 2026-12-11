---
name: sentry-logs
description: Autonomous loop — on each run, scan Sentry logs for errors or wrong behavior and notify me with the relevant details
argument-hint: (run with /loop, e.g. `/loop 2h /sentry-logs`)
---

Review the Sentry logs since the last run, looking for possible errors or wrong behavior.

Check logs, not issues (issues belong to `/sentry-issues`).

If you find something, **notify me** of what's happening with the relevant details: what the error is, where it happens, how often, when it started, and anything else useful to understand it. Don't fix anything — just report.

If nothing noteworthy comes up, stay quiet until the next run.
