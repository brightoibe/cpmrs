# F18 – Client Referrals (National Client Referral Form, HTS 005)

| | |
|---|---|
| **Status** | Draft v0.1, for review |
| **Depends on** | [F12 Dynamic Forms](F12-dynamic-forms.md), F05 Client, F10 Dashboard |
| **Used by** | [F12a](F12a-hts-forms.md) (HTS referral), F06/F06a (return to facility), F11 Follow-up |
| **Source** | *Client Referral Form HTS 005, version July 2021* ([docs/source](../source/)) |
| **Priority** | P1 (HTS positive and DSD discontinuation both need it) |

The national paper form has **Part A (referral slip)**, filled by the referring organisation and carried by the client, and **Part B (services provided)**, filled by the receiving organisation and returned. CPMRS keeps the same two-part process, digitally, and prints the paper slip for the client. As with every service, the referral is a **form (F12)**; the extra part is the workflow around it.

---

## 1. User story

> **Sarah** (nurse) finds a client HIV positive. She opens **Refer client**, picks the service the client needs (e.g. *ART*), the receiving facility and a contact person. The client's name, age, sex, code, phone and HIV status are already filled in. She saves, prints the slip for the client, and the referral goes to the facility's OpenMRS at the next sync.
> Two weeks later the client returns with the completed slip. Sarah opens the referral, records **Part B** (service provided, completed Y/N, follow-up needed), and the referral is closed. Referrals still open show in the pharmacy's referral worklist.
> **Musa** (pharmacist) sees a stable client with an unsuppressed viral load. He refers the client back to the facility with service **30. Discontinued from DSD**, reason *e) Unsuppressed viral load*, and the client's status changes to "returned to facility".

---

## 2. Business rules

