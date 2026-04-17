## Purpose

These standards ensure that projects created from this template remain:

- consistent across the team
- easy to review and maintain
- safe to upgrade
- stable in CI and production

They apply to all projects generated from the `platform` starter kit unless the project explicitly overrides them.

---

## 1) General Conventions

### Language
- Code and comments: **English**
- Docs: **English** (unless the project requires multilingual docs)

### Naming
- Use clear, descriptive names.
- Avoid abbreviations unless widely understood.
- Prefer domain terms over generic names (`InvoiceService` vs `Helper2`).

### Structure
- Keep modules cohesive.
- Avoid “god classes” and overly generic utility classes.
- Prefer composition over inheritance where appropriate.

---

## 2) PHP / Laravel Standards

### PHP Version & Features
- Target the project’s pinned PHP version.
- Prefer modern language features where they improve clarity (typed properties, enums, readonly, etc.).

### Formatting (Mandatory)
- Use **Laravel Pint** as the source of truth.
- Before pushing:
  ```bash
  bin/sail artisan pint
  ```
- CI will run:
  ```bash
  bin/sail artisan pint --test
  ```

### Strictness
- Prefer explicit typing where possible:
  - method return types
  - argument types
  - DTOs/value objects when useful

### Laravel Conventions
- Keep controllers thin: validation + orchestration only.
- Move business logic to:
  - Services
  - Actions
  - Jobs
  - Domain classes

### Validation
- Prefer Form Requests for non-trivial validation.
- Keep validation rules readable and grouped.

### Database / Migrations
- Migrations must be reversible (`down()` must work).
- Use proper indexes and foreign keys where appropriate.
- Avoid destructive changes without a clear migration path.

### Eloquent
- Avoid N+1 queries: use `with()` when needed.
- Prefer query scopes for reusable query logic.

### Background Jobs
- Jobs must be idempotent when possible.
- Use retries/backoff appropriately.
- Horizon queue names should be explicit (`default`, `emails`, `imports`, etc.).

### Config
- All environment-dependent values must come from `.env`.
- Do not hardcode service hosts/ports; use config files.

---

## 3) JavaScript / Frontend Standards

### Node / NPM
- Use the pinned Node version defined by the project.
- Always install using:
  ```bash
  npm ci
  ```
  (not `npm install`)

### Formatting
- Use **Prettier** for formatting.
- Use **ESLint** for linting.
- Recommended commands:
  ```bash
  npm run lint
  npm run format
  ```

### Vite
- Keep Vite config minimal and documented if changed.
- Ensure build works in CI:
  ```bash
  npm run build
  ```

---

## 4) Testing Standards

### Minimum expectation
- Every bug fix should include a test that would have caught the issue.
- Every new feature should include:
  - unit tests for logic
  - feature tests for key flows where relevant

### Laravel
- Use `php artisan test`.
- Prefer clear test names and arrange/act/assert structure.

### CI
- All tests must pass in CI.
- Do not merge if CI is red.

---

## 5) Git & PR Review Standards

### PR size
- Keep PRs focused and reasonably small.
- If a change touches many concerns (deps + refactor + feature), split it.

### Review checklist
- Does it follow these standards?
- Does it include tests?
- Does it preserve backwards compatibility (template users)?
- Is documentation required/updated?

---

## 6) Template-Specific Rules (Important)

### `.env` vs `.env.docker`
- `.env` contains Laravel internal service hosts:
  - `DB_HOST=mysql`
  - `REDIS_HOST=redis`
  - `MAIL_HOST=mailpit`
  - `MEILISEARCH_HOST=http://meilisearch:7700`
- Keep DB credentials aligned between `.env(.example)` and `.env.docker(.example)`:
  - `DB_DATABASE`
  - `DB_USERNAME`
  - `DB_PASSWORD`
- `.env.docker` contains:
  - `COMPOSE_PROJECT_NAME`
  - exposed ports
  - Docker image versions

Do not mix these responsibilities.

### Multi-project support
All changes must preserve the ability to run multiple projects simultaneously by configuring `.env.docker`.

### Lockfiles
Always commit:
- `composer.lock`
- `package-lock.json`

---

## 7) Documentation Standards

- Any change that affects onboarding must update:
  - `docs/DEVELOPMENT.md`
- Any change to services/stack must update:
  - `docs/STACK.md` (if used)

Docs must be:
- concise
- copy/paste friendly
- OS-aware (include Windows/WSL2 notes when relevant)

---

## 8) Definition of Done

A task/PR is done when:

- CI is green
- Pint passes (`pint --test`)
- Tests pass
- Docs updated (if needed)
- No manual hidden steps for setup
