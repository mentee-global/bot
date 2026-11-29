# Mentee Bot

Bot for the [menteeglobal.org](https://menteeglobal.org) platform. It guides platform mentees toward educational and scholarship opportunities and supports them through their learning journey.

## Structure

This is a monorepo with two independent projects — no root-level package manager or build orchestrator. `cd` into the relevant subproject before running any commands.

- [`backend/`](./backend) — FastAPI service (Python 3.13 or later)
- [`frontend/`](./frontend) — TanStack Start app (React 19, Vite, Tailwind 4)

See [`backend/README.md`](./backend/README.md) and [`frontend/README.md`](./frontend/README.md) for project details.

<img width="1216" height="809" alt="MENTEE Bot chat signed in as Juan Mentee, with the conversation list on the left. The user asks “Find scholarships that fit my profile” and the mentor lists Chevening Scholarships (UK) and DAAD Scholarships (Germany)." src="https://github.com/user-attachments/assets/98675a9f-8d51-4541-85e9-3a7b8167b2bd" />

## Local setup

A clone alone is insufficient. The backend is an OAuth client of the MENTEE platform and needs a registered client for sign-in. Another organization needs to adapt the backend OAuth integration to its own provider and update the `MENTEE_OAUTH_*` settings. Startup requires a reachable OAuth issuer and a Postgres database with current migrations. A full setup uses S3-compatible storage for uploads and provider keys for the real agent.

From the repository root, install the backend with uv and copy [`backend/.env.example`](./backend/.env.example).

```bash
cd backend
uv sync
cp .env.example .env
```

Set the values below in `backend/.env` before running the migrations and starting the backend.

| Variables | Purpose |
| --- | --- |
| `ENVIRONMENT`, `FRONTEND_URL`, `CORS_ORIGINS` | Deployment mode, frontend base URL, and allowed browser origins. |
| `MENTEE_OAUTH_ISSUER`, `MENTEE_OAUTH_CLIENT_ID`, `MENTEE_OAUTH_CLIENT_SECRET`, `MENTEE_OAUTH_REDIRECT_URI`, `MENTEE_OAUTH_SCOPES` | OAuth issuer, registered client ID and secret, callback URL, and requested scopes. The client secret has no default and must be set. |
| `DATABASE_URL` | Postgres connection URL using the `postgresql+asyncpg://` scheme. |
| `SESSION_SECRET` | Required Fernet key for session encryption. Use the generation command in the example file. |
| `SESSION_COOKIE_NAME`, `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_SAMESITE`, `SESSION_MAX_AGE_SECONDS` | Session cookie name, HTTPS-only flag, SameSite policy, and lifetime in seconds. |
| `OAUTH_STATE_TTL_SECONDS` | Lifetime of transient OAuth state. |
| `STORE_IMPL` | Thread storage. Defaults to `memory`, with `postgres` available for persistence. |
| `BLOB_STORE_IMPL` | Upload storage. Defaults to `s3`. For an ephemeral local trial, use `disk` with `ENVIRONMENT=local`. |
| `AWS_S3_BUCKET_NAME`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Bucket name and credentials required at startup in S3 mode. |
| `AWS_ENDPOINT_URL`, `AWS_DEFAULT_REGION`, `AWS_S3_URL_STYLE` | S3-compatible endpoint, signing region, and bucket addressing style. Addressing defaults to `virtual`. |
| `AGENT_IMPL`, `OPENAI_API_KEY`, `PERPLEXITY_API_KEY` | Defaults to `mock`, which needs no provider keys. Set `AGENT_IMPL=mentee` with an OpenAI key for the real agent. A Perplexity key enables its Perplexity integration. A blank `OPENAI_API_KEY=` is still set; comment the line out if you are not using OpenAI. |
| `OPENAI_ADMIN_API_KEY` | Optional admin-scoped key for fetching OpenAI organization costs. |
| `AGENT_MODEL`, `PERPLEXITY_MODEL` | OpenAI and Perplexity model names. |
| `AGENT_REQUEST_TIMEOUT_S`, `AGENT_REQUEST_LIMIT`, `AGENT_TOTAL_TOKENS_LIMIT`, `AGENT_ENABLE_WEB_SEARCH` | Request timeout in seconds, request and token limits, and web search toggle. |
| `LOGFIRE_TOKEN`, `LOGFIRE_SERVICE_NAME` | Optional token for cloud tracing and the service name attached to traces. |
| `POSTHOG_API_KEY`, `POSTHOG_HOST` | Optional server-side analytics key and ingestion host. |

```bash
uv run alembic upgrade head
uv run uvicorn app.main:app --reload --port 8001
```

The backend runs at http://localhost:8001. In a separate terminal, start from the repository root and use pnpm 11.1.1 to install the frontend.

```bash
cd frontend
pnpm install
cp .env.example .env.local
pnpm dev
```

The frontend runs at http://localhost:3001. In [`frontend/.env.example`](./frontend/.env.example), `VITE_API_URL` sets the backend base URL and defaults to `http://localhost:8001`. Set `VITE_AGENT_STREAM` to `false` to use the non-streaming chat endpoint. The frontend also supports optional `VITE_POSTHOG_KEY` for analytics and `VITE_POSTHOG_HOST` for a custom ingestion host.

## License

The code is available under the [MIT License](./LICENSE). Reuse of the MENTEE name, logo, or program materials requires permission from MENTEE Global.
