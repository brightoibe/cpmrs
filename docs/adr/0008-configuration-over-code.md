# ADR-0008: Admin-managed configuration instead of code for changing programme content

Status: Proposed
Date: 2026-12-09

## Context
The programme will keep adding services and forms (HTS, TB screening, EAC, NCD), referral services, identifier formats, commodities and thresholds. If each is a code change, every change needs a developer, a release and a deployment to 80 pharmacies.

## Decision
Anything that is **programme content** or a **tunable threshold** is modelled as **versioned, admin-managed data** with audit: forms (FHIR Questionnaire), services, option lists, referral service codes, identifier types and patterns, products and price lists, alert thresholds, facility list and delivery modes. Code provides **engines** and **extension points** (ARCHITECTURE.md §3.5), not content.

## Consequences
- New forms and services go live at the next sync without a release.
- The engines (forms, identifiers, alerts, sync) must be robust and well-tested; they carry more responsibility.
- Admin configuration needs validation, preview, versioning and audit (already in F12 and F05a).
- Some things stay code on purpose: legal/clinical rules that must not be changed casually are code with settings for their thresholds only.

## Alternatives considered
- **Hard-coded forms and services:** rejected (slow, costly, release per change).
- **Fully generic rule scripting for admins:** rejected, too risky; limited, validated expressions (FHIRPath) are enough.
