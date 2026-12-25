# Identity Lifecycle & Access Governance

**Independent portfolio project | Microsoft Entra ID | IAM governance**

### The question

Why did student-facing SSO access stop working after graduation while university webmail remained accessible and the associated Entra account still appeared enabled?

### My work

I documented the reported access sequence and reviewed supplied read-only Entra portal screenshots. I examined account and role visibility, selected Azure permission views, tenant user settings, device inventory and an enterprise application inventory entry.

### Findings

The account profile showed an enabled Member account with no listed group memberships, application assignments or assigned Entra directory roles. The inspected PIM views showed no active or eligible role assignments. No Azure subscriptions were visible, and the selected-subscription role assignment view returned no assignments.

A tenant Properties statement separately said the account holder could manage access to Azure subscriptions and management groups. I could not reconcile it with the other views. Its effective meaning remains unknown.

The 24 December 2026 tenant overview displayed 153 users, 18 groups, 98 devices, 74 stale devices, 98 unmanaged devices and 2 noncompliant devices. An earlier screenshot showed 97 devices, 73 stale devices, 97 unmanaged devices and 2 noncompliant devices. Both snapshots are preserved.

The project also records user-setting values, inaccessible authentication and cross-tenant views, two Windows device records and the “PowerBI to Word” application inventory entry. These are observations, not proof of misconfiguration.

### Deliverables

- Evidence register with provenance and limitations.
- Technical investigation findings.
- IAM control assessment and conditional risk register.
- NIST CSF 2.0, NIST SP 800-53 Rev. 5, NIS2 and GDPR mapping.
- Final report, methodology and interview walkthrough.

### Skills demonstrated

- Identity lifecycle and access-governance analysis.
- Interpretation of selected Microsoft Entra ID portal views.
- Evidence classification and provenance tracking.
- Distinguishing Entra directory roles, Azure RBAC and application permissions.
- IAM control mapping, conditional risk identification and technical reporting.

These capabilities are demonstrated through independent educational work. They are not presented as professional implementation, audit or penetration-testing experience.

### Scope

The inspection was self-initiated and was not institutionally authorised. The portal review was read-only. This is retrospective educational portfolio work, not a commissioned audit, penetration test or professional implementation engagement.

[Open the GitHub repository](https://github.com/gianniskoutellas/identity-lifecycle-security-assessment)
