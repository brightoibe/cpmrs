# F06 – OpenMRS → CPMRS Patient Ingestion (Devolution Push)

| | |
|---|---|
| **Status** | Draft v0.1 – for review |
| **Priority** | P1 |
| **Depends on** | F01 Foundation, F02 Admin (facilities & pharmacies), F03 Drug catalogue (regimen codes) |
| **Feeds** | F07 Enrolment, F08 Dispensing, F10 Dashboard & alerts |
| **Source user story** | Stella (Garki Hospital → Lugbe pharmacy) – see §1 |
| **Source templates** | `docs/source/` – Care Card (Initial Visit, Follow-up, Nov 2025) and Integrated Lab Order/Result form |

---

## 1. User story

> Stella is receiving care at Garki Hospital (GHA). She has been consistently adherent, has no opportunistic infections and has a suppressed viral load (20 copies/ml). Her doctor, after discussing with her, decides to devolve her to a pharmacy near her home in Lugbe. In **OpenMRS** he records the DSD model and selects the pharmacy from a drop-down of the 80 supported pharmacies.
> A data assistant switches on the internet modem and clicks a button, which makes OpenMRS **push** Stella's demographics and clinical summary to the CPMRS. The push can also happen **automatically** when internet becomes available.
> When the pharmacist logs into CPMRS he gets an **alert**. He **enrols** Stella when she shows up. If she doesn't show up, her record **stays in a queue**.

### 1.1 Scope of this feature
**In scope (CPMRS side):**
1. Pharmacy master list API for OpenMRS drop-down.
2. Secure FHIR endpoint receiving the devolution snapshot.
3. Validation, idempotent storage, quarantine of bad bundles.
4. "Awaiting enrolment" queue + alert for the target pharmacy.
5. Admin visibility of inbound pushes.

**Out of scope here:**
- OpenMRS 3.x module/script (built by IHVN informatics in a separate project; this spec is its API contract).
- Enrolment workflow itself (F07), viral-load updates after enrolment (F09 – same endpoint is reused, see §6.3), dispensing (F08).

---

## 2. Actors

| Actor | Interaction |
|---|---|
| Facility doctor (OpenMRS) | Chooses DSD model (CBM1) + pharmacy |
| Facility data assistant | Triggers/permits the push (OpenMRS side) |
| OpenMRS integration client | Calls CPMRS FHIR API (OAuth2 client credentials, one per facility) |
| Pharmacist / clinician (pharmacy) | Sees alert and the awaiting-enrolment queue |
| System admin (Health Informatician) | Monitors inbound log, fixes rejected bundles, manages integration clients |

---

## 3. Business rules

| # | Rule |
|---|---|
| BR1 | Only patients with DSD model **CBM1** and an assigned pharmacy are accepted. Any other DSD model → rejected with `OperationOutcome` (reason `unsupported-dsd-model`). |
| BR2 | The **assigned pharmacy** must exist and be active in CPMRS; otherwise reject (`unknown-pharmacy`). |
| BR3 | An integration client may only push patients whose **source facility** equals the facility bound to its credentials (`403` otherwise). |
| BR4 | Each push is a **full patient snapshot** (decision recorded): the latest valid snapshot replaces the previously stored clinical summary. Older snapshots (by `snapshotTimestamp`) than the one stored are ignored and reported as `stale`. |
| BR5 | Pushes are **idempotent**: re-sending the same bundle (same `Bundle.identifier`) has no further effect and returns the original result. |
| BR6 | Patient identity key = (source facility code + OpenMRS patient UUID). The CPMRS never creates a second client for the same key. Secondary identifiers (Unique ID / NDR, hospital number, ART number) are stored and indexed for matching. |
| BR7 | A first-time devolved patient enters status **`DEVOLVED_AWAITING_ENROLMENT`** and appears in the target pharmacy's queue. The record remains in the queue **indefinitely** until enrolled, re-assigned or recalled (no auto-expiry in v1; ageing indicator shown – see §7). |
| BR8 | If a later snapshot changes the **assigned pharmacy** while the patient is still awaiting enrolment, the patient moves to the new pharmacy's queue and the old pharmacy is notified on next sync. If the patient is **already enrolled** at a pharmacy, a pharmacy change is not applied automatically: the snapshot is stored, a *reassignment conflict* alert is raised for admin/facility (resolved in F07 **[OPEN]**). |
| BR9 | If a later snapshot shows the patient is no longer CBM1 (e.g. back to FBM/ND, transferred out, died, stopped ART), CPMRS flags the patient **`RECALLED_BY_FACILITY`**, blocks ART dispensing and alerts the pharmacy. |
| BR10 | Clinical data received from OpenMRS is **read-only** in CPMRS. |
| BR11 | Every accepted/rejected push is recorded in the inbound log (who, when, facility, bundle id, outcome, counts). PLHIV data in the log is minimised/redacted. |
| BR12 | Non-PLHIV client data never uses this endpoint. |

