# CPMRS – Community Pharmacy Medical Record System
## Product & Technical Specification (v0.2 – DRAFT)

> **Decisions confirmed so far:** Every service has a form (F12); all commodities (drugs, test kits, condoms, etc.) are documented per client; programme commodities and services are free (0.00) and accountable, retail items are priced by the pharmacy (F13); Java 21 / Spring Boot 3 / PostgreSQL; React PWA first, Kotlin later; FHIR R4 as exchange format; sync is user-initiated; first release = priority use cases + stock management; facility OpenMRS is **3.x** and the OpenMRS-side FHIR module is built by IHVN informatics in a **separate project** (CPMRS provides the API contract); OpenMRS pushes **full patient snapshots**; OpenMRS pulls the **pharmacy list** from a CPMRS API; repo is private on GitHub with one feature branch + PR per feature.
>
> Status: Draft for review. Items marked **[ASSUMPTION]** are my proposals and need your confirmation. Items marked **[OPEN]** are unresolved questions (see §14).
> Source: *CPMRS System Specification.docx* (IHVN user story) + planning discussion.

---

## 1. Overview

### 1.1 Purpose
CPMRS is a pharmacy management system for retail community pharmacies in Nigeria that dispense ART to stable People Living with HIV (PLHIV) under the **DSD model CBM1 – Community Pharmacy ART Refill**, while also supporting the full day-to-day operations of a retail pharmacy (registration, dispensing, sales, stock, credit, basic clinical encounters).

### 1.2 Context
- **Programme:** IHVN, funded by CDC/PEPFAR (ASPIRE project); ~380 facilities in Katsina, Rivers, FCT, Nasarawa; 250,000+ active patients.
- **Facility EMR:** OpenMRS, hosted inside each facility, normally offline; synchronises with NDR/CDR when a data assistant connects it to the internet.
- **CPMRS scale target:** ~80 retail pharmacies, ≥3 users each, plus informaticians, programme managers and facility data assistants.
- **Data exchange scope:** only PLHIV data is exchanged with OpenMRS. Non-PLHIV customer data stays within CPMRS.

### 1.3 Goals
1. Improve retention, adherence and viral suppression by letting stable PLHIV collect ART near home/work.
2. Guarantee **viral load (VL) safety**: no ART dispensing once annual VL is overdue; unsuppressed patients are returned to the facility.
3. Give pharmacies one tool for dispensing, sales, stock and credit so adoption is driven by business value, not just programme reporting.
4. Work reliably with **intermittent or no internet and unreliable power**.

### 1.4 Non-goals (v1)
- Native Kotlin/Android app (planned later; the API and sync protocol must be designed to support it).
- Full accounting/general ledger, insurance (NHIS) claims, e-commerce.
- Replacing OpenMRS for clinical HIV care.

---

## 2. Glossary

| Term | Meaning |
|---|---|
| PLHIV | Person living with HIV |
| DSD | Differentiated Service Delivery |
| CBM1 | Community pharmacy ART refill (DSD model) |
| ND / NE | Non-devolved / Not eligible (patient DSD status at facility) |
| VL | Viral load test; *suppressed* vs *unsuppressed* result |
| NDR / CDR | National / Clinical Data Repository |
| FHIR | HL7 FHIR R4 – data exchange standard |
| PWA | Progressive Web App (installable, offline-capable web app) |
| Devolution | Moving a stable patient from facility care to a DSD model/pharmacy |
| Fractional dispensing | Dispensing part of a pack/unit (e.g. 10 of 30 tablets) |
| Fragmented dispensing | Dispensing a prescription in several partial refills over time |

---

## 3. Actors & Roles

| Role | Typical user | Key permissions |
|---|---|---|
| **Pharmacist** | Pharmacy | Everything pharmacy-side: register/enrol, dispense, stock, billing, reports, manage pharmacy staff **[ASSUMPTION]** |
| **Clinician / Nurse** | Pharmacy | Register, HIV testing & TB screening, SOAP encounters, appointments; dispense ART only if permitted **[OPEN]** |
| **Pharmacy Technician / Cashier** | Pharmacy (optional) | Sales, billing, stock receiving; no PLHIV clinical data **[ASSUMPTION – confirm if needed]** |
| **System Administrator** | IHVN Health Informatician | Create pharmacies, users, roles; manage drug catalogue, regimens, facility linkage, sync clients; audit logs |
| **Programme Manager** | IHVN | Read-only patient dashboards across assigned scope; reports; performance dashboards; export |
| **Facility Data Assistant** | Hospital | Read-only patient dashboards for patients devolved from **their** facility |
| **Integration client** | Facility OpenMRS | Machine-to-machine API access (OAuth2 client credentials), scoped to one facility |

