# F12 – Dynamic Forms: Form Builder & Form Runtime

| | |
|---|---|
| **Status** | Draft v0.1 – for review |
| **Priority** | P1 (platform capability; first form = HIV Testing Service intake, see F12a) |
| **Depends on** | F01 Foundation (roles, audit), F02 Admin, F04 Offline PWA & sync, F05 Client registration, F10 Patient dashboard |
| **Enables** | F12a HTS & TB screening forms, F17 SOAP encounter, Enhanced Adherence Counselling, NCD forms, any future service form, F18 referrals (as triggers) |

---

## 1. User story

> Retail pharmacies may be given new responsibilities beyond dispensing (e.g. **HIV Testing Services**, later **TB screening**, **Enhanced Adherence Counselling**, **NCD** care). Each service is documented on a paper form.
> A **system administrator** uses a **form builder** inside CPMRS to design a FHIR-compliant form (e.g. *HTS Client Intake Form*), previews it, and **publishes** it. After the next sync it **automatically appears on the patient dashboard** for pharmacists/nurses (according to role), who fill it in digitally – even offline.
> Every form carries **encounter date, encounter provider, encounter location, entered by and date entered**.
> Later the admin can add or remove variables on an existing form, or create new forms, **without a software release**.

### Goals
1. No-code creation, versioning and publishing of clinical/service forms by admins.
2. All definitions and data are **native FHIR R4**: `Questionnaire` (definition) and `QuestionnaireResponse` (data), with the standard **SDC** (Structured Data Capture) extensions, plus FHIR resources extracted from answers.
3. Forms are usable **offline** and feel fast and tap-friendly on low-power tablets/laptops.
4. Changing a form never corrupts or loses historic data.

### Non-goals (v1)
Workflow engine/BPMN, e-signatures, patient-facing (self-service) forms, forms for non-patient entities (e.g. staff HR), arbitrary scripting.

---

## 2. Actors & permissions

| Actor | Can |
|---|---|
| **System Administrator** (Health Informatician) | Create/edit/publish/retire forms, manage question library & option lists, set form access by role, view/export responses |
| ~~Form Approver~~ | **Not needed (decided):** forms are designed and published by System Administrators only; no second approver. Programme Managers cannot build or publish. |
| **Pharmacist / Clinician / Nurse** | Open published forms they are permitted to use, fill, save draft, submit, view past submissions for patients in their pharmacy |
| **Programme Manager / Facility data assistant** | View submitted responses (read-only) in scope; export (PM) |

Access rules are **per form**: `canFill` roles, `canView` roles. Pharmacist and nurse default to both; admin sets otherwise (e.g. HTS only for trained staff).

---

## 3. Concepts

| Concept | Meaning | FHIR |
|---|---|---|
| **Form** | Logical service form (e.g. *HTS Client Intake*) with stable URL/identifier | `Questionnaire.url` |
| **Form version** | Immutable once published; edits create a new version | `Questionnaire.version`, `status` = `draft`/`active`/`retired` |
| **Form item (variable)** | Question, group, display text | `Questionnaire.item` (type, linkId, code, text) |
| **Question library** | Reusable, pre-coded variables (e.g. *HIV test result*, *Weight*) so the same variable has the same code across forms | Items with `code` (LOINC/SNOMED/IHVN) |
| **Option list** | Answer choices, optionally coded | `ValueSet` / `answerOption` |
| **Submission** | One completed form for one client and one service event | `QuestionnaireResponse` + `Encounter` |
| **Extraction** | Turning answers into discrete clinical resources | `Observation`, `Condition`, `Procedure`, etc. (SDC *definition-based* extraction) |

---

## 4. Business rules

