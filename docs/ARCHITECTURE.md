# CPMRS Architecture

| | |
|---|---|
| **Status** | Draft v0.1, for review |
| **Audience** | Developers and maintainers (today and in future) |
| **Related** | [SPEC.md](SPEC.md) §4–5 (what the system must do), [adr/](adr/) (why we decided), [../CONTRIBUTING.md](../CONTRIBUTING.md) (how we work) |

The goal is simple: **a new feature, service, form or integration should be added by writing one new module or one piece of configuration, not by editing many existing ones.** Everything below serves that.

---

## 1. Design principles

| # | Principle | In practice |
|---|---|---|
| P1 | **Configuration over code** | Things the programme will keep changing (forms, services, identifier types, option lists, products, referral services, alert thresholds, price lists) are **data managed by admins**, not code. A new TB screening form is zero code. |
| P2 | **Modular monolith, strict boundaries** | One deployable, many modules with enforced boundaries (verified by tests, not by good intentions). Split into services later only if needed. |
| P3 | **Dependencies point one way** | Modules are in tiers; a module may depend only on lower tiers. Upward communication is by **events**. No cycles. |
| P4 | **Domain at the centre** | Business rules (VL rules, stock rules, form validation) live in pure domain code that does not know about HTTP, SQL, FHIR or Spring. |
| P5 | **Ports and adapters at every edge** | OpenMRS, SMS/WhatsApp, file storage, identity provider, printers are behind interfaces. Swapping or adding one touches one adapter. |
| P6 | **FHIR at the boundary and in the form engine** | Core entities are relational and queryable. FHIR is produced and consumed by mappers at the edges; the form engine stores FHIR natively (ADR-0004). |
| P7 | **Offline-first is a platform capability** | A generic sync engine; a feature registers *what* to sync, never *how*. |
| P8 | **Append-only for facts** | Dispenses, stock movements, form revisions and audit rows are never overwritten. Corrections are new rows. |
| P9 | **Evolvable by default** | Versioned APIs, versioned forms, versioned sync protocol, tolerant readers, additive migrations. Devices can be weeks behind. |
| P10 | **Boring technology, explicit decisions** | Mainstream, well-supported tools. Every significant choice is an ADR. |

---

## 2. System context

```mermaid
flowchart LR
  subgraph Pharmacy["Pharmacy device (browser PWA)"]
    UI["React UI"] --> LOCAL["IndexedDB + outbox"]
    LOCAL --> SYNC["Sync client"]
  end
  SYNC -- "HTTPS REST (versioned)" --> API
  subgraph IHVN["IHVN data centre (Docker Compose)"]
    API["CPMRS backend<br/>(Spring Boot modular monolith)"]
    DB[("PostgreSQL")]
    FILES[("File store")]
    API --> DB
    API --> FILES
  end
  OMRS["Facility OpenMRS 3.x"] -- "FHIR / REST JSON,<br/>OAuth2 client credentials" --> API
  API -- "FHIR / REST JSON" --> OMRS
  API --> SMS["SMS / WhatsApp provider"]
  ADMIN["Admin console<br/>(same web app)"] --> API
```

---

## 3. Backend architecture

### 3.1 Technology
Java 21, Spring Boot 3.x, **Spring Modulith** (module boundaries, events, module tests), Spring Data JPA, Flyway, HAPI FHIR (structures, parsers, validation; not the JPA server), PostgreSQL, Testcontainers, ArchUnit. (ADR-0001, ADR-0002)

### 3.2 Module map (tiers)

