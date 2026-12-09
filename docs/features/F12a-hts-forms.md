# F12a – HIV Testing Services (HTS) Form and Facility Referral

| | |
|---|---|
| **Status** | Draft v0.1, ready for review |
| **Depends on** | [F12 Dynamic Forms](F12-dynamic-forms.md), F05 Client registration, F11 Appointments, F18 Referrals |
| **Source** | National *HIV Testing Services Form (HTS 001), version November 2025* ([docs/source](../source/)) |
| **Priority** | P1 (first form published on the platform) |

HTS is **not coded as a custom module**. It is the first form built in the F12 form builder and published by a System Administrator. This document is the **definition of that form** (what the admin must be able to build) and the **rules around it**. If the builder cannot express something here, that is a gap in F12, not a reason to hard-code HTS.

---

## 1. User story

> **Sarah** is a nurse at a retail pharmacy. A walk-in client asks for an HIV test. Sarah registers the client on the spot, opens **HTS Client Intake** from the client's dashboard, completes pre-test counselling and risk assessment, records the test result and post-test counselling, and submits. The form is on the client's dashboard history straight away, even without internet.
> If the client tests positive, Sarah completes a **Facility Referral** form. At the next sync, the referral and the key HTS data go to the client's chosen facility's OpenMRS, so the facility can link the client to care.

---

## 2. Decisions already made

| # | Decision |
|---|---|
| D1 | Only System Admins build/publish; no second approver (F12). |
| D2 | A positive client is **referred back to the facility using a referral form**; its data goes to OpenMRS in **FHIR** or **REST JSON** (§6). |
| D3 | Creator can edit at any time; unlimited backdating; *Updated by / Date updated* shown per form and per changed answer (F12 BR10). |
| D4 | Walk-in clients can be registered at the pharmacy (F12 BR13). |
| D5 | English only for now. |

---

## 3. HTS form definition (HTS 001, Nov 2025)

All items below are `Questionnaire` items. "0/1" check boxes on the paper form become **Yes/No** (`boolean`). **Code** is a proposed stable data-element code in the CPMRS code system `https://cpmrs.ihvn.org/fhir/CodeSystem/hts` (national/LOINC/SNOMED codes to be mapped when profiles are written, see §8).

### 3.1 Header (system-provided, not form items)
The paper form header maps to the F12 system header and the client record. They are **not asked again**.