| # | Rule |
|---|---|
| BR1 | **One slip, one record per service (decided).** The user ticks all the services the client needs and CPMRS prints **one slip listing all of them** (the national paper form says one form per service; the pharmacy decided on one combined slip). Behind the slip, CPMRS keeps **one referral record per service** (own status, outcome and OpenMRS `ServiceRequest`), grouped by a **slip** that shares the client, receiving organisation and header. Part B has one row per service. |
| BR2 | A referral has **Part A** (referring) and **Part B** (services provided). Both are published F12 forms, so an admin can add or remove variables. They are linked by a **referral ID** (UUID plus a readable referral number). |
| BR3 | **Status:** `draft` → `issued` (Part A submitted) → `sent` (delivered to the facility's OpenMRS, if shared) → `completed` (Part B recorded, service completed = Yes) / `not_completed` (Part B = No) / `cancelled` / `expired`. **Expiry and overdue limits are deferred** (decided: "we will figure this out later"); they will be configurable, with no default in release 1. |
| BR4 | **Prefilled Part A** from the client record and the source form: name, code/unique ID/hospital no., address, phone, age, sex, HIV status, referring unit/facility (the pharmacy), person referring and designation (the logged-in user), date (encounter date). Editable only where the paper form is free text. |
| BR5 | **HIV status** is one of: *Negative*, *Known positive not on ART*, *Known positive on ART*, *New positive*. It is **suggested by CPMRS** (HTS final status, ART enrolment) and the user can change it. |
| BR6 | **Services needed** use the 31 national service categories (§4). One service per referral. Service **30. Discontinued from DSD** requires one or more of the reasons a–i. Service **31. Others** requires a text description. |
| BR7 | **Receiving facility (decided):** only **facilities** are receiving organisations, chosen from the **supported-sites list** maintained by IHVN System Administrators (name, code, address, phone, OpenMRS endpoint and delivery mode). CBOs and other organisations are out of scope. See Q15/Q16 for the list's loading and for non-supported sites. |
| BR8 | **Part B** is recorded by the **referring pharmacy**, copying from the returned paper slip. Whether OpenMRS sends the outcome back electronically is **deferred** (decided: later). Each Part B row = *service provided*, *completed Y/N*, *type of follow-up needed*, with date, name of service provider, phone and comments. |
| BR9 | **Pharmacies refer to any of the 31 services (decided), but receive clients only from OpenMRS.** There is no "incoming referral" form in CPMRS. Clients arrive through the OpenMRS push (F06, devolution to a pharmacy). Receiving paper referrals from other organisations is out of scope. |
| BR10 | **Edit rules** are as for all forms: creator edits at any time, with *Updated by / Date updated* and a field-level change log (F12 BR10). Once Part B is recorded the status is derived from it, so changing Part B updates the status and the history. |
| BR11 | **Referral slip printing:** Part A is printed or saved as PDF as **one slip listing all services** (BR1), in a clean CPMRS layout that carries **the same fields** as the national form (HTS 005); it need not be identical (decided), plus a blank Part B for the receiving facility. **No QR code (decided).** Printing is audit-logged. |
| BR12 | **Referral is free (programme service)**, billing class `PROGRAMME`, 0.00 (F13). |
| BR13 | **Follow-up:** referrals still `issued` or `sent` appear on the client dashboard and in a **Referral worklist** for the pharmacy. The overdue alert threshold is **deferred** (decided); until set, the worklist is sorted by age with no alert. |
| BR15 | **Attached service forms (decided).** For **HIV-positive** clients and **presumptive TB** clients, the referral is sent **together with the service forms** that led to it: the **whole HTS form response** (positive, or presumptive TB found on the HTS form; decided: send all of it, including risk and sexual-history answers) and the TB screening response (presumptive TB on a separate TB form), including their extracted Observations. Which forms are attached is **configurable per referral service** (§6.1), so the admin can add rules later. Other referrals send the referral only. Viral load and the clinical summary are **not** part of this package (not requested). |
| BR14 | **Confidentiality:** the HIV status and reason are sensitive. Only users with access to the form see them; only the **minimum data** needed (§6) goes to the facility, and only if the client **agreed to share** (consent item). |

---

## 3. Form definitions (both are F12 forms)

### 3.1 Part A: Referral slip (`referral.a`)
| Code | Label | Type | Source/rule |
|---|---|---|---|
| (system) | Date | date | Encounter date |
| `ref.client_name` | Client name | read-only | Patient |
| `ref.client_code` | Client code / unique ID / hospital no. | read-only identifiers | The client's configured identifiers marked *show on slip* (F05a): e.g. HTS code, NDR ID, hospital/ART number |
| `ref.client_address` | Client address (descriptive) | text | Patient |
| `ref.client_phone` | Client phone | string | Patient |
| `ref.age` / `ref.sex` | Age, Sex | read-only | Patient |
| `ref.hiv_status` | HIV status | choice (4 options, BR5) | suggested |
| `ref.referred_from_unit` | Referred from (unit/department/health facility) | string | default: pharmacy name |
| `ref.referring_person` | Name of person referring / designation | read-only | Entered by + designation |
| `ref.referring_org` | Referring facility/organisation: name, address, phone | read-only | Pharmacy |
| `ref.referred_to_unit` | Referred to (unit/department) | string | |
| `ref.contact_person` | Name of contact person | string | |
| `ref.receiving_org` | Receiving facility: name, address, phone | pick from supported sites | BR7 |
| `ref.service` | **Services needed** | multi-choice of 31 (§4) | one referral record per selected service (BR1); all listed on one slip |
| `ref.dsd_reasons` | Reason for discontinuation from DSD | multi-choice a–i | only when service = 30 |
| `ref.dsd_reason_other` | Others (specify) | string | when reason *i* or service = 31 |
| `ref.comments` | Comments | text | |
| `ref.consent_share` | Client agreed to share this referral with the receiving facility | boolean | **Kept (decided).** Required if the facility is on the platform; not on the paper form, added for data protection |
| `ref.source_response` | Source form/encounter (e.g. the HTS response) | reference | system |

### 3.2 Part B: Services provided (`referral.b`)
| Code | Label | Type |
|---|---|---|
| `refb.org` | Name and address of facility providing the service | facility pick |
| `refb.date` | Date | date |
| `refb.client_name` | Client name | read-only |
| `refb.services` | **Services provided** (rows): *List services provided*, *Service completed as requested? Y/N*, *Type of follow-up needed* | repeating group |
| `refb.comments` | Additional comments | text |
| `refb.provider_name` | Name of service provider | string |
| `refb.provider_phone` | Phone no. | string |
| (system) | Signature | not captured; electronic *entered by/date* replaces it (**decided**) |

---

## 4. Service categories (national list, July 2021)

| Code | Service | | Code | Service |
|---|---|---|---|---|
| 1 | Adherence counselling and treatment support | | 17 | Food support |
| 2 | Antiretroviral therapy | | 18 | OB/GYN services |
| 3 | Viral load test | | 19 | Education / schooling |
| 4 | PMTCT services | | 20 | Home-based care |
| 5 | Clinical care | | 21 | Family planning |
| 6 | STI services | | 22 | Nutrition counselling |
| 7 | TB services | | 23 | Legal support |
| 8 | HIV testing services | | 24 | Financial, material and microfinance support |
| 9 | EID/PCR test | | 25 | Social services |
| 10 | Prevention services (peer counselling and information) | | 26 | Psychosocial support |
| 11 | Child care | | 27 | Spiritual support |
| 12 | PLHIV support | | 28 | OVC |
| 13 | PEP services | | 29 | Oncology |
| 14 | PrEP services | | 30 | **Discontinued from DSD** (reasons a–i below) |
| 15 | Recency test confirmation | | 31 | Others (specify) |
| 16 | Pharmacy | | | |

**Reasons for 30 (Discontinued from DSD):** a) Poor adherence · b) Adverse drug reactions · c) Presumptive TB · d) Presence of OIs · e) Unsuppressed viral load · f) Pregnancy · g) Other co-morbidities · h) Self referral · i) Others (specify).

