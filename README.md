# Platform — Starter Kit

`platform` is the **Hideolab standard stack** to start new Laravel projects with a stable, production-like development environment optimized for the team's workflow.

The main goals are:
- **Same stack everywhere** (no “works on my machine”)
- **Production-like services locally** (DB, cache, search, mail testing)
- **Easy multi-project workflow** (run multiple projects at the same time without port conflicts)
- **Standardized commands** for the team (bootstrap, start/stop, logs, artisan, npm)

---

## What this repository is for

Use this repository as a **Template Repository** (or fork it) whenever you start a new project.

Each new project should:
- update `.env.docker` with a **unique** `COMPOSE_PROJECT_NAME`
- choose dedicated host ports so multiple projects can run in parallel

---

## Included services (Starter Kit)

This starter kit provides the following services out of the box:

- **Laravel App (Nginx + PHP-FPM)** — the main application container
- **MySQL** — relational database
- **Redis** — cache + queues (Horizon-ready)
- **Meilisearch** — search engine for Laravel Scout integrations
- **Mailpit** — local SMTP + inbox UI for testing emails
- **Vite** (via exposed port) — front-end dev server

> Optional / project-dependent:
- **Horizon** (runs via `bin/sail artisan horizon`)
- **Scheduler** (runs via `bin/sail artisan schedule:work`)
- **Reverb** (runs via `bin/sail artisan reverb:start`, if enabled by the project)

---

## Installation & setup

Full installation and development setup instructions are documented here:

➡️ **`docs/DEVELOPMENT.md`**

This includes:
- requirements
- `.env` vs `.env.docker` explanation
- bootstrap steps
- common commands
- multi-project port strategy
- troubleshooting and reset procedures

---

## Quick start (TL;DR)

```bash
cp .env.example .env
cp .env.docker.example .env.docker

# IMPORTANT: edit .env.docker and set a unique COMPOSE_PROJECT_NAME + ports
bin/bootstrap
bin/sail composer install
bin/dev up -d

# Run app commands in containers
bin/sail artisan migrate
bin/sail npm ci
bin/sail npm run dev
```

`composer` is tools-only and runs on-demand via `bin/sail composer ...`; it is not part of `bin/dev up -d`.

---

## Standard commands

### Docker stack

```bash
bin/dev up -d
bin/dev down
bin/dev ps
bin/dev logs -f
```

### Laravel / NPM (inside containers)

```bash
bin/sail artisan test
bin/sail artisan pint --test
bin/sail npm run dev
```

---

## Multi-project workflow (recommended)

To run multiple projects at the same time, **each project must have unique values** in `.env.docker`:

* `COMPOSE_PROJECT_NAME`
* exposed ports (`APP_PORT`, `FORWARD_DB_PORT`, `FORWARD_REDIS_PORT`, etc.)

The internal Laravel `.env` should keep service hosts unchanged:

* `DB_HOST=mysql`
* `REDIS_HOST=redis`
* `MAIL_HOST=mailpit`
* `MEILISEARCH_HOST=http://meilisearch:7700`

Database credentials must stay aligned between `.env` and `.env.docker`:

* `DB_DATABASE`
* `DB_USERNAME`
* `DB_PASSWORD`
* `VITE_PORT`
