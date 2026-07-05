# Account BC (Event Sourced)

Aggregate state is rebuilt by replaying events from `event_store`; reads go
through `account_projections` (O(1), sync-updated on every event).

Invariants: bcmath money (2dp) · currency must match · no negative balance ·
positive-amount guard · insufficient-funds check.

Key classes: `Account` (aggregate), `TransferMoneySaga` (orchestrator),
`MoneyTransferDomainService`, `TransferLimitPolicy`, `AccountProjectionHandler`.

Detail:
- Structure (entities, VOs, exceptions, services, specs, policies, ports) → [`docs/bounded_contexts.md`](../../docs/bounded_contexts.md#bounded-context-account)
- Events & event sourcing mechanics → [`docs/event_catalog.md`](../../docs/event_catalog.md#account-srcaccountdomainevent)
- Commands, queries, handlers, saga, API Platform, projections → [`docs/cqrs_read_write_split.md`](../../docs/cqrs_read_write_split.md#account)
- Decisions → [`docs/adr/001-event-sourcing-for-account.md`](../../docs/adr/001-event-sourcing-for-account.md), [`002-projections-for-read-side.md`](../../docs/adr/002-projections-for-read-side.md)
