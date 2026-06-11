# SAGE Submission Ingestion Agent — Specification

**Status:** Draft
**Owner:** Lachlan Nelder
**Created:** 2026-06-12
**Last Updated:** 2026-06-12

## Overview

When a broker files a Commercial Lines submission (via a PDF or structured form), a SAGE **orchestrator** spins up three specialist agents that run **concurrently**, then synthesizes their outputs into an underwriting **recommendation** (BIND / REFER / DECLINE / RFI) with a **confidence score**. High-confidence recommendations are surfaced immediately; borderline ones route to an underwriter who can approve or override. Every reasoning step is recorded to a persistent **audit trail**.

The orchestrator is a **Temporal workflow**; each agent is a Temporal **activity** whose "thinking" is a **model call** (Azure OpenAI, with a deterministic mock mode for demos). Results and the audit trail are persisted in **Supabase**, and the run is visualised live in the frontend.

The headline demo moment: **a submission (PDF) goes in, the gen-AI layer is visibly working, and a reasoned recommendation comes out** — closing the PM's core gap.

---

## Goals

- Demonstrate agentic orchestration: one orchestrator dispatching 3 specialist agents concurrently, synthesizing into a single recommendation.
- Make the "gen AI layer visible": each agent's output comes from a model call via a Temporal activity — not a rules engine, not a chatbot.
- Produce an auditable, explainable recommendation: confidence-scored with per-agent rationale and a full reasoning audit trail in the database.
- Show human-in-the-loop: when confidence < 75%, the workflow pauses and waits for an underwriter's override decision (Temporal signal).
- Be demo-reliable: `MODEL_MODE=mock` yields deterministic, realistically-timed output with zero external dependency; `MODEL_MODE=azure` uses the real model.

---

## Non-Goals

- No real PDF OCR — the "submission text" is pre-loaded sample text (or pasted); agents reason over extracted text, not raw pixels.
- No real appetite database integration — the Appetite Check agent uses simulated appetite guidelines baked into its prompt.
- No real loss-database lookup — the Loss Pattern agent reasons over the loss history described in the submission text.
- No authentication / authorization beyond stack defaults.
- Not production hardening (rate limits, PII handling, multi-tenancy) — this is a Day-2 SDD demo feature.
- No premium calculation or binding execution — SAGE recommends; a human or downstream system acts.

---

## User Stories

### As an underwriter, I want to load a submission and watch SAGE analyse it, so that I can see how the recommendation was reached.

**Acceptance Criteria:**
- [ ] An editable submission form shows a pre-loaded sample (insured name, class of business, sum insured, description, prior loss history text).
- [ ] A "Load Sample PDF" button populates the form with a realistic Commercial Lines submission.
- [ ] Clicking "Analyse Submission" starts a workflow run and begins live polling.
- [ ] Three agent cards (Clause Analysis, Appetite Check, Loss Pattern) show live status: `queued → running → done`.
- [ ] The three agents run **concurrently** (their `running` states visibly overlap).
- [ ] Each agent card streams its reasoning line-by-line, then shows a structured result (key signals + one-line rationale).

### As an underwriter, I want a clear recommendation with a confidence score, so that I know whether to bind or escalate.

**Acceptance Criteria:**
- [ ] After all agents complete, a Recommendation panel shows: **BIND**, **REFER**, **DECLINE**, or **RFI** with a confidence %.
- [ ] If confidence < **75%**, the recommendation is **REFER TO UNDERWRITER** and the workflow pauses for a human decision.
- [ ] In the human path, the UI offers **Accept Recommendation** / **Override** buttons; the chosen decision resolves the run.
- [ ] The recommendation panel shows which agent signals drove the outcome (brief explanation).
- [ ] Both the auto-path and human-override path are demonstrable from the sample data.

### As a compliance reviewer, I want every agent step recorded, so that the recommendation is explainable after the fact.

**Acceptance Criteria:**
- [ ] Every streamed agent reasoning line and each agent's structured result is written to the Supabase audit trail with a timestamp and agent name.
- [ ] The submission payload, three agent results, and the final recommendation are persisted and queryable in Supabase Studio.
- [ ] An Audit Trail panel in the UI renders recorded lines in order for the completed run.

---

## Technical Design

### Architecture

```
Frontend (React)  ──HTTP──▶  FastAPI gateway  ──gRPC──▶  Temporal
  - Load sample /            - POST /submission           SubmissionIngestionWorkflow
    edit form                  (start)                      ├─ extract_text_activity (sync)
  - Submit                   - GET  /submission/{id}        ├─ dispatch 3 agents concurrently
  - Poll status                (query live state)           │    • clause_analysis_agent (model)
  - Accept / Override        - POST /submission/{id}        │    • appetite_check_agent  (model)
                               /decision (signal)           │    • loss_pattern_agent    (model)
                                                            ├─ synthesize → recommendation + confidence
                                                            └─ if confidence < 0.75: wait for signal
                                                                 activities persist to Supabase
```