The list is an **admin-managed option list** (F12 §5.3), so it can change without a release. **Pharmacies may refer to any of the 31 services (decided).** The red boxes on the form (3, 9, 14, 15, 28, 30) carry no meaning for CPMRS.

---

## 5. How other features create referrals

| From | Trigger | Referral created |
|---|---|---|
| HTS: final status **Positive** | F12a R6 | Prefilled referral, service **2 ART** (and **5 Clinical care**); if pregnant, a second one for **4 PMTCT**; if recency test needed, **15 Recency test confirmation** |
| HTS: negative with sex-partner risk ≥1 | F12a R2 | **14 PrEP** |
| HTS or TB screen: TB score ≥1 | F12a R3 | **7 TB services** |
| HTS: STI score ≥1 | F12a R4 | **6 STI services** |
| Client dashboard, **Return to facility** (F06/F10) | Pharmacist action, or the alert engine (VL unsuppressed, new OI, side effects, pregnancy, presumptive TB, poor adherence) | **30 Discontinued from DSD**, reasons ticked from the alert; the referral is issued and recorded on the dashboard. The effect on the client's active status and on dispensing is **deferred (decided)**; the existing F06a "block, return to facility" flag rules still apply meanwhile |
| Dashboard **Refer client** | Manual | Any of the 31 services |

The pharmacist can edit or decline a suggested referral (reason recorded).

**Mapping of DSD reasons to F06a flags:** a) poor adherence (missed pickups, pharmacist-observed), b) ADR → side-effect flag, c) presumptive TB → TB status, d) OIs → new OI flag, e) unsuppressed VL → VL status, f) pregnancy, g) co-morbidity, h) self-referral, i) other.

---

## 6. Delivery to the facility's OpenMRS

