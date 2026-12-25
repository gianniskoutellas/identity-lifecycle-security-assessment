# Post-Graduation Digital Identity Persistence and Cloud Access Governance

**Independent educational case study | University-associated Microsoft cloud environment | December 2026**

## Executive summary

This investigation began after the account holder's formal MSc degree award in June 2026. The University of Piraeus requested the return of the student ID and deactivated the student Single Sign-On (SSO) account a few days later. University webmail nevertheless remained accessible using the same university credentials. The account holder subsequently used the retained university email address to register for student benefits and services.

This prompted an attempt to sign in to the Azure portal with the university email credentials. The account holder reports that this revealed an accessible Microsoft cloud environment associated with a university tenant. A limited, read-only inspection followed. The account holder reviewed the portal views available to that account and documented observations with screenshots.

The investigation examines two connected questions: what the post-graduation access outcomes reveal about identity lifecycle across university-associated services, and what the accessible Microsoft cloud environment reveals about the account and selected aspects of identity and access governance. The evidence does not establish the university's identity architecture, the complete tenant security posture or a confirmed control failure.

## 1. Origin and chronology

- **February 2026:** The account holder presented the MSc thesis, completed the academic requirements and received the thesis grade and an MSc completion document.
- **June 2026:** The university formally awarded the degree and requested return of the student ID.
- **A few days after the June award:** The university deactivated the student SSO account.
- **After SSO deactivation:** University webmail remained accessible and functional using the same university credentials, according to the account holder.
- **Subsequent use:** The account holder used the retained university email address to register for student benefits and services that accepted it.
- **Azure portal discovery:** The account holder attempted to sign in to the Azure portal with the university email credentials and reports discovering an accessible Microsoft cloud environment associated with a university tenant.
- **December 2026:** The account holder conducted a limited read-only review of available portal views and supplied screenshots for analysis.

The exact calendar dates of the June administrative actions, the initial Azure sign-in and individual portal observations are not established in the retained chronology. The February academic completion date must not be conflated with the June formal degree award.

## 2. Research question and objectives

**Research question:** What happens to a university-associated digital identity and its access to institutional cloud services after formal student status ends, and what can an examination of the remaining accessible Microsoft cloud environment reveal about identity lifecycle management and access governance?

The investigation aims to:

1. Reconstruct the reported sequence from formal degree award through SSO deactivation, retained webmail access, student-benefit registration and Azure portal discovery.
2. Distinguish the account holder's reported service access from the directory and tenant states displayed in portal screenshots.
3. Examine the account-level identity and permission information visible in the accessible environment.
4. Review selected tenant, privileged-access, Azure resource, device and enterprise application views.
5. Assess relevant IAM control objectives and identify conditional organisational risk scenarios.
6. Map the observations to relevant cybersecurity standards and regulatory themes without asserting compliance or noncompliance.

## 3. Scope and method

The work uses user-confirmed chronology, retrospective investigation notes, supplied Microsoft portal screenshots and a user-supplied enterprise application inventory entry. Each retained observation has an evidence ID, provenance and limitation in the [Evidence Register](evidence-register.md).

The review was limited to portal views accessible to the account holder. It was read-only. No settings, permissions or accounts were changed. The investigation did not involve scanning, exploitation, privilege escalation, access to other users' accounts or further interaction with the original environment.

The analysis distinguishes:
- Formal student status and the reported administrative SSO action.
- Webmail access and student-benefit registration from Microsoft directory account state.
- The ability to enter an Azure portal context from effective Azure resource permissions.
- Entra directory roles from Azure role-based access control (RBAC).
- Application inventory visibility from effective application permissions.
- Device inventory labels from device ownership, management and compliance conclusions.
- Source observations from interpretation and conditional risk scenarios.

## 4. Findings

### 4.1 Post-graduation identity and service access

The university formally awarded the MSc in June 2026, requested return of the student ID and deactivated the student SSO account a few days later. The account holder reports that university webmail remained functional using the same credentials. The account holder also used the university email address to register for student benefits and services.

These events raise a question about how student status, SSO access, webmail and other services using a university email address are governed after graduation. They do not establish that the services shared an identity store or authentication mechanism, that the university intended to terminate every service at the same time or that the continued access violated a policy. The eligibility rules of the third-party student-benefit services were not assessed.

### 4.2 Discovery of the Microsoft cloud environment

After observing that webmail remained available, the account holder attempted to sign in to the Azure portal using the university email credentials. The account holder reports that the portal presented an accessible Microsoft cloud environment associated with a university tenant. The subsequent read-only review was limited to the views available through that account.

This discovery is the transition from the identity-lifecycle question to the cloud access-governance investigation. The ability to sign in to an Azure portal context does not, by itself, establish access to Azure subscriptions, resources or administrative functions. Nor does an account's apparently limited visible privileges establish the privilege posture of the tenant as a whole.

### 4.3 Account state and directory roles

The account profile screenshot displayed a Member account with Enabled status, no listed group memberships, no application assignments, no assigned Entra directory roles and one assigned license, Microsoft Fabric (Free). The account's separate Assigned roles page displayed no directory roles.

