# User BC (CRUD)

Doctrine ORM entity, no event sourcing. Provides authentication (implements
Symfony `UserInterface` + `PasswordAuthenticatedUserInterface`). Domain events
are collected via `DomainEventsTrait` and dispatched by the repository through
Messenger (sync).

Invariants: private constructor — create via `User::create()` (records
`UserCreatedEvent`); `Email` validated + normalised to lowercase; passwords
hashed through the `PasswordHasherInterface` domain port.

Key classes: `User`, `Email`, `UserRole`, `DoctrineUserRepository`,
`SymfonyPasswordHasher`.

Detail:
- Structure (entity, VOs, exceptions, ports, repository) → [`docs/bounded_contexts.md`](../../docs/bounded_contexts.md#bounded-context-user)
- Domain events → [`docs/event_catalog.md`](../../docs/event_catalog.md#user-srcuserdomainevent)
- Commands, handlers, API Platform → [`docs/cqrs_read_write_split.md`](../../docs/cqrs_read_write_split.md#user)