Follows F12a §6.2 (decided: FHIR or REST JSON, sent at the next sync, asynchronous, visible status, retry).

| Aspect | Design |
|---|---|
| **When** | Part A is `issued`, consent is Yes, and the receiving facility has a configured OpenMRS |
| **FHIR mode** | Transaction Bundle: `Patient`, `Practitioner`, `Organization` (pharmacy), **`ServiceRequest`** (one per referral: `category` = national service code, `reasonCode` = DSD reasons, `requester`, `performer` = receiving org, `status`/`intent=order`), `Observation` (HIV status), `Task` (referral tracking, status `requested`) |
| **REST JSON mode** | Same content as a versioned flat JSON, posted to the facility endpoint |
| **Return of Part B** | Deferred. Until decided, Part B is entered by the pharmacy from the paper slip. The `Task` is included in the bundle so the facility can update it when the electronic return is added |
| **Not on platform** | Paper slip only; no data leaves CPMRS |
| **Attached forms (BR15)** | Positive HTS: the HTS `QuestionnaireResponse`, its `Encounter` and extracted `Observation`s (HIV test results, recency, pregnancy, TB/STI screening, risk scores). Presumptive TB: the TB screening `QuestionnaireResponse` and Observations. Added to the same transaction Bundle (FHIR) or as a `forms` array (REST JSON) |
| **Minimum data** | Other referrals: client identifiers and contact, HIV status, service needed, reason, referring pharmacy, comments |
| **Idempotency** | Bundle identifier = referral ID + version; amendments resend |

---

## 7. UI

| Screen | Contents |
|---|---|
| **Refer client** (from dashboard, from a form trigger, or from a client search) | Prefilled Part A, service chips (31, search), receiving org picker, preview slip, **Save and print**, **Save** |
| **Client dashboard → Referrals** | List: referral no., service, receiving org, date, status badge (issued/sent/completed/not completed), Part B summary |
| **Referral worklist** (pharmacy) | Open referrals sorted by age, filter by status/service, **Record Part B**, **Retry sending**, **Trace client** |
| **Record Part B** | Rows of services provided, completed Y/N, follow-up, date, provider, comments |
| **Admin** | Service list, supported-sites list, delivery mode, attached-form rules per service |

---

## 8. Data model (additions)

| Table | Key columns |
|---|---|
| `referral_slip` | id (UUIDv7), number, client_id, pharmacy_id, receiving_org_id, receiving_org_text, hiv_status, consent_share, part_a_response_id, part_b_response_id, issued_at, printed_at, status (derived from its referrals) |
| `referral` | id (UUIDv7), slip_id, client_id, pharmacy_id, service_code, status, closed_at, source_response_id, delivery_status, delivery_mode |
| `referral_attachment_rule` | service_code, form_id, condition (FHIRPath, e.g. HTS final status = Positive; TB presumptive = true), active |
| `referral_attached_response` | referral_id, form_response_id |
| `referral_dsd_reason` | referral_id, reason_code (a–i), other_text |
| `referral_service_provided` | referral_id, service_text, completed (Y/N), follow_up_type |
| `facility` (shared with F06; extended here) | id, code, name, state, lga, address, phone, openmrs_base_url, delivery_mode (`FHIR`/`REST_JSON`), supported (bool), active |
| `referral_delivery_log` | referral_id, attempt_at, mode, outcome, message |

Part A and Part B answers are stored as F12 `form_response` rows (`QuestionnaireResponse`); `referral` holds the workflow state and links.

---

## 9. Offline and sync
- Referrals, prints and Part B are created offline; the slip prints without internet (the device needs a printer, or save as PDF).
- Delivery to OpenMRS needs internet and happens at the next sync. The supported-sites list and service list are synced down.
- Append-only: new revision per edit, same as F12.

---

## 10. Acceptance criteria (Gherkin)

