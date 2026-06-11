# SAGE — Smart Automated Guidance Engine

AI underwriting agent for SSP Commercial Lines. Reads insurance submissions, runs concurrent specialist agents, and produces an auditable BIND / REFER / DECLINE / RFI recommendation.

## Stack

- **Orchestration:** Temporal (Python worker)
- **API gateway:** FastAPI (`:8001`)
- **Frontend:** React + Vite + TanStack Router + shadcn/ui (`:3000`)
- **Database:** Supabase (Postgres `:54322`, Studio `:54323`, API `:54321`)
- **Model:** Azure OpenAI `gpt-5.4` — switchable via `MODEL_MODE=mock|azure`

## Quick start

```powershell
# 1. Copy env
Copy-Item .env.example .env   # add AZURE_OPENAI_API_KEY if using azure mode

# 2. Start containers (Windows / Rancher Desktop — no make/pnpm)
docker compose up -d --build

# 3. Start full Supabase (separate CLI stack)
supabase start --workdir .
```

Services once up:

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Temporal UI | http://localhost:8080 |
| Gateway | http://localhost:8001/healthz |
| Supabase Studio | http://localhost:54323 |

## Development

See `specs/sage-submission-ingestion/` for the feature spec, plan, and ADR.

## Contributing

All work goes through a PR — never commit directly to `main`.  
See `.github/PULL_REQUEST_TEMPLATE.md` for the review checklist.

Branch naming: `feat/<slug>` · `fix/<slug>` · `chore/<slug>` · `pipeline/<issue>-<slug>`