**Data scoping rule:** every record carries `pharmacy_id` and/or `facility_id`; users only see data in their scope. PLHIV data is further restricted (§11).

---

## 4. High-level Architecture

> The detailed architecture (principles, module map and tiers, extension points, events and outbox, frontend structure, compatibility rules, quality gates, "how to add things") is in [ARCHITECTURE.md](ARCHITECTURE.md), with decisions recorded in [adr/](adr/). This section is the overview.

```
 ┌────────────── Retail pharmacy (laptop / tablet) ─────────────┐
 │  Browser PWA (React + TS + Tailwind)                          │
 │   ├─ Service Worker (app shell cache, background sync hooks)  │
 │   ├─ IndexedDB (Dexie) – local data + outbox + sync cursor    │
 │   └─ Sync Engine (user-initiated "Sync now")                  │
 └───────────────────────────┬───────────────────────────────────┘
                             │ HTTPS (REST + FHIR), JWT
 ┌───────────────────────────▼───────────────────────────────────┐
 │  IHVN Data Center (Linux)                                      │
 │  Spring Boot (Java 21+, Spring Boot 3.x)                       │
 │   ├─ Core API (pharmacy ops)    ├─ Sync API (push/pull)        │
 │   ├─ FHIR API (HAPI FHIR types) ├─ Notification service (SMS/WA)│
 │   └─ Reporting/Dashboards                                      │
 │  PostgreSQL        Object store (prescription scans)           │
 └───────────────────────────▲───────────────────────────────────┘
                             │ HTTPS (FHIR), OAuth2 client creds
 ┌───────────────────────────┴───────────────────────────────────┐
 │  Facility OpenMRS (module/script pulls & pushes when online)   │
 └────────────────────────────────────────────────────────────────┘
```

### 4.1 Technology choices

| Layer | Choice | Notes |
|---|---|---|
| Frontend | React + TypeScript + Tailwind, built as PWA (Vite + Workbox) | Mobile/tablet-friendly, large tap targets |
| Local DB (browser) | IndexedDB via Dexie | Lightweight; avoids heavy WASM DBs on low-power devices **[ASSUMPTION]** |
| Backend | Java 21 LTS, Spring Boot 3.x, Spring Security, Spring Data JPA, Flyway | |
| FHIR | HAPI FHIR library (structures, validation, parsers) inside Spring Boot | Not the full HAPI JPA server – see §4.2 |
| Database | **PostgreSQL** | Lightweight enough, robust, JSONB for FHIR payloads **[ASSUMPTION – confirm]** |
| Auth | Spring Authorization Server or Keycloak; JWT access + refresh tokens | **[OPEN]** |
| Messaging | SMS gateway + WhatsApp Business API | Provider **[OPEN]** |
| Deployment | Docker Compose on IHVN Linux servers; Nginx reverse proxy; TLS | |
| Later | Kotlin Android app reusing the same Sync/FHIR API | API must be client-agnostic |

### 4.2 FHIR usage (**[ASSUMPTION]** – key design decision)
Use **FHIR R4 as the exchange format and as the canonical model for clinical/patient data**, but keep retail concerns (sales, stock, credit) in a relational domain model, because FHIR has no good native model for retail POS.

| CPMRS concept | FHIR resource |
|---|---|
| Client / patient | `Patient` (+ identifiers: pharmacy no., HIV/ART no., NDR id) |
| Next of kin | `Patient.contact` / `RelatedPerson` |
| Pharmacy / facility | `Organization`, `Location` |
| Pharmacist/clinician | `Practitioner`, `PractitionerRole` |
| Drug catalogue | `Medication` |
| Prescription | `MedicationRequest` |
| Dispense event | `MedicationDispense` |
| Viral load result | `Observation` (LOINC) |
| HIV test / TB screen / any service form | `Questionnaire` + `QuestionnaireResponse` + `Encounter`, extracted `Observation`s (see F12) |
| Appointment | `Appointment` |
| Referral | `ServiceRequest` / `Task` |
| SOAP encounter | `Encounter`, `Observation`, `Condition`, `Procedure` |
| Stock, commodity issues | Internal relational tables; non-drug commodities given to a client also as `SupplyDelivery`, receipts as `SupplyDelivery` (see F13 §7) |