---

## 4. Data to be received (data dictionary)

Principle (from you): *the pharmacy must have all clinical data needed to decide which drug to give the patient.* The list below is derived from the Care Card, Lab form and your story. Fields marked **R** are required for the push to be accepted; others are optional but should be sent when available. **Please review – see §10 Q1.**

### 4.1 Identity & demographics
| Field | Source (card item) | FHIR | Req |
|---|---|---|---|
| Source facility code + name | Facility | `Patient.managingOrganization`, `Organization` | R |
| OpenMRS patient UUID | – | `Patient.identifier` (system: openmrs) | R |
| Unique ID (NDR, 12-digit) | Initial #2 | `Patient.identifier` | R |
| Hospital number | Initial #1 | `Patient.identifier` | R |
| ART/Care card number | Initial header | `Patient.identifier` | O |
| Surname, other names | #4 | `Patient.name` | R |
| Sex | #14 | `Patient.gender` | R |
| DOB (+ estimated flag), Age | #15, #16 | `Patient.birthDate` (+ extension `dob-estimated`) | R |
| Address | #5 | `Patient.address` | R |
| Phone | #9 | `Patient.telecom` | R (at least one of phone/NOK phone) |
| Next of kin: name, phone, relationship | #10–12 | `Patient.contact` | R (name) |
| Marital status, occupation, education | #6–8 | `Patient.maritalStatus` / extensions | O |
| Mother's Unique ID (infants) | #17 | `Patient.link` / identifier | O |

### 4.2 HIV care history
| Field | Source | FHIR | Req |
|---|---|---|---|
| Date enrolled in HIV care | #3 | `EpisodeOfCare.period.start` (HIV programme) | R |
| Date of confirmed HIV diagnosis | #19 | `Condition.onsetDateTime` (HIV) | R |
| Prior ART / transfer-in info | #22, #24 | `Observation` | O |
| **ART start date** | #28 | `MedicationStatement.effectivePeriod.start` (first ART) or `Observation` | R |
| First ART regimen | #29 | `MedicationStatement` (regimen code) | O |
| WHO clinical stage (at start & latest) | #25, Follow-up E | `Observation` | R (latest) |
| CD4 at start + latest CD4 | #26, Follow-up | `Observation` | O |
| Regimen substitutions/switches (date, reason, new regimen) | #35–47 | `MedicationStatement` history | O |
| DR genotype result | #41 | `Observation` | O |
| KP typology | #23 | **Not sent by default** (data minimisation) | – **[OPEN]** |

### 4.3 Current treatment (needed to dispense)
| Field | Source | FHIR | Req |
|---|---|---|---|
| **Current ART regimen code + line** (e.g. 1a, 4a, "1aP") | Follow-up E19/E20 | `MedicationStatement` / `MedicationRequest` | R |
| ARV drugs prescribed: drug, dose, frequency, duration (months), quantity | Follow-up ARV Drugs | `MedicationRequest` (dosageInstruction, dispenseRequest) | R |
| Last visit date, **last drug pick-up date**, refill duration | Follow-up | `Encounter`, `MedicationDispense` | R |
| **Next appointment date** | Follow-up | `Appointment` | R |
| Adherence level (G/F/P) + reasons | Follow-up | `Observation` | O |
| Cotrimoxazole & TB Preventive Therapy (drug, dose, dates) | #33, E21 | `MedicationStatement` | O |
| Other drugs prescribed | Follow-up | `MedicationStatement` | O |
| Months on ART | Follow-up | derived | – |
| **DSD status + date devolved** (CBM1) | Follow-up E18 | `EpisodeOfCare` (type DSD-CBM1, period.start = date devolved) | R |
| **Assigned pharmacy** | Story | `EpisodeOfCare` extension `assigned-pharmacy` → `Organization` | R |
| Devolving clinician | – | `EpisodeOfCare.careManager` → `Practitioner` | O |