```mermaid
flowchart TB
  subgraph T4["Tier 4: edges (adapters and views)"]
    openmrs["openmrs<br/>(inbound + outbound)"]
    notifications
    reporting
    web["admin and pharmacy web API"]
  end
  subgraph T3["Tier 3: operations"]
    dispensing
    stock
    sales["sales (F15)"]
    credit["credit (F16)"]
  end
  subgraph T2["Tier 2: client and clinical"]
    client
    forms["forms (engine)"]
    hiv["hiv (enrolment, devolution, VL rules)"]
    referral
    appointment
    alerts
  end
  subgraph T1["Tier 1: reference data"]
    org["org (pharmacy, facility, supported sites)"]
    catalogue["catalogue (products, services, option lists, regimens)"]
    identifiers
  end
  subgraph T0["Tier 0: platform kernel"]
    iam["iam (users, roles, devices, scope)"]
    audit
    settings["settings and feature flags"]
    sync["sync engine"]
    events["events and outbox"]
    fhirkit["fhirkit (profiles, mapping helpers)"]
    files
  end
  T4 --> T3 --> T2 --> T1 --> T0
```

**Rule:** a module may use the public API of modules in **its own tier or lower tiers only**, and cycles within a tier are not allowed. If a lower module needs to react to something in a higher one, the higher one **publishes an event** and the lower one (or any module) **subscribes**. Verified in the build (§9).

| Module | Owns | Feature(s) |
|---|---|---|
| `iam` | Users, roles, permissions, devices, data **scope** (pharmacy/facility), tokens | F01–F03 |
| `audit` | Audit log (who/what/when/before/after), read-access logging | F01 |
| `settings` | Typed configuration store, feature flags, thresholds | F01 |
| `sync` | Generic push/pull engine, cursors, outbox ingestion, device sync status | F04 |
| `events` | Domain-event publication, durable **outbox** for external delivery, retry | all |
| `fhirkit` | FHIR profiles (StructureDefinitions), code systems, mapping utilities, validators | all |
| `org` | Pharmacies, facilities, supported-sites list, delivery mode | F02, F06, F18 |
| `catalogue` | Products, services, option lists, regimen and DSD code tables, price lists (retail part in `sales`) | F13 |
| `identifiers` | Identifier types, pattern generator, number blocks | F05a |
| `client` | Patient (demographics, contacts, identifiers link), duplicate detection, walk-in registration | F05 |
| `forms` | Form definitions (Questionnaire), versions, runtime, validation, extraction, triggers, item-type plug-ins | F12, F12a |
| `hiv` | HIV programme enrolment, devolution, VL status and due rules, clinical summary store | F06–F10 |
| `referral` | Referral slips, per-service referrals, Part B, delivery status | F18 |
| `appointment` | Appointments and reminders requests | F11 |
| `alerts` | Alert/flag engine with pluggable rules | F10 |
| `stock` | Batches, movements, receipts, counts, reconciliation | F13 |
| `dispensing` | Drug dispense, prescriptions, refill rules | F08 |
| `sales`, `credit` | POS, payments, credit book (retail) | F15, F16 |
| `openmrs` | Adapter: inbound snapshots, outbound dispense feed and referral bundles, auth per facility | F06, F09, F18 |
| `notifications` | SMS/WhatsApp adapter, templates, delivery status | F11 |
| `reporting` | Read models, dashboards, exports | F14 |

Modules start small: if a module is only a thin table plus a service, that is fine. The map is the **target**; modules are created when their feature is built.

### 3.3 Inside a module (hexagonal, package by feature)

```
org.ihvn.cpmrs.<module>
  ├─ <Module>Api.java            # public interface other modules may call
  ├─ <Module>Events.java         # public event types (records) this module publishes
  ├─ <PublicDto>.java            # public value types (kept minimal)
  └─ internal/                   # NOT visible to other modules (enforced)
       ├─ web/                   # REST controllers, FHIR providers, request/response DTOs
       ├─ application/           # use-case services (transactions, orchestration)
       ├─ domain/                # entities, value objects, domain services, rules (pure Java)
       ├─ persistence/           # JPA repositories, mappers
       └─ adapter/               # outbound ports' implementations (e.g. HTTP clients)
```

