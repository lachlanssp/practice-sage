# ADR-001: Workflow Shape and Model Hosting for SAGE Submission Ingestion

**Status:** Accepted  
**Date:** 2026-06-12  
**Deciders:** Lachlan Nelder  
**Technical Story:** SAGE Submission Ingestion spec — closes PM gap "gen AI layer not visible"

## Context

SAGE needs to take an insurance submission, run multi-agent analysis (clause risk, appetite check, loss patterns), and produce an auditable recommendation. The key constraints are:

1. The feature must touch the database, show on screen, and do its thinking through a model call (accelerator rule).
2. The browser cannot speak Temporal gRPC directly.
3. Demo reliability is critical — the feature must work with zero external dependencies for the pitch.
4. Multiple agents must visibly run concurrently to demonstrate agentic orchestration.
5. Human-in-the-loop is required for borderline recommendations.

## Decision

**Use a Temporal workflow as the orchestrator** with three concurrent agent activities, a FastAPI gateway for browser access, Azure OpenAI as the model backend (with a deterministic mock mode), and the Supabase generic entity model for persistence.

Specifically:
- `SubmissionIngestionWorkflow` is the single orchestrator. It is deterministic: no I/O, clock, or randomness in the body. All side effects live in activities.
- Three agent activities run via `asyncio.gather` — true concurrency, not sequential.
- Activities are called by string name to avoid importing activity modules into the deterministic sandbox.
- `model_client.py` provides a `MODEL_MODE=mock|azure` switch. The switch is the only change needed to go from demo to live AI.
- The FastAPI gateway exposes three endpoints (start / query / signal) so the browser can control the workflow.
- Human-in-the-loop uses `@workflow.signal` + `workflow.wait_condition` with a 1-hour timeout, mirroring the template's `ApprovalWorkflow`.
- Persistence is best-effort (try/except) so a DB hiccup never kills the demo.

## Consequences

### Positive

- Temporal's event-sourcing gives us workflow replay, visibility in the Temporal UI, and non-determinism errors as a compile-time-style safety net.
- `MODEL_MODE=mock` means the demo is fully offline; `MODEL_MODE=azure` requires only an env-var flip — no code change.
- The gateway's query endpoint returns live workflow state, enabling real-time streaming UI without WebSockets.
- The audit trail is a side effect of how Temporal records activity inputs/outputs — plus our explicit `time_series_points` writes.

### Negative

- The browser→gateway→Temporal→worker hop adds latency (~750ms polling feels fine for a demo, would need WebSockets for production).
- Temporal's determinism constraint means reasoning about "what can go in the workflow body" vs. "what must be an activity" is a constant discipline.
- A full Supabase CLI stack + Temporal compose stack is heavier than a simple REST backend — worth it for the demo, overkill for production.

### Neutral

- The generic entity model (`entities`, `entity_facts`, `time_series_points`) requires a new migration for SAGE-specific `fact_types` but no schema changes to shipped tables.

## Options Considered

### Option 1: Temporal workflow + FastAPI gateway (chosen)
- **Pros:** True concurrency via `asyncio.gather`; human-in-the-loop via signals; full audit trail in Temporal UI + Supabase; `mock|azure` toggle; matches accelerator rule exactly.
- **Cons:** Heavier stack; determinism discipline required; polling latency.

### Option 2: Direct FastAPI orchestration (no Temporal)
- **Pros:** Simpler stack; easier to debug locally.
- **Cons:** Loses Temporal UI visibility (no concurrency demo); no built-in human-in-the-loop; no replay/audit; breaks the accelerator rule ("real thinking through a Temporal workflow").

### Option 3: Supabase Edge Functions as the orchestrator
- **Pros:** Serverless; no extra infra.
- **Cons:** No long-running workflow support; no signal/query pattern; hard to demo concurrency; no Temporal UI.

## Related Decisions

- See `spec.md` — synthesis logic (weighted blend, thresholds, veto) is defined there and implemented as pure deterministic Python in the workflow body (not an activity, not a model call).

## Notes

- The `MODEL_MODE` env var is read at settings load time via `pydantic-settings`. It must be overridden in tests via `monkeypatch` of `settings.model_mode` to pin mock mode — do NOT rely on the ambient `.env` value in tests (it will flake when `.env` has `MODEL_MODE=azure`).
- Azure endpoint must be normalised to `scheme://host` before passing to the OpenAI SDK — users often paste the full portal URL including path.
