# CQRS Read/Write Split

Write side (commands → handlers → aggregates), read side (queries → handlers → read models/projections), the API Platform adapters that drive both, and orchestration sagas.

Companion docs:
- Context structure, entities, VOs, ports, services, specifications, policies → [`bounded_contexts.md`](bounded_contexts.md)
- Domain events, integration events, event sourcing mechanics → [`event_catalog.md`](event_catalog.md)

## API Flow (CQRS via API Platform)

```
HTTP → State Processor → Command → Handler → Aggregate → Repository (write)
HTTP → State Provider  → Query   → Handler → ReadModelQuery (read)
```

Domain exceptions are mapped to HTTP responses by `DomainExceptionSubscriber` (`src/Infrastructure/EventSubscriber/`).

---

## Account

**Commands** (`Application/Command/`)
- `CreateAccountCommand`, `DepositMoneyCommand`, `WithdrawMoneyCommand`, `TransferMoneyCommand`

**Queries** (`Application/Query/`)
- `GetAccountBalanceQuery` → `AccountBalanceResponse`
- `GetUserAccountsQuery` → `UserAccountsResponse` (wraps `AccountSummary[]`)
- `GetAccountTransactionsQuery` → `TransactionDto[]`

**Handlers** (`Application/Handler/`)

| Handler | Type | Description |
|---|---|---|
| `CreateAccountHandler` | Command | Creates ES account, checks uniqueness via projection |
| `DepositMoneyHandler` | Command | Deposits via ES aggregate |
| `WithdrawMoneyHandler` | Command | Withdraws via ES aggregate |
| `GetAccountBalanceHandler` | Query | Reads from projection table |
| `GetUserAccountsHandler` | Query | Lists user's accounts from projection table |
| `GetAccountTransactionsHandler` | Query | Reads from Transaction context (DBAL) |

**Sagas** (`Application/Saga/`)
- `TransferMoneySaga` — pure orchestrator for fund transfers. Delegates business rule validation to `MoneyTransferDomainService`, then executes: creates Transaction (PENDING), withdraws from source, deposits to destination, marks COMPLETED. Dispatches Integration Events via `IntegrationEventMapper`. All saves wrapped in a single DBAL transaction for ACID guarantees.

**API Platform** (`Infrastructure/ApiPlatform/`)
- Resource: `AccountResource` — DTO with `#[ApiResource]` annotations defining all routes
- Processors: `CreateAccount`, `DepositMoney`, `WithdrawMoney`, `TransferMoney` — call ES handlers, return `AccountResource`
- Providers: `AccountBalance`, `UserAccounts`, `AccountTransactions`
- DTOs: `CreateAccountDto`, `MoneyOperationDto`, `TransferMoneyDto`

---

## User

**Commands** (`Application/Command/`)
- `CreateUserCommand` — `email`, `password`, `UserRole`
- `ChangeUserEmailCommand` — `userId`, `Email`
- `DeleteUserCommand` — `userId`

**Handlers** (`Application/Handler/`)
- `CreateUserHandler` — hashes password via `PasswordHasherInterface` domain port, creates user via `User::create()` factory
- `ChangeUserEmailHandler` — validates user exists + email unique, delegates to `User::changeEmail()`
- `DeleteUserHandler` — validates user exists, delegates to `UserRepositoryInterface::delete()`

**API Platform** (`Infrastructure/ApiPlatform/`)
- `Resource/UserResource` — output DTO with `fromUser()` factory
- `Dto/CreateUserDto` — POST `/api/users` input (email, password, role)
- `Dto/ChangeUserEmailDto` — PUT `/api/users/{id}/email` input (email)
- `StateProcessor/CreateUserStateProcessor`, `ChangeUserEmailStateProcessor`, `DeleteUserStateProcessor`
- `StateProvider/GetUserStateProvider`
- Delete endpoint guards against orphaned accounts via `GetUserAccountsHandler`

---

## Transaction

> No Application layer — write operations are driven by `Account`'s `TransferMoneySaga` (above). Persistence via `DoctrineTransactionRepository` (see [`bounded_contexts.md`](bounded_contexts.md)).

---

## Notification

**Handlers** (`Application/Handler/`)
- `TransactionCreatedNotificationHandler` — handles `TransactionCreatedIntegrationEvent`
- `TransactionCompletedNotificationHandler` — handles `TransactionCompletedIntegrationEvent`
- `TransactionFailedNotificationHandler` — handles `TransactionFailedIntegrationEvent`
- `GetNotificationHistoryHandler` — query handler

**Queries** (`Application/Query/`)
- `GetNotificationHistoryQuery` → `NotificationHistoryResponse` (wraps `NotificationHistoryItem[]`)

**API Platform** (`Infrastructure/ApiPlatform/`)
- `StateProvider/NotificationHistoryStateProvider` — API endpoint for notification history
- `Dto/NotificationHistoryDto` — output DTO

---

## Projections (Account read side)

**Projections** (`Infrastructure/Projection/`)
- `AccountProjectionHandler` — Messenger handler that updates `account_projections` table on `AccountCreated/MoneyDeposited/MoneyWithdrawn` events (sync transport, atomic with event store)
- `DoctrineAccountProjectionQuery` — DBAL reads from projection table for O(1) account queries
- Read queries (`GetAccountBalanceHandler`, `GetUserAccountsHandler`) use projection table
- `CreateAccountHandler` uses projection for duplicate check (UNIQUE index on user_id + currency)

See [`adr/002-projections-for-read-side.md`](adr/002-projections-for-read-side.md) for rationale.