Rules:
1. `web → application → domain`; `persistence` and `adapter` implement interfaces declared in `domain`/`application`. **Domain imports nothing from Spring, JPA, HAPI or Jackson** (ArchUnit-checked). JPA entities are separate from the domain model where the rules are non-trivial; simple reference data may use the JPA entity directly.
2. A controller contains **no business logic**; it validates, calls one use case, maps the result.
3. Other modules call `<Module>Api` or subscribe to `<Module>Events`. They never touch `internal`.
4. Each module owns its tables (prefix `<module>_`). **No cross-module joins in write paths**; read-side joins only in `reporting` through database views or dedicated read models.
5. Transactions are per use case; cross-module effects go through events (published inside the transaction, delivered after commit, with a persistent event log).

### 3.4 Events and the outbox
- **Internal events** (Spring Modulith `ApplicationModuleListener`, persisted event publication registry): e.g. `ClientRegistered`, `FormResponseSubmitted`, `ReferralIssued`, `StockMovementRecorded`, `VlResultReceived`, `DispenseRecorded`. Subscribers are idempotent.
- **External delivery** (OpenMRS, SMS) always uses the **transactional outbox**: the event and the outbox row are written in the same transaction; a worker delivers with retry and back-off, records attempts, and exposes status (matches F12a/F18 "pending/sent/failed, retry").
- This is how F12 forms trigger stock movements, referrals, alerts and appointments **without `forms` knowing those modules exist**.

### 3.5 Extension points (SPIs)

Each is a small interface in the owning module; new behaviour = a new implementation, no change to the engine.

| Extension point | Owner | Implemented by | Example |
|---|---|---|---|
| `FormItemType` | `forms` | Any module | `stock` registers the **commodity** item type (validation, batch picker contract, extraction to stock movement) |
| `FormSubmissionListener` (event) | `forms` | Any module | `referral` creates referrals from HTS triggers; `appointment` creates the 3-month retest |
| `FormTriggerAction` | `forms` | Any module | Raise alert, create referral, book follow-up, set attribute |
| `AlertRule` | `alerts` | `hiv`, `stock`, `referral`, … | VL due soon, VL overdue, stock near expiry, referral still open |
| `SyncEntityHandler` | `sync` | Any module with offline data | Declares entity type, scope query, pull page, idempotent apply |
| `IdentifierGenerator` token | `identifiers` | `identifiers` (add a token) | New pattern token |
| `OutboundDelivery` | `events` | `openmrs`, `notifications` | OpenMRS FHIR delivery; REST JSON delivery; SMS |
| `InboundMapper` | `openmrs` | `openmrs` | OpenMRS snapshot → `hiv` use cases |
| `ReportDefinition` | `reporting` | Any module | Commodity consumption, VL cascade |
| `ReferralServiceCatalog` / option lists | `catalogue` | admin data | 31 national services |

### 3.6 FHIR strategy (see ADR-0004)
- **Forms module:** stores `Questionnaire` and `QuestionnaireResponse` as FHIR JSON (JSONB) plus flattened `form_answer` rows for reporting; extracts FHIR `Observation`s.
- **All other modules:** relational domain model. A `FhirMapper` per resource lives in the module's `adapter` (or in `openmrs` for the integration) and converts at the boundary. FHIR types **never** appear in domain code.
- Profiles, code systems and example bundles live in `fhir/` in the repo, versioned, and are used by contract tests.

### 3.7 Data scoping and security (cross-cutting, one mechanism)
- Every scoped table carries `pharmacy_id` and/or `facility_id`.
- A single **`AccessScope`** is resolved per request from the token and applied automatically (Hibernate filter plus repository base class). Feature code does not write scope conditions by hand.
- **Defence in depth:** PostgreSQL **row-level security** on tables holding client data, set per connection (ADR-0006, decision requested).
- Permissions are **declarative** (`@RequiresPermission("referral.create")`) and defined in a permission catalogue, so a new feature declares permissions in one file.
- Every read of client data and every write goes through `audit`; this is done by the framework (aspect and event), not by each feature.
- HIV-related data has an additional confidentiality scope check (SPEC §11).

