# ADR-004: Inject dependencies through initializers

- Status: Accepted
- Date: 2026-11-10
- Deciders: Mobile team

## Context

After introducing repositories ([[ADR-003-repository-pattern]]), some ViewModels
created their own repositories (`let repo = UserRepositoryImpl()`) or reached
shared instances through global singletons (`.shared`, Kotlin `object`). This
hid dependencies, made ViewModels impossible to test with fakes, and tied them
to concrete data-layer classes.

## Decision

Dependencies are **passed in through the initializer/constructor** as protocols
(Swift) or interfaces (Kotlin). A type never creates the collaborators it
depends on.

Rules:

- A `ViewModel` must not create its own repository or `APIClient`.
- A `ViewModel` depends on the repository protocol/interface, not on a concrete
  class.
- Avoid reaching dependencies through global singletons (`.shared`, `object`)
  where they could be injected.

## Consequences

- ViewModels can be unit-tested with fake repositories.
- The composition root (app start-up or a DI container) is the single place
  where concrete implementations are chosen.
- A ViewModel that creates its own dependencies is an architecture violation and
  should be reported, for example:
  "[HIGH] ViewModel creates its own repository — violates ADR-004 (Dependency Injection)".
