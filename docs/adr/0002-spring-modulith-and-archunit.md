# ADR-0002: Enforce boundaries with Spring Modulith and ArchUnit

Status: Proposed
Date: 2026-12-09

## Context
Boundaries only last if the build enforces them. We want module verification, module-scoped tests and persisted events with minimal custom code.

## Decision
Use **Spring Modulith** to declare and verify modules (`ApplicationModules.verify()`), to run module-scoped tests, and for event publication. Use **ArchUnit** for rules Modulith does not cover: tier direction, domain purity (no Spring/JPA/HAPI/Jackson in `domain`), layering inside a module. Frontend equivalent: ESLint boundaries or dependency-cruiser.

## Consequences
- A boundary violation fails CI, not a code review a month later.
- Adds two build dependencies and a short learning curve.
- Module public API must be kept small and deliberate.

## Alternatives considered
- **Conventions only (documented in CONTRIBUTING):** rejected, not enforceable.
- **Maven/Gradle multi-module build per module:** stronger isolation but heavier build and slower refactoring; can be adopted later per module if needed.
