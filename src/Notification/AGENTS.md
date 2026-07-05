# Notification BC (CRUD)

**Consumes Integration Events** (`Shared/Integration/Event/`), not Transaction
domain events — this decouples Notification from Transaction BC. Cross-context
reads go through anti-corruption query ports (raw DBAL, no User/Account domain
dependencies).

Key classes: `NotificationLog`, `NotificationType`,
`Transaction{Created,Completed,Failed}NotificationHandler`,
`DoctrineNotification{User,Account,History}Query` (ACL adapters).

Detail:
- Structure (entity, VO, exception, repository, ACL ports) → [`docs/bounded_contexts.md`](../../docs/bounded_contexts.md#bounded-context-notification)
- Integration Events it consumes → [`docs/event_catalog.md`](../../docs/event_catalog.md#integration-events-published-language)
- Handlers, history query, API endpoint → [`docs/cqrs_read_write_split.md`](../../docs/cqrs_read_write_split.md#notification)
- Decision → [`docs/adr/004-integration-events-separation.md`](../../docs/adr/004-integration-events-separation.md)
