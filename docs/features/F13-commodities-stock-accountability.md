# F13 – Commodities, Stock, Accountability and Billing Class

| | |
|---|---|
| **Status** | Draft v0.1, for review |
| **Depends on** | F01 Foundation, F05 Client, F08 Dispensing, [F12 Dynamic Forms](F12-dynamic-forms.md) |
| **Used by** | F08 (drugs), [F12a](F12a-hts-forms.md) (HTS kits, condoms), F14 Reports, F15 Sales/POS, F16 Credit |
| **Priority** | P1/P2 (in release 1) |

This feature **replaces the narrow "drug stock" idea** in the master spec. Anything a pharmacy gives to a client or uses to deliver a service is a **commodity**: drugs, HIV test kits, self-test kits, syphilis kits, TB sample containers, condoms, lubricants, FP items, gloves and so on. Each one is tracked, linked to the client and the service, and accounted for.

---

## 1. User story

> **Sarah** (nurse) tests a walk-in client for HIV. She records the test kits used, gives the client condoms and an HIV self-test kit for the partner, and all of it shows on the client's dashboard. The client pays nothing, because HTS is a programme service.
> **Musa** (pharmacist) later sells paracetamol and a blood-pressure check to a retail customer. That sale has a price and a receipt, and it uses the pharmacy's **own** stock, not the programme's.
> At month end, Musa counts programme stock. CPMRS shows opening balance + received − issued to clients − kits used − expired/damaged = expected closing. He enters the physical count, explains the variance, and submits the report to the programme manager.

**Goals**
1. Every commodity that leaves the pharmacy for a client or a service is documented against that client and visit.
2. **Programme-funded** commodities are fully accountable to the programme and are always free to the client.
3. The pharmacy can use the same platform to run its **own** retail stock and charge for it, without mixing the two.
4. Works offline; balances stay correct after sync.

---

## 2. Concepts

| Concept | Meaning |
|---|---|
| **Product** | An item in the catalogue. Has a **type**: `DRUG`, `TEST_KIT`, `PREVENTION` (condoms, lubricant), `FP`, `LAB_CONSUMABLE`, `OTHER`. Programme products are defined centrally by admin; pharmacies can add their own retail products |
| **Funding source** (stock pool) | `PROGRAMME` = supplied by the programme/IHVN, free, accountable. `RETAIL` = bought and owned by the pharmacy, priced |
| **Service** | Something the pharmacy does for a client (HTS, TB screening, ART refill, EAC, consultation, BP check). **Every service has a form (F12)**, even if it is only a short one |
| **Billing class** | Per service and per product: `PROGRAMME` (always 0.00, cannot be edited) or `RETAIL` (priced by the pharmacy) |
| **Batch** | A received lot: product, lot number, expiry, quantity, funding source, supplier |
| **Stock movement** | Append-only ledger row: receipt, issue to client, use in service, transfer, adjustment, write-off, return. Balance = sum of movements |
| **Issue** | A movement that gives or uses a commodity: *to a client* (condoms, drugs, self-test kits) or *in a service* (kits consumed in a test) |
| **Commodity line** | The issue as the user records it, on a dispense (F08), a form (F12), or a sale (F15) |

---

## 3. Business rules

### 3.1 Documentation
| # | Rule |
|---|---|
| BR1 | Every commodity given to a client or used in a service is recorded as a **commodity line** with client, encounter, product, **batch**, quantity, unit, user, time and funding source. Nothing is issued "off the books". |
| BR2 | The **patient dashboard** has a **"Commodities & services"** timeline: date, service/form, item, quantity, batch, funding (Programme / Retail), amount (0.00 for programme), provider. Filterable by type. |
| BR3 | **Drugs** follow F08 (clinical rules, days supplied, fragmented dispensing) and also create stock movements here. Other commodities have simpler rules: product, quantity, batch. |
| BR4 | A commodity line can be entered **inside a form** (F12 item type `commodity`), so "kit used" and "condoms given" are part of the service record, not a separate step. A form may also be saved with no commodity (e.g. counselling only). |