### 3.8 Database
- One PostgreSQL schema; **module-prefixed tables**; **Flyway** migrations per module in `db/migration/<module>/V<yyyyMMddHHmm>__<what>.sql`.
- Rules: additive first (**expand → migrate → contract** across releases), no destructive change while a supported client version needs it; no manual schema edits; migrations are tested against a copy of realistic data.
- IDs: client-generated **UUIDv7** for anything created offline; server surrogate keys elsewhere.
- JSONB only where the shape is externally defined (FHIR payloads, form definitions, settings); everything queryable is relational columns.

### 3.9 API design
- Versioned: `/api/v1/...` (REST), `/fhir/...` (FHIR R4, for OpenMRS), `/sync/v1/...`. A breaking change means `v2` served alongside `v1`.
- **Contract-first OpenAPI**; the frontend TypeScript client and types are **generated** from it so UI and API cannot drift. CI fails on an accidental breaking change (OpenAPI diff).
- Errors: RFC 9457 problem details for REST, `OperationOutcome` for FHIR. Idempotency keys on every write that can be retried (sync, OpenMRS).
- Pagination, filtering and sorting follow one convention across modules.

### 3.10 Configuration and feature flags
- `settings` module: typed settings with defaults, per-environment and per-pharmacy overrides, audit on change. Thresholds (VL lead time, block sizes, overdue days) live here, not in code.
- **Feature flags** let an unfinished module be merged to `main` but not exposed; flags are removed after release.

### 3.11 Observability and operations
Structured JSON logs with a **correlation ID** carried from the sync batch through events and outbox deliveries; health/readiness endpoints; metrics (sync duration, outbox lag, failed deliveries, per-pharmacy last sync); alerting on outbox backlog. Backups and restore are tested, not assumed. Config only through environment variables and secrets files, never in the repo.

---

## 4. Frontend architecture

### 4.1 Technology
React, TypeScript (strict), Tailwind, Vite, PWA with Workbox, IndexedDB via Dexie, TanStack Query for server state where online, generated API client.

### 4.2 Structure
```
frontend/src
  ├─ app/                  # shell, routing, providers, layout, auth guard
  ├─ platform/             # cross-cutting: auth, sync client, db, permissions, i18n, error boundary
  │    ├─ db/              # Dexie instance, migrations, entity registry
  │    └─ sync/            # outbox, cursors, engine (generic)
  ├─ features/<feature>/   # one folder per feature, mirrors backend module names
  │    ├─ api/ (generated + thin wrappers)  ├─ model/ (types, pure logic)
  │    ├─ data/ (Dexie tables, sync registration)  ├─ ui/ (components)  └─ routes
  ├─ forms-runtime/        # form renderer and FHIRPath evaluation (isolated package)
  └─ components/           # design-system components, no business logic
```

### 4.3 Rules
1. **Pure logic in `model/`** (rules, calculations, validators) with unit tests, no React and no I/O. The same rule text lives once: where a rule must run on both sides (form calculations, enableWhen) it is **FHIRPath evaluated by the same expression library on both sides**, checked by a shared conformance suite.
2. **UI reads from the local DB** (live queries), never directly from the network; writes go to the local DB and outbox (P7).
3. A feature registers its offline entities once: `registerSyncEntity({ name, table, schemaVersion, toWire, fromWire })`. The sync engine does the rest.
4. Features import from `platform/` and `components/` only; **feature-to-feature imports are forbidden** except through a feature's `index.ts`. Enforced by lint (§9).
5. The **form renderer** is a separate, lazy-loaded package that knows only `Questionnaire` and plug-in item types (e.g. commodity picker, identifier display). Features supply item-type plug-ins; the renderer is replaceable (F12 §11).
6. No `any`, no business logic in components, no global mutable state outside `platform/`.

### 4.4 Local database versions
Dexie schema versions are explicit and migrate in order. The app refuses to sync if its schema is older than the server's minimum (see §6).

---

## 5. Offline and sync architecture

The engine is generic; features plug in (P7).