- **Orchestrator** = `SubmissionIngestionWorkflow` (Temporal). Maintains live state (plan, per-agent status + streamed lines, recommendation) exposed via `@workflow.query`; resolved by `@workflow.signal` in the human path.
- **Agents** = three activities, each one model call (Azure or mock). Run via `asyncio.gather` for true concurrency.
- **Model client** = `model_client.py` with `MODEL_MODE=mock|azure`. Mock is deterministic + fixed delays; Azure uses Azure OpenAI chat-completions.
- **Gateway** = new FastAPI service (`api.py`, new compose service on `:8001`) — browsers can't speak Temporal gRPC.

### Agent Designs

| Agent | Input | Model task | Key output fields |
|---|---|---|---|
| **Clause Analysis** | submission text | Identify non-standard/unusual clauses, exclusions, or coverage concerns | `flagged_clauses[]`, `risk_level` (0-1), `rationale` |
| **Appetite Check** | class of business, limits, geography | Check against appetite guidelines; veto if out-of-appetite | `in_appetite` (bool), `match_score` (0-1), `flags[]`, `rationale` |
| **Loss Pattern** | prior loss history text | Assess frequency, severity, trends; flag poor loss history | `loss_score` (0-1, higher = worse), `trend`, `flags[]`, `rationale` |

### Synthesis (deterministic, in workflow body)

```
appetite_weight   = 0.40
clause_weight     = 0.30
loss_weight       = 0.30

overall = appetite_match_score * 0.40
        + (1 - clause_risk_score) * 0.30
        + (1 - loss_score) * 0.30

if in_appetite == False:       → DECLINE (veto, confidence = 0.90)
elif overall >= 0.75:          → BIND    (confidence = overall)
elif overall >= 0.50:          → REFER   (confidence = overall)
else:                          → DECLINE (confidence = 1 - overall)

if any agent flagged "info_needed": → RFI (overrides BIND/REFER)
if confidence < 0.75: route to underwriter signal
```

### Data Model

Uses the generic entity model (new migration for SAGE-specific `fact_types`):

- **Submission** → `entities` (`entity_type = 'submission'`), payload snapshot in `entity_versions.data`.
- **Agent scores** → `entity_facts` (numeric):
  - `clause_risk_score` — 0.0–1.0, from Clause Analysis agent
  - `appetite_match_score` — 0.0–1.0, from Appetite Check agent
  - `loss_pattern_score` — 0.0–1.0 (higher = worse history), from Loss Pattern agent
  - `recommendation_confidence` — 0.0–1.0, final synthesis confidence
- **Audit trail / streamed reasoning** → `time_series_points` (`fact_type_id = agent_audit`; `data_payload = {agent, line, phase}`).
- **Final recommendation** → `entity_facts` (`fact_type = recommendation_outcome`, value = confidence; metadata holds outcome label + path taken).
- New `fact_types` migration seeds: `clause_risk_score`, `appetite_match_score`, `loss_pattern_score`, `recommendation_confidence`, `recommendation_outcome`, `agent_audit`.

### API Design (gateway — `:8001`)

- `POST /submission` — body = submission payload. Returns `{ workflow_id }`. Reject oversized payloads (>50 KB → 413). Reject empty body (400).
- `GET /submission/{workflow_id}` — returns live state: `{ plan, agents: [{name, status, lines[], result}], recommendation }`. Never leak internal tracebacks.
- `POST /submission/{workflow_id}/decision` — body `{ accepted: bool, decided_by, override_note? }`. Sends the underwriter signal. Return 409 if run is not awaiting a decision.
- `GET /healthz` — readiness probe.

### UI/UX Design

Single TanStack route `/submission`. Layout:
1. **Top** — editable submission form (insured name, class of business, sum insured, geography, occupation, prior loss history). "Load Sample PDF" button pre-fills with a realistic submission. "Analyse Submission" button starts the run.
2. **Middle** — three agent cards in a row, each streaming reasoning lines then a result block. Visual concurrency overlap is the demo showpiece.
3. **Bottom left** — Recommendation panel (outcome badge + confidence %, driver signals, Accept / Override when human-routed).
4. **Bottom right** — Audit Trail list (timestamped lines from the database).

Add a sidebar link in `__root.tsx`. Point `VITE_GATEWAY_URL=http://localhost:8001`.

---

## Implementation Plan