The inspected PIM My roles views displayed no active or eligible Entra role assignments. A licensing notice was also displayed. This notice limits conclusions from the PIM views; the screenshots do not prove that every possible role assignment or permission source was enumerated.

### 4.4 Azure resource access and permission boundaries

The Microsoft Entra Properties page displayed the “Access management for Azure resources” setting as No. Microsoft documents this as a per-user Global Administrator elevation switch. Setting it to No removes the User Access Administrator assignment created through that specific switch.

The selected Azure subscription view displayed no visible subscriptions and returned no role assignments for the selected subscription. These are limited portal observations. They do not enumerate direct, inherited or separately assigned Azure RBAC permissions at every possible scope. The evidence does not establish Global Administrator, Owner, User Access Administrator or unrestricted Azure access.

### 4.5 Tenant, device and application observations

The 24 December inventory snapshot (UNI-023) and a second screenshot set supplied on 25 December (UNI-036) display matching headline counts: 153 users, 18 groups, 98 devices, 74 stale devices, 98 unmanaged devices, 2 noncompliant devices and one application. The 25 December Devices overview warns that some figures may not reflect all recent changes. These are portal-reported point-in-time values, not independently verified tenant-wide measurements. Metric definitions, thresholds, ownership and policy context were not established.

A third-party document-integration application entry was visible in a user-supplied inventory row. Its ownership, business purpose, API permissions, consent grants, credentials and activity were not assessed. The entry is a governance review topic, not evidence of misconfiguration.

### 4.6 Settings not available for review

The inspected account could not access some recommendations, authentication-method and cross-tenant views. Some external collaboration values were not sufficiently legible to transcribe. These are limitations in the reviewer's access and evidence coverage, not evidence that the underlying controls were weak or absent.

## 5. IAM control assessment and conditional risks

The [IAM Control Assessment](iam-control-assessment.md) evaluates seven selected control objectives against the retained evidence. It is not a formal audit or institutional maturity rating.

The [Risk Register](risk-register.md) records conditional scenarios for an authorised institutional review. Review priorities are sequencing aids, not likelihood, impact or severity scores. The principal review question concerns coordination of identity lifecycle and service-specific access after student status ends. Other scenarios concern account permissions, device lifecycle, application governance and self-service settings.

## 6. Regulatory and standards context

The [Regulatory and Standards Mapping](regulatory-and-standards-mapping.md) identifies thematic connections to NIST CSF 2.0, NIST SP 800-53 Rev. 5, NIS2 and GDPR. It does not determine legal applicability or establish noncompliance. NIST PS-4 concerns personnel termination in an employment context and is not treated as a direct control mapping for the end of student status.

Greek Law 5160/2024 transposes NIS2 into Greek law. The project does not establish whether the university or any particular service is within NIS2 scope.

## 7. What the evidence does not establish

The available material does not establish:
- The university's identity architecture or formal post-graduation retention requirements.
- Why webmail remained accessible after SSO deactivation.
- The eligibility rules applied by student-benefit services.
- Whether SSO, webmail and the Microsoft cloud environment shared an identity store or lifecycle process.
- The complete effective Entra, application or Azure permission set.
- Access to Azure subscriptions or resources merely from the ability to enter an Azure portal context.
- Device compromise, unauthorised persistence or application compromise.
- A confirmed vulnerability, security incident or institutional control failure.
- GDPR infringement or NIS2 noncompliance.

## 8. Recommendations for a properly authorised institutional review

1. Compare approved student-status and leaver procedures with service-specific deprovisioning requirements and records.
2. Review identity sources, account lifecycle dependencies and directory-object state transitions across SSO, webmail and relevant cloud services.
3. Establish which services rely on the university email address and what eligibility or account-retention rules apply to each.
4. Reconcile directory roles, delegated permissions, application permissions and Azure RBAC separately at relevant scopes.
5. Establish ownership and lifecycle context for device records and enterprise applications.
6. Review self-service settings alongside effective policy behaviour and compensating controls.
7. Preserve and correlate relevant identity, authentication and administrative audit records.

These are proposed review activities, not findings that the institution lacks the controls.

## 9. Scope and professional claims

The investigation was self-initiated and was not authorised, commissioned or endorsed by the university. The supplied portal review was read-only. No settings or permissions were changed. No further interaction with the original environment is planned.

This is an independent educational portfolio project, not a commissioned audit, penetration test or professional implementation engagement. It demonstrates evidence classification, interpretation of selected Microsoft Entra and Azure portal views, IAM control analysis and regulatory mapping. It does not claim professional cybersecurity implementation, audit or regulatory-compliance experience.

**CV-ready description:** Conducted an independent, read-only investigation into post-graduation digital identity persistence after university SSO deactivation and continued access to university webmail. Used the retained university email credentials to discover an accessible university-associated Microsoft cloud environment, then analysed supplied portal evidence covering account state, directory roles, privileged-access visibility, Azure resource access, tenant inventory, device governance and application inventory. Produced an evidence register, IAM control assessment, conditional risk register and NIST/NIS2/GDPR mapping.
