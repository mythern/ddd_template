# AGENTS.md

Guidance for AI coding agents working in this repository.

## Stack

DDD + CQRS + Event Sourcing + Hexagonal Architecture on Symfony 7 / PHP 8.3, with API Platform, Doctrine ORM, and Messenger. All commands run inside Docker via Make; the PHP container is required for all PHP/Symfony operations.

## Project Structure

`src/` is organised by bounded context (`Account`, `User`, `Transaction`, `Notification`) plus a `Shared` kernel, each split into `Domain` / `Application` / `Infrastructure` layers. Presentation entry points live in `src/UI/`.

```bash
make setup          # First-time setup (copies .env, starts containers, installs deps, runs migrations)
make up / make down # Start/stop containers

# Database
make migrate        # Run pending migrations
make db-reset       # Drop + create + migrate
make fixtures       # Load demo data (admin@fintech.com/admin123, user@fintech.com/user123)
```

## Verification

Use non-mutating commands for validation. Mutating fix commands are listed
separately and should only be run when file changes are intended.

```bash
# Testing
make test                # All tests
make test-unit           # Unit tests only (tests/Unit/)
make test-integration    # Integration tests only (tests/Integration/)

# Run a single test file or method
docker compose exec php vendor/bin/phpunit tests/Unit/Account/Domain/Entity/AccountTest.php
docker compose exec php vendor/bin/phpunit --filter testMethodName

# Code quality
make cs-check       # Check coding standards without changing files
make phpstan        # Static analysis
```

## Artifact-Generating Checks

These commands create generated artifacts and should be run only when those
artifacts are intended.

```bash
make test-coverage       # HTML coverage report in var/coverage/
```

## Mutating Fix Commands

```bash
make cs-fix         # Auto-fix coding standards (php-cs-fixer); modifies files
```

## Key Domain Rules

- Money arithmetic uses `bcmath` (string-based, 2 decimal precision)
- One account per user per currency
- No negative balances; no negative Money amounts
- Currency must match for all operations on an account

## Reference

**Domain / architecture questions** start at [`ARCHITECTURE.md`](ARCHITECTURE.md)
— the orchestrator that indexes each bounded context and links the domain
reference in `docs/` (bounded contexts, event catalog, CQRS split, ADRs). Each
`src/{Context}/` also has a local `AGENTS.md` (auto-loaded when working in that
tree via a thin `CLAUDE.md` import) with its essentials and pointers into `docs/`.

**Operational reference:**
- [`docs/docker.md`](docs/docker.md) — Docker setup, per-platform quick start, service ports, make/compose commands, Xdebug, backup/restore
- [`docs/api_testing.md`](docs/api_testing.md) — API testing: JWT auth flow, account endpoints, event store inspection, end-to-end curl example
- [`TODOS.md`](TODOS.md) — deferred decisions and planned follow-ups, updated during feature development
