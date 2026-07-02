# Bounded Contexts & Layer Structure

**Stack:** Symfony 7 / PHP 8.3, API Platform, Doctrine ORM, Messenger
**Pattern:** DDD + CQRS + Event Sourcing + Hexagonal Architecture

Companion docs:
- Events, event sourcing, and event infrastructure → [`event_catalog.md`](event_catalog.md)
- Commands, queries, handlers, sagas, API Platform adapters, projections → [`cqrs_read_write_split.md`](cqrs_read_write_split.md)
- Architecture decision records → [`adr/`](adr/)

## Layer Structure (per bounded context)

```
{Context}/
├── Domain/
│   ├── Entity/         # Aggregates
│   ├── ValueObject/    # Immutable value objects
│   ├── Event/          # Domain events
│   ├── Exception/      # Domain exceptions
│   ├── Repository/     # Write repository interfaces (Ports)
│   ├── Port/           # Read-model query interfaces + data DTOs (Ports)
│   ├── Service/        # Domain services (pure domain logic)
│   ├── Specification/  # Composable business rules
│   └── Policy/         # Enforceable business policies
├── Application/
│   ├── Command/        # Write-side commands
│   ├── Handler/        # Command & query handlers
│   ├── Query/          # Read-side queries + response DTOs
│   └── Saga/           # Multi-step orchestrations
└── Infrastructure/
    ├── Repository/     # Doctrine implementations (Adapters)
    ├── Console/        # Symfony Console commands (CLI driving adapters)
    ├── Security/       # Security infrastructure adapters
    ├── Query/          # DBAL query adapters for domain ports
    ├── Projection/     # Event-driven read model projections
    └── ApiPlatform/    # State Processors (commands) + State Providers (queries) + DTOs
```

## Implementation Pattern (per context)

- **Account context** — Event Sourced. `Account` aggregate with state reconstructed by replaying events from `event_store` table. Read queries use `account_projections` table for O(1) lookups.
- **User context** — CRUD only. `User` entity with Doctrine ORM. Domain events (`UserCreatedEvent`, `UserEmailChangedEvent`) dispatched via `DomainEventsTrait` and Messenger.
- **Transaction context** — CRUD only (`Transaction`, `DoctrineTransactionRepository`). Not an ES aggregate.
- **Notification context** — CRUD only (`NotificationLog`). Consumes Integration Events from Transaction BC.

---

## Bounded Context: Account

**Entities** (`Domain/Entity/`)
- `Account` — ES aggregate extending `AbstractAggregateRoot`. State rebuilt by replaying domain events. Enforces deposit/withdraw rules via bcmath, positive-amount guards, currency matching, and insufficient funds checks.

**Value Objects** — `Money` and `Currency` live in Shared kernel (`src/Shared/Domain/ValueObject/`)

**Domain Exceptions** (`Domain/Exception/`)
- `AccountAlreadyExistsException` → 409
- `AccountNotFoundException` → 404
- `InsufficientFundsException` → 400

Note: `InvalidAmountException`, `NegativeBalanceException`, and `CurrencyMismatchException` are in Shared kernel (`src/Shared/Domain/Exception/`).

**Repository Interfaces** (`Domain/Repository/`)
- `AccountRepositoryInterface` — `save`, `findById`

**Domain Services** (`Domain/Service/`)
- `MoneyTransferDomainService` — validates transfer eligibility via Specification composite + Policy enforcement. Pure domain, no infrastructure dependencies.

**Specifications** (`Domain/Specification/`)
- `SpecificationInterface<T>` — composable business rule with `isSatisfiedBy(T): bool`, `reason(): string`, and `and()/or()/not()` operators
- `AbstractSpecification<T>` — base class providing `and()/or()/not()` composition methods
- `AndSpecification`, `OrSpecification`, `NotSpecification` — boolean composites
- `Transfer/TransferRequest` — DTO carrying transfer context (account IDs, currencies, amount)
- `Transfer/NotSameAccountSpecification` — rejects same-account transfers
- `Transfer/CurrencyMatchSpecification` — rejects cross-currency transfers
- `Transfer/AmountCurrencyMatchSpecification` — rejects amount/account currency mismatch

**Policies** (`Domain/Policy/`)
- `TransferLimitPolicyInterface` — contract: `enforce(accountId, amount): void` (throws on violation)
- `TransferLimitPolicy` — enforces daily transfer limit per account. Reads transfer history via `TransferActivityQuery` port. UTC timezone, configurable limit.

