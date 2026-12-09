# ADR-0006: One data-scoping mechanism plus PostgreSQL row-level security

Status: Proposed (decision requested)
Date: 2026-12-09

## Context
Users must see only their pharmacy's (or facility's) data, and HIV data is highly sensitive. If each feature writes its own scope conditions, one mistake leaks data.

## Decision
- Resolve an **`AccessScope`** once per request from the token. Apply it **automatically** to all scoped entities (Hibernate filter and a repository base class). Feature code never hand-writes pharmacy or facility conditions.
- Add **PostgreSQL row-level security** on tables with client data as a second line of defence, using a per-connection setting for the current scope.
- Programme managers get explicit, narrower read models (programme data only), never raw access to retail tables.

## Consequences
- A forgotten filter in one query cannot leak data across pharmacies.
- Adds some complexity to connection handling and tests (tests must set the scope).
- Reporting jobs that need cross-pharmacy access run under a dedicated role.

## Alternatives considered
- **Application-level filters only:** simpler, but a single bug exposes data.
- **Schema or database per pharmacy:** rejected, about 80 tenants with shared reporting and sync make this costly.