### 4.4 Clinical safety (drug-choice relevant)
| Field | Source | FHIR | Req |
|---|---|---|---|
| **Weight (kg)**, height/length (cm), BMI / MUAC code | #30–32 / E3–E5 | `Observation` (LOINC 29463-7, 8302-2, 39156-5) | R (weight) |
| **Blood pressure** | Follow-up | `Observation` panel (LOINC 85354-9) | O |
| **Drug allergies** (substance, reaction, severity) | #54 | `AllergyIntolerance` | R (send empty list = none known) |
| Pregnancy / breastfeeding status (+EDD) | E7 | `Observation` | R for females of childbearing age |
| Family planning status | E8 | `Observation` | O |
| TB status | E11 | `Observation` | R |
| Hepatitis B/C status | E14 | `Observation` | O (relevant to TDF/3TC regimens) |
| Cryptococcal status, cervical cancer screening | E12, E13 | `Observation` | O |
| Other OIs / problems, side effects noted | E15, E16 | `Condition`, `AdverseEvent` | O |
| Pediatric/adolescent disclosure status | E9 | `Observation` | O |
| Insurance coverage | E30 | `Coverage` | O |
| Other tests: creatinine, ALT/AST, HB/PCV, RBS | E27/E28 | `Observation` (latest + date) | O |

### 4.5 Viral load (drives the VL rule)
| Field | Source | FHIR | Req |
|---|---|---|---|
| **Last VL result (copies/ml)** | Lab form | `Observation` (LOINC 20447-9, `valueQuantity` copies/mL; or "LDL"/"<20" via `valueString` + interpretation) | R |
| **VL sample collection date** | Lab form | `Observation.effectiveDateTime` | R |
| Result released date | Lab form | `Observation.issued` | O |
| Indication (baseline / routine / targeted / confirmation) | E27 / Lab | `Observation.reasonCode` (extension) | O |
| EAC for VL > 1000 | E27c | `Observation` | O |
| Next VL due date | computed by CPMRS from sample date + 12 months; OpenMRS may send its own for cross-check | – | – |

> VL history (last 2–3 results) is accepted; the latest by sample date is authoritative.

> **Not sent:** biometrics, KP typology, cause of death details, free-text clinical notes, signatures.

---

## 5. Interfaces

All endpoints under `/fhir` (FHIR R4), JSON only, HTTPS only, `application/fhir+json`.

### 5.1 Authentication
OAuth2 **client credentials**, one client per facility; token endpoint `POST /oauth2/token`. Scopes: `cpmrs.patient.push`, `cpmrs.pharmacy.read`, `cpmrs.dispense.read` (F09). Tokens short-lived (e.g. 15 min). Rate limiting per client.

### 5.2 Pharmacy list (for the OpenMRS drop-down)
`GET /fhir/Organization?type=pharmacy&active=true&_lastUpdated=gt{ts}` → `Bundle(searchset)` containing active pharmacies: stable **pharmacy code**, name, state, LGA, address, phone. OpenMRS caches the list locally and refreshes when online. Deactivated pharmacies come back with `active=false` so OpenMRS can remove them.

### 5.3 Devolution push
`POST /fhir` with a **transaction Bundle** (one patient per Bundle):

```
Bundle (type=transaction)
  identifier        -> unique per push (UUID) – idempotency key
  meta.extension    -> snapshotTimestamp (when snapshot was generated in OpenMRS)
  Patient           (identifiers, demographics, contacts, managingOrganization=facility)
  EpisodeOfCare     (type=DSD-CBM1, assigned-pharmacy ext, period.start = date devolved)
  Condition, Observation*, AllergyIntolerance*, MedicationStatement*/MedicationRequest*,
  Appointment, Encounter (last visit), Coverage?
```

Responses:
| Code | Meaning | Body |
|---|---|---|
| `200/201` | Accepted (new or replaced) | `Bundle(transaction-response)` + `OperationOutcome` info (e.g. `queued-awaiting-enrolment`) |
| `200` | Duplicate of an already processed bundle | original response replayed |
| `200` | Stale snapshot ignored | `OperationOutcome` warning `stale-snapshot` |
| `400/422` | Validation failure | `OperationOutcome` with FHIRPath locations of every error |
| `401/403` | Unauthenticated / facility mismatch | `OperationOutcome` |
| `429/503` | Retry later | `Retry-After` |

Validation: FHIR structural (HAPI validator) + CPMRS profiles (required fields in §4, value sets for DSD, regimen codes, LOINC units) + business rules BR1–BR3.

**Atomicity:** one Bundle = one database transaction (all-or-nothing).
**Size:** gzip supported; expected < 100 KB per patient. OpenMRS may send multiple patients as separate Bundles sequentially; CPMRS does not require ordering.

