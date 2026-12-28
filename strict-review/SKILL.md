---
name: strict-review
description: Strictly review changes for correctness, tests, types, warnings, and dead code. Use when asked for a strict review.
disable-model-invocation: true
---

# Strict review

Load `ponytail-review` for review scope and priorities, and `caveman-review` for concise, actionable findings. Follow project-specific review rules.

Run applicable full tests, type or compilation checks, and lint or warning checks across relevant packages and targets. Report failures and checks that were unavailable or incomplete; never claim unrun checks passed.

Find confirmed dead code, accounting for public APIs, dynamic use, feature flags, and platform-specific code. Report removal recommendations; do not change any code or project files.

Output a report using `ponytail-review`'s structure. Keep findings concise, with file and line references, concrete consequences, and the smallest fix. Summarize verification and unchecked items.
