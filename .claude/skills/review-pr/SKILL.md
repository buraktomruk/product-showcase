---
name: review-pr
description: Independently review an exact PR candidate for correctness and release risk.
---

# review-pr

Read the repository's AGENTS.md and preserve its stricter rules.

Read base/head and changed files; examine concurrency, data ownership, errors, regressions and test assertions. Report actionable findings with paths, reproduction and severity. Recheck updated SHA. Do not approve based on test counts alone or mutate the reviewed branch without authorization.
