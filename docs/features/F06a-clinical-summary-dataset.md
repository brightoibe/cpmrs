# F06a – Clinical Summary Dataset (OpenMRS → CPMRS)

| | |
|---|---|
| **Status** | Draft v0.1 – for review |
| **Part of** | [F06 – OpenMRS ingestion](F06-openmrs-ingestion.md) (this file is the data contract for the push) |
| **Sources** | Care Card Page 1 / Initial Visit, Care Card Follow-up (E-columns), Integrated Lab Order & Result Form – all *Version November 2025* (`docs/source/`) |

## 1. Purpose and principle
The EMR holds hundreds of variables. CPMRS only needs a **Clinical Summary**: the *key data elements* a pharmacist needs to (a) confirm identity, (b) decide which ARVs and how much to dispense safely, (c) decide when the patient must go back to the facility. Everything else stays in OpenMRS.

A summary is a **snapshot**: the latest value of each element (plus a small history where stated), produced by OpenMRS at push time, with the **date each value was recorded**.

**Selection test for every element:** *Does it change what the pharmacist dispenses, whether they may dispense, or when the patient must return?* If not, it is not sent.

Tiers: **T1** = required (push rejected if missing) · **T2** = send when available (shown on dashboard) · **Excluded** = never sent.

Form references: **P1-n** = Care Card Page 1 item *n*; **E-n** = Follow-up card column/legend *n*; **LAB** = Lab form. Where I could not read the exact E-column number from the form, the column name is given and the number is marked *(confirm)*.

---

## 2. Summary sections

### S1. Identity & contact (T1 unless noted)
| Element | Form ref | Notes |
|---|---|---|
| Source facility (code, name) | P1 header | T1 |
| OpenMRS patient UUID | – | T1, technical key |
| Unique ID (NDR, 12-digit: state-facility-client no.) | P1-2 / LAB ID | T1 |
| Hospital number | P1-1 | T1 |
| Care/ART card number | P1 header | T2 |
| Surname, other names | P1-4 | T1 |
| Sex | P1-14 | T1 |
| DOB (+ "estimated" flag); age in years/months | P1-15/16 | T1 |
| Address (incl. state, LGA) | P1-5 / LAB | T1 |
| Patient phone | P1-9 | T1 (phone or NOK phone) |
| Next of kin: name, phone, relationship | P1-10/11/12 | T1 (name) |
| Mother's Unique ID (infants) | P1-17 | T2 |
| Occupation, marital status, education | P1-6/7/8 | **Excluded** (not needed for dispensing) |
| Biometric captured flag | P1-13 | **Excluded** |

### S2. HIV programme history (key dates)
| Element | Form ref | Tier |
|---|---|---|
| Date enrolled in HIV care | P1-3 | T1 |
| Date of confirmed HIV test | P1-19 | T2 |
| **ART start date** | P1-28 / LAB | T1 |
| First ART regimen (code) | P1-29 | T2 |
| WHO stage at ART start | P1-25 | T2 |
| CD4 at ART start | P1-26a/b | T2 |
| Prior ART / transfer-in | P1-22, 24 | T2 |
| Regimen substitutions/switches: date, line, reason (code), new regimen (last 3) | P1-35…47 | T2 |
| DR genotype result (if done) | P1-41 | T2 |
| ART interruptions (stopped/defaulted, date, reason, restart date) – last 3 | P1-48 | T2 |
| Transfer-out / death (date) | P1-49/51 | T1 *if applicable* (triggers recall, see F06 BR9); cause of death **excluded** |
| KP typology | P1-23 | **Excluded** (stigma risk; revisit only if programme requires) |
| Care entry point, HIV test location/mode, adherence-counselling date | P1-18/20/21/27 | **Excluded** |

### S3. DSD & assignment (T1)
| Element | Form ref | Notes |
|---|---|---|
| DSD status code (must be **CBM1**) | Legend E18 | T1 |
| **Date devolved** | "Date devolved" column *(confirm E-no.)* | T1 |
| **Assigned pharmacy code** | Story / OpenMRS drop-down | T1 |
| Devolving clinician (name) | Provider's name | T2 |
| Months on ART | "Duration (months) on ART" *(confirm E-no.)* | T2 (CPMRS can derive from ART start date) |

