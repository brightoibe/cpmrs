# ADR-0004: FHIR at the boundary and in the form engine; relational core

Status: Proposed
Date: 2026-12-09

## Context
The decision was made that FHIR R4 is the exchange format and the data model for clinical data. FHIR resources are verbose and poorly suited to relational reporting and to retail concerns (stock, billing). The form builder is naturally FHIR-native (`Questionnaire`, `QuestionnaireResponse`).

## Decision
1. **Form engine (module `forms`)** stores definitions and responses as **FHIR JSON** (JSONB), plus flattened answer rows for reporting, and extracts FHIR Observations.
2. **All other modules** use a **relational domain model**. FHIR is produced and consumed by **mappers at the edges** (`openmrs` adapter, FHIR API, exports). FHIR types never enter `domain` code.
3. Profiles, code systems and example bundles live in `fhir/` and are tested in CI.
4. Retail data (sales, stock, credit, prices) stays relational and is not exchanged as FHIR, except `SupplyDelivery` for commodities given to clients when needed.

## Consequences
- Core logic is simple, queryable and testable; FHIR compliance is verified at the boundary.
- Mapping code must be maintained; contract tests protect it.
- Data exchanged with OpenMRS is FHIR-compliant without forcing the whole app into FHIR persistence.

## Alternatives considered
- **Full HAPI FHIR JPA server as the datastore:** rejected, heavy, awkward for retail and reporting, little control over sync.
- **No FHIR inside, custom JSON only:** rejected, conflicts with the FHIR-native requirement for forms and exchange.
