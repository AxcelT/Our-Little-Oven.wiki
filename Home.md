# Our Little Oven — Tech Overview

Nothing is built yet. This is the plan.

## What it is

A private memory box for two people (plus a read-only guest account for recruiters),
reachable from a browser or from Discord.

## Stack

| Layer | Choice |
|---|---|
| API | Python 3.12, FastAPI, Pydantic v2 |
| DB | Postgres, SQLAlchemy 2.0, Alembic |
| Web | Vite + React + TypeScript, TanStack Query, Tailwind |
| Bot | discord.py |
| Photos | S3, presigned uploads |
| Hosting | AWS App Runner + RDS + CloudFront |
| Local dev | Docker Compose: postgres + minio |

## Shape

One FastAPI core, two front doors. The Discord bot is not a second app — it's a thin
client calling the same API the browser does.

Everything sits behind one CloudFront domain (`/` → React, `/api/*` → App Runner,
`/photos/*` → S3). Same-origin means plain session cookies, no CORS, no JWT juggling.

## Accounts

Three, seeded at deploy. No sign-up flow.

- **Axcel** — admin, plus admin mode for maintenance
- **Zoie** — member
- **Guest** — read-only, sees one seeded demo album

## Build order

1. Docker Compose + models + first migration
2. CRUD API, no auth
3. Auth + the three roles
4. React app
5. S3 photo uploads
6. Discord bot
7. AWS infra + CI

Deploy last, once we know what we're deploying.