FHIR **profiles** (Nigeria/IHVN extensions: DSD model, devolution status, ART regimen line, VL due date) will be defined as StructureDefinitions in the repo.

---

## 5. Offline-First & Synchronisation Design

### 5.1 Principles
1. The PWA is fully usable offline for all priority use cases once the device has been **provisioned** (logged in online at least once and initial data downloaded).
2. Writes always go to the local DB first and into an **outbox**; the UI never blocks on the network.
3. **Synchronisation is user-initiated** ("Sync now" button) with a visible connectivity indicator, last-sync time, and pending-changes count. Optional auto-sync prompt when connectivity is detected **[OPEN]**.
4. Sync is **incremental, idempotent, resumable and chunked** (small batches, retry-safe) to survive dropped connections on poor networks.
5. Minimal payloads (gzip, delta only, no heavy background processing – NFR power).

### 5.2 Sync protocol (outline)
- **Identity:** all client-created records use client-generated UUIDv7 IDs (collision-free offline).
- **Push:** client sends outbox batches `POST /sync/push` with `deviceId`, `batchId`, ordered changes; server applies idempotently (dedupe by `changeId`) and returns per-change result.
- **Pull:** client calls `GET /sync/pull?since=<cursor>` per entity type; server returns changes scoped to the pharmacy (patients devolved to it, drug catalogue, regimens, templates, stock settings, alerts) with a new cursor.
- **Order:** push first, then pull.
- **Conflict rules [ASSUMPTION]:**
  - Dispense, sale, stock movement, encounter: **append-only events** → never conflict.
  - Patient demographics: last-write-wins by server timestamp, with full audit history; PLHIV clinical fields from OpenMRS are **read-only** in CPMRS.
  - Drug catalogue/regimens/config: server authoritative.
  - Stock balances: computed from movements, not overwritten.
- **Security:** device registration, short-lived JWT + refresh, offline PIN/password re-verification, remote disable of a lost device (effective on next sync), local data wipe on revoke **[ASSUMPTION]**.
- **Local storage risk:** browser storage cannot be fully secured; mitigate with minimal local data scope, field-level encryption of PLHIV identifiers using a key derived from user credentials, auto-lock, and logout wipe options **[OPEN]**.

### 5.3 Facility OpenMRS ↔ CPMRS exchange
| Direction | Content | Mechanism |
|---|---|---|
| OpenMRS → CPMRS | Demographics + clinical data of **devolved** patients (regimen, last pickup, VL history, next VL due, DSD model, assigned pharmacy) | OpenMRS module/script `POST`s FHIR Bundle (transaction) when online |
| CPMRS → OpenMRS | Drug dispense records (`MedicationDispense`) for facility's patients | OpenMRS pulls `GET /fhir/MedicationDispense?_lastUpdated=gt…&facility=…` |
| OpenMRS → CPMRS | Latest viral load results | FHIR `Observation` push |
| Both | Patient dashboard available in each system | Derived from exchanged data |

Requirements: asynchronous, idempotent, resumable, authenticated with OAuth2 client credentials (one client per facility), full audit trail, retry with back-off on OpenMRS side.

---

## 6. Core Domain Rules (HIV / CBM1)

1. Only **stable** patients are devolved; status at facility is ND or NE. CPMRS only receives devolved patients.
2. A devolved patient is assigned to one **pharmacy** (changeable by reassign request **[OPEN]**) and one **parent facility**.
3. **Enrolment** into HIV programme at the pharmacy happens in person after the OpenMRS record arrives (matches the arrived record to the person in front of the pharmacist; confirms identity, consent).
4. **VL rule:** VL required every 12 months. At a configurable threshold before due date (default 30 days **[ASSUMPTION]**) the patient is flagged *VL Due Soon*; on/after due date, status becomes *VL Overdue* → **dispensing of ART is blocked** (with documented override only for authorised role **[OPEN]**) and the pharmacist is told to refer the patient to the facility.
5. **VL outcome** (received from OpenMRS):
   - *Suppressed* (<1000 copies/ml per Nigeria guideline **[confirm]**) → remains at pharmacy; next VL due +12 months.
   - *Unsuppressed* → patient flagged *Return to Facility*; dispensing blocked; referral/feedback loop created.
