## What
<!-- one sentence describing the change -->

## Linked issue
Closes #

## Review checklist
- [ ] Matches spec acceptance criteria for the linked issue
- [ ] Tests cover new behaviour (unit + integration at minimum)
- [ ] Tests pin MODEL_MODE=mock — no ambient .env dependency
- [ ] No secrets in code, CLAUDE.md, committed settings, or PR body
- [ ] New migration is timestamped and additive — no edits to shipped migrations
- [ ] Branch was cut from origin/main (not stale local main)
- [ ] CLAUDE.md updated if this introduces a new team convention
