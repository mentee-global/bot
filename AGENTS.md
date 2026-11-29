# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## Project

Mentee Bot for the **menteeglobal.org** platform. Its purpose is to guide platform mentees toward educational and scholarship opportunities and to support them through their learning journey.

## Repository Layout

The workspace is split into two independent projects — there is no root-level git, package manager, or build orchestrator. `cd` into the relevant subproject before running any commands.

- `backend/` — FastAPI service (Python 3.13 or later, uv). See `backend/AGENTS.md`.
- `frontend/` — React + TanStack Start app. See `frontend/AGENTS.md` (also contains the TanStack skill-mapping table).

## Cross-cutting Architecture

- **Auth**: `MenteeOAuthClient` in `app/auth/oauth_client.py` uses the `MENTEE_OAUTH_*` settings. `GET /api/auth/login` redirects to the MENTEE authorize URL or directly to the frontend if the HttpOnly session cookie identifies a session that is still fresh. `GET /api/auth/callback` exchanges the authorization code, sets the HttpOnly session cookie (default name `mentee_session`), and redirects to the frontend. OAuth failures redirect to `{frontend}/auth/error`. The auth router also serves `GET /api/auth/me` and `POST /api/auth/logout`. Another organization needs to adapt the integration to its own OAuth provider.
- **Transport**: frontend uses `fetch` with `credentials: 'include'`; backend CORS allows `allow_credentials=True` against `cors_origins` (defaults to `http://localhost:3000`).
- **Agent**: `MockAgent` behind the `AgentPort` interface; swap for OpenAI / Perplexity / pydantic-ai without touching routes or services.
- **Dev ports**: backend on `:8001`, frontend on `:3001` (moved off `:8000`/`:3000` so the Mentee provider can keep those locally). Frontend points at the backend via `VITE_API_URL`.

## Git Commits

Never add `Co-Authored-By: Codex` or any Codex/Anthropic attribution to commit messages.