6. **Positive HIV test or presumptive TB** at the pharmacy → mandatory referral to facility.
7. Dispensing supports **fractional** and **fragmented** quantities; ART refill duration (e.g. 1/3/6 months) and quantity are constrained by programme rules **[OPEN]**.
8. Non-PLHIV clients are normal pharmacy customers; no data leaves CPMRS.

---

## 7. Feature Catalogue

Priority: **P1** = first release; **P2** = included in first release per your scope decision (stock management) or next.

| ID | Feature | Priority |
|---|---|---|
| F01 | Foundation: auth, roles, multi-pharmacy tenancy, audit log, device provisioning | P1 |
| F02 | Admin: pharmacies, users, facility linkage | P1 |
| F03 | Admin: drug catalogue (add/edit drugs, ART regimens) | P1 |
| F04 | Offline PWA shell & Sync engine | P1 |
| F05 | Client registration (PLHIV & non-PLHIV) | P1 |
| F06 | FHIR API + OpenMRS → CPMRS ingestion (demographics + clinical) | P1 |
| F07 | HIV programme enrolment (match arrived OpenMRS record) | P1 |
| F08 | Drug dispensing (incl. fractional & fragmented) | P1 |
| F09 | CPMRS → OpenMRS dispense feed (pull API) + VL result ingestion | P1 |
| F10 | Patient dashboard + alert/flagging engine (VL due, appointments, refills) | P1 |
| F11 | Appointment booking + SMS/WhatsApp reminders | P1 |
| F12 | **Dynamic Forms: form builder + runtime** (FHIR `Questionnaire` / `QuestionnaireResponse`, publish, versioning, dashboard forms) | P1 |
| F12a | HIV Testing Service (HTS) intake & TB screening **as published forms** (+ referral triggers); further forms (EAC, NCD) added by admins | P1 |
| F13 | **Commodities, stock & accountability**: drugs, test kits, condoms and other commodities documented per client; programme (free, accountable) vs retail (priced) stock; service catalogue (every service has a form) | P2 (in release 1) |
| F14 | Reports & performance dashboards (programme managers) | P1/P2 |
| F15 | Sales/POS & payments for **retail** items and services only; programme items are always 0.00 and cannot be paid for (F13); mixed-visit receipts | P2 (needed for "end-to-end" – see §14) |
| F16 | Informal credit ("Book") sales | P3 |
| F17 | Quick SOAP encounter (+ procedure & nursing notes) – delivered as a form on F12 | P3 |
| F18 | **Client referrals** (national HTS 005: Part A slip + Part B, 31 services, return-to-facility, printing, OpenMRS delivery with service forms attached) | P1 (needed by HTS and DSD discontinuation) |
| F19 | Prescription scan upload | P3 |
| F20 | Kotlin Android app | Later |

> Suggested build order: F01 → F02 → F03 → F04 → F05 → F06 → F07 → **F13 (catalogue, batches, movements core)** → F08 → F09 → F10 → F11 → F12 → F12a → **F18 (referrals, right after F12a)** → F13 (accountability, stock-take, reports) → F14 → … Dispensing (F08) and forms with commodities (F12/F12a) both depend on the F13 core, so it is built first. Each feature gets its own detailed spec section (user stories, data, API, UI, acceptance criteria, offline behaviour, tests) in §15 before it is built.

---

## 8. Feature Outlines (user stories – to be detailed one by one)

### F01 Foundation
- As a user I can log in online, and offline after a device has been provisioned.
- As an admin I can disable a user/device.
- All data changes are audit-logged (who, when, device, before/after).

### F02 Admin – pharmacies & users
- Create pharmacy (name, licence no., state/LGA, address, GPS optional, linked facilities); create users with roles; reset passwords; link data assistants to facilities; assign programme managers to scope (state/all).

### F03 Drug catalogue
- Admin adds drugs: name, generic name, strength, form, pack size, dispensing unit, ART flag, regimen/line, barcode optional, active/inactive.
- Dispense UI uses a searchable dropdown fed by this catalogue (synced to devices).

