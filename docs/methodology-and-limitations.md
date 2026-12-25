# Methodology and Limitations

## Purpose

This document defines the scope, method and evidence limitations of the retrospective identity lifecycle and access governance case study. It is independent educational work, not a commissioned audit, penetration test or legal opinion.

## Scope and sources

The material reviewed consists of:
- Investigation handoffs dated 19 and 23 December 2026.
- User-confirmed chronology concerning academic completion, formal degree award and student SSO deactivation, plus the reported continued access to university webmail after the SSO login failure.
- Microsoft Entra portal screenshots supplied on 24 December 2026.
- A user-supplied enterprise application inventory row.
- Technical and governance references used to interpret the observations.

The inspection was self-initiated and was not institutionally authorised. The supplied portal review was read-only. No settings or permissions were changed. The original environment is not an active testing target and no further testing is planned.

## Out of scope

The project does not include:
- Access to other users' accounts or data.
- Password reset, account recovery or further authentication attempts.
- Scanning, exploitation, privilege escalation or configuration changes.
- Access to secrets, tokens, private credentials or sign-in records.
- Testing devices not owned or administered by the researcher.
- A legal determination of GDPR or NIS2 applicability or compliance.

## Method

1. Reconstruct the reported chronology while keeping February academic completion separate from the June formal degree award, later SSO portal response and reported continued webmail access.
2. Assign evidence IDs and record provenance, classification and limitations.
3. Separate source statements from interpretation and hypotheses.
4. Distinguish Entra directory roles, Azure RBAC and application permissions.
5. Assess relevant IAM control objectives and conditional risk scenarios.
6. Map relevant themes to NIST, NIS2 and GDPR without treating a framework mapping as proof of legal noncompliance.
7. Review public disclosure for unnecessary identifiers and technical fingerprinting.

## Evidence handling

A screenshot transcription records what a portal displayed at a point in time. It is not a tenant export or independent validation of effective policy behaviour. A handoff summary is not represented as a raw artefact reviewed in this repository.

The repository does not contain original screenshots, tenant exports, sign-in logs, device policy records or application permission records. The webmail access observation is based on user recollection; raw login/session logs and original webmail screenshots are not included. Detailed mail-service protocol testing, client configuration, message content and mail-server fingerprinting are not part of this case study. Evidence records are retrospective summaries and must not be described as independently reproduced unless the underlying artefact is later added and reviewed.

Account, tenant and object identifiers, credentials and other people's personal data are not included. The high-level webmail access outcome is retained because it is relevant to cross-service identity lifecycle. The underlying detailed mail-service investigation remains outside the scope of this case study.

## Interpretation boundaries

The analysis does not infer:
- Account deletion from an SSO account-not-found response.
- Complete account deactivation from the June administrative action.
- Azure resource access from an enabled Entra account.
- Absence of all Azure permissions from a disabled access-management setting or a single selected-scope view.
- Excessive privilege from directory inventory visibility.
- Device compromise from stale, unmanaged or noncompliant labels.
- Application misconfiguration from an inventory entry.
- Weak configuration from an access-denied portal view.

## Known limitations

- The exact dates of the June administrative actions and later SSO response are not preserved.
- The university's formal student-status and identity lifecycle policies were not supplied.
- The identity architecture and account lifecycle dependencies across SSO and webmail are unknown.
- The reported continued webmail access is based on user recollection and is not independently verified by retained session logs or original screenshots.
- The PIM views displayed a licensing notice; the portal screenshots do not prove that every possible role assignment or permission source was enumerated.
- The selected Azure subscription view does not establish permissions at every possible scope.
- Device metric definitions, thresholds, ownership and policy context were not available. UNI-023 is the sole inventory snapshot used; earlier figures are excluded.
- Application ownership, API permissions, consent grants, credentials and activity were not reviewed.
- Authentication methods, recommendations and cross-tenant settings were inaccessible or unreadable from the inspected account context.

## Conclusions not supported

The current evidence does not establish authentication bypass, privilege escalation, excessive Azure or Entra permissions, unauthorised access to other users' information, compromised devices, application compromise, a confirmed institutional control failure, a security incident, GDPR infringement or NIS2 noncompliance.

A stronger institutional conclusion would require authoritative lifecycle records, relevant service and sign-in logs, approved identity architecture documentation, full permission records and applicable policies. Those materials are not available for this retrospective project.
