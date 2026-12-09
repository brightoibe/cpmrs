# Architecture Decision Records (ADRs)

Each significant decision is recorded in a short file so future maintainers know **why**, not just **what**. To change a decision, add a new ADR that supersedes the old one; do not rewrite history.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-modular-monolith.md) | Modular monolith with strict module boundaries | Proposed |
| [0002](0002-spring-modulith-and-archunit.md) | Enforce boundaries with Spring Modulith and ArchUnit | Proposed |
| [0003](0003-events-and-transactional-outbox.md) | Domain events inside, transactional outbox outside | Proposed |
| [0004](0004-fhir-strategy.md) | FHIR at the boundary and in the form engine; relational core | Proposed |
| [0005](0005-contract-first-api.md) | Contract-first OpenAPI with generated frontend client | Proposed |
| [0006](0006-data-scoping-and-rls.md) | One data-scoping mechanism plus PostgreSQL row-level security | Proposed |
| [0007](0007-authentication-server.md) | Authentication server choice | Open |
| [0008](0008-configuration-over-code.md) | Admin-managed configuration instead of code for changing programme content | Proposed |

## Template
```
# ADR-NNNN: Title
Status: Proposed | Accepted | Superseded by ADR-XXXX | Open
Date: YYYY-MM-DD

## Context
## Decision
## Consequences
## Alternatives considered
```
