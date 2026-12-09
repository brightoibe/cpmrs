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
> Two weeks later the client returns with the completed slip. Sarah opens the referral, records **Part B** (service provided, completed Y/N, follow-up needed), and the referral is closed. If it is not completed, CPMRS reminds the pharmacy to follow up.
> **Musa** (pharmacist) sees a stable client with an unsuppressed viral load. He refers the client back to the facility with service **30. Discontinued from DSD**, reason *e) Unsuppressed viral load*, and the client's status changes to "returned to facility".

---

## 2. Business rules

| # | Rule |
|---|---|
| BR1 | **One referral per service needed** (as on the paper form). The user may tick several services in one go; CPMRS creates one referral per service, sharing the client and receiving-organisation details, so each has its own status and outcome. |
| BR2 | A referral has **Part A** (referring) and **Part B** (services provided). Both are published F12 forms, so an admin can add or remove variables. They are linked by a **referral ID** (UUID plus a readable referral number). |
| BR3 | **Status:** `draft` → `issued` (Part A submitted) → `sent` (delivered to the facility's OpenMRS, if shared) → `completed` (Part B recorded, service completed = Yes) / `not_completed` (Part B = No) / `cancelled` / `expired` (no Part B after N days **[OPEN Q6]**). |
| BR4 | **Prefilled Part A** from the client record and the source form: name, code/unique ID/hospital no., address, phone, age, sex, HIV status, referring unit/facility (the pharmacy), person referring and designation (the logged-in user), date (encounter date). Editable only where the paper form is free text. |
| BR5 | **HIV status** is one of: *Negative*, *Known positive not on ART*, *Known positive on ART*, *New positive*. It is **suggested by CPMRS** (HTS final status, ART enrolment) and the user can change it. |
| BR6 | **Services needed** use the 31 national service categories (§4). One service per referral. Service **30. Discontinued from DSD** requires one or more of the reasons a–i. Service **31. Others** requires a text description. |
| BR7 | **Receiving organisation** is chosen from the **facility/organisation registry** (name, address, phone, optional OpenMRS delivery mode) or entered as free text for an organisation not on the platform (e.g. a CBO, legal-aid office). |
| BR8 | **Part B** is recorded by (a) the **referring pharmacy**, copying from the returned paper slip, or (b) a receiving organisation using CPMRS, or (c) later, the facility's OpenMRS sending the outcome back (**[OPEN Q5]**). Each Part B row = *service provided*, *completed Y/N*, *type of follow-up needed*, with date, name of service provider, phone and comments. |
| BR9 | **Incoming referrals:** another organisation may refer a client **to the pharmacy** (e.g. service **16. Pharmacy**). The pharmacy records the paper Part A as an *incoming referral* (this may also create a walk-in client, F12 BR13), then completes Part B and returns it. |
| BR10 | **Edit rules** are as for all forms: creator edits at any time, with *Updated by / Date updated* and a field-level change log (F12 BR10). Once Part B is recorded the status is derived from it, so changing Part B updates the status and the history. |
| BR11 | **Referral slip printing:** Part A can be printed or saved as PDF in the layout of the national form (HTS 005), with a **QR code** carrying the referral number **[OPEN Q4]**, plus a blank Part B for the receiving organisation. Printing is audit-logged. |
| BR12 | **Referral is free (programme service)**, billing class `PROGRAMME`, 0.00 (F13). |
| BR13 | **Follow-up:** `issued` or `sent` referrals not closed within N days appear as an alert on the client dashboard and in a **Referral worklist** for the pharmacy; the pharmacist can book a tracing call/visit (F11). |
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
| `ref.receiving_org` | Receiving facility/organisation: name, address, phone | registry pick or free text | BR7 |
| `ref.service` | **Service needed** | choice of 31 (§4) | one per referral (BR1) |
| `ref.dsd_reasons` | Reason for discontinuation from DSD | multi-choice a–i | only when service = 30 |
| `ref.dsd_reason_other` | Others (specify) | string | when reason *i* or service = 31 |
| `ref.comments` | Comments | text | |
| `ref.consent_share` | Client agreed to share this referral with the receiving facility | boolean | required if the facility is on the platform (not on the paper form, added for data protection) |
| `ref.source_response` | Source form/encounter (e.g. the HTS response) | reference | system |

### 3.2 Part B: Services provided (`referral.b`)
| Code | Label | Type |
|---|---|---|
| `refb.org` | Name and address of facility/organisation providing the service | string/registry pick |
| `refb.date` | Date | date |
| `refb.client_name` | Client name | read-only |
| `refb.services` | **Services provided** (rows): *List services provided*, *Service completed as requested? Y/N*, *Type of follow-up needed* | repeating group |
| `refb.comments` | Additional comments | text |
| `refb.provider_name` | Name of service provider | string |
| `refb.provider_phone` | Phone no. | string |
| (system) | Signature | not captured; electronic *entered by/date* replaces it **[OPEN Q3]** |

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

The list is an **admin-managed option list** (F12 §5.3), so it can change without a release. Six items are boxed in red on the form you shared (3, 9, 14, 15, 28, 30); I need to know why **[OPEN Q1]**.

---

## 5. How other features create referrals

| From | Trigger | Referral created |
|---|---|---|
| HTS: final status **Positive** | F12a R6 | Prefilled referral, service **2 ART** (and **5 Clinical care**); if pregnant, a second one for **4 PMTCT**; if recency test needed, **15 Recency test confirmation** |
| HTS: negative with sex-partner risk ≥1 | F12a R2 | **14 PrEP** |
| HTS or TB screen: TB score ≥1 | F12a R3 | **7 TB services** |
| HTS: STI score ≥1 | F12a R4 | **6 STI services** |
| Client dashboard, **Return to facility** (F06/F10) | Pharmacist action, or the alert engine (VL unsuppressed, new OI, side effects, pregnancy, presumptive TB, poor adherence) | **30 Discontinued from DSD**, reasons ticked from the alert; client status becomes *returned to facility*; ART dispensing is blocked until the facility recalls the client (F06) |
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
| **Return of Part B** | Receiving facility updates the `Task` (`completed`/`rejected` with `output`); CPMRS pulls or receives it and fills Part B *(later release, OPEN Q5)*. Until then, Part B is entered by the pharmacy from the paper slip |
| **Not on platform** | Paper slip only; no data leaves CPMRS |
| **Minimum data** | Client identifiers and contact, HIV status, service needed, reason, referring pharmacy, comments. HTS answers are **not** sent unless the facility needs them **[OPEN Q2]** |
| **Idempotency** | Bundle identifier = referral ID + version; amendments resend |

---

## 7. UI

| Screen | Contents |
|---|---|
| **Refer client** (from dashboard, from a form trigger, or from a client search) | Prefilled Part A, service chips (31, search), receiving org picker, preview slip, **Save and print**, **Save** |
| **Client dashboard → Referrals** | List: referral no., service, receiving org, date, status badge (issued/sent/completed/not completed), Part B summary |
| **Referral worklist** (pharmacy) | Open referrals sorted by age, filter by status/service, **Record Part B**, **Retry sending**, **Trace client** |
| **Record Part B** | Rows of services provided, completed Y/N, follow-up, date, provider, comments |
| **Incoming referrals** | Create from paper Part A, then complete Part B |
| **Admin** | Service list, facility/organisation registry, delivery mode, expiry days |

---

## 8. Data model (additions)

| Table | Key columns |
|---|---|
| `referral` | id (UUIDv7), number, client_id, pharmacy_id, direction (`OUT`/`IN`), service_code, receiving_org_id, receiving_org_text, hiv_status, status, issued_at, closed_at, part_a_response_id, part_b_response_id, source_response_id, delivery_status, delivery_mode, consent_share |
| `referral_dsd_reason` | referral_id, reason_code (a–i), other_text |
| `referral_service_provided` | referral_id, service_text, completed (Y/N), follow_up_type |
| `organisation` | id, name, type (`FACILITY`/`CBO`/`OTHER`), address, phone, openmrs_base_url, delivery_mode, active |
| `referral_delivery_log` | referral_id, attempt_at, mode, outcome, message |

Part A and Part B answers are stored as F12 `form_response` rows (`QuestionnaireResponse`); `referral` holds the workflow state and links.

---

## 9. Offline and sync
- Referrals, prints and Part B are created offline; the slip prints without internet (the device needs a printer, or save as PDF).
- Delivery to OpenMRS needs internet and happens at the next sync. Facility registry and service list are synced down.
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

  Scenario: One referral per service
    When the nurse ticks "ART" and "PMTCT" and saves
    Then two referrals are created with separate statuses

  Scenario: DSD discontinuation needs a reason
    Given the service is "30. Discontinued from DSD"
    Then at least one reason a-i is required
    And selecting "i) Others" requires text

  Scenario: Return to facility from the dashboard
    Given a client with an unsuppressed viral load
    When the pharmacist chooses "Return to facility"
    Then a referral for service 30 with reason "e) Unsuppressed viral load" is created
    And the client's status becomes "Returned to facility"

  Scenario: Print the slip
    When the nurse taps "Save and print"
    Then the HTS 005 slip prints with Part A filled and a blank Part B
    And the print is audit-logged

  Scenario: Delivery to OpenMRS
    Given the client agreed to share and the facility is configured for FHIR
    When the pharmacy syncs
    Then a ServiceRequest bundle is sent
    And the referral shows "Sent"

  Scenario: No consent, no transmission
    Given the client did not agree to share
    Then the referral stays on paper only and nothing is sent

  Scenario: Record Part B from the returned slip
    Given an issued referral
    When the nurse records "ART initiation, completed Yes, follow-up: adherence visit"
    Then the referral status becomes "Completed"

  Scenario: Overdue referral
    Given a referral issued more than the expiry days ago with no Part B
    Then an alert shows on the client dashboard
    And the referral appears in the worklist

  Scenario: Incoming referral
    Given a client brings a paper referral for service "16. Pharmacy"
    When the pharmacist records it and completes Part B
    Then the referral is closed and visible on the dashboard
```

---

## 11. Open questions

| # | Question |
|---|---|
| Q1 | **Red boxes:** services 3, 9, 14, 15, 28 and 30 are outlined in red on your copy. What does that mean? (Services pharmacies provide or receive? Services that need special handling? Missing in the older version?) Which of the 31 services should pharmacies be able to **refer to** and **receive** (service 16 *Pharmacy* in particular)? |
| Q2 | **What goes to the facility:** is the referral enough, or must HTS answers, VL values or the clinical summary also go? |
| Q3 | **Signature:** is electronic *entered by* enough in place of the paper signature? |
| Q4 | **Printing:** must the slip match the paper form exactly (A4)? A QR code on the slip so the facility can scan the referral number: useful? |
| Q5 | **Part B from the facility:** in release 1, will pharmacy staff always enter it from the returned slip, or will OpenMRS send it back electronically? |
| Q6 | **Overdue limit:** after how many days without Part B do we alert (e.g. 14 days) and when does a referral expire? |
| Q7 | **Receiving organisation registry:** do we hold only facilities (from the OpenMRS facility list), or also CBOs, legal-aid and other organisations that receive referrals? Who maintains it? |
| Q8 | **Return to facility (service 30):** after referral, is the client automatically removed from the pharmacy's active list, or does it wait until the facility acknowledges? Does CPMRS block dispensing straight away? |
| Q9 | ~~Which identifiers on the slip~~ **Answered:** whichever identifier types the admin marks *show on slip* ([F05a](F05a-patient-identifiers.md)). |
| Q10 | The paper form says *one form per service needed*. Should CPMRS also print one slip per service, or one slip listing all services? |