### Phase 1: Backend (Temporal + model + persistence)
- [ ] Extend `config.py` with `model_mode`, `azure_openai_*` settings, `supabase_db_url`, confidence threshold.
- [ ] Add `model_client.py` (mock + azure modes, normalise endpoint to scheme://host).
- [ ] Add three agent activities (`clause_analysis_agent`, `appetite_check_agent`, `loss_pattern_agent`).
- [ ] Add sync persistence activities (`persist_submission`, `persist_agent_result`, `persist_audit_event`, `persist_recommendation`).
- [ ] Add `SubmissionIngestionWorkflow` (concurrent dispatch, synthesis, threshold routing, signal path, query).
- [ ] Register workflow + activities in `worker.py`.
- [ ] Create `temporal/requirements.txt` (temporalio, pydantic, pydantic-settings, fastapi, uvicorn, httpx, psycopg[binary]).

### Phase 2: Gateway + schema
- [ ] `api.py` — FastAPI gateway with start/status/signal endpoints + hardening (413, 400, 409, no error leakage).
- [ ] Add `api` service to `docker-compose.yml` (port 8001, `extra_hosts: host-gateway`).
- [ ] New Supabase migration: `fact_types` seed rows for the 6 SAGE fact types.

### Phase 3: Frontend
- [ ] `/submission` route: submission form, 3 agent cards, recommendation panel, audit trail, Accept/Override controls.
- [ ] Sidebar link in `__root.tsx`.
- [ ] `VITE_GATEWAY_URL` env wired in compose.

---

## Testing Strategy

- **Unit** — synthesis math (all branches + boundaries at 0.75, 0.50, veto), mock determinism, endpoint normalisation, empty/oversized input rejection.
- **Integration** — Temporal time-skipping: concurrency completes, auto-path, human-signal path, timeout auto-resolution, agent-error/degraded path.
- **Gateway unit** — TestClient + mocked Temporal client: validation (422), 413, 400, 409, no error leakage.
- **E2E** — live gateway: happy path (auto-BIND) + human-override path.
- **Two-AI loop** — reviewer subagent → `TEST_REVIEW.md`; exploratory subagent → `EXPLORATORY_REPORT.md`; promote findings to regression tests.

---

## Rollout Plan

This is a Day-2 SDD demo feature — no staged production rollout.

1. **Local dev** — bring up the full 10x stack in mock mode; verify end-to-end in the browser.
2. **Azure mode verification** — flip `MODEL_MODE=azure` in `.env`, confirm the real model drives recommendations without any other changes.
3. **Demo** — run in mock mode (zero external dependency); have the Azure key ready to flip live during the pitch if needed.
4. **Pipeline** — once the GitHub repo is set up, the issue-to-merge pipeline handles any follow-on changes (file issue → approve → AI implements → PR → merge).

---

## Metrics & Success Criteria

- A submitted sample produces a reasoned BIND/REFER/DECLINE/RFI recommendation end-to-end in mock mode with no external dependency.
- Agents demonstrably run concurrently (overlapping `running` states).
- Audit trail + submission entity + agent facts + recommendation are present in Supabase Studio after a run.
- Flipping `MODEL_MODE=azure` produces a model-driven recommendation with no frontend/workflow changes.

---

## Dependencies

- Running 10x stack: Temporal + worker, full Supabase (Studio/API/Postgres), frontend.
- Azure OpenAI endpoint + `gpt-5.4` deployment + api-version `2024-10-21` + `AZURE_OPENAI_API_KEY` (for `azure` mode only).
- `temporalio`, `fastapi`, `uvicorn[standard]`, `httpx`, `psycopg[binary]` (to add to worker image).

---

## Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Azure access flaky / blocked in demo | High | Medium | `MODEL_MODE=mock` deterministic fallback; default mock for live demo |
| Worker → Supabase network isolation | High | High (by design) | `host.docker.internal:54322` + `extra_hosts: host-gateway` |
| "Live feel" hard via polling | Medium | Medium | Workflow buffers per-agent lines; UI reveals progressively at ~750 ms |
| Scope creep (real OCR, real appetite DB) | Medium | Medium | Explicit Non-Goals; agents simulate inputs, model does reasoning |
| `time_series_points` insert fails | Medium | Low | Use `data_payload` column (not `data`); `fact_type_id` NOT NULL (use `agent_audit` type) |

---

## Open Questions

- [ ] Azure deployment name + API version confirmed as `gpt-5.4` / `2024-10-21` — verify once key is available.
- [ ] Should the Audit Trail panel auto-refresh from the database after run completes, or only show in-memory streamed lines? (Default: both — show streamed, then persist; on load query DB.)

---

## References

- `Guide_for_agents_using_supabase_template.md` (entity/fact/time-series model)
- `temporal/src/workflows/example/approval_workflow.py` (human-in-the-loop signal/query pattern)
- `C:\Projects\VolarisAccelerator\fnol-10x-stack` (reference implementation)
- ADR-001 (alongside this spec — workflow shape + model hosting)