**Ports** (`Domain/Port/`)
- `AccountProjectionQuery` / `AccountProjectionData` — read-model queries for account projections (O(1) via `account_projections` table)
- `TransferActivityQuery` / `TransferActivityData` — read-only access to daily transfer activity for policy enforcement

**Infrastructure** (`Infrastructure/`)
- `AccountRepository` — wraps `EventStoreInterface`; persists and reconstitutes aggregates from event store. Dispatches events via Messenger inside DBAL transaction.
- `Query/DoctrineTransferActivityQuery` — DBAL adapter for `TransferActivityQuery` port. Queries COMPLETED transfers from transactions table.

> Application-layer components (commands, queries, handlers, `TransferMoneySaga`) and API Platform adapters are documented in [`cqrs_read_write_split.md`](cqrs_read_write_split.md). Domain events and projections mechanics are in [`event_catalog.md`](event_catalog.md).

**Console commands** (`Infrastructure/Console/`)
- `app:deposit-money`, `app:withdraw-money`, `app:transfer-money`
- `app:get-account-balance`, `app:get-user-accounts`, `app:account:transactions`
- `app:rebuild-account-projections`

---

## Bounded Context: User

**Entities** (`Domain/Entity/`)
- `User` — CRUD entity, Doctrine ORM. Implements Symfony `UserInterface` + `PasswordAuthenticatedUserInterface`. Uses `DomainEventsTrait` for domain event collection. Private constructor; created via `User::create()` static factory which records `UserCreatedEvent`. `changeEmail(Email)` records `UserEmailChangedEvent`.

**Value Objects** (`Domain/ValueObject/`)
- `Email` — `final readonly`; validates via `FILTER_VALIDATE_EMAIL`, normalises to lowercase
- `UserRole` — backed enum: `USER = 'ROLE_USER'`, `ADMIN = 'ROLE_ADMIN'`

**Domain Exceptions** (`Domain/Exception/`)
- `UserAlreadyExistsException` → 409
- `UserNotFoundException` → 404
- `InvalidCredentialsException` → 401

**Ports** (`Domain/Port/`)
- `PasswordHasherInterface` — domain port for password hashing (`hash(string): string`). Infrastructure adapter: `SymfonyPasswordHasher` wraps Symfony's `PasswordHasherFactoryInterface`.

**Repository Interfaces** (`Domain/Repository/`)
- `UserRepositoryInterface` — `save`, `findById`, `findByEmail`, `delete`

**Infrastructure** (`Infrastructure/Repository/`)
- `DoctrineUserRepository` — persists via Doctrine ORM, dispatches domain events via `MessageBusInterface` inside DBAL transaction

**Infrastructure** (`Infrastructure/Security/`)
- `SymfonyPasswordHasher` — adapter implementing `PasswordHasherInterface`, wraps `PasswordHasherFactoryInterface`

> Application-layer components (commands, handlers) and API Platform adapters are documented in [`cqrs_read_write_split.md`](cqrs_read_write_split.md). Domain events are in [`event_catalog.md`](event_catalog.md).

**Console commands** (`Infrastructure/Console/`)
- `app:create-user`, `app:user:change-email`, `app:user:info`

---

## Bounded Context: Transaction

**Entities** (`Domain/Entity/`)
- `Transaction` — CRUD aggregate. Fields: `id`, `fromAccountId`, `toAccountId?`, `TransactionType`, `amount`, `currency`, `TransactionStatus`, `createdAt`, `completedAt?`. Methods: `complete()`, `fail()` guard against double-completion.

**Value Objects** (`Domain/ValueObject/`)
- `TransactionStatus` — backed enum: `PENDING`, `COMPLETED`, `FAILED`
- `TransactionType` — backed enum: `DEPOSIT`, `WITHDRAWAL`, `TRANSFER`

**Domain Exceptions** (`Domain/Exception/`)
- `TransactionAlreadyCompletedException`
- `TransactionNotFoundException`

**Repository Interfaces** (`Domain/Repository/`)
- `TransactionRepositoryInterface` — `save`, `findById`, `findByAccountId`, `findByStatus`, `findPendingByAccountId`, `delete`

> No Application layer — write operations are driven by `Account`'s `TransferMoneySaga` (see [`cqrs_read_write_split.md`](cqrs_read_write_split.md)). Domain vs Integration events are in [`event_catalog.md`](event_catalog.md).

