# Investigation Findings

This document contains the technical analysis. Individual observations and their provenance are recorded in the [Evidence Register](evidence-register.md).

## 1. Post-graduation access

The account holder completed the MSc academic requirements and received the thesis grade and an MSc completion document in February 2026. The formal degree award took place in June 2026, when the university requested return of the student ID and deactivated the student SSO account. Approximately one month after formal degree conferral, a later SSO login attempt returned an account-not-found response. The June administrative action and the later portal response are separate events. Webmail continued accepting the same credentials. A later Entra portal screenshot showed the associated directory account as enabled.

An earlier handoff separately reports successful POP3 authentication after the SSO failure. The raw transcript is unavailable. This is therefore a handoff-reported result, not an independently reproduced test.

The observations raise a question about how access was managed across services after graduation. They do not establish whether the services shared an identity store, the university's retention requirements or the cause of the different outcomes.

**Evidence:** UNI-002, UNI-003, UNI-019, UNI-032 and UNI-033.

## 2. Account and permission views

The supplied account profile screenshot displayed an enabled Member account with no listed group memberships, application assignments or assigned Entra directory roles. One Microsoft Fabric (Free) licence was displayed.

The inspected PIM My roles views showed no active or eligible Entra role assignments. No administrative units or Azure subscriptions were visible. The Azure role-assignment view returned no assignments for the selected subscription.

The tenant Properties page showed the “Access management for Azure resources” setting as disabled (UNI-031). This is a limited setting observation. It does not enumerate every Azure RBAC assignment or exclude other permission paths.

**Interpretation:** The inspected views did not show the listed role assignments. They do not establish the complete effective permission set or prove Global Administrator, Owner, User Access Administrator or unrestricted Azure access.

**Evidence:** UNI-019 to UNI-022 and UNI-031.

## 3. Tenant inventory

The 24 December 2026 tenant overview screenshot displayed:

| Metric | Value |
|---|---:|
| Users | 153 |
| Groups | 18 |
| Applications | 1 |
| Devices | 98 |
| Stale devices | 74 |
| Unmanaged devices | 98 |
| Noncompliant devices | 2 |

An earlier screenshot displayed 97 devices, 73 stale devices, 97 unmanaged devices and 2 noncompliant devices (UNI-006). The later values are recorded in UNI-023. These are separate snapshots. The differences in total and stale-device counts are unresolved.

The later screenshot displayed Microsoft Entra ID Basic for EDU. Microsoft Entra Connect appeared as not enabled and sync as never run. This does not establish the complete identity architecture or exclude another synchronisation mechanism.

**Evidence:** UNI-006 and UNI-023.

## 4. Individual devices

Two Windows device records were reported as enabled, without MDM association and noncompliant. The available evidence does not establish ownership, last activity, intended management design or whether the records represented active physical devices.

Enabled status, management association and compliance are separate properties. These observations do not establish compromise or unauthorised persistence.

**Evidence:** UNI-007.

## 5. User settings and inaccessible views

The User settings screenshot displayed:
- User application registration: enabled.
- Agent identity blueprint registration: enabled.
- Restriction preventing non-admin users from creating tenants: disabled.
- User security group creation: enabled.
- Guest directory access: limited.
- Restriction of access to the Entra admin center: disabled.
- LinkedIn account connections: enabled.
- Keep users signed in: enabled.

These are screenshot transcriptions. Effective behaviour, policy precedence, exceptions and business rationale were not tested.

The Recommendations page denied access. Cross-tenant access settings were inaccessible. Authentication methods returned a 401 insufficient-privileges error. External collaboration controls appeared unavailable and selected values could not be reliably transcribed. These are coverage limitations, not evidence of weak configuration.

**Evidence:** UNI-025 to UNI-028.

## 6. Application inventory

A third-party document-integration application entry was visible in the inventory. Its ownership, permissions, consent grants, credentials, assignments, sign-in activity and current business use were not assessed. Nonessential application and vendor identifiers are omitted from this public report.

The entry identifies an application governance question. It is not evidence of misconfiguration.

**Evidence:** UNI-017 and UNI-029.

## 7. Tenant properties

The tenant Properties screenshot displayed Greece as the country/region and “EU Model Clause compliant datacenters” as the primary data location. Contact and privacy URL fields appeared blank.

These are portal values. They do not establish contractual data residency or prove a privacy governance deficiency.

**Evidence:** UNI-024.

## 8. Overall interpretation

The strongest observation is the difference between the reported SSO outcome, continued webmail access and the later enabled Entra account status. The account-level and tenant screenshots add context about role visibility, user settings and inventory.

The evidence does not establish the cause of the access discrepancy, effective unrestricted Azure permissions, device compromise, application misconfiguration, a formal control failure or regulatory noncompliance. No further interaction with the original environment is planned.