```gherkin
Feature: Client referrals (HTS 005)

  Scenario: Prefilled referral from a positive HTS result
    Given an HTS form with final status Positive for a 28-year-old female client
    When the nurse opens the suggested referral
    Then name, code, phone, age, sex and "New Positive" are prefilled
    And the service is "2. Antiretroviral therapy"

  Scenario: One slip, one record per service
    When the nurse ticks "ART" and "PMTCT" and saves
    Then two referral records are created with separate statuses
    And one slip is printed listing both services
    And Part B has one row per service

  Scenario: DSD discontinuation needs a reason
    Given the service is "30. Discontinued from DSD"
    Then at least one reason a-i is required
    And selecting "i) Others" requires text

  Scenario: Return to facility from the dashboard
    Given a client with an unsuppressed viral load
    When the pharmacist chooses "Return to facility"
    Then a referral for service 30 with reason "e) Unsuppressed viral load" is created
    And it is shown on the client's dashboard

  Scenario: Print the slip
    When the nurse taps "Save and print"
    Then the HTS 005 slip prints with Part A filled and a blank Part B
    And the print is audit-logged

  Scenario: Delivery to OpenMRS
    Given the client agreed to share and the facility is configured for FHIR
    When the pharmacy syncs
    Then a ServiceRequest bundle is sent
    And the referral shows "Sent"

  Scenario: Positive HTS referral carries the HTS form
    Given an HTS response with final status Positive and a referral for service "2. Antiretroviral therapy"
    When the pharmacy syncs
    Then the Bundle contains the referral, the HTS QuestionnaireResponse, its Encounter and its Observations

  Scenario: Presumptive TB referral carries the TB screening form
    Given a TB screening response with presumptive TB and a referral for service "7. TB services"
    When the pharmacy syncs
    Then the Bundle contains the referral and the TB screening response with its Observations

  Scenario: Other referral sends the referral only
    Given a referral for service "25. Social services"
    When the pharmacy syncs
    Then no service form is attached

  Scenario: No consent, no transmission
    Given the client did not agree to share
    Then the referral stays on paper only and nothing is sent

  Scenario: Record Part B from the returned slip
    Given an issued referral
    When the nurse records "ART initiation, completed Yes, follow-up: adherence visit"
    Then the referral status becomes "Completed"

  Scenario: Pharmacy can refer to any service
    When the nurse opens "Refer client"
    Then all 31 services can be selected

  Scenario: Clients arrive only from OpenMRS
    Then there is no screen to create an incoming referral
    And new clients for the pharmacy arrive through the OpenMRS push (F06)
```

---

## 11. Open questions

**Answered:** pharmacies refer to any of the 31 services and receive clients only from OpenMRS (BR9); for HIV-positive and presumptive TB clients the referral goes with the service forms (BR15), **the whole HTS form** being sent; no QR code; electronic *entered by* replaces the signature; one slip lists all services (BR1); the consent-to-share item stays; **receiving organisations are only facilities, from the supported-sites list maintained by IHVN admins** (BR7); the slip does not have to match the paper layout exactly, only carry the same fields (BR11). Red boxes ignored.

**Deferred (decided: "we will figure this out later" / "leave for the future"):** electronic return of Part B from OpenMRS; overdue and expiry limits; what happens to the client's active status and dispensing when returned to facility (service 30); the exact definition of presumptive TB, and whether a separate TB screening form follows the same rule.

**Still open**

| # | Question |
|---|---|
| Q15 | **Supported-sites list:** how is it loaded (import of a facility list, e.g. with DATIM codes, or typed in by admins), and what does each site need (code, name, state/LGA, address, phone, OpenMRS endpoint and delivery mode FHIR/REST)? This list is shared with F06 (pharmacy ↔ facility linking). |
| Q16 | **Referral to a facility that is not a supported site** (e.g. client lives elsewhere): block it, or allow a free-text facility with a paper slip only? |
