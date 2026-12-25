# Identity Lifecycle & Access Governance

**Independent portfolio case study | December 2026**

## The question

After graduation, the university's student-facing SSO portal reportedly returned an account-not-found response while webmail continued accepting the same credentials. A later read-only Entra portal review showed the associated directory account as enabled.

I wanted to understand what the available evidence could establish about post-graduation access and where it stopped being sufficient.

## Approach

I reconstructed the sequence from investigation handoffs and user clarifications, then reviewed supplied screenshots from a limited read-only Entra portal session. I examined my account profile, PIM and role views, a selected Azure role-assignment view, tenant properties, user settings, device inventory and an application inventory entry.

An earlier handoff separately reported successful POP3 authentication after the SSO failure. The raw transcript is unavailable, so I treated this as a handoff-reported observation rather than an independently reproduced result.

## Main analytical result

The account profile displayed an enabled Member account with no listed group memberships, application assignments or assigned Entra directory roles. The inspected PIM views showed no active or eligible Entra role assignments. No Azure subscriptions were visible, and the selected-subscription role-assignment view returned no assignments.

A separate tenant Properties statement said the account holder could manage access to Azure subscriptions and management groups. I could not reconcile it with the other views. This is an unresolved permission-scope observation, not proof of Global Administrator, Owner, User Access Administrator or unrestricted Azure access.

The tenant overview also contained two different device inventory snapshots. The later screenshot displayed 98 devices and 74 stale devices; an earlier screenshot displayed 97 devices and 73 stale devices. Both remain in the evidence register. The discrepancy is unresolved.

## What I learned from the evidence

The most important analytical decision was to keep separate:
- A service's authentication response and the state of a directory object.
- Entra directory roles and Azure resource permissions.
- An inventory entry and the permissions actually granted to an application.
- Device enabled status, management association and compliance state.

Those distinctions prevented me from turning incomplete observations into claims of account deletion, excessive privilege, device compromise or failed offboarding.

## Supporting material

- [Investigation Findings](investigation-findings.md) contains the technical observations and evidence IDs.
- [Evidence Register](evidence-register.md) records each observation's source and limitation.
- [IAM Control Assessment](iam-control-assessment.md) evaluates the control objectives.
- [Risk Register](risk-register.md) records conditional scenarios.
- [Final Assessment Report](final-assessment-report.md) provides the overall conclusions and recommendations.

## Scope

The inspection was self-initiated and was not institutionally authorised. The portal review was read-only. No settings were changed and no further testing of the original environment is planned.

The evidence is retrospective. Original screenshots, raw protocol transcripts, tenant exports, sign-in logs, device policy records and application permission records are not included. No confirmed vulnerability, compromise, excessive privilege, formal control failure, GDPR infringement or NIS2 noncompliance was established.

## CV-ready description

**Identity Lifecycle & Access Governance Assessment | Independent Portfolio Project**

Analysed a post-graduation access discrepancy involving student-facing SSO, university webmail and Microsoft Entra ID. Reviewed supplied read-only directory evidence, distinguished authentication outcomes from directory and Azure permission models, and produced an evidence register, IAM control assessment, conditional risk register and NIST/NIS2/GDPR mapping.
