# Identity Lifecycle & Access Governance

**Independent educational portfolio case study | Microsoft Entra ID | Identity and access management**

## Executive summary

This retrospective case study examines a reported post-graduation access discrepancy involving student-facing SSO, university webmail and a later Microsoft Entra account-state observation. It documents what the available evidence supports, distinguishes observations from hypotheses and identifies what would be required for a properly authorised institutional review.

The central conclusion is that the different service outcomes warrant an identity-lifecycle question, but the available material does not establish the underlying architecture, the cause of the discrepancy or a failed institutional control.

## Project overview

The work reconstructs the reported sequence from user statements and investigation handoffs, reviews supplied read-only Entra portal screenshots, records account and tenant observations, assesses IAM control objectives and maps relevant themes to NIST, NIS2 and GDPR references. It is an evidence-led governance case study rather than a penetration test or a claim of professional implementation experience.

## Scope and authorisation

This was a self-initiated investigation of a university-associated identity environment. **It was not authorised, commissioned or endorsed by the university.** The portal review described here was read-only. A separate attempted resource-deletion operation failed; no successful deletion was established. No further interaction with the original environment is planned.

This distinction matters: the project is an educational case study, not a conventional authorised security assessment, audit or penetration test.

## Evidence base

The analysis draws on:
- User-reported chronology and outcomes involving the SSO portal and webmail.
- Retrospective investigation handoff notes.
- Supplied Microsoft Entra portal screenshots reviewed during a read-only inspection.
- Screenshot transcriptions and evidence records with explicit provenance and limitations.

The original screenshots, raw protocol transcripts, tenant exports, sign-in logs, device policy records and application permission records are not included. The repository therefore does not present the underlying observations as independently reproducible. Nonessential mail-server fingerprints, endpoint details, mail-client configuration and named third-party application/vendor details have been excluded from this public version.

See the [Evidence Register](docs/evidence-register.md) for record-level provenance and limitations.

## Principal analytical findings

- The SSO account-not-found response and continued webmail access are observations about separate services. They do not establish the university's identity architecture or prove that an account was deleted or retained across all services.
- The inspected account profile displayed an enabled Member account with no listed group memberships, application assignments or assigned Entra directory roles.
- The inspected PIM views displayed no active or eligible Entra role assignments, although a licensing notice limited what could be concluded from those views.
- The tenant Properties page showed the “Access management for Azure resources” setting as disabled. This does not establish the complete set of Azure RBAC assignments or exclude other permission paths.
- The available device and application inventory observations raise governance questions but do not establish a control failure or excessive access.

The analysis distinguishes authentication from authorisation, Entra directory roles from Azure RBAC and application permissions, and direct observations from hypotheses. The academic requirements were completed and the MSc completion document and thesis grade were received in February 2026; the formal degree award took place in June 2026. The later SSO account-not-found response is a separate subsequent observation.

## Deliverables

| Document | Purpose |
|---|---|
| [Portfolio case study](docs/portfolio-case-study.md) | Investigation question, approach and conclusions |
| [Investigation findings](docs/investigation-findings.md) | Detailed observations and analysis |
| [Evidence register](docs/evidence-register.md) | Evidence IDs, provenance and limitations |
| [IAM control assessment](docs/iam-control-assessment.md) | Control objectives and evidence-based assessment |
| [Risk register](docs/risk-register.md) | Conditional risk scenarios and review priorities |
| [Final assessment report](docs/final-assessment-report.md) | Consolidated conclusions and recommendations |
| [Regulatory and standards mapping](docs/regulatory-and-standards-mapping.md) | Thematic references to NIST SP 800-53, NIS2 and GDPR |
| [Interview walkthrough](docs/interview-walkthrough.md) | Explanation of the work and its limitations |
| [Recruiter overview](docs/recruiter-overview.md) | Short hiring-manager summary |
| [Scope and methodology](docs/scope-and-methodology.md) · [Limitations](docs/limitations.md) | Boundaries, methods and evidence constraints |
| [Evidence workflow diagram](docs/diagrams/assessment-evidence-flow.md) · [Identity lifecycle diagram](docs/diagrams/identity-lifecycle-observation.md) | Visual summaries of the analytical workflow and reported sequence |

## Methods and demonstrated capabilities

The project applies a documented workflow:

1. Reconstruct the reported chronology without assuming that separate services share one identity store.
2. Record each item with a unique evidence ID, provenance and limitation.
3. Separate displayed or reported facts from interpretation and possible explanations.
4. Distinguish Entra directory roles, Azure RBAC and application permissions.
5. Link observations to IAM control objectives and conditional risk scenarios.
6. Map relevant themes to NIST CSF 2.0, NIST SP 800-53 Rev. 5, NIS2 and GDPR without claiming compliance findings.

**Capabilities demonstrated through this educational project**
- Identity lifecycle and access-governance analysis.
- Interpretation of selected Microsoft Entra ID portal views.
- Evidence classification, provenance tracking and limitation writing.
- IAM control-objective assessment and conditional risk identification.
- Cybersecurity framework and regulatory mapping.
- Technical reporting and recruiter-facing communication.

These are demonstrated analytical capabilities. They are not claims of professional implementation, audit, penetration-testing or regulatory-compliance experience.

## What the evidence does not establish

The available material does not establish:
- The university's identity architecture or formal retention requirements.
- The cause of the SSO and webmail access discrepancy.
- Effective unrestricted Azure permissions or privileged access.
- A confirmed vulnerability, compromise or formal IAM control failure.
- GDPR infringement, NIS2 noncompliance or another regulatory breach.
- The ownership, permissions or security posture of the visible application and device records.

No professional cybersecurity implementation, audit or regulatory-compliance experience is claimed.

## Project status

This is a retrospective, evidence-limited educational case study. No further testing of the original environment is planned. Any future hands-on validation should take place only in a separately authorised lab using synthetic identities and data.

**Repository:** Independent work. No institutional affiliation or endorsement is claimed.
