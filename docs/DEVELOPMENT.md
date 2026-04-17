# Platform Starter Kit

This repository is the **Hideolab standard platform** to start new projects with a stable, production-like stack optimized for the team workflow.

It uses **Docker Compose** for services and a local `bin/sail` wrapper for application commands.

---

## Requirements

### Required
- Docker (Docker Desktop / Orbstack / Colima)
- Git

### Recommended
- Make sure Docker has enough resources:
  - **CPU:** 4+
  - **RAM:** 8GB+ (16GB recommended)
  - **Disk:** 20GB+ free

## Repository Setup (New Project)

### 1) Create the project from the template
Create a new repository using this one as a template (or fork it).

Then clone it:

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

---

## Initial Configuration

This project uses **two environment files**:

* `.env` → Laravel application configuration (DB host, cache, mail host, etc.)
* `.env.docker` → Docker/Compose configuration (project name, exposed ports, docker image versions)

This separation allows you to run **multiple projects at the same time** without port collisions.

---

### 2) Create local env files

```bash
cp .env.example .env
cp .env.docker.example .env.docker
```

---

### 3) Customize `.env.docker` (IMPORTANT)

Open `.env.docker` and set at least:

#### A) Unique project name

This **must be unique** across all running projects:

```env
COMPOSE_PROJECT_NAME=myproject
```

Why this matters:

* It prevents collisions of Docker networks, volumes, and container names.
* It allows multiple projects to run simultaneously.

#### B) Ports (to avoid conflicts)

Change ports if you already have another project running:

```env
APP_PORT=8081
VITE_PORT=5173
FORWARD_DB_PORT=33081
FORWARD_REDIS_PORT=6381
FORWARD_MEILISEARCH_PORT=7701
MAILPIT_UI_PORT=8026
MAILPIT_SMTP_PORT=1026
```

> Tip: keep a personal convention (e.g. one "block" of ports per project) to avoid conflicts.

---

### 4) Customize `.env` (optional)

In most cases you can keep `.env` as-is.

Common edits:

* `APP_NAME`
* `APP_URL` (if you’re using a local domain)
* mail sender name/address

**Important:** these internal service hosts should remain unchanged:

* `DB_HOST=mysql`
* `REDIS_HOST=redis`
* `MEILISEARCH_HOST=http://meilisearch:7700`
* `MAIL_HOST=mailpit`

**Also important:** keep DB credentials aligned in both files:

* `.env` values: `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`
* `.env.docker` values: `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`
* keep `VITE_PORT` aligned in both files too

---

## Bootstrap (One-time)

### 5) Run bootstrap script

This will:

* ensure `.env` and `.env.docker` exist
* prepare the initial environment files only

```bash
bin/bootstrap
bin/sail composer install
```

`composer` is a tools-only service: it is not started by `bin/dev up -d` and is run on-demand by `bin/sail composer ...`.

---

## Start / Stop the stack

### 6) Start containers

```bash
bin/dev up -d
```

Check status:

```bash
bin/dev ps
```

View logs:

```bash
bin/dev logs -f
```

Stop containers:

```bash
bin/dev down
```

---

## Application Commands (Laravel / NPM)

This boilerplate provides a local wrapper (`bin/sail`) that loads `.env.docker` before running commands in containers.

### 7) Run Laravel Artisan commands

```bash
bin/sail artisan migrate
bin/sail artisan db:seed
bin/sail artisan tinker
```

### 8) Run tests & code style

```bash
bin/sail artisan test
bin/sail artisan pint
bin/sail artisan pint --test
```

### 9) Run NPM commands

```bash
bin/sail npm ci
bin/sail npm run dev
bin/sail npm run build
```

---

## URLs and Access

### Application

* App: `http://localhost:<APP_PORT>`

  * Example: `http://localhost:8081`

### Mailpit (local emails)

* UI: `http://localhost:<MAILPIT_UI_PORT>`

  * Example: `http://localhost:8025`

### Meilisearch

* API: `http://localhost:<FORWARD_MEILISEARCH_PORT>`

  * Example: `http://localhost:7701`

---

## Running Multiple Projects at the Same Time

To run two projects simultaneously:

1. Each project must have a different:

   * `COMPOSE_PROJECT_NAME`
   * exposed ports (APP, DB, Redis, Meili, Mailpit)

Example:

* Project A:

  * `COMPOSE_PROJECT_NAME=project_a`
  * `APP_PORT=8081`
  * `FORWARD_DB_PORT=33081`
* Project B:

  * `COMPOSE_PROJECT_NAME=project_b`
  * `APP_PORT=8082`
  * `FORWARD_DB_PORT=33082`

The `.env` Laravel values can remain the same (mysql/redis/mailpit/etc.) because they are resolved internally in the Docker network.

---

## Database

### Connect from your host machine (GUI tools)

Use the forwarded port from `.env.docker`.

Example:

* Host: `127.0.0.1`
* Port: `33080` (from `FORWARD_DB_PORT`)
* User: `app`
* Password: `password`
* Database: `app`

---

## Horizon (Queues)

This boilerplate assumes queues use Redis.

### Run Horizon

In a terminal:

```bash
bin/sail artisan horizon
```

Common troubleshooting:

* Ensure `QUEUE_CONNECTION=redis`
* Ensure Redis container is running (`bin/dev ps`)

---

## Scheduler

To run the scheduler continuously in dev:

```bash
bin/sail artisan schedule:work
```

(Or run `schedule:run` manually when needed.)

---

## Reverb (WebSockets)

If the project uses Laravel Reverb, you typically run it like this:

```bash
bin/sail artisan reverb:start
```

Then ensure your `.env` is configured accordingly (keys/host/port).
If you need to expose an additional Reverb port on the host, update `docker-compose.yml` to map it and keep the mapping configurable via `.env.docker`.

---

## Common Troubleshooting

### Ports already in use

Symptoms:

* `bind: address already in use`
  Fix:
* Change the conflicting port in `.env.docker`, then restart:

```bash
bin/dev down
bin/dev up -d
```

### Containers are running but the app returns 502 / blank page

Check logs:

```bash
bin/dev logs -f
```

Also ensure dependencies are installed:

```bash
bin/sail composer install
bin/sail npm ci
```

### Database connection refused

* Ensure MySQL container is healthy:

```bash
bin/dev ps
bin/dev logs mysql -f
```

* Ensure Laravel DB config points to Docker network and matching credentials:

```env
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=app
DB_USERNAME=app
DB_PASSWORD=password
```

* Re-run migrations:

```bash
bin/sail artisan migrate
```

### Reset everything (⚠️ deletes DB data)

```bash
bin/dev down -v
bin/dev up -d
bin/sail artisan migrate --seed
```

---

## Update Policy (Stability + Latest Stable)

This project pins Docker image tags and uses lockfiles:

* `composer.lock`
* `package-lock.json`

Dependency updates should be performed via automated PRs (Renovate/Dependabot) or explicit update PRs with CI.

Do not run uncontrolled updates locally without CI validation.

---

## Suggested Daily Workflow

```bash
# Start
bin/dev up -d

# Install deps (only if needed)
bin/sail composer install
bin/sail npm ci

# Run app dev server (Vite)
bin/sail npm run dev

# Tests
bin/sail artisan test

# Stop
bin/dev down
```
