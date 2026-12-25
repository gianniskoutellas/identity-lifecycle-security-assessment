# Scope and Methodology

## 1. Purpose

This document defines the scope and method used for the retrospective IAM case study. The project examines reported post-graduation access outcomes and supplied Microsoft Entra portal screenshots. It is independent educational work, not a commissioned audit, penetration test or legal opinion.

## 2. Scope

The material reviewed consists of:
- Investigation handoffs dated 19 and 23 December 2026.
- User clarifications about SSO and webmail access.
- Microsoft Entra portal screenshots supplied on 24 December 2026.
- A user-supplied enterprise application inventory row.
- Technical and governance references used to interpret the observations.

The inspection was self-initiated and was not institutionally authorised. The supplied portal review was read-only. No settings or permissions were changed. The original environment is not an active testing target and no further testing is planned.

The assessment covers identity lifecycle, reported legacy authentication behaviour, account and role visibility, Azure permission-scope observations, tenant user settings, device inventory and an application inventory entry.

## 3. Out of scope

The project does not include:
- Access to other users' accounts, mailboxes or data.
- Password reset, account recovery or further authentication attempts.
- Scanning, exploitation, privilege escalation or configuration changes.
- Access to secrets, tokens, private credentials or sign-in records.
- Testing devices not owned or administered by the researcher.
- A legal determination of GDPR or NIS2 applicability or compliance.
- Claims of compromise, breach or formal institutional control failure.

## 4. Method

The work followed five steps:

1. **Reconstruct the sequence.** Record the reported SSO response, continued webmail access and later Entra account status without assuming they shared one identity store.
2. **Preserve provenance.** Distinguish user statements, handoff summaries, screenshot transcriptions, configuration notes and hypotheses in the [Evidence Register](evidence-register.md).
3. **Separate observation from interpretation.** Record what the source supports, what remains unknown and what evidence would be needed for a stronger conclusion.
4. **Analyse access and governance.** Distinguish Entra directory roles, Azure RBAC and application permissions. Consider relevant IAM control objectives and conditional risk scenarios.
5. **Map relevant references.** Use NIST, NIS2 and GDPR as analytical references without treating a framework mapping as proof of legal noncompliance.

## 5. Evidence handling

Each evidence record uses a unique ID and records the observation, source, provenance, classification and limitation where available.

A screenshot transcription is a point-in-time record of what the portal displayed. It is not a tenant export or independent validation of effective policy behaviour. A handoff summary is not represented as a raw artefact reviewed in this repository.

Original screenshots, raw protocol transcripts, tenant exports and other source material are not included. The public-facing documentation retains selected aggregate tenant inventory values and portal-setting transcriptions because they are material to the analysis. Account and tenant identifiers, application/object identifiers, credentials and other users' personal data are not included.

## 6. Reporting boundaries

The analysis does not infer:
- Account deletion from an SSO account-not-found response.
- Azure resource access from an enabled Entra account.
- Excessive privilege from directory inventory visibility.
- Device compromise from stale, unmanaged or noncompliant labels.
- Application misconfiguration from an inventory entry.
- Weak configuration from an access-denied portal view.

The project records the two tenant inventory snapshots separately. It also retains the unresolved tenant Properties statement about Azure access-management authority. Neither discrepancy is silently reconciled.

## 7. Current status

The case study is retrospective and evidence-limited. The underlying screenshots, raw protocol transcripts, raw network outputs, tenant exports and authoritative institutional records have not been independently reviewed in this repository. Control effectiveness is not rated. No further interaction with the original environment is planned.
