# Post-Graduation Digital Identity Persistence and Cloud Access Governance

**Independent educational case study | University-associated Microsoft cloud environment | December 2026**

## Executive summary

This investigation began after the University of Piraeus formally awarded the account holder's MSc in June 2026. The university requested the return of the student ID and deactivated the student Single Sign-On (SSO) account a few days later. University webmail nevertheless remained accessible using the same university credentials.

The account holder then found that the retained university email address could still be used to register for student benefits and services. This prompted a further question: what other university-associated digital services remained accessible? A subsequent attempt to sign in to the Azure portal using the university email credentials led to the discovery of an accessible Microsoft cloud environment associated with a university tenant. The account holder then conducted a limited, read-only inspection of the portal views available to that account and documented observations with screenshots.

The case study examines the relationship between post-graduation identity lifecycle, service-specific access and the governance characteristics visible in the accessible Microsoft environment. It does not claim that the university's entire tenant was accessible, that the account had administrative privileges or that a security vulnerability or control failure was established.

## The investigation at a glance

1. **Change in student status:** MSc academic requirements were completed in February 2026. The formal degree award took place in June 2026. The student ID was returned and SSO was deactivated a few days later.
2. **Retained access:** University webmail remained functional. The account holder also used the university email address to register for student benefits and services.
3. **Cloud discovery:** Signing in to the Azure portal with the university email credentials revealed an accessible university-associated Microsoft cloud environment.
4. **Read-only review:** The account holder inspected available portal views and recorded observations concerning account state, directory roles, privileged access, Azure resource access, tenant configuration, devices and enterprise applications.

## Research question

**What happens to a university-associated digital identity and its access to institutional cloud services after formal student status ends, and what can an examination of the remaining accessible Microsoft cloud environment reveal about identity lifecycle management and access governance?**

## Selected tenant observations

The 24 December snapshot (UNI-023) and a second screenshot set supplied on 25 December (UNI-036) display matching headline inventory counts: **153 users, 18 groups, 98 devices, 74 stale devices, 98 unmanaged devices, 2 noncompliant devices and one application.** The 25 December Devices overview warns that some figures may not reflect all recent changes. These are portal-reported point-in-time values, not independently verified tenant-wide measurements.

Other reviewed views displayed an enabled Member account, no listed group memberships, application assignments or assigned Entra directory roles, and no active or eligible Entra role assignments in the inspected PIM views. A licensing notice limited what could be concluded from PIM. The Microsoft Entra Properties page displayed the per-user “Access management for Azure resources” setting as No. The selected Azure subscription view did not show visible subscriptions or role assignments for the selected subscription. These observations do not establish the complete effective permission set or the security posture of the entire tenant.

## Project deliverables

| Document | Purpose |
|---|---|
| [Case Study Report](docs/case-study-report.md) | Origin, discovery sequence, investigation, findings and conclusions |
| [Evidence Register](docs/evidence-register.md) | Evidence IDs, provenance, observations and limitations |
| [IAM Control Assessment](docs/iam-control-assessment.md) | Evidence-based assessment of selected IAM control objectives |
| [Risk Register](docs/risk-register.md) | Conditional organisational risk scenarios for an authorised review |
| [Regulatory and Standards Mapping](docs/regulatory-and-standards-mapping.md) | Thematic NIST, NIS2 and GDPR references |
| [Methodology and Limitations](docs/methodology-and-limitations.md) | Scope, evidence handling, exclusions and limitations |
| [Evidence Workflow](docs/diagrams/assessment-evidence-flow.md) | Analytical workflow |
| [Investigation Timeline](docs/diagrams/identity-lifecycle-observation.md) | Post-graduation events and cloud discovery sequence |
| [Technical and Regulatory References](references/technical-references.md) | Microsoft, NIST, EU and Greek legal sources |

## Scope and limitations

This is an independent, self-initiated educational investigation. It was not commissioned, authorised or endorsed by the university. The portal inspection described here was read-only; no settings or permissions were changed. No further interaction with the original environment is planned.

The repository does not include the original screenshots, tenant exports, sign-in logs, device policy records or application permission records. Evidence entries are retrospective statements and screenshot transcriptions. They are not independent reproductions or a complete tenant audit.

The available evidence does not establish the university's identity architecture, the reason webmail remained available, the formal eligibility rules for student benefits, the complete effective permissions of the account or the cause of the observed service outcomes. It does not establish a confirmed vulnerability, compromise, excessive privilege, institutional control failure, GDPR infringement or NIS2 noncompliance.

## Capabilities demonstrated

- Identity lifecycle and access-governance analysis.
- Interpretation of selected Microsoft Entra and Azure portal views.
- Evidence classification, provenance tracking and limitation writing.
- Distinguishing Entra directory roles, Azure RBAC and application permissions.
- IAM control-objective assessment and conditional risk identification.
- Cybersecurity framework and regulatory mapping.
- Technical reporting.

These are analytical capabilities demonstrated through independent educational work. They are not claims of professional implementation, audit, penetration-testing or regulatory-compliance experience.

**Repository:** Independent work. No institutional affiliation or endorsement is claimed.
