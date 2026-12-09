# ADR-0005: Contract-first OpenAPI with generated frontend client

Status: Proposed
Date: 2026-12-09

## Context
Frontend and backend are developed together but deployed separately, and devices may run older app versions. Hand-written API types drift and break silently.

## Decision
- Describe REST endpoints with **OpenAPI** (generated from code annotations or authored first; one source of truth checked into the repo).
- **Generate** the TypeScript client and types from it. CI regenerates and fails if the committed client is out of date.
- CI runs an **OpenAPI diff** and fails on breaking changes to a released version. Breaking changes require a new `/v2`.
- FHIR endpoints follow the FHIR spec and the capability statement in `fhir/`.

## Consequences
- Type-safe UI, early detection of breaking changes, living API documentation.
- Slightly more build tooling.

## Alternatives considered
- **Hand-written clients:** rejected (drift).
- **GraphQL:** rejected, sync and FHIR are resource-oriented and REST fits offline sync better.
