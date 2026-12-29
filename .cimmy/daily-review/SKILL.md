---
name: Daily review
enabled: true
mode: report
timezone: UTC
timeout_minutes: 30
notify: findings
outputs:
  report: report.md
---

Review Syraa, in `/work/repo`, for architecture problems. Skip style, naming and "add more tests".

See how the apps and packages fit together, then trace one or two important paths, like a chat turn or a file being ingested. Look for:

- packages reaching into layers they shouldn't, or internals leaking to the client
- the same thing owned in two places
- queue, database or tool contracts that can drift, especially between Node and Python
- one failure taking down more than it should
- missing user or tenant checks
- connections, startup order or long-lived handles that will hurt in production

Report the strongest eight at most. Give each one these labels, because Cimmy formats them: `**Severity:**` (high, medium or low), `**Where:**`, `**Issue:**`, `**Why it matters:**` and `**Suggestion:**`. Add what looks sound and what you didn't check. If nothing important is wrong, say so.

Write only to `/work/out/report.md`. Don't change the repo, push, or print secrets.
