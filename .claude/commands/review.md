---
description: Review the current diff for correctness, test quality, and spec compliance
allowed-tools: Glob, Grep, Read
---

Review the staged/unstaged diff against the linked spec section. Check:

1. **Spec compliance** — does the code satisfy the acceptance criteria in `specs/sage-submission-ingestion/spec.md`?
2. **Correctness** — logic bugs, off-by-one errors, unhandled edge cases
3. **Test quality** — are tests pinning MODEL_MODE=mock? Any vanity assertions? Any tests that only cover the happy path?
4. **Security** — no secrets in code or config; no SQL injection; no error leakage in gateway responses
5. **Conventions** — branch naming, commit footer, migration is timestamped and additive

Output findings as a short bulleted list. Flag blockers (must fix before merge) separately from suggestions.
