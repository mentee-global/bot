# Backend

FastAPI service for the Mentee bot.

## Stack

- Python 3.13 or later, as declared in `pyproject.toml`
- FastAPI 0.141.1 and Uvicorn 0.54.0
- Pydantic 2.13.5 and `pydantic-settings` 2.15.0
- Dependencies managed with [uv](https://docs.astral.sh/uv/) and pinned in `uv.lock`

## Setup

```bash
uv sync
cp .env.example .env
```

Configure `.env` using the [root README](../README.md#local-setup). Startup needs a reachable MENTEE OAuth issuer and a Postgres database. Set `DATABASE_URL` using the `postgresql+asyncpg://` scheme, then apply migrations before running the service. Startup checks the database's Alembic revision and refuses to start if it differs from the migration head.

```bash
uv run alembic upgrade head
```

## Running

```bash
uv run uvicorn app.main:app --reload --port 8001
```

The app runs at http://localhost:8001 with interactive docs at `/docs`.

## Linting

```bash
uv run ruff check .
```

## Authentication and implementations

`MenteeOAuthClient` in `app/auth/oauth_client.py` uses the `MENTEE_OAUTH_*` settings. The auth router serves `/api/auth/login`, `/api/auth/callback`, `/api/auth/me`, and `/api/auth/logout`. Another organization needs to adapt the integration to its own OAuth provider.

- `STORE_IMPL` defaults to `memory`. Use `postgres` for persistent thread and document storage.
- `BLOB_STORE_IMPL` defaults to `s3`, which requires `AWS_S3_BUCKET_NAME`, `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY` to initialize upload storage. Use `disk` only with `ENVIRONMENT=local`.
- `AGENT_IMPL` defaults to `mock`. `MockAgent` needs no provider keys. The `mentee` agent requires `OPENAI_API_KEY` and enables Perplexity integration when `PERPLEXITY_API_KEY` is set.

## Layout

- `app/main.py` creates the FastAPI app and runs startup checks.
- `app/api/` contains dependency wiring and routes for auth, chat, documents, health, me, profile, reports, and admin operations.
- `app/agents/` contains the agent interface and the mock and Mentee implementations.
- `app/auth/` handles OAuth and sessions. `app/core/` holds application settings.
- `app/db/` contains the database engine and Alembic migrations.
- `app/budget/`, `app/documents/`, and `app/reports/` contain their respective feature logic.
- `app/domain/` contains domain models. `app/services/` contains message orchestration and thread stores.