### 3.2 Programme vs retail (funding and billing)
| # | Rule |
|---|---|
| BR5 | Every product, stock batch and commodity line has a **funding source**: `PROGRAMME` or `RETAIL`. A batch has exactly one. |
| BR6 | **Programme commodities and services are free.** Price is **0.00, enforced by the system**, not typed by users. No payment can be taken for them. The receipt or dashboard shows "Programme-funded: 0.00". |
| BR7 | **Programme stock may only be issued under a programme service** (a service whose billing class is `PROGRAMME`), for a client, or recorded as consumed (QC, invalid test, wastage). It cannot be sold in POS **[OPEN Q3]**. |
| BR8 | **Retail products and services are the pharmacy's own.** The pharmacy sets prices, takes payment (F15) and may sell on credit (F16). Retail stock is invisible to programme reports (§3.4). |
| BR9 | **One visit can mix both.** Example: ART refill and HTS (free) plus paracetamol (paid). The receipt lists all lines; the **total counts only retail lines**. |
| BR10 | Pricing is per pharmacy for retail products. Programme-product prices are fixed at 0.00 globally. A programme product can have a **reference/replacement value** for loss reporting **[OPEN Q4]**. |
| BR11 | The **client type** does not decide billing; the **service and product** do. Any client (programme PLHIV, walk-in) can receive both kinds. A pure retail customer needs only a minimal record **[OPEN Q5]**. |

### 3.3 Stock control
| # | Rule |
|---|---|
| BR12 | Stock is tracked **per pharmacy, per product, per batch**, per funding source. Balance is computed from movements, never overwritten. |
| BR13 | Issue picks a batch using **FEFO** (first expiry, first out); the user can change the batch (e.g. a box that is open). **Expired batches cannot be issued.** |
| BR14 | **Offline:** the device checks its local balance and blocks an issue that would go negative. If two devices at the same pharmacy both issue the last units offline, the server **accepts both** (records are facts, we cannot undo a handed-out item) and raises a **stock discrepancy** alert for the pharmacist to resolve with an adjustment. The master spec's "no negative stock" means *prevented where the device can see it, and flagged if it still happens*. |
| BR15 | **Receiving:** pharmacist records a receipt (programme: delivery note/issue voucher number, source, batches, quantity; retail: supplier, invoice). Programme receipts must carry the **voucher reference**. |
| BR16 | **Adjustments, write-offs (expired, damaged, lost, stolen) and returns** need a **reason** and are audit-logged. Programme write-offs above a threshold need pharmacist approval and are always reported **[OPEN Q6]**. |
| BR17 | **Stock-take** (physical count): enter counted quantity per batch; the system shows variance; posting creates adjustment movements with reason. Required monthly for programme stock **[OPEN Q7]**. |
| BR18 | Alerts: low stock (reorder level per product), near expiry (configurable, default 90 days), expired on shelf, stock discrepancy. |
| BR19 | **Units:** every product has a base unit (tablet, kit, piece) and optional pack sizes (bottle of 30, box of 100). Quantities can be fractional only if the product allows it (drugs yes, kits no). |

### 3.4 Accountability to the programme
| # | Rule |
|---|---|
| BR20 | **Programme stock ledger** per pharmacy per period: opening + received − issued to clients − used in services − QC/wastage − expired/damaged ± adjustments = expected closing; compared with the counted closing; variance explained. |
| BR21 | **Monthly programme commodity report** per pharmacy (consumption by product and service, balances, expiries, variances). Submitted from CPMRS to the programme manager (status: draft → submitted → acknowledged). Format and indicators **[OPEN Q8]**. |
| BR22 | Programme managers see **programme stock and consumption** for their pharmacies, not retail stock, prices or sales. |
| BR23 | **Traceability:** from a batch, list every client/encounter it was issued to; from a client, list every batch. Used for recalls. |
| BR24 | **Consumption cross-check:** tests recorded in forms (HTS results, TB screens) are compared with kits issued. A test result with no kit issued, or kits used with no results, is flagged on the reconciliation report. |
| BR25 | **Transfers** between pharmacies, or back to the programme store, are two-step (send → receive) so stock is never lost in transit **[OPEN Q9; later release]**. |

---

## 4. Service catalogue

Services are configured by an admin, like forms. This is what links "every service has a form" to "every commodity is documented".

| Field | Meaning |
|---|---|
| `service` | Name, category (HIV, TB, FP, NCD, general), active |
| `form` | The F12 form used to document it (required) |
| `billing_class` | `PROGRAMME` (free) or `RETAIL` (price list) |
| `default_commodities` | Commodities usually used (e.g. HTS: initial test kit, confirmatory kit), prefilled as commodity lines; the user can change them |
| `applicability` | Who is eligible (same rules as F12 BR8) |
| `price` (retail only) | Per pharmacy |

