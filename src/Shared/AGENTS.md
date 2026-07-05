# Shared Kernel

Cross-context building blocks: value objects, base domain exceptions, the
aggregate/event-sourcing infrastructure, the event store, and the cross-BC
Integration Events + mapper.

Invariants: `Money` guards negative amounts and currency mismatches;
`DoctrineEventStore` enforces optimistic concurrency via a version check.

Key classes: `Money`, `Currency`, `AbstractAggregateRoot`, `DomainEventsTrait`,
`AbstractDomainEvent`, `DoctrineEventStore`, `IntegrationEventMapper`.

Detail:
- Value objects & domain exceptions → [`docs/bounded_contexts.md`](../../docs/bounded_contexts.md#shared-kernel-non-event-structure)
- Aggregate base, domain event infra, event store → [`docs/event_catalog.md`](../../docs/event_catalog.md#shared-event-infrastructure)
- Integration Events (Published Language) & mapper → [`docs/event_catalog.md`](../../docs/event_catalog.md#integration-events-published-language)
