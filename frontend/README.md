# Frontend

TanStack Start app for the Mentee bot.

## Stack

- React 19 + React Compiler
- TanStack Start / Router / Query / Store
- Vite
- Tailwind CSS 4
- Biome (lint + format)
- Paraglide (i18n)
- PostHog (optional analytics)

## Setup

Use pnpm 11.1.1, as pinned in `package.json`. Dependencies are locked in `pnpm-lock.yaml`.

```bash
pnpm install
cp .env.example .env.local
```

## Commands

```bash
pnpm dev       # Vite dev server at http://localhost:3001
pnpm build     # production build
pnpm preview   # preview production build
pnpm test      # Vitest (single run)
pnpm lint      # Biome lint
pnpm format    # Biome format
pnpm check     # Biome check
```

## Project Layout

- `src/routes/` — file-based routes (TanStack Router)
- `src/components/` — shared components
- `src/features/` — feature modules
- `src/hooks/` — shared hooks
- `src/integrations/` — third-party integrations (PostHog, TanStack Query)
- `src/lib/` — utilities
- `messages/` — i18n message sources (Paraglide)
- `project.inlang/` — Paraglide i18n config

Path aliases `#/*` and `@/*` both resolve to `src/*`.

## Environment

- `VITE_API_URL` — backend base URL (defaults to `http://localhost:8001`)
- `VITE_AGENT_STREAM` — streaming chat is enabled by default. Set to `false` to use the non-streaming endpoint.
- `VITE_POSTHOG_KEY` — optional PostHog project API key that enables analytics
- `VITE_POSTHOG_HOST` — optional, set for EU Cloud or self-hosted PostHog

## Adding UI Components

This project uses [shadcn/ui](https://ui.shadcn.com/):

```bash
pnpm dlx shadcn@latest add <component>
```
