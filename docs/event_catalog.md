# Event Catalog

Domain events per context, the cross-BC Published Language (integration events), and the shared event infrastructure that powers event sourcing and CRUD event dispatch.

Companion docs:
- Context structure, entities, VOs, ports → [`bounded_contexts.md`](bounded_contexts.md)
- Commands, queries, handlers, sagas, projections → [`cqrs_read_write_split.md`](cqrs_read_write_split.md)
- Rationale (Domain vs Integration events) → [`adr/004-integration-events-separation.md`](adr/004-integration-events-separation.md)

---

## Domain Events by Context

### Account (`src/Account/Domain/Event/`)
- `AccountCreatedEvent` — `accountId`, `userId`, `Currency`
- `MoneyDepositedEvent` — `accountId`, `Money`, `newBalance`
- `MoneyWithdrawnEvent` — `accountId`, `Money`, `newBalance`

### User (`src/User/Domain/Event/`)
- `UserCreatedEvent` — `userId`, `email`, `UserRole`
- `UserEmailChangedEvent` — `userId`, `oldEmail`, `newEmail`

Events are dispatched via `DoctrineUserRepository` using Messenger (sync transport).

### Transaction (`src/Transaction/Domain/Event/`)
> These events are internal to Transaction BC. Cross-BC consumers receive
> Integration Events (`Shared/Integration/Event/`) via IntegrationEventMapper.

- `TransactionCreatedEvent` — `transactionId`, `accountId`, `TransactionType`, `amount`, `currency`
- `TransactionCompletedEvent` — `transactionId`, `accountId`
- `TransactionFailedEvent` — `transactionId`, `accountId`, `reason?`

### Notification
> Notification defines no domain events of its own — it **consumes** Integration Events (see below).

---

## Integration Events (Published Language)

Integration events decouple cross-BC communication from domain models.

**Integration Events** (`Shared/Integration/Event/`)
- `TransactionCreatedIntegrationEvent` — `transactionId`, `accountId`, `amount`, `currency`
- `TransactionCompletedIntegrationEvent` — `transactionId`, `accountId`
- `TransactionFailedIntegrationEvent` — `transactionId`, `accountId`, `reason?`

**Mapper** (`Shared/Integration/`)
- `IntegrationEventMapperInterface` / `IntegrationEventMapper` — translates Transaction domain events to integration event DTOs

**Flow:** TransferMoneySaga calls `IntegrationEventMapper.map()` with domain events → integration event DTOs → Messenger dispatch (sync) → Notification handlers

Domain Events (Transaction BC internal) vs Integration Events (cross-BC public contract). See [`adr/004-integration-events-separation.md`](adr/004-integration-events-separation.md) for rationale.

---

## Event Sourcing (Account BC)

`AbstractAggregateRoot` (`src/Shared/Domain/Aggregate/`) is the base for event-sourced aggregates:
1. Domain method calls `$this->recordEvent(new SomeDomainEvent(...))`
2. `recordEvent` stores the event via `DomainEventsTrait`, then calls `apply{EventClassName}()` to mutate state
3. Repository saves pending events via `DoctrineEventStore` and dispatches via Messenger

---

## Domain Events for CRUD Entities (User BC)

`DomainEventsTrait` (`src/Shared/Domain/Event/`) provides event collection for non-ES entities:
1. Entity calls `$this->recordEvent(new SomeDomainEvent(...))`
2. Events accumulate until repository save
3. Repository dispatches events via Messenger inside a DBAL transaction, then calls `markEventsAsCommitted()`

---

## Shared Event Infrastructure

**Aggregate base** (`src/Shared/Domain/Aggregate/`)
- `AggregateRootInterface` — contract: `getId`, `getVersion`, `getUncommittedEvents`, `markEventsAsCommitted`, `applyEvent`
- `AbstractAggregateRoot` — uses `DomainEventsTrait` for event collection. Overrides `recordEvent()` to also call `apply{EventClassName}()` via reflection. `reconstitute()` replays events without constructor.

**Domain event infrastructure** (`src/Shared/Domain/Event/`)
- `DomainEventInterface` — contract: `getAggregateId`, `getEventType`, `getOccurredAt`, `getEventData`, `getVersion`
- `AbstractDomainEvent` — base class implementing `DomainEventInterface`. Sets `occurredAt = now()`, `version = 1`. Subclasses implement `getAggregateId()` and `getEventData()`.
- `DomainEventsTrait` — reusable trait for domain event collection. Provides `recordEvent()`, `getUncommittedEvents()`, `markEventsAsCommitted()`. Used by both `AbstractAggregateRoot` (ES) and `User` entity (CRUD).

**Event store** (`src/Shared/Infrastructure/EventStore/`)
- `EventStoreInterface` — `saveEvents`, `getEventsForAggregate`, `getEventsForAggregateFromVersion`, `getAllEvents`, `getEventsByType`
- `DoctrineEventStore` — DBAL implementation. Stores events in `event_store` table. Enforces optimistic concurrency via version check. Deserializes events via reflection-based type resolution (handles value objects, backed enums, and scalars automatically).