### 5.4 Status check (optional, helpful on poor networks)
`GET /fhir/Bundle/{identifier}/$status` (custom operation) → returns processing result of a previous push, so OpenMRS can safely retry after a timeout without guessing.

---

## 6. Behaviour

### 6.1 Processing flow
```
OpenMRS push ─► authenticate ─► idempotency check ─► validate (FHIR+profile+rules)
   ├─ invalid ─► save raw bundle to inbound_log (status=REJECTED) ─► 422
   └─ valid  ─► [tx] upsert client by identifier key
                    ├─ new  ─► status=DEVOLVED_AWAITING_ENROLMENT, raise "new devolved patient" alert for pharmacy
                    └─ existing ─► apply BR4/BR8/BR9
                 store snapshot + normalised clinical summary, compute VL status & due date
                 write inbound_log (ACCEPTED) ─► 201
```

### 6.2 Reaching the pharmacy (offline reality)
The pharmacy device only learns of Stella **after its next sync** (F04). On that sync the pharmacy receives Stella's record, which then shows up:
- as a **badge/alert** on the pharmacist's home screen ("2 new devolved patients awaiting enrolment");
- in the **Awaiting enrolment queue**, sorted oldest first, showing: name, age/sex, phone, facility, date devolved, days waiting, last VL result/date, current regimen.
Until F07 enrols her, she cannot be dispensed ART.

### 6.3 Re-pushes (after enrolment)
The same endpoint and rules accept later snapshots (new VL, regimen change, new appointment). For enrolled patients CPMRS updates the read-only clinical summary, recalculates VL due/overdue and flags (BR9). VL-specific behaviour is detailed in F09.

### 6.4 Rejected bundles
Rejected pushes are visible to admins (Inbound log screen: filter by facility/status/date; view `OperationOutcome` and redacted payload; **Re-process** button after a fix, e.g. after the missing pharmacy is created). Optional email/dashboard notice to IHVN informatics for repeated rejections **[OPEN]**.

---

## 7. UI requirements (CPMRS)

### 7.1 Pharmacist
- **Home alert:** banner/badge with count of patients awaiting enrolment; tapping opens the queue.
- **Awaiting-enrolment queue:** list + search (name, phone, Unique ID, hospital no.); ageing indicators (e.g. amber > 14 days, red > 30 days **[OPEN thresholds]**); tap a row → read-only **clinical summary** (same layout as dashboard, F10) + **"Enrol patient"** button (leads to F07). No data entry here.
- Works offline (reads local copy).

### 7.2 Admin (Health Informatician)
- **Inbound pushes** screen (§6.4).
- **Integration clients** screen: create/rotate/disable a facility's client credentials.

### 7.3 Facility data assistant (read-only)
- Can see patients devolved from their facility, their status (*awaiting enrolment / enrolled / recalled*) and when the pharmacy last synced. This lets the facility chase patients who do not show up.

---

## 8. Data model (additions)

| Table | Key columns |
|---|---|
| `facility` | id, code (DATIM/MFL), name, state, lga |
| `integration_client` | id, facility_id, client_id, secret_hash, scopes, status, last_used_at |
| `client` (existing F05) | + `source_facility_id`, `openmrs_uuid`, `is_plhiv` |
| `devolution` | id, client_id, facility_id, pharmacy_id, dsd_model, date_devolved, status (`AWAITING_ENROLMENT`, `ENROLLED`, `RECALLED`, `TRANSFERRED`), devolving_clinician, first_received_at, enrolled_at |
| `clinical_summary` | id, client_id, snapshot_timestamp, received_at, current_regimen_code, regimen_line, weight_kg, height_cm, bmi_code, who_stage, tb_status, pregnancy_status, art_start_date, last_pickup_date, next_appointment_date, adherence_level, … + `payload_fhir` JSONB (full normalised snapshot) |
| `vl_result` | id, client_id, sample_date, result_date, copies_per_ml, is_suppressed, indication, source_bundle_id |
| `allergy` | id, client_id, substance, reaction, severity |
| `inbound_log` | id, bundle_identifier (unique), facility_id, client_key, received_at, status, http_status, error_summary, payload (redacted), processed_at |
| `alert` (F10) | `NEW_DEVOLVED_PATIENT`, `PATIENT_RECALLED`, `REASSIGNMENT_CONFLICT` |

Latest values are denormalised on `clinical_summary` for fast offline reads; full history stays in child tables / JSONB.

---

