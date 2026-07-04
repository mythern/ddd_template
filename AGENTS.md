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

```bash
# Testing
make test                # All tests
make test-unit           # Unit tests only (tests/Unit/)
make test-integration    # Integration tests only (tests/Integration/)
make test-coverage       # HTML coverage report in var/coverage/

# Run a single test file or method
docker compose exec php vendor/bin/phpunit tests/Unit/Account/Domain/Entity/AccountTest.php
docker compose exec php vendor/bin/phpunit --filter testMethodName

# Code quality
make cs-fix         # Auto-fix coding standards (php-cs-fixer)
make phpstan        # Static analysis
```

## Key Domain Rules

- Money arithmetic uses `bcmath` (string-based, 2 decimal precision)
- One account per user per currency
- No negative balances; no negative Money amounts
- Currency must match for all operations on an account

## Reference

Detailed architecture documentation lives in `agent_docs/`:
- [`agent_docs/bounded_contexts.md`](agent_docs/bounded_contexts.md) — layer structure and per-context building blocks (entities, value objects, exceptions, repositories, ports, services, specifications, policies), Shared Kernel non-event structure, cross-cutting infrastructure, UI layer
- [`agent_docs/event_catalog.md`](agent_docs/event_catalog.md) — domain events per context, integration events (Published Language), event sourcing mechanics, shared event infrastructure
- [`agent_docs/cqrs_read_write_split.md`](agent_docs/cqrs_read_write_split.md) — API flow, commands/queries/handlers per context, sagas, API Platform adapters, projections
- [`agent_docs/docker.md`](agent_docs/docker.md) — Docker setup, per-platform quick start, service ports, make/compose commands, Xdebug, backup/restore
- [`agent_docs/api_testing.md`](agent_docs/api_testing.md) — API testing: JWT auth flow, account endpoints, event store inspection, end-to-end curl example
- [`agent_docs/adr/`](agent_docs/adr/) — architecture decision records
- [`TODOS.md`](TODOS.md) — deferred decisions and planned follow-ups, updated during feature development