Seed services: ART refill (drug dispensing, F08), HTS, TB screening, EAC, HIV self-test distribution, condom distribution, general consultation, BP/glucose check (retail).

A new service = new form + catalogue entry. No code release.

---

## 5. UI

| Screen | Contents |
|---|---|
| **Client dashboard → Commodities & services** | Timeline (BR2), totals by funding source, "Give commodity" quick action, link to the form for each service |
| **Commodity picker (in a form or dispense)** | Product search by type, funding source label (green "Programme: Free", blue "Retail: price"), batch (FEFO default), quantity, running balance shown, expiry warning |
| **Stock dashboard** | Two tabs, **Programme** and **Retail**: balance, low stock, near expiry, discrepancies |
| **Receive stock / Adjust / Write-off / Stock-take** | Forms per BR15–BR17 |
| **Programme accountability** | Period ledger, variance, submit monthly report |
| **Admin: Catalogue** | Products (type, units, funding source, reorder level), services, price lists |

Tap-friendly, quantity steppers, minimal typing, scan barcode/GS1 later **[OPEN Q10]**.

---

## 6. Data model (additions to SPEC §8)

| Table | Key columns |
|---|---|
| `product` | id, code, name, type, base_unit, pack_sizes, funding_source (`PROGRAMME`/`RETAIL`), pharmacy_id (null for central programme products, set for pharmacy-owned retail products), allow_fractions, reorder_level, active, fhir_code |
| `service` | id, code, name, category, form_id, billing_class, applicability_json, active |
| `service_default_commodity` | service_id, product_id, default_qty |
| `price_list_item` | pharmacy_id, product_id or service_id, price, currency, effective_from (retail only; programme rows rejected by a DB constraint) |
| `stock_batch` | id, pharmacy_id, product_id, funding_source, lot_no, expiry_date, received_qty, receipt_id, status |
| `stock_receipt` | id, pharmacy_id, funding_source, source/supplier, voucher_or_invoice_no, received_by, received_at |
| `stock_movement` | id (UUIDv7, client-generated), pharmacy_id, batch_id, product_id, type (`RECEIPT`, `ISSUE_CLIENT`, `USE_SERVICE`, `QC_WASTAGE`, `ADJUSTMENT`, `WRITE_OFF`, `RETURN`, `TRANSFER_OUT`, `TRANSFER_IN`), qty (signed, in base unit), reason, client_id (nullable), encounter_id (nullable), source_ref (dispense/form_response/sale id), user_id, occurred_at (device), received_at (server) |
| `commodity_line` | id, encounter_id, client_id, product_id, batch_id, qty, funding_source, unit_price (0.00 when programme), source (`DISPENSE`/`FORM`/`SALE`), source_ref |
| `stock_count` / `stock_count_line` | id, pharmacy_id, funding_source, counted_at, counted_by; batch_id, expected, counted, variance, reason |
| `stock_discrepancy` | id, pharmacy_id, batch_id, detected_at, qty_short, status, resolved_by, resolution |
| `programme_commodity_report` | id, pharmacy_id, period, status, submitted_at, submitted_by, acknowledged_by, payload_json |

Constraints: `unit_price = 0` and no `payment` when `funding_source = PROGRAMME`; `stock_movement` is insert-only; programme products cannot be assigned a retail price.

---

## 7. FHIR mapping

Stock and pricing stay relational (SPEC §4.2); the clinical side is FHIR.

| CPMRS | FHIR |
|---|---|
| Drug product | `Medication` |
| Drug issue | `MedicationDispense` (F08/F09) |
| Non-drug commodity given to a client (condoms, self-test kit) | `SupplyDelivery` (`patient`, `suppliedItem`, `occurrence`, `supplier`) |
| Kit used in a test | Recorded in the HTS `QuestionnaireResponse` and as `Observation.device`/`Procedure.usedCode` on the test result |
| Receipt into pharmacy | `SupplyDelivery` (destination = pharmacy `Location`) |
| Billing of free services | `ChargeItem` with price 0 **[optional, only if a funder needs it]**; retail billing is relational |

---

## 8. Offline and sync
- Device keeps product catalogue, service catalogue, price lists and **its pharmacy's batch balances** (as of last sync).
- Issues, receipts, adjustments and counts are created offline as **append-only movements** with client-generated IDs; idempotent on upload (SPEC §6).
- After upload the server recomputes balances, returns the new batch balances, and flags discrepancies (BR14).
- Programme monthly report needs internet to submit; the ledger is viewable offline.

