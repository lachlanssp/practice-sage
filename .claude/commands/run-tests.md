---
description: Run the test pyramid (unit + integration + gateway) inside Docker
allowed-tools: Bash, PowerShell
---

Run the unit, integration, and gateway-unit tests in a one-off container. No host Python needed.

```powershell
docker compose --project-directory . -f docker-compose.yml -f docker-compose.dev.yml run --rm --no-deps temporal-worker sh -lc "pip install -q -r requirements-dev.txt && python -m pytest tests/test_unit_logic.py tests/test_workflow_integration.py tests/test_gateway_unit.py -q"
```

Report any failures with the full pytest output. If all pass, confirm green.
