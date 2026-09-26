# Our Little Oven — Tech Overview

The skeleton is up: models, the first migration, local dev, and the two front-end
pages. Nothing is wired together yet. The rest is the plan.

## What it is

A private memory box for two people (plus a read-only guest account for recruiters),
reachable from a browser or from Discord.

## Stack

| Layer | Choice |
|---|---|
| API | Python 3.12, FastAPI, Pydantic v2 |
| DB | Postgres, SQLAlchemy 2.0, Alembic |
| Web | plain HTML/CSS/JS today, no build step; Vite + React + TypeScript, TanStack Query, Tailwind when it needs one |
| Discord client | discord.py, in `discord-client/` |
| Photos | S3, presigned uploads |
| Hosting | AWS App Runner + RDS + CloudFront |
| Local dev | Docker Compose: postgres + minio |

## Shape

One FastAPI core, two front doors. The Discord client is not a second app — it calls
the same API the browser does. Its folder is `discord-client/`, not `discord/`, which would
shadow the `discord.py` import.

Everything sits behind one CloudFront domain (`/` → React, `/api/*` → App Runner,
`/photos/*` → S3). Same-origin means plain session cookies, no CORS, no JWT juggling.

## Accounts

Three, seeded at deploy. No sign-up flow.

- **Axcel** — admin, plus admin mode for maintenance
- **Zoie** — member
- **Guest** — read-only, sees one seeded demo album

## Build order

1. ~~Docker Compose + models + first migration~~ — done
2. CRUD API, no auth — next
3. Auth + the three roles
4. React app
5. S3 photo uploads
6. Discord client
7. AWS infra + CI

Deploy last, once we know what we're deploying.

## Where it stands

Built:

- `backend/` — FastAPI app with a single `/api/health` route, SQLAlchemy models for
  users, loaves and photos, and the first Alembic migration
- `docker-compose.yml` — postgres and minio for local dev
- `frontend/index.html` — the login page, pixel oven and all
- `frontend/dashboard.html` — the kitchen and counter views, with drag-and-drop between
  stages

Not built: every API route past `/api/health`, auth, and anything that talks to S3. The
dashboard runs on hardcoded data in `js/dashboard.js` — swapping that for real fetches is
what step 2 is for.

A loaf moves through four stages: **recipe** (an idea, no date), **proofing** (planned,
has a date), **baking** (happening now), **cooled** (done, on the rack).

## Running it

Frontend — open `frontend/index.html`. No build step.

Backend:

```bash
docker compose up -d
pip install -r backend/requirements.txt
cd backend && alembic upgrade head && uvicorn app.main:app --reload
```
