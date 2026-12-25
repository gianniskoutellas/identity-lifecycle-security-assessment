# IAM Risk Register

## Status and method

This register contains conditional organisational risk scenarios that could matter if validated by an authorised review. It does not record confirmed vulnerabilities, incidents or control failures.

The source material consists of retrospective user reports, handoff summaries and supplied portal screenshots. Review priority is a sequencing aid only. Likelihood, impact and residual risk are not scored because the evidence is insufficient.

Assessment coverage limitations are documented separately and are not represented as organisational risks. No further interaction with the original environment is planned.

## Conditional risk scenarios

| ID | Scenario to evaluate | Related control objective | Evidence | Potential consequence if confirmed | Current evidence position | Review priority |
|---|---|---|---|---|---|---|
| R-01 | Leaver deprovisioning may not have been applied consistently across student-facing SSO, webmail and the associated directory identity. | IAM-01 | UNI-019, UNI-032, UNI-033 | Access could remain available beyond the authorised eligibility period, depending on policy and service design. | The student SSO account was reportedly deactivated at formal degree award and a later SSO login returned account not found. The account holder reported that university webmail continued to accept the same credentials and remained functional. A later Entra screenshot displayed the associated account as enabled. The identity architecture, retention rules and cause are unknown. | 1: Review first |
| R-02 | Directory information or administrative functions may be available beyond the account's intended need. | IAM-03, IAM-08 | UNI-019 to UNI-022, UNI-031 | Unnecessary disclosure or unauthorised changes, depending on effective permissions. | Inventory visibility was reported. The account's Assigned roles page displayed no Entra directory roles. The Azure access-management setting was displayed as No, which Microsoft documents as removing the User Access Administrator assignment created through that specific per-user elevation switch. Other effective permissions at all scopes were not enumerated. | 2: Governance review |
| R-03 | Stale or unmanaged device records may weaken inventory accuracy and lifecycle oversight. | IAM-04 | UNI-023 | Inaccurate asset records or unreliable access and compliance decisions. | The latest snapshot displayed 98 devices, 74 stale, 98 unmanaged and 2 noncompliant. Definitions, ownership and policy context are unavailable. No compromise is established. | 2: Governance review |
| R-04 | The enterprise application may lack clear ownership or have permissions that are not proportionate to its purpose. | IAM-05 | UNI-023, UNI-029 | Unnecessary data access or unmanaged application access, if a weakness exists. | A third-party document-integration application entry was observed. Ownership, permissions, consent and activity were not assessed. | 2: Governance review |
| R-05 | Self-service defaults may permit unmanaged application, group or tenant creation if compensating governance is insufficient. | IAM-06 | UNI-027 | Unowned objects or unnecessary access paths, if the scenario is confirmed. | Several settings were displayed as enabled or unrestricted. Effective behaviour, policy precedence and compensating controls are unknown. | 2: Governance review |

## Assessment limitations, not organisational risks

The following items constrain this portfolio assessment. They must not be interpreted as evidence that the institution lacks controls:

- Raw authentication logs, protocol transcripts and configuration exports were not available in the repository. This limits independent reconstruction; it does not establish an institutional logging deficiency.
- Authentication methods, recommendations and cross-tenant settings were inaccessible or unreadable from the inspected account context. This is a coverage limitation, not evidence of weak configuration.
- The tenant overview contains two device snapshots with differing counts. The cause of the difference is unknown.
- The selected Azure subscription view returned no assignments and no subscriptions were visible. This does not constitute a complete review of every Azure RBAC scope or permission source.

## Review priorities

- **R-01:** In an authorised institutional review, compare the approved leaver process with existing service-specific deprovisioning records and the formal student-status timeline.
- **R-02:** Review authoritative directory, delegated and Azure RBAC permissions at relevant scopes. The No setting alone does not establish the complete effective permission set.
- **R-03 to R-05:** Review only with the relevant ownership, configuration, policy and business-purpose evidence.

## General control themes

Potential control treatments include coordinated leaver procedures, documented identity-source dependencies, least-privilege reviews, device ownership and lifecycle reconciliation, application ownership and permission reviews, and governance of user self-service capabilities. These are general practices, not claims that the institution lacks them.

## Use of priorities

Priority 1 and Priority 2 are sequencing labels for review attention only. They are not likelihood, impact, severity or residual-risk ratings. No likelihood, impact or residual-risk values have been assigned. A change in status requires new evidence and a clear explanation of what it establishes.
