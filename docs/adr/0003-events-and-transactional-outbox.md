# ADR-0003: Domain events inside, transactional outbox outside

Status: Proposed
Date: 2026-12-09

## Context
Features must react to each other without coupling: a submitted HTS form leads to stock movements, a referral, an alert and an OpenMRS delivery. External systems (OpenMRS, SMS) are unreliable and slow; deliveries must be retried, visible and idempotent.

## Decision
- **Inside the monolith:** modules publish **domain events**; other modules subscribe (Spring Modulith persisted event publication, delivery after commit, idempotent listeners).
- **To external systems:** write an **outbox row in the same transaction** as the business change. A worker delivers with retry and back-off, records every attempt and exposes status (pending / sent / failed) for the UI and for manual retry.

## Consequences
- Upstream modules never depend on downstream ones; new reactions are new subscribers.
- No lost deliveries after a crash; at-least-once delivery, so receivers must be idempotent (bundle identifiers, idempotency keys).
- Eventual consistency between modules must be reflected in the UI (e.g. "pending").

## Alternatives considered
- **Direct calls between modules:** rejected, creates cycles and tight coupling.
- **Message broker (Kafka/RabbitMQ):** rejected for now, extra infrastructure; the outbox can feed a broker later without changing publishers.
