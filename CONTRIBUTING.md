# Contributing

## Workflow
1. Feature spec in `docs/features/Fxx-*.md` is approved first.
2. Create a branch from `main`: `feature/F06-openmrs-ingestion` (fixes: `fix/<short-name>`).
3. Small, focused commits using Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).
4. Open a pull request into `main`; CI must pass; link the feature spec and tick its acceptance criteria.

## Code organisation (maintainability rules)
The full rationale is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/adr/](docs/adr/). Summary:

**Backend (`backend/`)** – modular monolith, package by feature (not by layer), modules arranged in tiers (lower tiers never depend on higher ones; upward reactions use events):
```
org.ihvn.cpmrs.<module>
  ├─ <Module>Api.java        # public interface other modules may call
  ├─ <Module>Events.java     # public events this module publishes
  └─ internal/               # hidden from other modules (enforced)
       ├─ web/               # controllers, FHIR providers, DTOs
       ├─ application/       # use cases, transactions
       ├─ domain/            # entities, rules (pure Java: no Spring/JPA/HAPI/Jackson)
       ├─ persistence/       # repositories
       └─ adapter/           # implementations of outbound ports
```
- A module talks to another only through its `Api` or by subscribing to its events; never through `internal`.
- Business rules live in `domain`, never in controllers.
- Programme content (forms, services, identifier types, thresholds, option lists) is admin-managed data, not code.
- External deliveries (OpenMRS, SMS) always go through the transactional outbox.
- Client data access goes through the single `AccessScope` mechanism; do not write pharmacy/facility filters by hand.
- DB changes only via Flyway migrations (`db/migration/<module>/`), additive first (expand then contract).
- Every feature ships with unit + module integration tests (Testcontainers); its Gherkin scenarios become automated tests.
- Architecture tests (Spring Modulith `verify()`, ArchUnit) must pass in CI.

**Frontend (`frontend/`)** – `src/app`, `src/platform` (auth, db, sync, permissions), `src/features/<feature>` (api, model, data, ui), `src/forms-runtime`, `src/components`. Pure logic in `model/`; UI reads from the local DB; features register offline entities with the sync engine; features do not import each other (lint-enforced). Strict TypeScript, no `any`. API client is generated from OpenAPI.

**General** – small functions, meaningful names, comments only where the *why* isn't obvious, no secrets in the repo (use environment variables).
