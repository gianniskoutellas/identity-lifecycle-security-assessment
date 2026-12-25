# IAM Risk Register

## Status and method

This register contains conditional organisational risk scenarios that could merit review if validated by an authorised institutional assessment. It does not record confirmed vulnerabilities, incidents or control failures.

The source material consists of retrospective user statements, supplied portal screenshots and a user-supplied application inventory entry. Review priority is a sequencing aid only. Likelihood, impact and residual risk are not scored because the evidence is insufficient. Assessment coverage limitations are documented separately and are not represented as organisational risks. No further interaction with the original environment is planned.

## Conditional risk scenarios

| ID | Scenario to evaluate | Related control objective | Evidence | Potential consequence if confirmed | Current evidence position | Review priority |
|---|---|---|---|---|---|---|
| R-01 | Post-graduation deprovisioning may not have been coordinated consistently across student SSO, webmail and other services associated with the university identity. | IAM-01 | UNI-032 to UNI-035 | Access or eligibility signals could remain available beyond the period intended by applicable policy or service terms. | The student SSO account was reportedly deactivated a few days after formal degree award. The account holder reports continued webmail access and use of the university email address for student-benefit registrations. The identity architecture, retention rules and benefit-provider eligibility terms were not assessed. | 1: Review first |
| R-02 | Account-level directory visibility or permissions may not be fully aligned with the account's intended post-graduation purpose. | IAM-02, IAM-03 | UNI-019 to UNI-022, UNI-031 | Unnecessary disclosure or unauthorised changes could be possible if effective permissions exceed approved need. | The account profile displayed no assigned Entra directory roles or listed group memberships. The inspected PIM views displayed no active or eligible roles but showed a licensing notice. The Azure access-management setting was No, which disables the specific elevation path described by Microsoft. The complete effective permission set at all scopes was not enumerated. | 2: Governance review |
| R-03 | Stale or unmanaged device records may reduce inventory accuracy and weaken lifecycle oversight if their status is not understood and reconciled. | IAM-04 | UNI-023, UNI-036 | Inaccurate asset records could affect access, compliance or incident-response decisions if the records are not current or correctly classified. | The 24 and 25 December screenshot sets displayed matching counts of 98 devices, 74 stale, 98 unmanaged and 2 noncompliant. Definitions, ownership and policy context are unavailable. No compromise or control failure is established. | 2: Governance review |
| R-04 | The enterprise application may lack clear ownership or have permissions that are not proportionate to its purpose. | IAM-05 | UNI-023, UNI-029 | Unnecessary data access or unmanaged application access could result if a weakness is confirmed. | A third-party document-integration application entry was observed. Ownership, permissions, consent and activity were not assessed. | 2: Governance review |
| R-05 | Self-service defaults may permit unmanaged application, group or tenant creation if compensating governance is insufficient. | IAM-06 | UNI-027 | Unowned objects or unnecessary access paths could arise if the settings are not appropriately governed. | Several settings were displayed as enabled or unrestricted. Effective behaviour, policy precedence and compensating controls are unknown. | 2: Governance review |

## Assessment limitations, not organisational risks

The following items constrain this portfolio assessment. They must not be interpreted as evidence that the institution lacks controls:

- Raw authentication records, audit logs and configuration exports were not available in the repository. This limits independent reconstruction; it does not establish an institutional logging deficiency.
- Authentication methods, recommendations and cross-tenant settings were inaccessible or unreadable from the inspected account context. This is a coverage limitation, not evidence of weak configuration.
- The selected Azure subscription view returned no assignments and no subscriptions were visible in the selected directory context. This does not constitute a complete review of every Azure RBAC scope or permission source.
- The two dated screenshot sets provide matching point-in-time values without the definitions, thresholds or ownership context needed to interpret the device labels fully.

## Review priorities

- **R-01:** In an authorised institutional review, compare the approved student leaver process with service-specific deprovisioning records and the formal student-status timeline. Establish the rules governing webmail retention and any services that accept the university email address.
- **R-02:** Review authoritative directory, delegated and Azure RBAC permissions at relevant scopes. The account profile and the No elevation setting do not establish the complete effective permission set.
- **R-03 to R-05:** Review only with relevant ownership, configuration, policy and business-purpose evidence.

## General control themes

Potential treatments include coordinated student leaver procedures, documented identity-source dependencies, least-privilege reviews, device ownership and lifecycle reconciliation, application ownership and permission reviews, and governance of user self-service capabilities. These are general practices, not claims that the institution lacks them.

## Use of priorities

Priority 1 and Priority 2 are sequencing labels for review attention only. They are not likelihood, impact, severity or residual-risk ratings. No likelihood, impact or residual-risk values have been assigned. A change in status requires new evidence and a clear explanation of what it establishes.
