# IAM Risk Register

## Status

This register identifies scenarios that could matter if confirmed. It does not record confirmed vulnerabilities, incidents or institutional control failures.

**Basis:** Retrospective user reports, handoff summaries and supplied portal screenshots.  
**Rating:** Review priority only. Likelihood, impact and residual risk are not scored because the evidence is insufficient.  
**Boundary:** No further interaction with the original environment is planned.

## Register

| ID | Scenario to evaluate | Related control objective | Evidence | Potential consequence if confirmed | Current evidence position | Priority |
|---|---|---|---|---|---|---|
| R-01 | Leaver deprovisioning may not have been applied consistently across SSO, webmail and the associated directory identity. | IAM-01, IAM-02 | UNI-002, UNI-003, UNI-019, UNI-032, UNI-033 | Access could remain available beyond the authorised eligibility period, depending on policy and service design. | Different service outcomes and an enabled account are reported. Architecture, retention rules and cause are unknown. | **1: Resolve first** |
| R-02 | Directory information or administrative functions may be available beyond the account's intended need. | IAM-03, IAM-08 | UNI-005, UNI-019 to UNI-022 | Unnecessary disclosure or unauthorised changes, depending on effective permissions. | Inventory visibility was reported; excessive access was not established. | **2: Governance review** |
| R-03 | Stale or unmanaged device records may weaken inventory accuracy and lifecycle oversight. | IAM-04 | UNI-006, UNI-007, UNI-023 | Inaccurate asset records or unreliable access and compliance decisions. | Two snapshots differ. Definitions, ownership and policy context are unavailable. No compromise is established. | **2: Governance review** |
| R-04 | The enterprise application may lack clear ownership or have permissions that are not proportionate to its purpose. | IAM-05 | UNI-017, UNI-029 | Unnecessary data access or unmanaged application access, if a weakness exists. | The inventory entry is known; permissions, owners, consent and activity were not assessed. | **2: Governance review** |
| R-05 | Identity and access events may be difficult to reconstruct if suitable logs or evidence are unavailable. | Evidence and logging limitations | Evidence limitations recorded throughout the register | Delayed or inconclusive incident investigation. | Raw logs and transcripts are absent from this portfolio. This does not establish an institutional logging deficiency. | **2: Assessment limitation** |
| R-06 | Self-service defaults may permit unmanaged application, group or tenant creation if compensating governance is insufficient. | IAM-06 | UNI-027 | Unowned objects or unnecessary access paths, if the scenario is confirmed. | Several settings were displayed as enabled or unrestricted. Effective behaviour and compensating controls are unknown. | **2: Governance review** |
| R-07 | Authentication and cross-tenant controls could not be evaluated from the available account context. | IAM-07 | UNI-025, UNI-026, UNI-028 | A material control area could be omitted from an assessment. | The relevant views were inaccessible or unreadable. This is not evidence of weak configuration. | **2: Assessment limitation** |
| R-08 | The tenant Properties statement may be misread as proof of effective Azure permissions. | IAM-03, IAM-08 | UNI-019 to UNI-022, UNI-031 | Incorrect conclusions about the account's actual authority. | The statement conflicts with the other views available; its meaning and scope remain unknown. | **1: Resolve first** |

## Review priorities

- **R-01:** In an authorised institutional review, compare the approved leaver process with existing service-specific deprovisioning records.
- **R-08:** Reconcile the tenant Properties statement against authoritative delegation and scope records. Do not infer permissions from the label alone.
- **R-02 to R-07:** Review only with the relevant ownership, configuration and policy evidence. The current material does not establish a deficiency.

## General control themes

Potential control treatments include coordinated leaver procedures, documented identity-source dependencies, least-privilege reviews, device ownership and lifecycle reconciliation, application ownership and permission reviews, and retention of identity audit evidence. These are general practices, not claims that the institution lacks them.

## Use of priorities

Priority 1 and Priority 2 are sequencing labels for review attention only. They are not likelihood, impact, severity or residual-risk ratings. R-01 and R-08 are listed first because they concern the central lifecycle question and the unresolved permission-scope statement, not because harm has been demonstrated.

## Limitations

The entries are conditional scenarios. Priorities are not severity ratings. No likelihood, impact or residual-risk values have been assigned. A change in status requires new evidence and a clear explanation of what it establishes.