## 9. Non-functional requirements (specific to F06)
- Idempotent & retry-safe for flaky networks; each push independent.
- Process a typical bundle in < 1 s server-side; support bursts of ≥ 100 pushes from many facilities when modems come online.
- No PLHIV data in logs or error messages (IDs only).
- Full audit trail; TLS 1.2+.
- The FHIR profiles, example Bundles and an **OpenAPI/FHIR CapabilityStatement** live in `fhir/` so the OpenMRS team can build against them.

---

## 10. Open questions for you
1. **Dataset review:** is the proposed list in §4 right? Anything to add/remove (e.g. KP typology excluded by default; are children/adolescents eligible for CBM1)?
2. **Pharmacy identification:** do you have a pharmacy licence/registration code to use as the stable pharmacy code, or should CPMRS generate one?
3. **Facility codes:** use DATIM/MFL code as the facility identifier?
4. **Reassignment (BR8):** who decides when an *enrolled* patient is moved to another pharmacy – the facility (via a new push), the pharmacy, or admin?
5. **Recall (BR9):** if the facility recalls a patient, should the pharmacy be able to complete the current dispensing, or is ART blocked immediately?
6. **Ageing thresholds** for patients not showing up, and should the facility be notified after N days?
7. **Duplicate/unsuppressed patients:** should CPMRS reject a push whose last VL is unsuppressed (> 1000) or older than 12 months (patient not stable/eligible)? Proposal: **accept but flag** so the pharmacist sees a *VL not current – refer to facility* status.
8. **Regimen codes:** use the Nov 2025 care-card regimen codes (1a, 2c, 4a …) as the catalogue, mapped to drug lists. Who provides the mapping to drug products and dosing?
9. **Auth:** certificate-based mutual TLS in addition to OAuth2? (Facilities have no fixed IPs.)

---

## 11. Acceptance criteria (Gherkin)

```gherkin
Feature: Receive a devolved patient from OpenMRS

  Scenario: New CBM1 patient is accepted and queued
    Given facility "GHA" has an active integration client
    And pharmacy "LUGBE-01" exists and is active
    When OpenMRS posts a valid snapshot bundle for Stella with DSD "CBM1" and pharmacy "LUGBE-01"
    Then the response is 201 with an informational outcome "queued-awaiting-enrolment"
    And Stella exists as a client with status "DEVOLVED_AWAITING_ENROLMENT"
    And a "NEW_DEVOLVED_PATIENT" alert exists for pharmacy "LUGBE-01"
    And her latest VL 20 copies/ml with its sample date is stored as suppressed

  Scenario: Pharmacist sees the alert and queue after sync
    Given Stella was accepted for "LUGBE-01"
    When a pharmacist at "LUGBE-01" syncs the device and opens the home screen
    Then the badge shows 1 patient awaiting enrolment
    And the queue lists Stella with days waiting, regimen and last VL
    And this works offline after the sync

  Scenario: Patient who never shows up stays queued
    Given Stella has been awaiting enrolment for 45 days
    Then she is still in the queue and marked as overdue (red)

  Scenario: Same bundle sent twice
    When the same bundle identifier is posted again
    Then no duplicate client is created and the original result is returned

  Scenario: Older snapshot is ignored
    Given a snapshot stamped 2026-03-02 is stored
    When a snapshot stamped 2026-03-01 is posted
    Then it is not applied and the response warns "stale-snapshot"

  Scenario: Unknown pharmacy
    When a bundle references pharmacy "XYZ"
    Then the response is 422 with "unknown-pharmacy" and the bundle is in the inbound log as REJECTED

  Scenario: Wrong DSD model
    When a bundle has DSD "FBM1"
    Then the response is 422 with "unsupported-dsd-model"

  Scenario: Facility cannot push another facility's patient
    Given the client belongs to facility "GHA"
    When it posts a patient whose source facility is "XYZ"
    Then the response is 403

  Scenario: Facility recalls a patient
    Given Stella is enrolled at "LUGBE-01"
    When a new snapshot arrives with DSD "FBM1"
    Then Stella is flagged "RECALLED_BY_FACILITY", ART dispensing is blocked
    And the pharmacy receives a "PATIENT_RECALLED" alert after sync

  Scenario: Atomicity
    When a bundle contains one invalid resource
    Then nothing from that bundle is stored
```

---

## 12. Test notes
- Contract tests with example Bundles in `fhir/examples/` (valid, each rejection reason, stale, duplicate, recall).
- Testcontainers (PostgreSQL) integration tests for idempotency and concurrency (two identical pushes at once).
- Security tests: scope & facility isolation; no PHI in logs.
- Playwright: offline queue view after sync.
