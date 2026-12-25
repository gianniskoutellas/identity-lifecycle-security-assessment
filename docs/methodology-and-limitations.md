# Methodology and Limitations

## Purpose

This document defines the scope, method and evidence limitations of the retrospective investigation into post-graduation digital identity persistence and access governance in a university-associated Microsoft cloud environment. It is independent educational work, not a commissioned audit, penetration test or legal opinion.

## Scope and sources

The material reviewed consists of:
- User-confirmed chronology concerning MSc academic completion in February 2026, formal degree award in June 2026, return of the student ID and subsequent SSO deactivation.
- User-reported continued access to university webmail after SSO deactivation.
- User-reported use of the university email address to register for student benefits and services.
- User-reported discovery of an accessible university-associated Microsoft cloud environment after signing in to the Azure portal with the university email credentials.
- Microsoft portal screenshots supplied on 24 and 25 December 2026.
- A user-supplied enterprise application inventory row.
- Technical and governance references used to interpret the observations.

The inspection was self-initiated and was not institutionally authorised. The supplied portal review was read-only. No settings or permissions were changed. The original environment is not an active testing target and no further interaction is planned.

## Out of scope

The project does not include:
- Access to other users' accounts or data.
- Password reset, account recovery or further authentication attempts.
- Scanning, exploitation, privilege escalation or configuration changes.
- Access to secrets, tokens, private credentials or sign-in records.
- Testing devices not owned or administered by the researcher.
- Assessment of student-benefit provider eligibility decisions or terms.
- A legal determination of GDPR or NIS2 applicability or compliance.

## Method

1. Reconstruct the reported sequence from academic completion and formal degree award through SSO deactivation, retained webmail access, student-benefit registration and Azure portal discovery.
2. Assign evidence IDs and record provenance, classification and limitations.
3. Separate user-reported events from screenshot transcriptions, interpretation and hypotheses.
4. Distinguish the ability to enter an Azure portal context from effective Azure resource permissions.
5. Distinguish Entra directory roles, Azure RBAC and application permissions.
6. Assess relevant IAM control objectives and conditional risk scenarios.
7. Map relevant themes to NIST, NIS2 and GDPR without treating a framework mapping as proof of legal noncompliance.
8. Review public disclosure for unnecessary identifiers and technical fingerprinting.

## Evidence handling

A screenshot transcription records what a portal displayed at a point in time. It is not a tenant export or independent validation of effective policy behaviour. A user-reported event is not represented as a raw artefact or independently reproduced observation.

The repository does not contain original screenshots, tenant exports, sign-in logs, device policy records or application permission records. The webmail access, student-benefit registration and initial Azure portal discovery are based on the account holder's recollection; the original service login records and initial Azure sign-in capture are not included. Portal observations are recorded separately with their screenshot provenance.

Account, tenant and object identifiers, credentials and other people's personal data are not included. The high-level webmail access outcome is retained because it is relevant to cross-service identity lifecycle. Detailed mail-service investigation, protocol testing, client configuration, message content and mail-server fingerprinting are not part of this case study.

## Interpretation boundaries

The analysis does not infer:
- Account deletion from an SSO account-not-found response.
- Complete account deactivation from the reported June administrative action.
- That retained webmail access proves a shared identity store or a failed deprovisioning control.
- That student-benefit registration establishes provider eligibility or a university policy violation.
- That Azure portal access establishes access to subscriptions, resources or administrative functions.
- That an enabled Entra account establishes Azure resource access.
- Absence of all Azure permissions from a disabled access-management setting or a single selected-scope view.
- Excessive privilege from directory inventory visibility.
- Device compromise from stale, unmanaged or noncompliant labels.
- Application misconfiguration from an inventory entry.
- Weak configuration from an access-denied portal view.

## Known limitations

- Exact dates for the June administrative actions, initial Azure sign-in and individual portal observations are not preserved.
- The university's formal student-status, leaver and identity lifecycle policies were not supplied.
- The identity architecture and account lifecycle dependencies across SSO, webmail and the Microsoft cloud environment are unknown.
- The reported continued webmail access and student-benefit registrations are based on user recollection and are not independently verified by retained records.
- The initial Azure portal discovery is user-reported; the repository does not include the original sign-in capture or tenant identifier.
- The PIM views displayed a licensing notice; the portal screenshots do not prove that every possible role assignment or permission source was enumerated.
- The selected Azure subscription view does not establish permissions at every possible scope.
- Device metric definitions, thresholds, ownership and policy context were not available. UNI-023 records the 24 December snapshot; UNI-036 records a second screenshot set supplied on 25 December with matching headline counts. The Devices overview warns that some figures may not reflect all recent changes.
- Application ownership, API permissions, consent grants, credentials and activity were not reviewed.
- Authentication methods, recommendations and cross-tenant settings were inaccessible or unreadable from the inspected account context.

## Conclusions not supported

The current evidence does not establish authentication bypass, privilege escalation, excessive Azure or Entra permissions, unauthorised access to other users' information, compromised devices, application compromise, a confirmed institutional control failure, a security incident, GDPR infringement or NIS2 noncompliance.

A stronger institutional conclusion would require authoritative lifecycle records, relevant service and sign-in logs, approved identity architecture documentation, full permission records and applicable policies. Those materials are not available for this retrospective project.
