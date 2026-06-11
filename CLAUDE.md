# SAGE — Project rules for Claude Code

## Build flow (always)
- Spec-Driven Development: spec → plan → ADR → execute → verify. Get human sign-off
  on the spec BEFORE writing code.
- Agentic features: orchestrate via a Temporal workflow (deterministic — I/O only in
  activities), model calls behind MODEL_MODE=mock|azure, a FastAPI gateway bridges the
  browser, persist to the Supabase entity model.

## Testing (always)
- Maintain the pyramid: unit (pure logic) + integration (Temporal time-skipping, mocked
  activities) + e2e (live gateway).
- Tests MUST pin MODEL_MODE=mock (autouse monkeypatch) — never depend on ambient .env.
- New behaviour ships with tests; run a second-AI review + an exploratory pass before merge.

## Conventions
- Windows: use `docker compose` directly (no make/pnpm). Worker→Supabase via
  host.docker.internal:54322.
- time_series_points uses `data_payload` column and a non-null fact_type_id.
- Don't edit shipped migrations — add a new timestamped migration.
- Secrets live in env / GitHub Actions secrets only — NEVER in code, CLAUDE.md, or
  committed settings.

## Git / PR
- Branch off origin/main; keep PRs small and independent; never commit to main directly.
- Branch naming: feat/<slug>, fix/<slug>, chore/<slug>, pipeline/<issue>-<slug>.
- main is protected: PRs require 1 review + the "test" CI check to pass.
- Every PR uses .github/PULL_REQUEST_TEMPLATE.md — check all boxes before requesting review.
- spec-approved label: tech lead only. It is the first human gate for pipeline issues.
- Commit footer: Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>

## Reference (load on demand)
@docs/AI-Accelerator-Build-Playbook.md
