# ADR-0007: Authentication server choice

Status: Open (decision requested)
Date: 2026-12-09

## Context
We need user login, roles, device registration, refresh tokens, machine-to-machine OAuth2 (one client per OpenMRS facility), password policy and lockout, and later possibly SSO with IHVN systems.

## Options
| | Keycloak | Embedded Spring Authorization Server |
|---|---|---|
| Services to run | +1 (and its own database) | None extra |
| Admin console, user federation, SSO, MFA | Built in | Build or add |
| Fit with custom device and offline-PIN flows | Possible via extensions | Full control in our code |
| Operational effort | Higher | Lower, but more code to own |

## Recommendation
Use **Keycloak if IHVN already operates it** or plans SSO; otherwise the **embedded Spring Authorization Server** to keep the first releases simple. Either way, the application depends on a standard OIDC/OAuth2 interface through the `iam` module, so switching later is contained.

## Decision
Pending: please confirm.
