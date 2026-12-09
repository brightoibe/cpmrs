# ADR-0001: Modular monolith with strict module boundaries

Status: Proposed
Date: 2026-12-09

## Context
CPMRS will grow feature by feature (about 20 features). A small team maintains it. It runs on IHVN servers with Docker Compose, for about 80 pharmacies. Microservices would add operational cost (many deployables, network calls, distributed transactions) that the team and scale do not justify. An unstructured monolith, however, becomes hard to change.

## Decision
Build **one deployable backend** organised as **modules** with enforced boundaries and one-way tier dependencies (see ARCHITECTURE.md §3). Modules talk through a small public API or events. Each module owns its tables.

## Consequences
- Simple to deploy, debug and transact within a module.
- Modules can later be extracted to services if a real need appears, because boundaries are already clean.
- Needs discipline and automated checks (ADR-0002), otherwise boundaries erode.

## Alternatives considered
- **Microservices:** rejected for now (operational overhead, no scale need).
- **Layered monolith (controller/service/repository packages):** rejected, it spreads each feature across the codebase and hides coupling.