### S4. Current treatment – *what the pharmacist dispenses*
| Element | Form ref | Tier |
|---|---|---|
| **Current regimen code** (e.g. `1a`, `4a`, `2c`, with `P`/`BF` suffix e.g. `1aP`) and **regimen line** (1st/2nd/3rd) | E19 legend + ARV "Regimen Line/Regimen Code" columns | T1 |
| **ARV drugs**: each drug, **dose**, frequency, **duration (months)**, **quantity prescribed** | "ARV DRUGS" columns | T1 |
| **Last visit date** | Visit Date *(confirm E-no.)* | T1 |
| **Last ARV pick-up date** and **days/months supplied** | derived from last dispense | T1 |
| **Next appointment date** | Next Appointment Date *(confirm E-no.)* | T1 |
| Adherence level (G/F/P) and reason for fair/poor (code) | ARV "Adherence" + legend E19/E23 | T2 (flag if F/P) |
| Cotrimoxazole: dose, adherence | COTRIMOXAZOLE columns | T2 |
| TB Preventive Therapy: code, dose, start/completion dates, adherence | E21, P1-33 | T2 |
| Other drugs prescribed (free text, short) | "Other Drugs Prescribed" | T2 |
| Visit outcome (Consult / Hospitalise / Refer) | E29 | T2 |

### S5. Clinical safety (decision support)
| Element | Form ref | Tier |
|---|---|---|
| **Weight (kg)** + date | E3 / P1-30 | T1 |
| Height/length (cm) | E4 / P1-31 | T2 |
| BMI/MUAC score (1–3) | E5 | T2 |
| Blood pressure (mmHg) – adults | E6 *(confirm)* | T2 |
| **Pregnancy / breastfeeding** status (P/BF) + EDD | E7 | T1 for females 10–49 |
| Family planning status/method | E8 | T2 |
| **WHO clinical stage** (latest) | E10 *(confirm)* | T1 |
| **TB status** (1–5, 4a–c) | E11 | T1 |
| Cryptococcal status | E12 | T2 |
| Cervical cancer screening status | E13 | T2 (female only) |
| **Hepatitis B/C status** | E14 | T2 (matters for TDF/3TC/FTC) |
| **New OIs / other problems** (codes) | E15 | T1 (any value → refer-to-facility flag) |
| **Noted side effects** (codes) | E16 | T1 (any value → refer-to-facility flag) |
| **Drug allergy history** (substance, reaction, severity) – send "none known" explicitly | P1-54 | T1 |
| Paediatric/adolescent disclosure status | E9 | T2 (peds only) |
| Health insurance coverage | E30 | **Excluded** (not clinical) |

### S6. Laboratory (latest + date)
| Element | Form ref | Tier |
|---|---|---|
| **Viral load**: result (copies/ml; "TND/LDL" allowed), **specimen collection date**, result released date | LAB "Test Result", "Specimen Collection Date", "Date released"; follow-up VL columns | T1 |
| VL indication (baseline / routine / clinical-immunologic failure / 32–36 wks gestation / confirmation after EAC / recent infection) | LAB; E27B (T/R) | T2 |
| EAC done for VL > 1000 (code) | follow-up VL col c | T2 |
| Prior VL results (last 2) | – | T2 |
| CD4: count (cells/mm³) or LFA (<200 / ≥200), date | LAB; E-CD4 | T2 |
| **Creatinine** (renal function; relevant for TDF) + date | E28 code 5 | T2 |
| ALT / AST + date | E28 codes 3/4 | T2 |
| HB/PCV + date | E28 code 1 | T2 |
| Random blood sugar (value + unit) | E27/RBS | T2 |
| HBsAg, HCV antibody results | LAB / E28 code 7 | T2 (same as hepatitis status) |
| TB LF-LAM, serum CrAg | LAB | T2 |
| EID, HPV, cytology, syphilis, urinalysis, CSF tests, sample logistics (lab no., sample type, lab name, signatures) | LAB | **Excluded** |

---

## 3. Derived flags computed by CPMRS (not sent by OpenMRS)

These drive the dashboard and alerts (F10) and the dispensing guard (F08). All thresholds are configurable by admin. **[PROPOSAL – needs your approval]**

