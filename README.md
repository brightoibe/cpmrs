# CPMRS – Community Pharmacy Medical Record System

Offline-first pharmacy management system for retail community pharmacies supporting the
**CBM1 – Community pharmacy ART refill** DSD model for PLHIV (IHVN / ASPIRE, CDC/PEPFAR).

> Status: specification phase. Features are specified and built one at a time.

## Repository layout

| Folder | Contents |
|---|---|
| [`docs/`](docs) | Master specification ([SPEC.md](docs/SPEC.md)), [architecture](docs/ARCHITECTURE.md), [decision records](docs/adr), and one detailed spec per feature in [`docs/features/`](docs/features) |
| `docs/source/` | Original source documents and EMR form templates |
| `backend/` | Spring Boot (Java 21) API, FHIR endpoints, sync service |
| `frontend/` | React + TypeScript + Tailwind offline-capable PWA |
| `fhir/` | FHIR profiles, value sets, example bundles, CapabilityStatement (contract for the OpenMRS team) |

## Tech stack
Java 21 · Spring Boot 3 · PostgreSQL · HAPI FHIR · React · TypeScript · Tailwind · Vite · IndexedDB (Dexie) · Docker.

## Working agreement
- One feature = one spec file in `docs/features/` = one branch + pull request into `main`.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for branch naming, commit style and code-structure rules.