**Infrastructure** (`Infrastructure/Repository/`)
- `DoctrineTransactionRepository` — queries both `fromAccountId` and `toAccountId`; orders by `createdAt DESC`

---

## Bounded Context: Notification

> Consumes **Integration Events** (`Shared/Integration/Event/`),
> not Transaction domain events. This decouples Notification from Transaction BC.

**Entities** (`Domain/Entity/`)
- `NotificationLog` — Doctrine ORM entity (`notification_log` table). Records sent notifications: `transactionId`, `accountId`, `userId`, `recipientEmail`, `notificationType`, `sentAt`.

**Value Objects** (`Domain/ValueObject/`)
- `NotificationType` — backed enum for notification types

**Domain Exceptions** (`Domain/Exception/`)
- `NotificationException`

**Repository Interfaces** (`Domain/Repository/`)
- `NotificationLogRepositoryInterface` — `save(NotificationLog): void`

**Query Ports** (`Domain/Port/`)
Anti-corruption layer — read-only cross-context access without depending on User/Account domain models.
- `NotificationUserQuery` / `NotificationUserData` (`userId`, `email`)
- `NotificationAccountQuery` / `NotificationAccountData` (`accountId`, `userId`, `currency`)
- `NotificationHistoryQuery` / `NotificationHistoryData` — read-only notification history

**Infrastructure** (`Infrastructure/`)
- `DoctrineNotificationLogRepository` — Doctrine ORM adapter
- `Query/DoctrineNotificationUserQuery` — raw DBAL, no User domain dependency
- `Query/DoctrineNotificationAccountQuery` — raw DBAL, no Account domain dependency
- `Query/DoctrineNotificationHistoryQuery` — DBAL adapter for `NotificationHistoryQuery` port

> Handlers, queries, and the API Platform history endpoint are documented in [`cqrs_read_write_split.md`](cqrs_read_write_split.md).

---

## Shared Kernel (non-event structure)

**Value Objects** (`Domain/ValueObject/`)
- `Currency` — backed enum (`UAH`, `USD`) with equality helper
- `Money` — immutable; wraps `string $amount` + `Currency`. Guards negative amounts and currency mismatches.

**Domain exceptions** (`Domain/Exception/`)
- `DomainException` — abstract base extending PHP `\DomainException`
- `InvalidAmountException` → 400 (negative amount, non-positive operation amount)
- `NegativeBalanceException` → 400 (subtraction would result in negative)
- `CurrencyMismatchException` → 400 (operation currency doesn't match account currency)

> Shared **event** infrastructure (aggregate base, domain event contracts, event store) is documented in [`event_catalog.md`](event_catalog.md).

---

## Cross-cutting Infrastructure

- `DomainExceptionSubscriber` — maps domain exceptions to HTTP responses (`kernel.exception`, priority 10)
- `OpenApiJwtDecorator` — injects JWT bearer security scheme into OpenAPI docs

---

## UI Layer (`src/UI/`)

Minimal presentation-layer entry points outside bounded contexts.

**`src/UI/Http/`** — HTTP controllers:
- `HealthController` — `GET /health`, `GET /`

> Console commands live inside each BC's `Infrastructure/Console/` directory (not in `src/UI/`).
> API endpoints are defined via API Platform in each BC's `Infrastructure/ApiPlatform/`.

**`src/DataFixtures/`** — Doctrine fixtures: `UserFixtures`, `AccountFixtures`, `AppFixtures`

---

## Architectural Notes

1. **Transaction events dispatched via Integration Events** — `TransferMoneySaga` creates Transaction domain events, maps them to Integration Events via `IntegrationEventMapper`, and dispatches via Messenger. Notification handlers consume the Integration Events.
2. **Account context is ES-only** — CRUD Account entity and handlers were removed in Phase 2.5. All Account operations go through the event store.
3. **User context is CRUD-only** — ES User entity and handlers were removed in Phase 6. Domain events are dispatched via `DomainEventsTrait` + `DoctrineUserRepository`.
4. **ES read performance** — Account reads use projections (`account_projections` table) for O(1) queries. Projections are updated synchronously on every event via Messenger. Use `app:rebuild-account-projections` to rebuild from event store.
5. **Messenger configuration** — All event routing uses sync transport. Bus configured with `allow_no_handlers: true` to support events without subscribers yet.