| Flag | Rule | Effect |
|---|---|---|
| **VL due soon** | Next VL due = last VL specimen date + 12 months; ≤ 30 days to go | Amber alert |
| **VL overdue** | Today > due date | **Block ART dispensing**, refer to facility |
| **VL unsuppressed** | Last VL ≥ 1000 copies/ml | **Block**, return to facility |
| **No valid VL on record** | No VL in the last 12 months at devolution | Accept push, flag; **block** until facility confirms **[OPEN]** |
| **Refer: new problem** | New OI (E15), side effects (E16), TB status ≠ "no signs"/TPT, hospitalised/referred visit outcome | Red flag: do not refill without clinician review |
| **Pregnant / breastfeeding** | E7 = P/BF | Info flag + show regimen suffix (P/BF) – pharmacist verifies regimen suitability |
| **Poor/fair adherence** | E-adherence = P or F | Amber flag |
| **Appointment due / missed** | Next appointment vs today (± grace days) | Reminder / missed alert (F11) |
| **Refill due** | Last pick-up + days supplied | Reminder |
| **Stale clinical data** | Last visit older than N months (default 12) | Info flag |
| **Recalled by facility** | DSD ≠ CBM1 / transfer-out / death in later snapshot | Block, alert (F06 BR9) |

---

## 4. FHIR mapping (summary)

Profiles will be written in `fhir/` (F06 work). Proposed resource usage:

| Section | FHIR resources |
|---|---|
| S1 | `Patient` (identifiers, name, gender, birthDate, address, telecom, contact) |
| S2 | `EpisodeOfCare` (HIV programme), `Condition` (HIV dx), `MedicationStatement` (ART history), `Observation` (CD4, DR, interruptions) |
| S3 | `EpisodeOfCare` (type = DSD-CBM1, period.start = date devolved, extension `assigned-pharmacy`) |
| S4 | `MedicationRequest` (ARVs, dosage, dispenseRequest), `MedicationStatement` (CTX, TPT), `Encounter` (last visit), `Appointment` (next), `MedicationDispense` (last pick-up) |
| S5 | `Observation` (vitals LOINC 29463-7 weight, 8302-2 height, 85354-9 BP, status observations with local code systems), `Condition` (OIs), `AdverseEvent`, `AllergyIntolerance` |
| S6 | `Observation` (VL LOINC 20447-9, copies/mL; collection date = `effectiveDateTime`; released = `issued`) and others |

Coded values (regimen codes, DSD codes, TB status, adherence, OI and side-effect codes, etc.) use **IHVN code systems** that mirror the card legends one-to-one (e.g. `https://fhir.ihvn.org/CodeSystem/art-regimen` `1a` = TDF+3TC+DTG), so OpenMRS can map its concepts directly. The regimen code → drug-list mapping is a catalogue maintained in CPMRS (F03).

---

## 5. Size and quality rules
- One push = one patient; target < 50 KB.
- Each observation carries its **recorded/effective date**; values older than the stale threshold are shown greyed out on the dashboard.
- Units normalised (kg, cm, mmHg, copies/ml, µmol/L).
- Free text limited to short fields (other drugs, allergy reaction); no clinical notes.

---

## 6. Questions for you
1. **Dataset sign-off:** do the T1 (required) elements in §2 look right? Anything in "Excluded" that you want (e.g. KP typology, insurance), or anything in T2 that must be required?
2. **E-numbers:** can you confirm the exact E-column numbers for *Visit date, Duration on ART, Height, BP, WHO stage, Date devolved, Regimen line, Next appointment*? The legends are clear; some column numbers are small on the form.
3. **Creatinine/ALT/HB:** the card only records *which* other tests were done (E28). Does OpenMRS hold the **numeric results**, so they can be sent?
4. **VL block rules (§3):** confirm 1000 copies/ml cut-off, 12-month interval, 30-day warning, and whether a **blocking** rule is wanted when no VL exists in the last 12 months.
5. **Refer flags:** is "any new OI, any side effect, or TB status other than no-signs/TPT ⇒ refer to facility" the right safety rule?
6. **ARV quantity:** does OpenMRS record *quantity prescribed / duration in months* per ARV? CPMRS needs this to limit the amount dispensed (multi-month dispensing).
7. **Paediatrics:** are children/adolescents eligible for CBM1 (the form has paediatric regimens and disclosure codes)?
