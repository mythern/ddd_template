# Architecture

**Stack:** Symfony 7 / PHP 8.3 · API Platform · Doctrine ORM · Messenger
**Pattern:** DDD + CQRS + Event Sourcing + Hexagonal Architecture

This file is the orchestrator. Per-context detail lives in a local `AGENTS.md`
inside each `src/{Context}/` (auto-loaded when working in that tree via a thin
`CLAUDE.md` import); exhaustive reference lives in [`docs/`](docs/).

## Layer Structure

Each bounded context splits into `Domain` / `Application` / `Infrastructure`.
Full directory template → [`docs/bounded_contexts.md`](docs/bounded_contexts.md#layer-structure-per-bounded-context).

## Key Domain Rules

- Money arithmetic uses `bcmath` (string-based, 2 decimal precision)
- One account per user per currency
- No negative balances; no negative Money amounts
- Currency must match for all operations on an account

## Bounded Contexts

Each has a local `AGENTS.md` with its essentials and pointers into `docs/`:

- **Account** (Event Sourced) — balances, deposit/withdraw/transfer, currency rules → [`src/Account/AGENTS.md`](src/Account/AGENTS.md)
- **User** (CRUD) — authentication, credentials → [`src/User/AGENTS.md`](src/User/AGENTS.md)
- **Transaction** (CRUD) — orchestrated by Account's `TransferMoneySaga` → [`src/Transaction/AGENTS.md`](src/Transaction/AGENTS.md)
- **Notification** (CRUD) — consumes Integration Events → [`src/Notification/AGENTS.md`](src/Notification/AGENTS.md)
- **Shared Kernel** — value objects, event infrastructure, event store → [`src/Shared/AGENTS.md`](src/Shared/AGENTS.md)

## Cross-cutting

- Domain & integration events, event sourcing mechanics → [`docs/event_catalog.md`](docs/event_catalog.md)
- CQRS read/write split, handlers, sagas, API Platform adapters, projections → [`docs/cqrs_read_write_split.md`](docs/cqrs_read_write_split.md)
- Architecture decision records → [`docs/adr/`](docs/adr/)

## Cross-cutting Infrastructure

- `DomainExceptionSubscriber` — maps domain exceptions to HTTP responses (`kernel.exception`, priority 10)
- `OpenApiJwtDecorator` — injects JWT bearer security scheme into OpenAPI docs

## UI Layer (`src/UI/`)

- `src/UI/Http/HealthController` — `GET /health`, `GET /`
- Console commands live per-BC in `Infrastructure/Console/`; API endpoints via API Platform in each BC's `Infrastructure/ApiPlatform/`.
- `src/DataFixtures/` — `UserFixtures`, `AccountFixtures`, `AppFixtures`

## Known Decisions

1. **Transaction → Integration Events** — `TransferMoneySaga` maps Transaction domain events to Integration Events via `IntegrationEventMapper`; Notification consumes those, not Transaction domain events. See [`docs/adr/004-integration-events-separation.md`](docs/adr/004-integration-events-separation.md).
2. **Account is ES-only** — CRUD Account entity/handlers removed in Phase 2.5; all operations go through the event store. See [`docs/adr/001-event-sourcing-for-account.md`](docs/adr/001-event-sourcing-for-account.md).
3. **User is CRUD-only** — ES User entity/handlers removed in Phase 6; domain events dispatched via `DomainEventsTrait` + `DoctrineUserRepository`.
4. **ES read performance** — Account reads use `account_projections` for O(1) queries, updated synchronously per event. Rebuild via `app:rebuild-account-projections`. See [`docs/adr/002-projections-for-read-side.md`](docs/adr/002-projections-for-read-side.md).
5. **Messenger** — all event routing uses sync transport; bus configured with `allow_no_handlers: true` to support events without subscribers yet.
