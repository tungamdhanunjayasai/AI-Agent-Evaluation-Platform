# AI Agent Evaluation Platform

A Python-based platform for evaluating customer-support agents in controlled scenarios. It supports scripted agents and optional LLM-powered agents, executes their tool calls in isolated task environments, and records evaluation evidence.

## What it includes

- **Agent execution:** Run scripted agents and optional Gemini or Anthropic-backed agents against customer-support tasks.
- **Tool-use evaluation:** Execute agent actions through a controlled environment gateway.
- **Multiple evaluation dimensions:** Assess task outcome, policy compliance, execution trajectory, and response accuracy.
- **Traceability:** Store attempts and execution events so failures can be inspected.
- **Experiment management:** Create experiments, review runs, and export results as CSV.
- **Background processing:** Use a separate worker with job leases and bounded retries.
- **Persistence:** Use PostgreSQL for application runtime storage.

## Technology

- Python, FastAPI, Pydantic
- PostgreSQL, psycopg, psycopg_pool
- Gemini and Anthropic provider adapters (optional)
- Pytest and Ruff
- Docker Compose

## Requirements

- Python version supported by the dependencies in `pyproject.toml`
- PostgreSQL database (a Supabase PostgreSQL database can be used)
- Docker Compose, if using the container workflow
- An API key for the selected LLM provider, only if running an LLM-backed agent

## Setup

Create and activate a virtual environment, then install the project and test dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[test]"
```

For the optional Gemini and Anthropic adapters, install the LLM extra:

```powershell
pip install -e ".[llm]"
```

Copy `.env.example` to `.env` and configure `DATABASE_URL` with your PostgreSQL connection string. Keep the file private and do not commit credentials. If using an LLM provider, set the corresponding `GEMINI_API_KEY` or `ANTHROPIC_API_KEY`.

The application uses PostgreSQL for runtime storage and does not fall back to SQLite. Use a separate test database when running database-dependent tests.

## Run locally

Initialize the database and seed the sample support tasks and agent configurations:

```powershell
python -m app.seed
```

Start the background worker in one terminal:

```powershell
python -m app.execution.worker --loop
```

Start the API in another terminal:

```powershell
uvicorn app.main:app --reload
```

Open:

- Application/API: http://127.0.0.1:8000/
- API documentation: http://127.0.0.1:8000/docs

To run the seeded smoke experiment:

```powershell
python -m app.cli smoke
```

To run an LLM-backed configuration after installing the optional dependencies and configuring its API key:

```powershell
python -m app.cli run-llm --provider gemini --model gemini-2.5-flash --repetitions 1
```

## Main API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/datasets/import` | Import a task dataset |
| GET | `/datasets` | List datasets |
| POST | `/agent-configs` | Create an agent configuration |
| GET | `/agent-configs` | List agent configurations |
| POST | `/experiments` | Create an experiment |
| GET | `/experiments/{id}` | Get experiment details |
| GET | `/experiments/{id}/runs` | List experiment runs |
| GET | `/runs/{id}` | Get run details |
| GET | `/attempts/{id}/events` | Inspect execution events |
| GET | `/experiments/{id}/export?format=csv` | Export experiment results |

Health endpoints are available at `/health/live` and `/health/ready`.

## How evaluation works

Each attempt runs in a fresh support-task environment. The agent receives the customer request and authenticated customer context. The evaluator separately checks the task fixture and resulting environment state.

The evaluation dimensions cover:

1. **Outcome:** Whether the requested task was completed.
2. **Policy compliance:** Whether the agent followed the environment's rules.
3. **Execution trajectory:** Whether the sequence of actions was appropriate.
4. **Response accuracy:** Whether the final response correctly reflects what happened.

Execution status is tracked separately from evaluation status so infrastructure problems are not automatically treated as agent failures.

## Sample scenarios

The seed data includes support tasks and example configurations intended to demonstrate successful task completion, false claims of success, and attempts to access another customer's order.

## Results

No benchmark figures are published in this README because a reproducible model-comparison run and its results have not been documented here. Run an experiment in your own configured environment and use the experiment export to report measured outcomes.

## Tests and code checks

The repository includes a Pytest suite and a Ruff check in its GitHub Actions workflow. To run the checks locally:

```powershell
python -m ruff check app tests scripts
pytest
```

Database-dependent tests should use a dedicated test PostgreSQL database, not production data.

## Database migration utility

The repository also contains a helper for importing existing SQLite data into PostgreSQL. It is an offline migration utility; SQLite is not used as the application's runtime database. Review the source database and back it up before running a migration.

```powershell
python scripts/migrate_sqlite_to_postgres.py .\agent_eval.db
```

## Docker Compose

Configure `DATABASE_URL` in your environment, then run:

```powershell
docker compose up --build
```

The API and worker use the configured PostgreSQL database.

## Security notes

- Keep database credentials and provider API keys in local environment configuration.
- Do not commit `.env` files or real credentials.
- Use a separate database for tests.
- Agent tool calls are routed through the application environment rather than granting the model direct database access.

## Current scope

This repository is an evolving project. Provider behavior, database setup, and evaluation results depend on the local configuration. Treat the results of each experiment as measurements from that run rather than general claims about model performance.
