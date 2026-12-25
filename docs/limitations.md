# Limitations

This document records what the available evidence cannot establish. Detailed provenance is maintained in the [Evidence Register](evidence-register.md).

## 1. Evidence available

The assessment uses:
- User-reported SSO and webmail outcomes.
- Investigation handoffs dated 19 and 23 December 2026.
- Supplied Microsoft Entra portal screenshots from 24 December 2026.
- A user-supplied enterprise application inventory row.
- Technical and governance reference material.

The repository does not contain original screenshots, raw POP3 transcripts, original message headers, raw connectivity test outputs, tenant exports, sign-in logs, device policy records or application permission records. Some observations are therefore available only as handoff summaries or screenshot transcriptions.

## 2. Identity lifecycle

The SSO account-not-found response does not prove deletion of the identity across all services. Continued webmail access and the later enabled Entra account status do not explain why the services behaved differently.

The evidence does not establish:
- Whether the services used the same identity store or credentials.
- Whether POP3 authentication was governed by a separate mechanism.
- The university's formal account and mailbox retention requirements.
- Whether deprovisioning was delayed, service-specific or otherwise configured.
- The cause of the different authentication outcomes.

The earlier handoff's POP3 authentication result cannot be independently checked because the raw transcript is unavailable.

## 3. Effective permissions

The account profile and inspected PIM views showed no assigned Entra directory roles or active/eligible PIM roles. No Azure subscriptions were visible, and the selected-subscription view returned no assignments.

These views do not establish every possible permission source or scope. The tenant Properties statement about managing access to Azure subscriptions and management groups remains unexplained. It must not be interpreted as proof of broad Azure authority.

The review also did not establish application API permissions, consent grants, credentials or effective access to resources.

## 4. Tenant and device inventory

The earlier and later tenant screenshots show different device totals and stale-device counts. Their definitions, collection conditions and exact reporting context are not available, so the difference cannot be reconciled.

The evidence does not establish the definitions or thresholds used for stale, unmanaged or noncompliant devices. The two Windows records do not establish ownership, last activity, physical-device status or intended management model.

## 5. Settings and application review

User-setting values are screenshot transcriptions. Policy precedence, exceptions, effective behaviour and business rationale were not tested.

Authentication methods, recommendations and cross-tenant settings were inaccessible. External collaboration values could not be reliably transcribed. An access-denied result is a limitation of this review, not evidence that the underlying configuration is weak.

The “PowerBI to Word” inventory entry does not establish ownership, permissions, consent, credentials, activity or current business purpose.

## 6. Authorisation and scope

The inspection was self-initiated and was not institutionally authorised. The supplied portal review was read-only. No settings were changed and no further testing of the original environment is planned.

This repository is an independent educational case study. It is not a commissioned audit, penetration test, legal opinion or institutional assessment.

## 7. Conclusions not supported

The current evidence does not establish:
- Authentication bypass or privilege escalation.
- Excessive Azure or Entra permissions.
- Unauthorised access to other users' information.
- Compromised devices or unauthorised persistence.
- Application compromise or excessive application permissions.
- A confirmed institutional control failure or security incident.
- GDPR infringement or NIS2 noncompliance.

A stronger institutional conclusion would require authoritative lifecycle records, relevant service and sign-in logs, approved identity architecture documentation, full permission records and the applicable policies. Those materials are not available for this retrospective project.
