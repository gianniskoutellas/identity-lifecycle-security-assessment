# Identity Lifecycle and Access Governance

**Independent educational portfolio case study | Microsoft Entra ID | December 2026**

## Executive summary

This retrospective case study examines a reported difference between student-facing SSO access and continued university webmail access after formal degree conferral. A later Microsoft Entra portal screenshot displayed the associated directory account as enabled. The purpose was to determine what the available evidence could support about identity lifecycle and access governance without turning incomplete observations into claims of a security incident or control failure.

The strongest conclusion is limited: separate services reportedly produced different access outcomes, and the later directory screenshot displayed an enabled account. The identity architecture, retention requirements and cause are unknown.

## Timeline and context

- **February 2026:** The account holder completed the MSc academic requirements and received the thesis grade and an MSc completion document.
- **June 2026:** The formal degree award took place. At that time the university requested return of the student ID and deactivated the student SSO account.
- **Approximately one month after formal conferral:** A later attempt to log in to the university SSO portal returned an account-not-found message.
- **After the SSO login failure:** The account holder reported that university webmail continued to accept the same credentials and remained functional.
- **24 December 2026:** Supplied read-only Microsoft Entra portal screenshots displayed the associated account as enabled.

The June administrative action and the later SSO portal response are separate events. The later portal response does not establish when or how an underlying directory object changed state.

## Scope and method

The work used user-reported chronology, investigation handoffs, supplied portal screenshots from a limited read-only review and a user-supplied application inventory row. Each retained observation has an evidence ID, provenance and limitation in the [Evidence Register](evidence-register.md).

The analysis separates:
- Service authentication outcomes from directory-object state.
- Microsoft Entra directory roles from Azure role-based access control (RBAC).
- Application inventory visibility from effective application permissions.
- Device enabled status, management association and compliance state.
- Source observations from hypotheses and conclusions.

An earlier investigation handoff separately reported successful POP3 authentication after the SSO failure. Its raw transcript is unavailable, so it remains a handoff-reported observation and is not presented as independently reproduced.

## Findings

### Identity lifecycle

The reported SSO account-not-found response and continued webmail access concern separate services. A later screenshot showed the associated Entra account as enabled. These observations raise a question about service-specific identity lifecycle dependencies, but do not establish whether the services shared an identity store, whether mailbox retention was intentional or whether a control failed.

### Account and permissions

The account profile displayed Member and Enabled status, with no listed group memberships, application assignments or assigned Entra directory roles. The inspected PIM views displayed no active or eligible Entra role assignments. A licensing notice was also displayed in PIM. The account's separate Assigned roles page displayed no directory roles. The PIM notice limits the completeness of conclusions drawn from PIM views; it does not negate the separate account-page observation.

The Microsoft Entra Properties page showed the **“Access management for Azure resources” setting as No**. Microsoft documents this as a per-user Global Administrator elevation switch: setting it to No removes the User Access Administrator assignment created through that switch. The selected Azure subscription view displayed no visible subscriptions and returned no role assignments for the selected subscription. These are limited portal observations. They do not enumerate other direct, inherited or separately assigned Azure RBAC permissions and do not prove the absence of all other permissions.

The evidence does not establish Global Administrator, Owner, User Access Administrator or unrestricted Azure access.

### Tenant and device inventory

The 24 December 2026 tenant overview displayed 153 users, 18 groups, 98 devices, 74 stale devices, 98 unmanaged devices and 2 noncompliant devices. An earlier screenshot displayed 97 devices, 73 stale devices, 97 unmanaged devices and 2 noncompliant devices. The snapshots are retained separately; their differences are unexplained.

Two Windows device records were reported as enabled, without MDM association and noncompliant. Ownership, last activity, intended management design and applicable policy context were not established. These observations do not demonstrate compromise.

### Application governance

A third-party document-integration application entry was visible in the application inventory. Its ownership, business purpose, API permissions, consent grants, credentials and activity were not assessed. The entry is a governance review topic, not evidence of misconfiguration.

### Inaccessible settings

The inspected account could not access some recommendations, authentication-method and cross-tenant views. Some external collaboration values were not sufficiently legible to transcribe. These are assessment coverage limitations, not evidence that the underlying controls were weak or absent.

## Control assessment and conditional risks

The [IAM Control Assessment](iam-control-assessment.md) evaluates selected control objectives based on the available evidence. It is not a formal audit or compliance rating.

The [Risk Register](risk-register.md) records conditional scenarios for an authorised institutional review. Review priorities are not likelihood, impact or severity scores. Evidence gaps and inaccessible portal views are listed as assessment limitations, not organisational risks.

## Regulatory and standards context

The [Regulatory and Standards Mapping](regulatory-and-standards-mapping.md) identifies thematic connections to NIST CSF 2.0, NIST SP 800-53 Release 5.2.0, NIS2 and GDPR. It does not determine legal applicability or establish noncompliance. In particular, NIST PS-4 concerns personnel termination in an employment context and is not treated as a direct control mapping for the end of student status.

## What the evidence does not establish

The available material does not establish:
- The university's identity architecture or formal retention requirements.
- The cause of the different SSO and webmail outcomes.
- The complete effective Entra or Azure permission set.
- Device compromise, unauthorised persistence or application compromise.
- A confirmed vulnerability, security incident or institutional control failure.
- GDPR infringement or NIS2 noncompliance.

## Recommendations for a properly authorised institutional review

1. Compare the approved student-status and leaver procedures with existing service-specific deprovisioning records.
2. Map identity sources and authentication dependencies for SSO, webmail and any legacy services.
3. Reconcile directory roles, delegated permissions, application permissions and Azure RBAC separately at relevant scopes.
4. Establish ownership and lifecycle context for device records and enterprise applications.
5. Review self-service settings alongside effective policy behaviour and compensating controls.
6. Preserve relevant identity, authentication and administrative audit records.

These are proposed review activities, not findings that the institution lacks the controls.

## Scope and professional claims

The inspection was self-initiated and was not authorised, commissioned or endorsed by the university. The supplied portal review was read-only. No settings were changed. No further interaction with the original environment is planned.

This is an independent educational portfolio project, not a commissioned audit, penetration test or professional implementation engagement. It demonstrates evidence classification, interpretation of selected Entra portal views, IAM control analysis and regulatory mapping. It does not claim professional cybersecurity implementation, audit or regulatory-compliance experience.

**CV-ready description:** Analysed a reported post-graduation access discrepancy involving student-facing SSO, university webmail and Microsoft Entra ID. Reviewed supplied read-only directory evidence, distinguished authentication outcomes from directory and Azure permission models, and produced an evidence register, IAM control assessment, conditional risk register and NIST/NIS2/GDPR mapping.
