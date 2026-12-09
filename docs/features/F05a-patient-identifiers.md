# F05a – Patient Identifier Types (configurable)

| | |
|---|---|
| **Status** | Draft v0.1, for review |
| **Part of** | F05 Client registration |
| **Used by** | F06 (OpenMRS match), [F12a](F12a-hts-forms.md) (HTS client code), [F18](F18-referrals.md) (referral slip), F10 dashboard, search |
| **Priority** | P1 |

A patient can have **several identifiers**. Which ones exist, and how each one is created, is **configured by the System Administrator**, not hard-coded. An identifier is either **entered manually** or **auto-generated from a pattern**. This replaces the single "pharmacy client number" in the first draft and removes the need to fix the HTS code format in code.

---

## 1. User story

> The admin creates the identifier type **HTS Client Code** with the pattern `{SITE}/{YY}/{MM}/{SEQ:4}{ALPHA:2}`, auto-generated, unique per pharmacy, with the counter restarting each month. She creates **Hospital/ART Number** as manual entry with a format check, and **NDR Unique ID** as manual entry, read-only once saved.
> When Sarah registers a walk-in client and starts HTS, the HTS code is generated for her, even offline, and appears on the form, the dashboard and the printed referral slip.

---

## 2. Business rules

| # | Rule |
|---|---|
| BR1 | A **patient identifier type** is an admin-defined configuration. Types can be added, edited and retired without a release. Retired types stay on existing patients but are not offered for new ones. |
| BR2 | Each identifier type has a **mode**: `MANUAL` (user types or scans it) or `AUTO` (system generates it from a pattern). |
| BR3 | **Uniqueness scope** per type: `GLOBAL` (unique across CPMRS), `PHARMACY` (unique within a pharmacy), or `NONE` (duplicates allowed). A duplicate is rejected with a clear message and a link to the existing client. |
| BR4 | Each type has **required at**: `registration`, `service` (e.g. HTS: created when the HTS form is first opened), `never` (optional), or a rule (e.g. *PLHIV only*). |
| BR5 | **Manual types** can have a **validation pattern** (regular expression, with an example hint, e.g. ART number `ABC/12/00345`) and an optional **check digit** rule. |
| BR6 | **Auto types** use a **pattern** (§3). The generated value is **permanent**: it is never changed after creation, even if the patient later moves to another pharmacy. |
| BR7 | A patient may hold **any number** of identifiers, including several of the same type if the type allows multiple (e.g. hospital numbers at two facilities). One identifier per type can be marked **preferred**. A **primary display identifier** (configurable order) is shown in lists, on slips and in the header. |
| BR8 | **Editing** a manual identifier is allowed for the creator or a supervisor **[OPEN Q4]**, with *Updated by / Date updated* and the old value kept (same rule as F12 BR10). Auto-generated values are read-only. |
| BR9 | **Voiding**: a wrong identifier is *voided* with a reason, never deleted; it stays searchable as "voided" so old slips can still be matched. |
| BR10 | **Search** finds a patient by **any** identifier (exact or partial for the pattern's suffix), and the search bar accepts a **scan** (barcode/QR) later. |
| BR11 | **Offline generation** must never produce duplicates across devices: see §4. |
| BR12 | Identifiers are **personal data**; they are included in audit logs, are not shown in notifications (SMS) unless the template allows, and follow the same field-level protection as other PLHIV identifiers. |
| BR13 | **Linking external IDs:** identifiers received from OpenMRS (hospital/ART number, NDR UID, OpenMRS patient UUID) arrive through the F06 snapshot and are stored as the matching identifier types (§6). They are **read-only** in CPMRS (the OpenMRS record is the source). |

---

## 3. Identifier type configuration

| Field | Meaning |
|---|---|
| `code` | Stable key (e.g. `HTS_CODE`) |
| `name` | Display name |
| `mode` | `MANUAL` / `AUTO` |
| `pattern` | For `AUTO`: the generation pattern (tokens below) |
| `validation_regex`, `example` | For `MANUAL` |
| `uniqueness` | `GLOBAL` / `PHARMACY` / `NONE` |
| `required_at` | registration / service / never / rule |
| `multiple_allowed` | boolean |
| `applies_to` | all clients, PLHIV only, a specific service/form |
| `read_only_after_save` | boolean |
| `sequence_reset` | For `AUTO`: `NEVER`, `YEARLY`, `MONTHLY`, `DAILY` |
| `sequence_scope` | For `AUTO`: `GLOBAL`, `PER_PHARMACY` |
| `fhir_system` | URI used as `Patient.identifier.system` (default `https://cpmrs.ihvn.org/fhir/identifier/<code>`) |
| `show_on_slip`, `display_order` | Appearance |
| `status` | active / retired |

### 3.1 Pattern tokens (`AUTO`)

| Token | Value | Example |
|---|---|---|
| `{SITE}` | Pharmacy code, or another configured site code (the "composite" part) | `FC01` |
| `{SITE_ALT}` | Optional second code on the pharmacy record (e.g. testing point/modality) | `CT` |
| `{YYYY}` / `{YY}` | Year of creation (encounter date) | `2025` / `25` |
| `{MM}` / `{DD}` | Month / day | `08` / `14` |
| `{SEQ:n}` | Sequence number, zero-padded to *n* digits; resets per `sequence_reset` | `0001` |
| `{ALPHA:n}` | *n* random letters (excluding easily confused ones) | `AB` |
| `{CHECK}` | Check digit/letter over the value so far (optional) | `7` |
| literal text and separators | Any other characters, e.g. `/`, `-` | `/` |

**Example.** `{SITE}/{YY}/{MM}/{SEQ:4}{ALPHA:2}` for pharmacy FC01 on 14 Aug 2025, client number 1 → `FC01/25/08/0001KM`. Because the pattern is configuration, the national HTS code format, whatever its exact composite and suffix rules, can be reproduced without code changes. The admin validates a pattern in a **live preview** before saving.

Rules: a pattern must include `{SEQ}` or `{ALPHA:n}` with n ≥ 6 so values can be unique; it is rejected if it cannot guarantee the chosen uniqueness scope; changing a pattern affects **new** identifiers only.

---

## 4. Offline generation (no duplicates)

Devices work offline, so a plain database counter would collide.

| Item | Design |
|---|---|
| **Sequence key** | `(identifier type, pharmacy if PER_PHARMACY, period)`, where period = the current year/month/day per `sequence_reset` |
| **Blocks** | At sync, the server **reserves a block** of numbers per device and sequence key (block size configurable, default 50). The device consumes its block offline in order |
| **Top-up** | Every sync refills the block when fewer than the low-water mark (default 20) remain. The device also asks for the **next period's** block shortly before the month ends, so month rollover works offline |
| **Exhausted** | The user sees a warning at the low-water mark. If a block runs out offline: a `MANUAL`-capable type lets the user type a value; otherwise the form can be saved **without the identifier** and the system assigns it at the next sync, or the admin can raise the block size. The number is **never reused or guessed** |
| **Gaps** | Unused numbers in a block may remain unused (gaps are normal and allowed) |
| **Safety net** | Uniqueness constraint in the database on `(type, scope, value)`; a clash on upload is rejected and flagged, never silently overwritten |

---

## 5. UI

| Screen | Contents |
|---|---|
| **Admin → Identifier types** | List, add/edit/retire, pattern editor with token picker and **live preview**, uniqueness, required-at, block size, test generation |
| **Registration / client header** | Identifier panel: all identifiers, preferred star, voided marked, copy/print; manual ones with the format hint and instant validation |
| **Forms (F12)** | Read-only identifier items prefilled from the client (e.g. `hts.client_code`); a form item can **require** an identifier type and create it on submit |
| **Search** | One box; searches names and all identifiers |

---

## 6. Standard types to start with (proposed)

| Type | Mode | Scope | Notes |
|---|---|---|---|
| CPMRS Client Number | AUTO | GLOBAL | Created at registration; the primary display identifier for pharmacy-only clients |
| HTS Client Code | AUTO | PHARMACY | Pattern per the national guidance, created when HTS starts (F12a) |
| Hospital / ART Number | MANUAL (read-only if from OpenMRS) | NONE | Per facility; arrives in the OpenMRS snapshot (F06) |
| NDR Unique ID | MANUAL (read-only if from OpenMRS) | GLOBAL | |
| OpenMRS Patient UUID | from snapshot | NONE | Used to match returning snapshots (F06) |
| Phone number, NIN | not identifiers | | Stored as contact/other data; NIN only if policy allows **[OPEN Q6]** |

The admin can add more (e.g. TB number, PMTCT number, pharmacy loyalty card) at any time.

---

## 7. Data model (replaces `client_identifier` in SPEC §8)

| Table | Key columns |
|---|---|
| `identifier_type` | id, code, name, mode, pattern, validation_regex, example, uniqueness, required_at, multiple_allowed, applies_to_json, read_only_after_save, sequence_reset, sequence_scope, fhir_system, show_on_slip, display_order, block_size, status |
| `client_identifier` | id (UUIDv7), client_id, identifier_type_id, value, pharmacy_id, is_preferred, source (`USER`/`GENERATED`/`OPENMRS`), status (`ACTIVE`/`VOIDED`), void_reason, created_by, created_at, updated_by, updated_at; unique (`identifier_type_id`, scope key, `value`) |
| `identifier_sequence` | identifier_type_id, pharmacy_id (nullable), period_key, last_issued |
| `identifier_block` | id, identifier_type_id, pharmacy_id, device_id, period_key, from_seq, to_seq, next_seq, issued_at |

FHIR: `Patient.identifier` with `type`, `system`, `value`, `use` (`official`/`usual`/`secondary`), `assigner` (pharmacy `Organization`). Voided identifiers use `status` extension or `use = old`.

---

## 8. Acceptance criteria (Gherkin)

```gherkin
Feature: Configurable patient identifiers

  Scenario: Admin creates an auto-generated identifier
    Given the admin defines "HTS Client Code" with pattern "{SITE}/{YY}/{MM}/{SEQ:4}{ALPHA:2}", scope per pharmacy, reset monthly
    Then the preview for pharmacy FC01 in August 2025 shows a value like "FC01/25/08/0001KM"

  Scenario: Pattern that cannot be unique is rejected
    Given a pattern with no sequence or random part
    When the admin saves it
    Then the system refuses it

  Scenario: Identifier generated offline
    Given the device is offline and holds a block of 50 numbers
    When the nurse starts HTS for a new client
    Then an HTS Client Code is generated with the next number and shown on the form

  Scenario: Two devices never produce the same number
    Given two devices in one pharmacy each hold different blocks
    When both create clients offline and sync
    Then all generated codes are unique

  Scenario: Month rollover offline
    Given the device holds a block for the next month
    When the date changes to the new month
    Then numbering restarts at the first number of the new block

  Scenario: Manual identifier validated
    Given "Hospital Number" requires the format ABC/12/00345
    When the user enters "12345"
    Then the system shows the format hint and does not save

  Scenario: Duplicate rejected
    Given a GLOBAL type and an existing client with value X
    When another client is saved with value X
    Then the save is rejected and the existing client is offered

  Scenario: Search by any identifier
    When the user types a client's NDR ID, HTS code or hospital number
    Then the client is found

  Scenario: Identifier from OpenMRS is read-only
    Given the snapshot carries an ART number
    Then it is stored as the Hospital/ART Number and cannot be edited in CPMRS

  Scenario: Voiding keeps history
    When a user voids an identifier with a reason
    Then it is marked voided, still searchable, and not used on new slips
```

---

## 9. Open questions

| # | Question |
|---|---|
| Q1 | **Starting set:** which identifier types do you want at launch, and which are auto vs manual? (My proposal in §6.) |
| Q2 | For the **HTS Client Code** pattern: what should `{SITE}` be (the pharmacy licence number, a DATIM/facility code, or a code IHVN assigns)? Does the "AB" suffix need a fixed meaning, or is a random/sequential suffix fine? Should the counter restart each month? |
| Q3 | **Pharmacy and facility codes:** who assigns them, and what format? (Also needed for F06.) |
| Q4 | **Who may edit** a manual identifier after saving: creator only, supervisor, admin? |
| Q5 | **Block size and low-water mark:** is 50 / 20 reasonable for a busy pharmacy (HTS volume per month)? |
| Q6 | Should **NIN** or other national IDs be captured, and under what policy? |
| Q7 | **Uniqueness across pharmacies** for the HTS code: since the pattern includes the site code, per-pharmacy uniqueness is enough, is that right? |
| Q8 | Should a **printed barcode/QR** of the primary identifier appear on slips and cards? |