### F05 Client registration
- Fields: names, DOB (or estimated age), gender, address, phone, next of kin (name, phone, relationship); flag *is PLHIV (devolved)* only via F06/F07.
- **Multiple identifiers per patient, configured by the admin** (F05a): each identifier type is *manual* (with format check) or *auto-generated* from a pattern (site code, year, month, serial, random suffix), with uniqueness scope, monthly/yearly counter reset and offline-safe number blocks. OpenMRS identifiers (hospital/ART no., NDR ID) arrive via F06 as read-only. Full spec: [features/F05a-patient-identifiers.md](features/F05a-patient-identifiers.md).
- Duplicate detection (name + DOB + phone); tap-friendly, minimal typing.

### F06 Inbound OpenMRS data
- FHIR transaction Bundle intake, validation, idempotent upsert, rejected-bundle report visible to admins.
- Arrived patients appear in pharmacy's **"Awaiting enrolment"** list after sync.

### F07 HIV programme enrolment
- Pharmacist searches arrived record, verifies identity with patient present, confirms consent and enrols; status becomes *Active at pharmacy*; event feeds back to facility.

### F08 Dispensing
- Select patient → select drug(s) from dropdown → quantity (supports fractions, e.g. ½ tab and partial packs) → days supplied → confirm; prevents dispensing when blocked (VL overdue, unsuppressed, not enrolled) or stock expired. ART drugs come from **programme stock** (free, billing class Programme); each dispense creates stock movements and commodity lines per F13.
- Fragmented dispensing: link multiple partial dispenses to one prescription/refill entitlement and show remaining balance.
- Prints/shows dispense slip.

### F09 Dispense feed & VL ingestion
- FHIR `MedicationDispense` search API for OpenMRS; VL `Observation` ingestion updates VL status and due date.

### F10 Patient dashboard & alerts
- Demographics, programme status, regimen, last/next pickup, VL history/status, appointments, dispense history, referrals, alerts (VL due soon/overdue, missed appointment, refill due, return to facility). Same dashboard (read-only) for programme managers and facility data assistants.

### F11 Appointments & reminders
- Book/reschedule/cancel; reminders via SMS/WhatsApp queued on server (requires online); message templates; delivery status; opt-out.
- Offline: appointments created offline; reminders sent after sync **[limitation to confirm]**.

### F12 Dynamic forms (form builder & runtime)
- Admins build, preview, version and publish FHIR `Questionnaire` forms (types, skip logic, calculations, option lists, question library) with no software release; published forms appear on the patient dashboard for permitted roles and work offline; submissions become `QuestionnaireResponse` + `Encounter` + extracted `Observation`s. Every form has encounter date, provider, location, entered by, date entered. Full spec: [features/F12-dynamic-forms.md](features/F12-dynamic-forms.md).

### F12a HIV testing & TB screening (as forms)
- First form built with F12: **HTS Client Intake (national HTS 001, Nov 2025)**: pre-test counselling and risk scoring, TB/STI screening, testing, post-test counselling, walk-in registration, and a **Facility Referral** form whose data goes to the facility OpenMRS in FHIR or REST JSON. Later: TB symptom screen, EAC, NCD, SOAP (F17) built the same way. Full spec: [features/F12a-hts-forms.md](features/F12a-hts-forms.md).

