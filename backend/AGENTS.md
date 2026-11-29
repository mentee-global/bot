# Backend Agents

FastAPI service for the Mentee bot. Sister project: `../frontend` (TanStack Start, React 19).

## Stack

- Python 3.13 or later (`.venv/`, managed by [uv](https://docs.astral.sh/uv/))
- FastAPI 0.141 (`[standard]` extra — pulls in `fastapi-cli` + `uvicorn[standard]`)
- Pydantic 2.13 + `pydantic-settings`; Pydantic AI 2.x
- httpx 0.28
- ruff (dev)

Dependencies are declared in `pyproject.toml` and locked in `uv.lock`. Use `uv add <pkg>` / `uv sync` — don't `pip install` into the venv.

## Running

Either activate the venv once and run tools directly, or prefix each command with `uv run`.

**With venv activated** (`source .venv/bin/activate`):

```bash
fastapi dev app/main.py --port 8001       # FastAPI CLI (reload on)
uvicorn app.main:app --reload --port 8001 # Uvicorn directly
ruff check .
```

**Without activating** (uv manages the venv per-command):

```bash
uv run fastapi dev app/main.py --port 8001
uv run uvicorn app.main:app --reload --port 8001
uv run ruff check .
```

`fastapi dev` and `uvicorn --reload` are equivalent for local dev; `fastapi dev` wraps uvicorn with sensible defaults. Use `fastapi run` (no reload) for production-like mode.

## Architecture

Hexagonal-lite: the service layer talks to abstract ports, so implementations swap without touching routes.

- `app/agents/base.py::AgentPort` — swap `MockAgent` for OpenAI / pydantic-ai / Perplexity.
- `app/services/thread_store.py::ThreadStore` — swap in-memory for Postgres / Mongo.
- `app/api/routes/auth.py` — `MenteeOAuthClient` in `app/auth/oauth_client.py` uses the `MENTEE_OAUTH_*` settings. `GET /api/auth/login` redirects to the MENTEE authorize URL or directly to the frontend if the HttpOnly session cookie identifies a session that is still fresh. `GET /api/auth/callback` exchanges the authorization code, sets the HttpOnly session cookie (default name `mentee_session`), and redirects to the frontend. OAuth failures redirect to `{frontend}/auth/error`. The auth router also serves `GET /api/auth/me` and `POST /api/auth/logout`. Another organization needs to adapt the integration to its own OAuth provider.
- `app/api/deps.py` — process-wide singletons for store / agent / service / sessions, plus `require_session` / `optional_session` cookie dependencies.

Session auth uses an HttpOnly `mentee_session` cookie (`SESSION_COOKIE`) set by `GET /api/auth/callback`. Route handlers take `Annotated[str, Depends(require_session)]` to gate access.

See `README.md` for the full layout.

## Library Agent Skills

FastAPI ships an official agent skill bundled with the package (see [https://tiangolo.com/ideas/library-agent-skills/](https://tiangolo.com/ideas/library-agent-skills/)). Read and follow it when writing or refactoring FastAPI / Pydantic code:

- `.venv/lib/python3.14/site-packages/fastapi/.agents/skills/fastapi/SKILL.md` — main skill (CLI, app structure, routers, dependencies, Pydantic patterns)
- `.venv/lib/python3.14/site-packages/fastapi/.agents/skills/fastapi/references/dependencies.md` — dependency injection patterns
- `.venv/lib/python3.14/site-packages/fastapi/.agents/skills/fastapi/references/streaming.md` — streaming responses
- `.venv/lib/python3.14/site-packages/fastapi/.agents/skills/fastapi/references/other-tools.md` — companion tooling

This backend also vendors the Pydantic AI agent-building skill from `pydantic/skills`; read it before replacing or extending the mock agent with Pydantic AI:

- `.agents/skills/building-pydantic-ai-agents/SKILL.md` — agents, tools, structured output, streaming, testing, capabilities, hooks, and multi-agent patterns
- `.agents/skills/building-pydantic-ai-agents/references/` — focused references for implementation details

Re-read the skill after upgrading FastAPI, since it is versioned with the installed package.

## Conventions

- All request / response bodies are Pydantic `BaseModel`s under `app/domain/` or defined locally in the route module.
- Routers mount under `/api/<resource>` (except `/health`).
- Dependencies injected via `Annotated[..., Depends(...)]` — see `app/api/routes/chat.py`.
