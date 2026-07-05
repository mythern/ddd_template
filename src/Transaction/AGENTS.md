# Transaction BC (CRUD)

Plain CRUD aggregate (not event-sourced). **No Application layer** — write
operations are driven by Account's `TransferMoneySaga`. Emits internal domain
events; cross-BC consumers receive Integration Events (via `IntegrationEventMapper`),
never the domain events directly.

Invariants: `complete()` / `fail()` guard against double-completion.

Key classes: `Transaction`, `TransactionStatus`, `TransactionType`,
`DoctrineTransactionRepository`.

Detail:
- Structure (entity, VOs, exceptions, repository) → [`docs/bounded_contexts.md`](../../docs/bounded_contexts.md#bounded-context-transaction)
- Domain vs Integration events → [`docs/event_catalog.md`](../../docs/event_catalog.md#transaction-srctransactiondomainevent)
- Write path (driven by the saga) → [`docs/cqrs_read_write_split.md`](../../docs/cqrs_read_write_split.md#transaction)
