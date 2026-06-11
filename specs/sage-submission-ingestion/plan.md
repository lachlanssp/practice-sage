# SAGE Submission Ingestion — Build Plan

**Status:** Approved  
**Created:** 2026-06-12

## Build Order

Backend → Gateway → Schema → Frontend → Verify

---

## Phase 1: Stack setup

1. Create `temporal/requirements.txt` (known Dockerfile fix — template ships `pyproject.toml` only)
2. Copy `.env.example` → `.env`; extend `.env` with `MODEL_MODE`, `AZURE_OPENAI_*`, `VITE_GATEWAY_URL`
3. Add `extra_hosts: host-gateway` to `temporal-worker` service in `docker-compose.yml` (worker→Supabase network fix)
4. Bring up compose stack: `docker compose up -d --build`
5. Start full Supabase: `supabase start --workdir .`
6. Verify: Temporal UI `:8080`, frontend `:3000`, worker polling task queue, 6 core tables in Studio

---

## Phase 2: Plan + ADR (this file + ADR-001)

---

## Phase 3: Backend

### config.py
- Add: `model_mode` (default `mock`), `azure_openai_endpoint`, `azure_openai_api_key`, `azure_openai_deployment`, `azure_openai_api_version`, `supabase_db_url` (default `postgresql://postgres:postgres@host.docker.internal:54322/postgres`), `recommendation_confidence_threshold` (default `0.75`)

### model_client.py (new file `temporal/src/model_client.py`)
- `call_model(system_prompt, user_prompt) -> str`
- `mock` mode: deterministic output dict keyed by a hash of the prompt; `asyncio.sleep(1.5–2.5s)` for realism
- `azure` mode: `httpx.AsyncClient` → Azure OpenAI chat-completions; normalise endpoint to `scheme://host`

### Agent activities (`temporal/src/activities/submission_agents.py`)
Three async activities, each does one model call:
- `clause_analysis_agent(submission_text: str) -> dict` — returns `{flagged_clauses, risk_level, rationale, lines[]}`
- `appetite_check_agent(class_of_business: str, sum_insured: float, geography: str, occupation: str) -> dict` — returns `{in_appetite, match_score, flags, rationale, lines[]}`
- `loss_pattern_agent(loss_history_text: str) -> dict` — returns `{loss_score, trend, flags, rationale, lines[]}`

Each activity builds its result as it "thinks" — appends reasoning lines progressively to the workflow state via a side-channel update pattern (lines pre-built in mock; streamed in azure mode via a mutable list passed by ref via workflow query).

### Persistence activities (`temporal/src/activities/submission_persistence.py`)
Sync activities (run in ThreadPoolExecutor) — all wrapped in `try/except` (best-effort):
- `persist_submission(workflow_id, payload_json) -> str` — creates entity + entity_version; returns entity UUID
- `persist_agent_result(entity_id, fact_type_key, score, metadata_json)` — upserts to `entity_facts`
- `persist_audit_event(entity_id, agent_name, line, phase)` — inserts to `time_series_points` (uses `agent_audit` fact_type, `data_payload` column)
- `persist_recommendation(entity_id, recommendation, confidence, path_taken)` — upserts `recommendation_outcome` fact + final audit event

### Workflow (`temporal/src/workflows/submission/submission_workflow.py`)
`SubmissionIngestionWorkflow`:
- `@workflow.run` — deterministic body:
  1. Persist submission (activity call by string name)
  2. `asyncio.gather` three agent activities (by string name)
  3. Persist agent results + audit lines
  4. Synthesize: weighted blend → recommendation + confidence
  5. If `confidence < threshold`: set state to `awaiting_decision`, `workflow.wait_condition(..., timeout=timedelta(hours=1))`; auto-resolve on timeout as REFER
  6. Persist final recommendation
- `@workflow.query("get_state")` — returns live `WorkflowState` dataclass
- `@workflow.signal("underwriter_decision")` — accepts `{accepted: bool, decided_by: str, override_note: str}`

### worker.py
Register `SubmissionIngestionWorkflow` + all 7 activities. Sync persistence activities use `ThreadPoolExecutor`.

---

## Phase 4: Gateway + schema

### api.py (new `temporal/src/api.py`)
FastAPI app:
- `POST /submission` — validate body (reject empty → 400, >50KB → 413); start workflow; return `{workflow_id}`
- `GET /submission/{workflow_id}` — query workflow state; mask internal errors
- `POST /submission/{workflow_id}/decision` — signal; return 409 if not `awaiting_decision`
- `GET /healthz`

### docker-compose.yml
Add `api` service: same image as `temporal-worker`, `command: uvicorn src.api:app`, port `8001:8001`, `extra_hosts: host-gateway`, env passthrough.

### Supabase migration
`supabase/migrations/20260612090000_sage_fact_types.sql` — inserts 6 fact_type rows: `clause_risk_score`, `appetite_match_score`, `loss_pattern_score`, `recommendation_confidence`, `recommendation_outcome`, `agent_audit`.

---

## Phase 5: Frontend

### `/submission` route (`frontend/src/routes/submission.tsx`)
TanStack file-route. Layout:
1. Submission form (insured_name, class_of_business, sum_insured, geography, occupation, loss_history) + "Load Sample" + "Analyse" buttons
2. Three agent cards (clause, appetite, loss) — each shows status badge + streaming lines + result
3. Recommendation panel (outcome badge, confidence %, drivers, Accept/Override if awaiting)
4. Audit trail list

Polling: `GET /submission/{id}` every 750ms while status ≠ terminal.

### `__root.tsx`
Add sidebar link "SAGE" → `/submission`.

### `.env` / compose
`VITE_GATEWAY_URL=http://localhost:8001` in `.env`; pass to `frontend` service in compose.

---

## Phase 6: Verify (mock mode)

1. `docker compose up -d --build` (rebuild with new services)
2. Submit sample → watch 3 agent cards run concurrently
3. Confirm auto-path (BIND/REFER/DECLINE) + human-override path (forced low-confidence)
4. Confirm rows in Supabase Studio: entity, entity_version, 4 entity_facts, time_series_points audit rows
5. Confirm workflow run in Temporal UI

## Determinism constraints

- No `datetime.now()`, `random`, or I/O in workflow body — all in activities
- Call all activities by string name (`workflow.execute_activity("name", ...)`) to avoid sandbox import issues
- Synthesis function is pure Python math — no activity calls

## Where the model call sits

```
Workflow body (deterministic)
  └─ execute_activity("clause_analysis_agent", ...)   ← model call lives here
  └─ execute_activity("appetite_check_agent", ...)    ← model call lives here
  └─ execute_activity("loss_pattern_agent", ...)      ← model call lives here
  └─ synthesize(results)                              ← pure math, in workflow body
```
