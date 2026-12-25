# Identity Lifecycle and Access Governance

**Independent educational portfolio case study | Microsoft Entra ID | IAM governance**

**Status:** Finalised documentation deliverable | Last reviewed: 25 December 2026

## Executive summary

This retrospective case study examines a reported difference between student-facing SSO access and continued university webmail access after formal degree conferral, alongside the associated Microsoft Entra identity state. The student SSO account was reportedly deactivated in June 2026. A later SSO login attempt returned an account-not-found response, while the account holder reported that university webmail continued to accept the same credentials and remained functional. A Microsoft Entra portal screenshot supplied on 24 December 2026 displayed the associated directory account as enabled. The assessment does not establish the university's identity architecture, service dependencies or root cause.

## Authoritative tenant inventory

The sole inventory snapshot used is UNI-023, transcribed from the 24 December 2026 portal screenshot: **153 users, 18 groups, 98 devices, 74 stale devices, 98 unmanaged devices, 2 noncompliant devices and one application.** These are point-in-time portal values, not independently verified tenant-wide measurements. Earlier inventory figures are excluded.

## Project work

The project reconstructs the reported chronology, reviews supplied read-only Entra portal screenshots, records evidence provenance and limitations, assesses IAM control objectives, identifies conditional risk scenarios and maps relevant themes to NIST, NIS2 and GDPR.

The academic requirements for the MSc were completed and the thesis grade and completion document were received in February 2026. The formal degree award took place in June 2026. The university requested return of the student ID and deactivated the student SSO account at that time. A later SSO account-not-found response and continued webmail access are documented as separate service outcomes.

## Principal observations

- The student SSO account was reportedly deactivated at formal degree award. A later SSO login attempt returned an account-not-found response, while the account holder reported continued access to university webmail using the same credentials. A later Entra screenshot displayed the associated directory account as enabled. The cause of the different service outcomes is unknown.
- A later account profile screenshot displayed an enabled Member account with no listed group memberships, application assignments or assigned Entra directory roles.
- The inspected PIM views displayed no active or eligible Entra role assignments. A licensing notice limits what can be concluded from those views.
- The Microsoft Entra Properties page showed the **“Access management for Azure resources” setting as No**. Microsoft documents this as a per-user Global Administrator elevation switch: setting it to No removes the User Access Administrator assignment created through that switch. The selected Azure subscription view displayed no visible subscriptions and returned no role assignments for the selected subscription. These observations do not enumerate other direct, inherited or separately assigned Azure RBAC permissions.
- Two tenant inventory screenshots displayed different device totals. The discrepancy remains unexplained.
- A third-party document-integration application entry was visible, but its ownership and permissions were not assessed.

## Documentation

| Document | Purpose |
|---|---|
| [Case Study Report](docs/case-study-report.md) | Consolidated question, chronology, findings and conclusions |
| [Evidence Register](docs/evidence-register.md) | Evidence IDs, provenance, classification and limitations |
| [IAM Control Assessment](docs/iam-control-assessment.md) | Evidence-based assessment of selected control objectives |
| [Risk Register](docs/risk-register.md) | Conditional organisational risk scenarios and review priorities |
| [Regulatory and Standards Mapping](docs/regulatory-and-standards-mapping.md) | Thematic NIST, NIS2 and GDPR references |
| [Methodology and Limitations](docs/methodology-and-limitations.md) | Scope, method, exclusions and evidence constraints |
| [Evidence Workflow](docs/diagrams/assessment-evidence-flow.md) | Analytical workflow |
| [Identity Lifecycle Diagram](docs/diagrams/identity-lifecycle-observation.md) | Reported sequence and unresolved relationships |
| [Technical and Regulatory References](references/technical-references.md) | Primary Microsoft, NIST, EU and Greek legal sources |

## Capabilities demonstrated

- Identity lifecycle and access-governance analysis.
- Interpretation of selected Microsoft Entra ID portal views.
- Evidence classification, provenance tracking and limitation writing.
- Distinguishing Entra directory roles, Azure RBAC and application permissions.
- IAM control-objective assessment and conditional risk identification.
- Cybersecurity framework and regulatory mapping.
- Technical reporting.

These are analytical capabilities demonstrated through independent educational work. They are not claims of professional implementation, audit, penetration-testing or regulatory-compliance experience.

This is a documentation-only case study. It does not contain a software application or automated test suite.

## Scope and limitations

The inspection was self-initiated and was not authorised, commissioned or endorsed by the university. The supplied portal review was read-only. No settings were changed and no further interaction with the original environment is planned.

Original screenshots, tenant exports, sign-in logs, device policy records and application permission records are not included. Account, tenant and object identifiers and personal data are excluded. 

The available evidence does not establish a confirmed vulnerability, compromise, excessive privilege, formal control failure, GDPR infringement or NIS2 noncompliance.

**Repository:** Independent work. No institutional affiliation or endorsement is claimed.