| # | Rule |
|---|---|
| BR1 | A form has **status**: `draft` → `active` (published) → `retired`. Only `active` versions are offered for new data entry. |
| BR2 | **Published versions are immutable.** "Add/remove variable" = create a new draft version from the latest, edit, publish. Version numbers are semantic-ish (`1.0`, `1.1`, `2.0`) and auto-incremented. |
| BR3 | Every response stores the **exact `Questionnaire` canonical (`url|version`)** it was captured on. Old responses are always rendered/exported with the version they were created on. |
| BR4 | Removing a variable in a new version never deletes historic answers. Reports show both old and new variables by their **code** (stable identifier of the data element). |
| BR5 | Only one `active` version of a form at a time. Devices still holding an older version may submit **offline responses against it**; the server accepts them if that version was ever published (even if now superseded or retired), and flags "captured on older version". |
| BR6 | **System header (not editable in builder, present on every form):** *Encounter date* (default today; cannot be in the future; **backdating unlimited**, i.e. any past date, so historic paper forms can be entered), *Encounter provider* (default = logged-in user; selectable among pharmacy staff), *Encounter location* (= pharmacy; fixed to the user's pharmacy), *Entered by* (system: logged-in user), *Date entered* (system timestamp; client time + server receipt time recorded). *Entered by* and *Date entered* are never user-editable. |
| BR7 | Every submission is linked to a **client** (patient) and creates one `Encounter`. A form can be configured as *once per client*, *once per encounter date*, or *unlimited*. |
| BR8 | **Applicability rules** per form (e.g. all clients, PLHIV only, sex = F, age ≥ 15) decide whether the form is listed for a client on the dashboard. |
| BR9 | Required items, data types, ranges, `enableWhen` (skip logic) and calculated values are enforced on the **client (offline)** and re-validated on the **server**. Invalid responses are rejected with `OperationOutcome`. |
| BR10 | **Editing submitted forms (decided).** The **creator** (the *Entered by* user) may edit a submitted form at any time, with no time limit. Responses are never deleted. Each save creates a new **revision** (new `QuestionnaireResponse` that `replaces` the previous one) so history is kept. The form and every changed answer carry **Updated by** and **Date updated**. The read view shows which answers changed, with old value, new value, who and when (field-level change log). *Entered by* and *Date entered* never change. Other users (supervisor, admin) cannot edit; whether they may is **[OPEN]**. |
| BR10a | **Field-level audit.** For each revision the system stores a diff per `linkId`/`code`: previous value, new value, `updated_by`, `updated_at`. Extracted Observations are updated to the new value with the previous one marked `entered-in-error`/superseded, not deleted. |
| BR11 | Publishing, retiring and every definition change are **audit-logged** (who, when, diff). |
| BR12 | Viewing/entering data in a form about a client is audit-logged like any other clinical access. HIV-related form data follows the same confidentiality scoping as PLHIV data (pharmacy-scoped; not shared with facilities unless the form is flagged *share with facility*). |
| BR13 | **Walk-in clients (decided).** A client who is not yet in CPMRS (e.g. walk-in for HTS or TB screening) can be **registered at the pharmacy** from the form flow (quick registration, F05) without leaving the form. They are created as a **non-PLHIV walk-in client** owned by that pharmacy and can later be linked/merged if they are found to be a facility patient. |
| BR14 | **Facility referral data to OpenMRS (decided).** When a service result needs facility care (e.g. HTS confirmed positive), the pharmacy completes a **Referral form** (a normal F12 form, flagged *share with facility*). Its data is sent to the facility's OpenMRS in **FHIR** (preferred) or **REST JSON** (adapter if the OpenMRS endpoint does not accept FHIR). Details in [F12a](F12a-hts-forms.md) §6 and F18. |
| BR16 | **Every service has a form (decided).** A **service** is a catalogue entry (F13 §4) linked to exactly one form, with a billing class (`PROGRAMME` = free, `RETAIL` = priced). Creating a new service in the admin console means building (or choosing) its form here and publishing it. |
| BR17 | **Commodities in forms (decided).** Any form can include a `commodity` item (F13). On submit, each commodity line creates a stock movement and appears in the client's "Commodities & services" timeline. Programme-funded lines are always 0.00. If a form is amended (BR10), the commodity change creates a **correcting stock movement** (never rewrites the old one). Rejected if it would use an expired batch. |
| BR15 | **Language (decided):** English only in v1. Labels are stored per language in the model (`Questionnaire` `_text` translation extension) so other languages can be added later without redesign. |

---

## 5. Form builder (admin UI)

### 5.1 Capabilities
- **Palette** of item types (FHIR `Questionnaire.item.type`):

| Builder element | FHIR type | Notes |
|---|---|---|
| Section / group (repeatable optional) | `group` | Collapsible; repeating groups for tables (e.g. multiple tests) |
| Instruction text | `display` | |
| Yes/No | `boolean` | Rendered as two big buttons |
| Number (whole / decimal, unit, min/max) | `integer`, `decimal`, `quantity` | |
| Date / time / date-time | `date`, `time`, `dateTime` | Date picker, partial dates allowed (optional) |
| Short / long text | `string`, `text` | |
| Single choice | `choice` | radio buttons / dropdown / button group |
| Multi choice | `choice` + `repeats` | checkboxes / chips |
| Choice with "Other, specify" | `open-choice` | |
| Attachment (photo of paper form/prescription) | `attachment` | optional v1 |
| **Commodity** (product picker, quantity, batch) | `group` (repeats) with SDC extension `cpmrs-commodity-line` | Records commodities given or used in the service (test kits, condoms, self-test kits, drugs). Admin chooses allowed product types/products and funding class; the runtime shows funding label, batch (FEFO) and balance. Creates stock movements and a commodity line on submit. See [F13](F13-commodities-stock-accountability.md) |

- **Item properties:** label, help text, `linkId` (auto), **code** (pick from question library/terminology, e.g. LOINC), required, read-only, repeats, default/initial value, units, min/max/regex, answer options (with codes), placeholder.
- **Skip logic:** `enableWhen` rules through a visual rule editor (e.g. show *Test result details* when *Tested = yes*), AND/OR.
- **Calculated / pre-populated values:** FHIRPath expressions (SDC `calculatedExpression`, `initialExpression`), exposed through a simple UI (e.g. *Age from DOB*, *Prefill sex from client record*, *BMI from weight & height*).
- **Reuse:** *Add from question library*; *Save item to library*; **duplicate** form; **import/export** `Questionnaire` JSON (so forms from other FHIR sources can be loaded).
- **Layout:** drag-and-drop ordering; sections; multi-page wizard or single scroll (setting); one question per screen mode for tablets.
- **Preview:** live preview as it will look on a tablet and phone, with a test mode that does not save data; JSON view of the generated `Questionnaire`.
- **Validation before publish:** unique linkIds, every choice has options, no broken `enableWhen` references, no required field hidden permanently, codes present for items flagged "extract".
- **Settings:** title, description, service category, applicability (§BR8), access roles (§2), occurrence (§BR7), whether it appears on dashboard "Services" tab, share-with-facility flag, print layout on/off.
- **Lifecycle actions:** Save draft · Preview · Publish · Create new version · Retire · View version history & diff · Compare responses count per version.

### 5.2 Variable management ("add or remove variables from existing forms")
Admin opens the active form → **Create new version** → adds/removes/reorders items → publishes. UI shows warning when removing an item that already has data ("N responses contain this variable; their data is kept and still reportable"). Renaming a label doesn't change the code; changing the *code or type* of an existing item requires creating a **new** variable (prevents data-type corruption).

### 5.3 Option lists & terminology
Admin-managed option lists (`ValueSet`s) with display text, optional code system/code (LOINC, SNOMED CT, IHVN local), multi-language labels **[OPEN – languages]**. Shipped starter sets: Yes/No/Unknown, test result, referral reason, Nigerian states/LGAs.

---

## 6. Form runtime (pharmacist/nurse UI)

1. **Patient dashboard → "Services / Forms" tab** lists published forms **applicable to this client and permitted for the user's role**, plus a history list of that client's previous submissions (form, encounter date, provider, status) with a badge for *pending sync*.
2. Tap a form → header block (encounter date, provider, location, entered-by/date-entered shown read-only) → body items → **Save draft** / **Submit**. Drafts are stored on the device (and synced as `in-progress` responses).
3. Renderer follows the *low-friction* NFR: large tap targets, button groups instead of dropdowns for short lists, minimal typing, keyboard type per field (numeric/date), progress bar, auto-save every few seconds.
4. Validation messages inline; submit disabled until valid; summary screen before final submit.
5. **After submit:** confirmation, optional **triggers** (§8), response appears immediately in the dashboard history (local), sync marker until uploaded.
6. **Read view:** a submitted response is shown read-only with the version it was captured on; option to **amend** (BR10) and print.
7. Works fully offline once the form definition has been synced; shows "form updated – available after next sync" hints for admins' changes.

---

## 7. FHIR design

### 7.1 Resources
| Purpose | Resource | Key fields |
|---|---|---|
| Form definition | `Questionnaire` | `url`, `version`, `status`, `title`, `subjectType=[Patient]`, `item[]` (linkId, type, text, code, required, repeats, readOnly, enableWhen, answerOption/answerValueSet, initial, extensions) |
| Option lists | `ValueSet` (+`CodeSystem` for local codes) | |
| Submission | `QuestionnaireResponse` | `questionnaire` (url\|version), `subject` → Patient, `encounter` → Encounter, `authored` (= date entered), `author` (= entered by → Practitioner), `source`, `status` (`in-progress`/`completed`/`amended`), `item[]` answers |
| Service event | `Encounter` | `period.start` (encounter date), `participant` → Practitioner (encounter provider), `location` → Location (pharmacy), `serviceType`/`type` (from form), `subject` |
| Extracted data | `Observation` / `Condition` / `Procedure` / `ServiceRequest` … | `derivedFrom` → QuestionnaireResponse, `encounter`, `subject`, `code` from item `code`, value from the answer |
| Who/when audit | `Provenance` (or `meta` + `author`) | entered by, date entered, device |

### 7.2 Extraction (making every variable FHIR-compliant & queryable)
- Every item that has a `code` is **extracted** on submit into an `Observation` (default) with: `code` = item code, `value[x]` by type, `effectiveDateTime` = encounter date, `encounter`, `subject`, `performer` = encounter provider, `derivedFrom` = the response.
- Items may override the target resource via SDC `definition` (e.g. a Condition `onset`, a Procedure).
- Extraction runs **server-side** (authoritative) and the same logic runs locally in the PWA so that dashboards, alerts and triggers work offline.
- The `QuestionnaireResponse` remains the **source of truth**; extracted resources can be regenerated (e.g. after a mapping fix).

### 7.3 Profiles
CPMRS profiles in `fhir/`: `CpmrsQuestionnaire` (required metadata, categories), `CpmrsQuestionnaireResponse` (required encounter/author/authored), `CpmrsEncounter`, plus extensions for *applicability*, *role access*, *occurrence*, *share-with-facility*, *extract flag*. Validation with HAPI FHIR validator in CI against example forms.

### 7.4 API
| Endpoint | Use |
|---|---|
| `GET/POST/PUT /fhir/Questionnaire` | Admin CRUD (draft); publish via `POST /fhir/Questionnaire/{id}/$publish`; `$retire` |
| `GET /fhir/Questionnaire?status=active&_lastUpdated=gt…` | Devices (sync) pull active definitions + `ValueSet`s |
| `POST /fhir/QuestionnaireResponse` / sync push | Submit response(s) (idempotent by client UUID) |
| `GET /fhir/QuestionnaireResponse?subject=…&questionnaire=…` | Dashboard history |
| `POST /fhir/Questionnaire/{id}/$validate-response`, `$extract` | Server validation & extraction |
| `GET /api/forms/{id}/responses.csv` | Admin/PM flattened export; bulk FHIR export (NDJSON) |

---

## 8. Post-submit triggers (rules)  *(P2 within this feature; needed for F12a)*
Admin can attach simple rules to a form: *IF [answer expression] THEN [action]*. Expressions are FHIRPath over the response/extracted data.

| Action | Example |
|---|---|
| Raise **alert/flag** on client dashboard | HTS result = reactive → "Reactive – refer to facility" |
| Create **referral** (F18) with referral slip | TB screen: any symptom = yes → presumptive TB referral |
| Create **appointment/follow-up** (F11) | Retest in 3 months |
| Set client attribute | `hivStatusKnown` |
| **Share with facility** | Flag response for transmission to OpenMRS (when defined) |

---

## 9. Offline & sync
- Published `Questionnaire` + `ValueSet` pulled during sync (small, versioned, ETag/`_lastUpdated`). Devices keep **current and previous** versions to complete in-flight drafts.
- Responses created offline are queued in the outbox as `QuestionnaireResponse` + `Encounter` (+ locally extracted data); server re-validates and re-extracts. Append-only; amendments are new entries.
- Admin builder requires internet (admin works from office); no offline builder.
- Definition changes reach pharmacies **only at their next sync**; admin UI shows per-pharmacy "forms version last synced" so rollout can be monitored.

---

## 10. Data model (additions)

| Table | Key columns |
|---|---|
| `form` | id, canonical_url (unique), name, category, created_at |
| `form_version` | id, form_id, version, status, questionnaire_json (JSONB), settings (applicability, roles, occurrence, triggers), published_at, published_by, retired_at |
| `option_list`, `option_list_item` | id, name, code_system, code, display, language, sort |
| `question_library_item` | id, code_system, code, label, type, default_options, item_json |
| `form_response` | id (UUID), form_version_id, client_id, encounter_id, status, encounter_date, provider_id, pharmacy_id, entered_by, entered_at (device), received_at (server), replaces_id, amendment_reason, qr_json (JSONB) |
| `form_answer` | response_id, link_id, code, data_type, value_string/number/date/bool/code, repeat_index (flattened for reporting) |
| `encounter` | id, client_id, pharmacy_id, type, start, provider_id, source_form_response_id |
| `observation_extracted` | id, client_id, encounter_id, code, value, effective, derived_from_response_id |
| `form_trigger_log` | response_id, trigger_id, outcome |
| `commodity_line` (see F13 §6) | linked by `source = FORM`, `source_ref = form_response.id` |

---

## 11. Technology approach (decision needed)

| Component | Option A (recommended to spike) | Option B |
|---|---|---|
| **Renderer** | Existing open-source FHIR/SDC renderer (e.g. NIH **LHC-Forms**, or CSIRO **Smart Forms** React renderer) wrapped in our Tailwind UI | Our own lightweight React renderer for the supported subset of SDC |
| **Builder** | Own React builder producing `Questionnaire` JSON (full control of UX, subset of SDC, tap-friendly preview) | Embed NIH *LHC-Forms Questionnaire Builder* (Angular) |
| **Server** | HAPI FHIR structures + validator in Spring Boot; custom `$publish`, `$extract` | Full HAPI JPA server |

Recommendation: **own React builder + own thin renderer for a defined SDC subset**, with an early **spike (1–2 days)** to evaluate LHC-Forms/Smart Forms renderers for offline use, bundle size on low-power devices and licence fit. The `Questionnaire` JSON is the interchange format, so we can swap renderers later.

---

## 12. Non-functional requirements
- Open and render a 100-item form in < 1 s on a low-end Android tablet; no jank while typing.
- Renderer bundle lazy-loaded; added gzip size ≤ ~150 KB **[ASSUMPTION]**.
- Builder: 50 concurrent admin edits not required; one editor lock per form draft.
- All definitions are exportable/importable as standard FHIR JSON (no vendor lock-in).
- Accessibility: keyboard navigation, labels, contrast.

---

## 13. Open questions
**Answered:** build/publish = System Admins only, no approver (BR-actors); sharing with OpenMRS = referral form in FHIR or REST JSON (BR14); amendments = creator, unlimited window and backdating, with updated-by/date (BR10); walk-in registration allowed (BR13); English only (BR15); HTS form supplied → [F12a](F12a-hts-forms.md).

**Still open**
1. **Who else may edit?** Creator only, or can a pharmacy supervisor/admin correct a record when the creator has left?
2. **Extraction default:** is "every coded item becomes an Observation" acceptable, or do you also want specific mappings (e.g. HIV test → `Observation` + `DiagnosticReport`)?
3. **Printing:** referral slips must print (national HTS 005, see [F18](F18-referrals.md)). Still open: printing any other filled form.
4. **Attachments:** photo capture of paper forms/prescriptions in v1 (links to F19)?
5. **Renderer choice:** OK to run the 1–2 day spike on §11 before committing?

---

## 14. Acceptance criteria (Gherkin)

```gherkin
Feature: Admin builds and publishes forms; pharmacists use them

  Scenario: Admin creates and publishes the HTS Client Intake form
    Given I am a System Administrator
    When I create a form "HTS Client Intake" with a date, a single-choice "Test result" and a conditional "Referral reason"
    And I preview it and click Publish
    Then the form version "1.0" has status "active"
    And a valid FHIR Questionnaire is stored with url, version and coded items

  Scenario: Published form appears on the dashboard after sync
    Given "HTS Client Intake 1.0" is active and permitted for Nurses
    When a nurse syncs and opens a client's dashboard
    Then the "Services" tab lists "HTS Client Intake"
    And it can be opened offline

  Scenario: System header is always captured
    When a nurse submits the form
    Then the response has encounter date, encounter provider, pharmacy location, entered by and date entered
    And entered by and date entered cannot be edited

  Scenario: Submission creates FHIR data
    When a nurse submits "HTS Client Intake" offline and later syncs
    Then the server stores a QuestionnaireResponse and an Encounter linked to the client
    And each coded item is extracted to an Observation derived from the response

  Scenario: Adding a variable creates a new version
    Given version 1.0 has 25 responses
    When the admin adds "Partner notification" and publishes
    Then version 1.1 is active and 1.0 is superseded
    And the 25 existing responses still open with version 1.0

  Scenario: Removing a variable keeps history
    When the admin removes an item that has data and publishes the new version
    Then historic answers remain in reports under their code

  Scenario: Old-version offline submission
    Given a device still has version 1.0
    When it submits a response after version 1.1 is published
    Then the server accepts it and flags "captured on older version"

  Scenario: Role restriction
    Given "HTS Client Intake" is limited to Nurses
    Then a Pharmacy cashier does not see it on the dashboard

  Scenario: Skip logic and required fields
    Given "Referral reason" is shown only when "Test result" = Reactive
    Then it is hidden for Non-reactive and required for Reactive
    And the server rejects a Reactive response without it

  Scenario: Trigger on reactive result
    Given a trigger "Test result = Reactive -> create referral and alert"
    When the form is submitted with Reactive
    Then a referral and a dashboard alert exist for the client

  Scenario: Amendment
    When an authorised user corrects a submitted response
    Then a new response replaces the original, the original is retained with reason, user and time
```

---

## 15. Test notes
- Contract tests: generated `Questionnaire`/`QuestionnaireResponse` validate against FHIR R4 + CPMRS profiles (HAPI validator).
- Builder: property-based tests that round-trip builder state ↔ Questionnaire JSON.
- Runtime: Playwright offline tests (publish → sync → fill offline → sync → verify server data).
- Versioning tests: remove/add items, old-version submission, extraction regeneration.
- Performance test with a 100-item form on throttled CPU.