### F13 Commodities, stock & accountability
- **Every commodity** (drugs, HIV test kits, self-test kits, condoms, FP items, TB containers, other) given to a client or used in a service is documented against the client and visit and shown on the **patient dashboard** ("Commodities & services").
- **Every service has a form** (F12). A service catalogue links service → form → billing class → default commodities.
- Two funding sources: **Programme** (supplied by the programme; **always 0.00, free**, fully accountable, monthly reconciliation and report to programme manager) and **Retail** (the pharmacy's own stock; own prices, payment, credit). One visit can mix both; the receipt totals retail lines only. Programme managers never see retail stock, prices or sales.
- Batch and expiry tracking, FEFO, receipts with voucher number, adjustments, write-offs, stock-take, low-stock/near-expiry/discrepancy alerts, batch-to-client traceability. Offline issues are append-only; conflicting last-unit issues are kept and flagged.
- Full spec: [features/F13-commodities-stock-accountability.md](features/F13-commodities-stock-accountability.md).

### F14 Reports
- Dispense line list, active/devolved clients, VL cascade, referral outcomes, **programme commodity consumption and stock ledger**, services delivered (HTS, TB screening etc.), pharmacy performance; export CSV/Excel; programme dashboards. Programme managers see programme data only; retail sales and stock stay private to the pharmacy.

### F18 Client referrals
- National **Client Referral Form (HTS 005)**: Part A slip (printed for the client) and Part B services provided; 31 service categories (pharmacies can refer to any), one referral per service; created by HTS/TB/STI triggers or manually; **Return to facility** = service 30 "Discontinued from DSD" with reasons a–i; delivered to the facility's OpenMRS (FHIR `ServiceRequest` or REST JSON), **with the HTS/TB screening forms attached for positive and presumptive-TB clients**; referral worklist. Pharmacies receive clients only from OpenMRS (F06). One combined slip lists all services. Deferred: electronic Part B return, overdue limits, return-to-facility effects. Full spec: [features/F18-referrals.md](features/F18-referrals.md).

(F15, F16, F17, F19 outlined later.)

---

## 9. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Offline-first | All P1 workflows usable offline after provisioning; no feature silently fails; clear "pending sync" states |
| Low friction | Tap-based checklists, regimen/dosing templates, smart defaults, searchable dropdowns, minimal typing; ≤ 3 taps to repeat a standard refill |
| Power & hardware | Runs on low-wattage laptops and Android tablets (Chrome); no heavy background work; sync only on demand; budget: initial JS bundle < ~300 KB gzip **[ASSUMPTION]** |
| Performance | Local operations < 300 ms; search over 5,000 local patients < 500 ms |
| Data integrity | No duplicate dispense on retry; no negative stock where the device can see it (offline conflicts are kept and flagged, F13 BR14); idempotent APIs |
| Security & privacy | See §11 |
| Availability | Central server 99.5%; planned maintenance windows; daily DB backups, tested restores |
| Scalability | 80 pharmacies, ≥ 300 users; growth to 300+ pharmacies without redesign |
| Usability | English; i18n-ready (Hausa/Pidgin/Yoruba/Igbo later) **[OPEN]**; accessible contrast, large touch targets |
| Observability | Structured logs, health endpoints, sync failure dashboards |
| Maintainability | Modular monolith, OpenAPI docs, automated tests, CI, DB migrations |

---

## 10. Data Model (initial entities – to be refined per feature)

`pharmacy`, `facility`, `user`, `role`, `device`, `client` (≈ FHIR Patient), `identifier_type`, `client_identifier`, `identifier_sequence`, `identifier_block`, `next_of_kin`, `hiv_enrolment`, `devolution` (facility, pharmacy, DSD model, date, status), `vl_result`, `drug`, `regimen`, `prescription`, `dispense`, `dispense_line`, `appointment`, `message_log`, `screening` (HIV/TB), `referral`, `alert`, `product`, `service`, `price_list_item`, `stock_item`, `stock_batch`, `stock_receipt`, `stock_movement`, `commodity_line`, `stock_count`, `stock_discrepancy`, `programme_commodity_report`, `sale`, `sale_line`, `payment`, `credit_account`, `encounter`, `attachment`, `sync_change_log`, `audit_log`, `fhir_inbound_log`.

Every syncable table: `id (UUID)`, `created_at`, `updated_at`, `created_by`, `device_id`, `pharmacy_id`, `version`, `deleted_at` (soft delete).

---

## 11. Security, Privacy & Compliance
- HIV status is highly sensitive: need-to-know access, scoped by pharmacy/facility; every view of a PLHIV record is audit-logged.
- Comply with the **Nigeria Data Protection Act (NDPA) 2023** and PEPFAR/CDC data-security expectations; consent capture at enrolment.
- TLS everywhere; password policy; account lockout; MFA for admins **[OPEN]**; role-based + scope-based authorisation enforced server-side.
- Data minimisation on devices; auto-lock after inactivity; remote device revocation.
- Non-PLHIV data never exposed to OpenMRS or facility roles.
- Hosting inside IHVN data centre; backups encrypted.

---

## 12. Release Plan (proposed)
- **Milestone 1 (foundation):** F01–F04
- **Milestone 2 (clients & HIV integration):** F05–F07, F09
- **Milestone 3 (care delivery):** F08, F10, F11, F12
- **Milestone 4 (stock & reporting):** F13, F14
- **Milestone 5 (retail completeness):** F15–F19
- **Later:** Kotlin app (F20)

---

## 13. Testing & Quality Approach
- Backend: JUnit 5, Testcontainers (PostgreSQL), contract tests for FHIR endpoints.
- Frontend: Vitest + React Testing Library; Playwright E2E including **offline scenarios** (network throttling/offline mode, sync resume).
- Sync: dedicated test suite for idempotency, duplicate retries, partial failures, clock skew.
- UAT in 2–3 pilot pharmacies before wider rollout.

---

## 14. Open Questions (to resolve before/while detailing features)

1. **Retail scope vs priority:** Sales & payment (F15) are not in the priority/non-priority lists but "selling drugs to payment" is the stated vision. Should basic POS be in release 1?
2. **Roles:** Can nurses/clinicians dispense ART, or only pharmacists? Is a separate cashier role needed?
3. **Auth:** Keycloak (separate service) or embedded Spring Authorization Server?
4. **Device security:** Acceptable to cache PLHIV data in browser storage on pharmacy laptops? Encryption/PIN policy?
5. **Sync trigger:** Button only, or also prompt/auto-sync when internet is detected?
6. **SMS/WhatsApp:** Provider and budget? Do reminders need to work offline (not possible server-side) or is "queued until next sync" acceptable?
7. ~~Identifiers~~ **Mostly resolved:** admin-configured identifier types, manual or pattern-generated (F05a). Remaining: starting set, site code format, matching rules with OpenMRS.
8. **VL rules:** Exact thresholds (suppressed < 1000 copies/ml?), reminder lead time, whether overriding the block is ever allowed; handling of patients with no VL record.
9. **Dispensing rules:** Allowed ART refill durations (MMD 1/3/6 months?), regimen/dose templates, who defines "prescription" for pharmacy-based refills (is there a prescriber)?
10. **Reassignment:** Moving a patient between pharmacies or back to facility — workflow and who initiates?
11. ~~OpenMRS side~~ **Resolved:** OpenMRS 3.x; IHVN builds the exchange module separately.
12. ~~Stock~~ **Partly resolved:** programme stock is free and accountable to the programme; retail stock is the pharmacy's own (see F13). Remaining: supplier, voucher format, report template (F13 §11).
13. **Reports:** The specific indicators and PEPFAR/MER-aligned reports required.
14. **Languages** needed for UI and SMS.
15. **Empty section** in the source document: service/tools table (HTS, enrolment, dispensing, consultation, lab, EAC, tracking) – is any mapping needed in CPMRS?

---

## 15. Detailed Feature Specifications
*(To be completed one feature at a time. Each will include: user stories, business rules, data & FHIR mapping, API endpoints, UI wireframe notes, offline behaviour, permissions, edge cases, acceptance criteria, test notes.)*

- [ ] F01 Foundation
- [ ] F02 Admin – pharmacies & users
- [ ] F03 Drug catalogue
- [ ] F04 Offline PWA shell & sync engine
- [~] F05 Client registration – **identifiers drafted**: [features/F05a-patient-identifiers.md](features/F05a-patient-identifiers.md); rest of F05 pending
- [~] F06 OpenMRS ingestion & FHIR API – **draft written**: [features/F06-openmrs-ingestion.md](features/F06-openmrs-ingestion.md); data contract: [features/F06a-clinical-summary-dataset.md](features/F06a-clinical-summary-dataset.md)
- [ ] F07 HIV programme enrolment
- [ ] F08 Dispensing
- [ ] F09 Dispense feed & VL ingestion
- [ ] F10 Patient dashboard & alerts
- [ ] F11 Appointments & reminders
- [~] F12 Dynamic forms (builder + runtime) – **draft written**: [features/F12-dynamic-forms.md](features/F12-dynamic-forms.md)
- [~] F12a HTS form & facility referral – **draft written**: [features/F12a-hts-forms.md](features/F12a-hts-forms.md)
- [~] F13 Commodities, stock & accountability – **draft written**: [features/F13-commodities-stock-accountability.md](features/F13-commodities-stock-accountability.md)
- [ ] F14 Reports & dashboards
- [~] F18 Client referrals – **draft written**: [features/F18-referrals.md](features/F18-referrals.md)
- [ ] F15, F16, F17, F19 Retail extras
