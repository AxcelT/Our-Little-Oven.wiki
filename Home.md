# Our Little Oven — Tech Overview

## What it is

A private memory box for two people, reachable from a browser or from Discord. Recruiters
get a separate read-only demo site with fake data. See [[Architecture]].

A loaf moves through four stages: **recipe** (an idea, no date), **proofing** (planned,
has a date), **baking** (happening now), **cooled** (done, on the rack).

## Stack

| Layer | Choice |
|---|---|
| API | Python 3.12, FastAPI, Pydantic v2 |
| DB | Postgres, SQLAlchemy 2.0, Alembic |
| Web | plain HTML/CSS/JS, no build step; React only if the dashboard outgrows it |
| Discord client | discord.py, in `discord-client/` |
| Photos | S3, presigned uploads |
| Hosting | One AWS EC2 server (Docker Compose + Caddy), S3, Terraform |
| Local dev | Docker Compose: postgres + minio |

## Shape

One FastAPI core, two front doors. The Discord client is not a second app — it calls
the same API the browser does. Its folder is `discord-client/`, not `discord/`, which would
shadow the `discord.py` import.

FastAPI serves both the pages and `/api/*` from one domain. Same-origin means plain
session cookies, no CORS, no JWT juggling. Details in [[Architecture]].

## Accounts

Created with a CLI command. No sign-up flow.

- **Axcel** — admin, plus admin mode for maintenance
- **Zoie** — member
- **Guest** — read-only, exists only on the demo site

## Running it

See the [README](https://github.com/AxcelT/Our-Little-Oven#readme).