| Concern | Design |
|---|---|
| **Entity registration** | Server: `SyncEntityHandler` per entity (type, scope query, change feed, idempotent apply, validation). Client: `registerSyncEntity`. Adding offline support for a feature = one handler each side |
| **Change feed** | Each syncable table has a monotonically increasing `change_seq` (or `updated_at` + id cursor); pull returns pages ordered by it |
| **Push** | Batches of ordered changes with `deviceId`, `batchId`, per-change `changeId` (idempotent); per-change result so one bad record does not block the batch |
| **Conflicts** | By entity kind, declared in the handler: **append-only** (events/facts), **last-write-wins with audit** (demographics), **server-authoritative** (config), **read-only** (OpenMRS clinical data) |
| **Rejections** | A rejected change is kept, shown to the user with a reason, and never silently dropped (e.g. expired batch, stock discrepancy is accepted and flagged instead) |
| **Number blocks** | IDs and identifier serials allocated in blocks per device (F05a) |
| **Resumable** | Chunked and retry-safe over poor links |
| **Observability** | Per-device last sync, pending count, failures, protocol and app versions |

---

## 6. Compatibility and evolution (devices lag behind)

Pharmacies may run an old app version for weeks. Therefore:
1. **Sync protocol version** and **client app version** are sent on every request. The server publishes a `minimumSupportedClientVersion`; older clients are told to update before syncing and can still work offline meanwhile.
2. **Tolerant reader:** unknown fields are ignored; new fields are optional with defaults.
3. **Form definitions are versioned and immutable**; old responses are pinned to their version (F12 BR3); devices keep the current and previous version.
4. **API versions** run side by side for a deprecation period.
5. **Database migrations** are additive across at least two releases (expand/contract).
6. Local DB schema upgrades run automatically on app start, with a backup of unsynced outbox before migrating.

---

## 7. Integration architecture (OpenMRS and others)

- The `openmrs` module is an **adapter**: it translates between OpenMRS FHIR/REST and CPMRS use cases (`hiv`, `referral`, `forms`). Nothing else in the codebase knows OpenMRS exists.
- **Inbound:** `POST /fhir` (transaction Bundle) → authenticate (OAuth2 client credentials, one client per facility) → idempotency check → `InboundMapper` → use case in `hiv`/`client` → audit → `OperationOutcome`.
- **Outbound:** an event (e.g. `ReferralIssued`) → outbox → `OutboundDelivery` implementation chosen by the facility's `delivery_mode` (FHIR or REST JSON) → retry and status. Adding a third mode = a new `OutboundDelivery`.
- **Contract tests:** sample bundles and expected `OperationOutcome`s live in `fhir/` and are used by CI, and can be handed to the OpenMRS-module team as the contract.
- Same pattern for SMS/WhatsApp (`notifications`) and any future system (DHIS2, NDR).

---

## 8. Cross-feature flows (how the pieces fit)

**HTS positive result (F12a → F18 → F13 → openmrs):**
1. `forms` validates and stores the HTS `QuestionnaireResponse`, extracts Observations, publishes `FormResponseSubmitted`.
2. `stock` (listener / `FormItemType`) records movements for the kits and condoms used.
3. `referral` (listener, via `FormTriggerAction`) creates the suggested referral for service 2 (ART) and raises the alert via `alerts`.
4. `appointment` is not involved unless a trigger asks.
5. When the referral slip is issued, `referral` publishes `ReferralIssued`; `openmrs` builds the Bundle (referral plus the attached HTS response), writes the outbox row, and delivers it at the next sync.

None of these modules calls the others directly except through the public APIs/events above.

---

## 9. Quality gates (architecture as tests)

