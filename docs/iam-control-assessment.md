# IAM Control Assessment

## Assessment basis

This assessment considers the observations in the [Evidence Register](evidence-register.md) and the technical analysis in [Case Study Report](case-study-report.md). It is not a formal audit or compliance rating.

The inspection was self-initiated and was not institutionally authorised. The supplied Entra review was read-only. The original environment is not an active testing target.

### Assessment labels

- **Observed:** A relevant state or response appears in the available evidence.
- **Partially evidenced:** Some evidence exists, but it does not establish control design or operation.
- **Not assessed:** The available material does not support a judgment.
- **Not established:** A suspected weakness has not been demonstrated.

These labels describe the evidence in this case, not the institution's overall control maturity. **Observed** means that a source reports or displays the item; it does not mean the original test was independently reproduced. Provenance and source limitations remain controlling.

The assessment evaluates control objectives, not the institution as a whole. A partially evidenced objective is not automatically a failed control. A not-assessed objective is not evidence that the control is absent.

## Control assessment

| ID | Control objective | Evidence | Assessment | Evidence needed for a stronger conclusion |
|---|---|---|---|---|
| IAM-01 | Coordinate leaver deprovisioning across connected services. | UNI-002, UNI-003, UNI-019, UNI-032, UNI-033 | **Partially evidenced.** SSO reportedly rejected the account while webmail remained accessible; the later Entra screenshot showed the account enabled. The cause and formal retention requirements are unknown. | Approved leaver policy, identity-source map, service-specific deprovisioning records and relevant existing authentication logs. |
| IAM-02 | Govern legacy authentication paths and include them in lifecycle decisions. | UNI-002, UNI-003, UNI-009, UNI-010 | **Partially evidenced.** An earlier handoff reports POP3 authentication after the SSO failure. The raw transcript and identity integration are unavailable. Nonessential mail-server fingerprint details have been excluded from the public evidence register. | Existing service architecture, protocol configuration, supported-version and patch records, plus the original test evidence if lawfully available. |
| IAM-03 | Limit directory visibility and administrative capability to approved need. | UNI-005, UNI-019 to UNI-022, UNI-031 | **Not established.** Inventory visibility was reported. The account's Assigned roles page displayed no Entra directory roles; the Azure access-management setting was displayed as disabled. Microsoft documents the disabled setting as removing the User Access Administrator assignment created through that per-user Global Administrator elevation switch. These views do not establish all other effective permissions or every Azure RBAC scope. | Authoritative directory role, delegated permission, group-derived access, application permission and Azure RBAC records at relevant scopes. |
| IAM-04 | Maintain accurate device ownership and lifecycle records. | UNI-006, UNI-007, UNI-023 | **Partially evidenced.** Two separate snapshots show different device totals. Two Windows records were reported enabled, without MDM association and noncompliant. Definitions, ownership and policy context are unavailable. | Inventory definitions and timestamps, asset ownership, device activity, management association and compliance policy records. |
| IAM-05 | Govern enterprise applications, permissions and credentials. | UNI-017, UNI-029 | **Not assessed.** A third-party document-integration application inventory entry was observed. Ownership, permissions, consent, credentials and activity were not reviewed. | Application and service principal records, owners, configured API permissions, consent grants, credential metadata and sign-in activity. |
| IAM-06 | Govern user self-service capabilities. | UNI-027 | **Partially evidenced.** The screenshot records displayed values for application registration, group creation, tenant creation and related settings. Effective policy behaviour and business rationale are unknown. | Effective settings and policy precedence, approved rationale, exception records, application consent and group lifecycle controls. |
| IAM-07 | Make authentication and external access controls reviewable. | UNI-025, UNI-026, UNI-028 | **Not assessed.** The inspected account could not access recommendations, authentication methods or cross-tenant settings. External collaboration values were not reliably readable. | Authorised, redacted configuration evidence for authentication methods, Conditional Access and cross-tenant policies. |
| IAM-08 | Base permission conclusions on a consistent view of all relevant scopes. | UNI-019 to UNI-022, UNI-031 | **Partially evidenced.** The setting was displayed as disabled, which according to Microsoft's documentation removes the User Access Administrator assignment created through that specific elevation switch. The selected-subscription view returned no assignments. The review did not enumerate every other possible Azure scope or permission source. | Existing authoritative delegation records and scope-specific role assignment evidence. No further access to the original environment is proposed. |

## Link to the risk register

The control objectives connect to the conditional scenarios as follows:

| Control objective | Related risk scenarios |
|---|---|
| IAM-01 and IAM-02: leaver lifecycle and legacy authentication | R-01 |
| IAM-03 and IAM-08: permission scope and least privilege | R-02 |
| IAM-04: device ownership and lifecycle | R-03 |
| IAM-05: application ownership and permissions | R-04 |
| Evidence and event reconstruction | Assessment limitation, not an organisational risk |
| IAM-06: user self-service governance | R-05 |
| IAM-07: authentication and external access reviewability | Assessment limitation, not an organisational risk |

The risk register records potential scenarios. It does not change the evidence status assigned in this assessment.

## Cross-cutting observations

**Ownership:** The supplied material does not identify accountable owners for the services, device records or application entry. This is unknown, not proof that ownership is absent.

**Logging:** Raw authentication transcripts, directory audit logs, application sign-in records and configuration exports are not included. This limits independent reconstruction.

**Access reviews and separation of duties:** No evidence was supplied to assess their design, frequency or operation.

## Overall assessment

The strongest control question concerns cross-service leaver deprovisioning. The permission-scope review remains limited to the available account and selected-subscription views. Device, application and self-service observations identify areas an authorised institutional review could examine.

The evidence does not support an overall IAM maturity score, a finding of excessive privilege or a conclusion that a control failed. The evidence requirements above describe what would be needed for a properly authorised assessment; they are not instructions to access or test the original environment.
