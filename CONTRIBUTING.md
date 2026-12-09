# Contributing

## Workflow
1. Feature spec in `docs/features/Fxx-*.md` is approved first.
2. Create a branch from `main`: `feature/F06-openmrs-ingestion` (fixes: `fix/<short-name>`).
3. Small, focused commits using Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).
4. Open a pull request into `main`; CI must pass; link the feature spec and tick its acceptance criteria.

## Code organisation (maintainability rules)
**Backend (`backend/`)** – modular monolith, package by feature (not by layer):
```
org.ihvn.cpmrs
  ├─ shared/          # cross-cutting: security, audit, errors, time, ids
  ├─ <feature>/       # e.g. patient, devolution, dispensing, stock, sync, fhir
  │    ├─ api/        # controllers / FHIR providers, DTOs
  │    ├─ domain/     # entities, domain services, business rules
  │    ├─ repo/       # Spring Data repositories
  │    └─ ...
```
- A feature talks to another feature only through its public service interface.
- Business rules live in the domain layer, never in controllers.
- DB changes only via Flyway migrations; no manual schema edits.
- Every feature ships with unit + integration tests (Testcontainers).

**Frontend (`frontend/`)** – feature folders (`src/features/<feature>/`), shared UI in `src/components`, offline data access in `src/db`, sync in `src/sync`. Strict TypeScript, no `any`.

**General** – small functions, meaningful names, comments only where the *why* isn't obvious, no secrets in the repo (use environment variables).