| Gate | Tool | What it enforces |
|---|---|---|
| Module boundaries | Spring Modulith `ApplicationModules.verify()` | No access to another module's `internal`; no cycles |
| Tier direction | ArchUnit | Lower tiers do not depend on higher tiers |
| Domain purity | ArchUnit | `domain` has no Spring/JPA/HAPI/Jackson imports |
| Layering in a module | ArchUnit | `web` does not touch `persistence` |
| No hand-written scope filters | ArchUnit / code review rule | Scope only via `AccessScope` |
| DB | Flyway `validate`; Testcontainers integration tests | Migrations apply on a clean and on a previous-version DB |
| API contract | OpenAPI diff in CI | No accidental breaking change; client regenerated |
| FHIR contract | Profile validation + sample bundle tests | Mapping stays valid |
| Frontend boundaries | ESLint boundaries plugin / dependency-cruiser | Features import only `platform`, `components`, own folder |
| Types | `tsc --strict`, ESLint | No `any` |
| Offline behaviour | Playwright (offline mode, flaky network, duplicate retry) | Acceptance Gherkin for offline and sync scenarios |
| Formatting | Spotless (Java), Prettier/ESLint | Consistency, no review noise |
| Secrets | gitleaks in CI | Nothing sensitive in the repo |

Test pyramid: many fast **domain unit tests**, **module integration tests** (Spring Modulith `@ApplicationModuleTest` + Testcontainers), few end-to-end flows taken from the Gherkin in each feature spec. Every feature's Gherkin scenarios become automated tests (backend and/or Playwright) before the feature is "done".

---

## 10. How to add things (the payoff)

| I want to… | What to do | Code? |
|---|---|---|
| Add a **TB screening / EAC / NCD form** | Admin builds and publishes it in the form builder; links a service in the service catalogue | **No** |
| Add a new **service** or **referral service code** | Admin adds it to the catalogue and option list | **No** |
| Add a new **identifier type** or pattern | Admin configures it (new token only if truly new) | No (rarely a token) |
| Add a **commodity** or product | Admin adds it to the catalogue | No |
| Change **VL thresholds**, overdue days | Admin changes a setting | No |
| Add a **new kind of form question** | Implement `FormItemType` (backend) and a renderer plug-in (frontend) | Small |
| Add a **new alert** | Implement `AlertRule` | Small, one class + test |
| Add a **new post-submit action** | Implement `FormTriggerAction` | Small |
| Add a **new report** | Implement `ReportDefinition` | Small |
| Add a **new entity that works offline** | One `SyncEntityHandler` and one `registerSyncEntity` | Small |
| Add a **new integration** (e.g. NDR, DHIS2) | New adapter module implementing `OutboundDelivery`/inbound mapper | One module |
| Add a **new feature module** | Create `<module>` with `Api`, `Events`, `internal/…`, Flyway folder, permissions, tests; register tier; add spec in `docs/features/` | One module |
| Swap the **SMS provider** | New `notifications` adapter | One class |
| Swap the **form renderer** | Replace `forms-runtime`; `Questionnaire` JSON is unchanged | One package |

---

## 11. Decisions requested

| # | Decision | Recommendation |
|---|---|---|
| A1 | Adopt **Spring Modulith** for module verification and events (ADR-0001/0003) | Yes |
| A2 | Use PostgreSQL **row-level security** as defence in depth (ADR-0006) | Yes, for tables with client data |
| A3 | **Auth server:** Keycloak (separate service, richer admin, SSO) or embedded Spring Authorization Server (one fewer service) (ADR-0007) | Keycloak if IHVN already runs it; else embedded |
| A4 | **Generated API client** from OpenAPI with CI breaking-change check (ADR-0005) | Yes |
| A5 | Single repo (monorepo) for backend, frontend, FHIR artefacts and docs | Yes (already in place) |
| A6 | **Minimum supported client version** policy: how long may a device be behind? | 8 weeks, then forced update before sync |
| A7 | Run **Playwright offline tests** in CI from F01 | Yes |

---

## 12. What happens next
1. Approve this document and the ADRs (or mark changes).
2. **F01 Foundation** is built to this architecture: repository skeleton, Spring Modulith modules for the Tier 0 kernel, ArchUnit and Modulith checks, Flyway, OpenAPI generation, frontend shell with the platform layer and sync entity registry, Docker Compose, CI (build, test, lint, architecture tests, secrets scan).
3. Each later feature then adds modules and configuration only, as described in §10.
