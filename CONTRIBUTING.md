
## Overview

This repository is a **starter kit / template** used to bootstrap new projects.  
Contributions should prioritize:

- **Stability** (no breaking changes without a clear upgrade plan)
- **Cross-platform compatibility** (macOS / Linux / Windows via WSL2)
- **Production-like development** (services and configuration aligned with production)
- **Reproducibility** (lockfiles, pinned versions, deterministic commands)

---

## Quick Principles

1. **No “works on my machine”**
   - Any change must work on a clean environment using only Docker + documented steps.

2. **Pin versions, upgrade via PR**
   - Docker image tags are pinned.
   - `composer.lock` and `package-lock.json` are committed.
   - Dependency updates should be done via Renovate/Dependabot or explicit upgrade PRs.

3. **Keep `.env` stable, use `.env.docker` for host-level config**
   - `.env` contains Laravel internal service hosts (`mysql`, `redis`, `mailpit`, `meilisearch`).
   - DB credentials (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`) must stay aligned between `.env(.example)` and `.env.docker(.example)`.
   - `.env.docker` controls: `COMPOSE_PROJECT_NAME`, exposed ports, image tags.

---

## How to Contribute

### 1) Branching Strategy

- Branch from `main`
- Use descriptive branch names:
  - `feature/<short-description>`
  - `fix/<short-description>`
  - `chore/<short-description>`
  - `docs/<short-description>`

Examples:
- `feature/add-minio-service`
- `fix/mysql-healthcheck-env`
- `docs/update-development-guide`

---

### 2) Commit Messages

Use clear commit messages. Recommended format:

- `feat: ...`
- `fix: ...`
- `chore: ...`
- `docs: ...`
- `refactor: ...`
- `test: ...`

---

### 3) Pull Requests

Each PR should include:

- Summary: what and why
- What changed (bulleted list)
- How to test locally (commands)
- Risk/impact (especially if it changes Docker, versions, or scripts)
- Screenshots/logs if relevant

#### PR acceptance criteria
- CI is green
- No undocumented manual steps required
- Works with fresh clone and bootstrap (`bin/bootstrap`, `bin/dev up -d`)

---

## Local Development & Testing

Before opening a PR:

### Start the stack
```bash
bin/dev up -d
```

### Install dependencies (if needed)
```bash
bin/sail composer install
bin/sail npm ci
```

### Run tests
```bash
bin/sail artisan test
```

### Run code style checks
```bash
bin/sail artisan pint --test
```

### Build frontend assets
```bash
bin/sail npm run build
```

---

## Dependency Updates

### Composer / NPM
- Prefer Renovate/Dependabot PRs.
- For manual upgrades, use:
  - `composer update` only in a dedicated PR
  - `npm update` only in a dedicated PR
- Always commit lockfiles:
  - `composer.lock`
  - `package-lock.json`

### Docker images
- Keep image tags pinned in `.env.docker.example`.
- Update tags via PR and ensure CI passes.
- Document major version bumps in `docs/STACK.md` (if applicable).

---

## Changes to Docker / Environment

Changes that affect Docker files (`docker-compose.yml`, Dockerfiles, scripts in `bin/`) must:

- Preserve the ability to run **multiple projects simultaneously**
- Not introduce OS-specific assumptions (paths, tools, permissions)
- Keep service names stable (`mysql`, `redis`, `meilisearch`, `mailpit`)
- Maintain a working `bin/bootstrap` flow

---

## Security Notes

- Do not commit real secrets.
- `.env` should never contain production credentials.
- Prefer `.env.example` and `.env.docker.example` with safe defaults.

---

## Reporting Issues

When reporting a bug include:

- OS (macOS/Linux/Windows+WSL2)
- Docker version and runtime (Docker Desktop / Orbstack / Colima)
- Steps to reproduce
- Output of:
  ```bash
  bin/dev ps
  bin/dev logs -n 200
  ```

---

## License / Ownership

This repository is maintained by Hideolab for internal use as a template.  
Any major changes should be coordinated with the maintainers.