| Paper field | CPMRS source |
|---|---|
| Date of Visit | Encounter date (F12 BR6) |
| Facility/Site name, State, LGA | Pharmacy (from the logged-in user's pharmacy record) |
| Completed by, Designation | Entered by + the user's role/designation; Date = Date entered |
| Sign. | Not captured; electronic audit replaces it **[OPEN Q4]** |
| Client's name, Age, Sex, Marital status, Phone, Residential address, Nearest landmark, State/LGA of residence | **Patient** record (F05). Pre-filled in the form, and quick-registered if the client is new (D4). Editing here updates the Patient with audit |
| No. of wives/co-wives, No. of biological children <15 | Form items (S0) because they are HTS-specific |

### 3.2 S0 Client and session

| Code | Label | Type | Options / rule |
|---|---|---|---|
| `hts.setting` | Setting | choice | Facility, Community. Default **Community**, hidden/locked for pharmacies **[OPEN Q2]** |
| `hts.modality` | Modality | choice | CT, Inpatient, Outpatient, Others (specify). Default for pharmacies **[OPEN Q2]** |
| `hts.modality_other` | Modality (specify) | string | shown when *Others* |
| `hts.client_code` | Client's code | string, read-only | System-generated (see §5.3) |
| `hts.num_wives` | No. of wives/co-wives | integer ≥0 | shown if sex = male and marital status = married |
| `hts.num_children_u15` | No. of biological children <15 years | integer ≥0 | |
| `hts.session_type` | Type of session | choice, required | Individual, Couple, Index Contact Testing, Previously Self Tested |
| `hts.index_client_id` | Index client ID | string | required when *Index Contact Testing* |
| `hts.index_relationship` | Relationship to index | choice | Mother, Father, Biological child, Spouse, Live-in partner, Boyfriend/Girlfriend, Casual partner, Social network; required when *Index Contact Testing* |
| `hts.pregnant` | Client is pregnant | boolean | shown if sex = female. *If positive, ensure linkage to PMTCT* (shown as a banner) |
| `hts.breastfeeding` | Breastfeeding | boolean | shown if sex = female |
| `hts.breastfeeding_duration` | Duration of breastfeeding | choice | `<6 months`, `≥6 months`; shown if breastfeeding = yes |

### 3.3 Pre-test counselling and risk assessment

**(A) Knowledge assessment** (6 yes/no answers → score 0–6)

| Code | Label |
|---|---|
| `hts.ka.prev_neg` | Previously tested HIV negative |
| `hts.ka.last_neg_time` | Time of last HIV-negative result (choice: `<3 months`, `>6 months`; **[OPEN Q5]** what about 3–6 months) , shown if previous = yes |
| `hts.ka.informed_routes` | Client informed about HIV transmission routes |
| `hts.ka.informed_risk_factors` | Client informed about risk factors for HIV transmission |
| `hts.ka.informed_prevention` | Client informed on preventing HIV transmission methods |
| `hts.ka.informed_results` | Client informed about possible test results |
| `hts.ka.consent` | **Informed consent for HIV testing given** (required; HTS cannot be submitted with a test result if *No*) |
| `hts.ka.score` | Knowledge assessment score = sum, **calculated** |

Rule text shown: *Test for HIV if risk score is ≥1 and last HIV test was more than 3 months ago.*

> The paper form says "sum of all the 6 answers" but lists the previous-negative item plus 5 "informed" items. I assumed those six. **[OPEN Q5]**

**(B) Personal HIV risk assessment, last 3 months** (7 yes/no, score 0–7)

| Code | Label |
|---|---|
| `hts.risk.ever_sex` | Ever had sexual intercourse |
| `hts.risk.multi_partner` | More than 1 sex partner |
| `hts.risk.unprot_vaginal` | Unprotected vaginal sex |
| `hts.risk.unprot_anal` | Unprotected anal sex |
| `hts.risk.transfusion` | Blood transfusion in last 3 months |
| `hts.risk.sex_drugs_alcohol` | Sex under the influence of drugs or alcohol |
| `hts.risk.sti_history` | History of STI |
| `hts.risk.score` | Personal HIV risk score = sum, **calculated** |
| `hts.risk.high_risk` | At high risk of HIV infection: **Yes if score ≥1, No if 0**, calculated, not editable |

**(C) TB and syndromic STI screening**

*Clinical TB screening* (4 yes/no, score 0–4)

| Code | Label |
|---|---|
| `hts.tb.cough` | Current cough |
| `hts.tb.weight_loss` | Weight loss |
| `hts.tb.fever` | Fever |
| `hts.tb.night_sweats` | Night sweats |
| `hts.tb.score` | TB screening score = sum, calculated. **Score ≥1 → test for Xpert MTB/RIF or refer to TB service** (banner + trigger T3) |

*Syndromic STI screening* (4 applicable questions per sex, score 0–4)

| Code | Label | Shown when |
|---|---|---|
| `hts.sti.vaginal_discharge` | Complaints of vaginal discharge or burning when urinating | female |
| `hts.sti.lower_abdominal_pain` | Complaints of lower abdominal pains with or without vaginal discharge | female |
| `hts.sti.urethral_discharge` | Complaints of urethral discharge or burning when urinating | male |
| `hts.sti.scrotal_swelling` | Complaints of scrotal swelling and pain | male |
| `hts.sti.genital_sore` | Complaints of genital sore(s) | all |
| `hts.sti.inguinal_nodes` | Complaints of swollen inguinal lymph nodes with or without pain | all |
| `hts.sti.score` | STI screening score = sum of the applicable questions, calculated. **Score ≥1 → follow syndromic STI management or refer** (banner + trigger T4) |

**(D) Sex partner risk, last 3 months.** *Have you had sex with a HIV-positive partner who is in any of these categories?* (5 yes/no, score 0–5)

| Code | Label |
|---|---|
| `hts.spr.new_on_tx` | Newly diagnosed and started treatment less than 3–6 months ago |
| `hts.spr.not_adherent` | Known HIV-positive partner not regularly taking their drugs |
| `hts.spr.pregnant_pmtct` | Who is pregnant and currently receiving ARV for PMTCT |
| `hts.spr.returned_after_ltfu` | Known HIV-positive recently returned to treatment after being lost to follow-up |
| `hts.spr.adolescent_known_pos` | An adolescent 15–19 years old and known to be HIV-infected, on ARV or not |
| `hts.spr.score` | Sex partner risk score = sum, calculated |

### 3.4 Diagnostic testing

| Code | Label | Type | Rule |
|---|---|---|---|
| `hts.test.early_detection` | Early HIV detection test result | choice | Negative / Positive **[OPEN Q6]** (appears to be early infant diagnosis; confirm) |
| `hts.test.suspected_acute` | Suspected acute HIV infection | boolean | |
| `hts.test.initial` | **Initial HIV test** | choice, required | Negative / Positive |
| `hts.test.confirmatory` | Confirmatory HIV test | choice | shown and required only if initial = Positive |
| `hts.test.recency` | Recency test | choice | Recent / Long term; shown only if the HIV result is positive |
| `hts.test.syphilis` | Syphilis test result | choice | Non-reactive / Reactive |
| `hts.test.final_status` | **Final HIV status** | choice, **calculated** | Negative (initial negative); Positive (initial positive **and** confirmatory positive); otherwise *Inconclusive, retest per national algorithm* **[OPEN Q7]** |
| `hts.kits` | **Test kits used** | commodity lines (F13) | One line per test: initial HIV kit, confirmatory kit, syphilis kit, recency kit. Programme-funded, batch (FEFO) and lot recorded; defaults come from the HTS service's *default commodities*. Required for each test result entered (BR24 cross-check) |

### 3.5 Post-test counselling

| Code | Label | Type |
|---|---|---|
| `hts.pt.tested_this_year` | Have you been tested for HIV before within this year? | choice: Not previously tested; Previously tested negative; Previously tested positive in HIV care; Previously tested positive not in HIV care |
| `hts.pt.received_result` | Client received HIV test result | boolean |
| `hts.pt.self_test_kits` | HIV self-test kits provided to client | boolean; if yes, **commodity line** (kit, batch, quantity) |
| `hts.pt.client_category` | Category of clients | string/choice **[OPEN Q8]** (blank on the paper form) |
| `hts.pt.accepted_index` | Accepted index testing | boolean (shown if final status = Positive) |
| `hts.pt.fp_info` | Provided with information on FP and dual contraception | boolean |
| `hts.pt.fp_non_condom` | Client/partner use FP methods (other than condom) | boolean |
| `hts.pt.fp_condom` | Client/partner use condoms as one FP method | boolean |
| `hts.pt.condom_demo` | Correct condom use demonstrated | boolean |
| `hts.pt.condoms_given` | Condoms provided to client | boolean; if yes, **commodity line** (male/female condoms, lubricant, batch, quantity) |
| `hts.pt.referred_other` | Client referred to other services | boolean (+ free-text/choice of service) |
| `hts.comments` | Comments | text |

### 3.6 What this tells us the builder must support
Single/multi choice, boolean, integer, string, text, date; **required**; **conditional visibility** on sex, age, marital status and earlier answers; **calculated sums** (`sum()` over a list of boolean items), **calculated choice** from rules (final status, high-risk); **read-only display text/banners** driven by FHIRPath (the "if score ≥1 then…" guidance); sections/groups; read-only system-supplied values; per-answer extraction to Observations. All fit the SDC subset in F12 §5. Nothing here needs repeating groups.

---

### 3.7 Commodities and billing
HTS is a **programme service**: billing class `PROGRAMME`, so everything on this form is **free (0.00)**. Kits, self-test kits and condoms come from **programme stock** and are accountable under [F13](F13-commodities-stock-accountability.md): each use appears on the client's dashboard and reduces the pharmacy's programme stock. A pharmacy cannot charge for HTS.

---

## 4. Rules and recommendations (shown to the user, and used as triggers)

| ID | Condition | Recommendation shown | Trigger (F12 §8) |
|---|---|---|---|
| R1 | Final status Negative, **and** (risk score ≥1 **or** STI score ≥1) | Recommend retest after 3 months | T1: create follow-up appointment (F11) in 3 months |
| R2 | Final status Negative **and** sex partner risk score ≥1 | Refer for PrEP services | T2: create PrEP referral (F18) |
| R3 | TB score ≥1 | Test for Xpert MTB/RIF or refer to TB service | T3: create TB referral (F18) |
| R4 | STI score ≥1 | Follow syndromic STI management or refer | T4: create STI referral (F18) |
| R5 | Final status Positive **and** pregnant | Ensure linkage to PMTCT | T5: flag "link to PMTCT" in the referral |
| R6 | Final status Positive | Complete Facility Referral form | T6: raise **HIV positive: referral required** alert; open Referral form (§6) |
| R7 | Final status Positive and index testing accepted | Index contact elicitation | T7: out of scope v1 **[OPEN Q9]** |
| R8 | Consent = No | HTS cannot proceed | Block test-result section |

Recommendations are **advice**; the pharmacist can record that they were declined.

---

## 5. Client registration and identifiers

### 5.1 Walk-in registration (D4)
From the client search screen, **"New walk-in client"** opens quick registration (F05): first/last name, sex, age or date of birth, phone, address, state/LGA. Client is created as a **walk-in (non-PLHIV)** record owned by the pharmacy, usable offline immediately. Duplicate check (name + sex + age + phone) before save.

### 5.2 Age
The paper form has *Age*. Store **date of birth** if known, else *estimated* DOB from age (flagged `estimated`).

### 5.3 HTS client code
Format on the form: `composite code / year / month / serial + suffix`, example `FC01/25/08/0001AB` = client 0001 in August 2025 at the Index Testing Point of the facility, CT modality.

For pharmacies:
- The **serial must be unique per pharmacy per month**, but devices work offline, so a plain counter would collide.
- Proposal: the **server allocates each device/pharmacy a block of serials** at sync (e.g. 50), used offline, topped up on every sync; if exhausted offline, fall back to a device-suffix scheme.
- The composite code and the suffix meaning must be defined by IHVN **[OPEN Q3]**.

---

## 6. Facility referral (positive result → OpenMRS) 

### 6.1 Referral form
A second published form, **Facility Referral (HTS)**, built in the same builder, flagged *share with facility*. It is **opened automatically** (prefilled) after an HTS form with final status Positive, and can also be opened from the dashboard.

Proposed items **[needs your confirmation, OPEN Q10]**:

| Code | Item |
|---|---|
| `ref.facility` | Receiving facility (chosen from the facility registry; default = client's facility if known) |
| `ref.date` | Referral date (encounter date) |
| `ref.reason` | Reason: HIV positive / TB presumptive / PMTCT / STI / other |
| `ref.hts_result_summary` | Auto-filled from HTS form: final status, recency, date, pregnancy status |
| `ref.hts_encounter_ref` | Link to the source HTS response |
| `ref.client_contact` | Client phone and address for tracing (prefilled; client consent) |
| `ref.consent_share` | Client agreed to share data with the facility (required) |
| `ref.referred_by` | Referring provider (system) |
| `ref.notes` | Notes |

Feedback side, later release: facility returns *linked to care / not linked*, via OpenMRS → CPMRS (extends F06).

### 6.2 What goes to OpenMRS and how

| Aspect | Design |
|---|---|
| **Trigger** | Referral form submitted (or amended) with `share with facility` |
| **Timing** | Queued in the outbox and sent in the **next sync** ("Sync now"), asynchronously with retries. Same resilience rules as the rest of CPMRS |
| **Destination** | The OpenMRS of the receiving facility (configured per facility in the registry: base URL, credentials, `delivery_mode`) |
| **Mode 1: FHIR (preferred)** | FHIR R4 **transaction Bundle**: `Patient` (with CPMRS ID and HTS client code as identifiers), `Encounter` (HTS), `Observation`s (HIV final status, recency, pregnancy, TB/STI screening scores), `ServiceRequest` (the referral, `intent=order`, reason HIV-positive), `Practitioner`/`Organization` (pharmacy). Bundle identifier gives idempotency |
| **Mode 2: REST JSON (fallback)** | A flat JSON payload (documented schema, versioned) posted to a configured endpoint, built from the same data; used when a facility's OpenMRS cannot accept FHIR |
| **Amendments** | If the creator edits a shared response, the update is re-sent (new bundle version); the receiving system sees the latest and the history |
| **Minimum necessary** | Only referral-relevant data is sent, not the whole HTS form. Full list in the integration spec **[OPEN Q11]** |
| **Failure** | Visible "Referral delivery: pending / sent / failed (reason)" status on the dashboard and admin console; manual **Retry** |
| **Patient matching** | The CPMRS client may not exist in the facility's OpenMRS. The receiving module matches (name, sex, DOB, phone, code), else creates a new patient. Matching is **on the OpenMRS side**, out of CPMRS scope **[OPEN Q12]** |

---

## 7. Data and access

- HTS answers are **highly sensitive**: visible only to users with `canView` for HTS in the same pharmacy; every read is audit-logged (F12 BR12).
- HTS data is **not** sent to the facility except via the referral (§6). Programme-level reports use aggregated or de-identified data.
- Each answer is stored as `form_answer` rows (F12 §10) and extracted as Observations (§8) so reports (HTS yield, positivity rate, linkage) do not parse JSON.

## 8. FHIR mapping (high level)

| CPMRS | FHIR |
|---|---|
| HTS form | `Questionnaire` `https://cpmrs.ihvn.org/fhir/Questionnaire/hts-001|1.0` |
| Submission | `QuestionnaireResponse` + `Encounter` (class: ambulatory, type: HTS) |
| Result items | `Observation` (HIV test: initial, confirmatory, final status, recency, syphilis; each with a `derivedFrom` link to the QR) |
| Screening scores | `Observation` (integer) |
| Risk factors / TB/STI symptoms | `Observation` (boolean) coded (or `Condition` for confirmed STI, later) |
| Referral | `ServiceRequest` + `Task` (status for feedback) |
| Walk-in | `Patient` |

LOINC/SNOMED mappings for HIV tests, TB symptom screen and pregnancy status will be taken from the **national/PEPFAR (Nigeria) data dictionary** and verified when the FHIR profiles are written. Please provide it if you have it **[OPEN Q13]**.

---

## 9. Acceptance criteria (Gherkin)

```gherkin
Feature: HTS form on the platform

  Scenario: Admin publishes HTS and it appears for pharmacists
    Given the admin has built "HIV Testing Services (HTS 001)" v1.0
    When the admin publishes it
    And a pharmacist syncs
    Then "HTS 001" appears on the dashboard of every eligible client

  Scenario: Walk-in client registered inside the HTS flow
    Given a client who is not in CPMRS
    When the nurse taps "New walk-in client", enters name, sex, age, phone and saves
    Then the client is created for this pharmacy
    And the HTS form opens for that client

  Scenario: Scores are calculated
    Given the nurse answers "Yes" to 2 of the 7 personal risk items
    Then the risk score shows 2
    And "At high risk" shows Yes

  Scenario: STI questions depend on sex
    Given the client is male
    Then the female STI questions are hidden
    And the STI score counts only the 4 applicable questions

  Scenario: Positive result requires the confirmatory test
    Given initial HIV test is Positive
    Then the confirmatory test field is required
    And final HIV status is calculated from both results

  Scenario: Positive result prompts the facility referral
    Given the final HIV status is Positive
    When the nurse submits the HTS form
    Then a prefilled "Facility Referral" form opens
    And an alert "HIV positive: referral required" shows on the dashboard

  Scenario: Negative client at risk gets a retest appointment
    Given the final status is Negative and the risk score is 1
    When the form is submitted
    Then a follow-up appointment is created for 3 months later

  Scenario: Edit shows who changed what
    Given a submitted HTS form entered by Sarah
    When Sarah changes "Syphilis test result" two weeks later
    Then the form shows "Updated by Sarah on <date>"
    And the change log shows the old value, new value and time for that answer
    And "Entered by" and "Date entered" are unchanged

  Scenario: Only the creator can edit
    Given a form entered by Sarah
    When another nurse opens it
    Then it is read-only

  Scenario: Referral delivered to OpenMRS
    Given a submitted referral to facility "Garki Hospital" in FHIR mode
    When the pharmacy syncs
    Then a transaction Bundle is sent to Garki's OpenMRS
    And the dashboard shows "Referral sent"

  Scenario: Delivery failure is visible and retryable
    Given the facility's OpenMRS is unreachable
    When the sync runs
    Then the referral shows "Failed: facility unreachable"
    And the nurse can tap Retry later

  Scenario: Offline HTS
    Given the device is offline
    When the nurse completes and submits the HTS form
    Then it is saved locally and shown "Pending sync"
    And it is uploaded at the next sync
```

---

## 10. Open questions

| # | Question |
|---|---|
| Q1 | Review the form definition in §3 against the paper form: any items missing, renamed or unnecessary for pharmacies? |
| Q2 | *Setting* and *Modality* for pharmacies: fixed to **Community** / **Others: community pharmacy**, or chosen each time? |
| Q3 | **Client code**: what is the composite (FC01), and what does the suffix (AB) mean? Is the pharmacy's code the composite? Is the serial per month per pharmacy? OK with server-allocated serial blocks for offline use? |
| Q4 | **Signature**: is electronic *Entered by* + date enough (paper "Sign." not captured)? |
| Q5 | Knowledge score: are the 6 items *Previously tested negative* + the 5 *informed* items? What about last negative test **3–6 months** (form shows only `<3 mths` and `>6 mths`)? |
| Q6 | *Early HIV detection test result*: what is it (early infant diagnosis, or acute infection test)? Needed for all clients, or only infants? |
| Q7 | **Final status rule**: is "initial positive + confirmatory positive = positive" correct? What for discordant results (retest after 14 days, etc.)? Which test kits/algorithm do pharmacies use? |
| Q8 | *Category of clients*: options? (blank on the form) |
| Q9 | **Index testing:** is index contact elicitation needed in pharmacies in release 1 (out of scope for now)? |
| Q10 | **Referral form**: please share the paper referral form/slip, or confirm my proposed items in §6.1. |
| Q11 | What must be sent to OpenMRS: only the referral, or also the HTS result and risk/TB/STI data? Does the facility need them for linkage? |
| Q12 | When the client is not in the facility's OpenMRS, will the OpenMRS side create the patient from the referral? Who owns the matching rules? |
| Q13 | Do you have the **national/PEPFAR HTS data dictionary** (codes for each HTS variable)? |
| Q14 | Does CPMRS need to send **HTS reporting** (e.g. DHIS2/NDR counts)? Out of scope for now. |
| Q15 | Should the facility send back **linkage feedback** (linked/not linked) in release 1 or later? |
