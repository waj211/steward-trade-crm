![STEWARD Trade CRM](assets/banner.svg)

# STEWARD Trade CRM

A trade-aware lead CRM for independent service businesses. Phase 1 runs with a real local SQLite database and Express login. Built by William Johnson.

## What it does

- Sign in, or create an account and choose a primary trade
- **20 trade configurations** seeded on startup, each with its own vocabulary and defaults
- Each new workspace starts with sample leads for its trade; stage changes persist across refreshes and restarts
- **Live agent activity panel** over server-sent events (SSE), with pause and resume handled on the server
- Every lead and event query is scoped to the signed-in organization
- Later-phase modules, such as QuickBooks, are shown as labeled placeholders

The agent activity is a server-side simulator, not real scraping.

## Architecture

- pnpm workspace monorepo, TypeScript
- React web app; Express API at `/api`; SSE stream at `/api/stream`
- The frontend only calls the API. A `DataStore` interface lets the server switch between a local SQLite adapter and a planned Supabase adapter (`DATA_MODE=local` by default; the Supabase adapter is an explicit stub)
- Supabase migration and seed SQL are prepared for the next phase
- Secrets stay in environment variables; no real values are committed

## Roadmap

1. Phase 1: auth, database schema, industry sidebar shell, Leads module (done)
2. Supabase adapter and data transfer
3. Real queues in place of the demo agent scheduler
4. Hosting split: React frontend plus Express backend

## Status

Developed in Replit. This repository holds the project overview; source is synced from the Replit workspace.

More of my work: https://github.com/waj211