---

## 9. Non-functional
- Issuing a commodity takes ≤ 3 taps/entries beyond choosing the product on a low-end tablet.
- Ledger totals always equal the sum of movements (verified in tests).
- Stock and billing changes are audit-logged: who, when, before/after.
- Pharmacies can have thousands of products; picker search < 200 ms offline.

---

## 10. Acceptance criteria (Gherkin)

```gherkin
Feature: Commodities, stock and billing

  Scenario: Programme commodity is free and recorded on the dashboard
    Given the pharmacy has programme stock of "Condoms" batch C-100
    When the nurse gives 10 condoms to a client during an HTS visit
    Then the client's Commodities & services timeline shows 10 condoms, batch C-100, "Programme", 0.00
    And programme stock of C-100 falls by 10

  Scenario: HTS kit usage is recorded inside the form
    Given the HTS form has the commodity item "Initial test kit"
    When the nurse submits the form with 1 kit from batch K-7
    Then a commodity line and a stock movement are created for batch K-7

  Scenario: Programme items cannot be priced or sold
    When anyone tries to set a price for a programme product
    Then the system refuses
    And programme stock cannot be added to a retail sale

  Scenario: Mixed visit receipt
    Given a client receives ART refill (programme) and paracetamol (retail, 500.00)
    Then the receipt shows ART refill 0.00 "Programme-funded" and paracetamol 500.00
    And the total due is 500.00

  Scenario: Expired batch blocked
    Given batch K-3 expired yesterday
    Then it cannot be selected for an issue

  Scenario: FEFO default
    Given batches B1 (expires June) and B2 (expires Sept)
    Then the picker suggests B1 first

  Scenario: Offline double-issue of the last unit
    Given two devices each show 1 unit left of batch B1
    When both issue it offline and then sync
    Then both issues are kept
    And a stock discrepancy alert is raised for the pharmacist

  Scenario: Monthly programme reconciliation
    Given opening 100, received 50, issued 90, wasted 2
    Then expected closing is 58
    When the pharmacist counts 55
    Then variance -3 is shown and a reason is required before submitting

  Scenario: Programme manager sees programme data only
    When a programme manager opens a pharmacy's stock
    Then only programme stock and consumption are shown
    And retail stock, prices and sales are not visible

  Scenario: Batch traceability
    When the pharmacist opens batch K-7
    Then every client and encounter it was issued to is listed

  Scenario: Test without kit is flagged
    Given 5 HTS results were submitted but 4 kits issued
    Then the reconciliation report flags the difference
```

---

## 11. Open questions

| # | Question |
|---|---|
| Q1 | **Commodity list:** please list the programme commodities pharmacies will receive (ARVs, HIV RTKs, syphilis kits, self-test kits, TB sputum containers, condoms, lubricants, FP items, others?), with units and pack sizes. |
| Q2 | **Who supplies** programme stock (IHVN warehouse, state, facility)? Is there an **issue voucher / delivery note** number we must record? |
| Q3 | May programme stock **ever** be sold or given outside a programme service (e.g. condoms to a non-client)? My assumption: no sale; free distribution counts as a programme service. |
| Q4 | Do programme items need a **reference value** for loss reporting? |
| Q5 | Retail-only customers: do you want a **light record** (name, phone) or full registration? Should retail sales be possible without selecting any client? |
| Q6 | **Write-off** rules for programme stock: who approves, what threshold, and must the programme be notified immediately? |
| Q7 | **Stock-take frequency** (monthly?) and are there **stock-out thresholds** (e.g. min/max months of stock)? |
| Q8 | **Monthly programme report**: is there an existing template/indicator list (e.g. a commodity consumption/LMIS form) CPMRS must produce? Should it be submitted in CPMRS only, or also sent to another system (DHIS2, LMIS)? |
| Q9 | Are **transfers between pharmacies** needed in release 1? |
| Q10 | **Barcode/QR scanning** of products/batches: useful now or later? |
| Q11 | Do retail pharmacies need **suppliers, purchase orders and cost prices** (margin reporting), or just receive and sell? |
| Q12 | Can a pharmacy that is **not** in the programme use CPMRS for retail only? (This affects tenancy and licensing.) |
| Q13 | **Tax/VAT and receipts** for retail sales: needed? (F15) |
