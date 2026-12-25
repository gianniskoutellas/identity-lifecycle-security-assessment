# IAM Control Assessment

## Assessment basis

This assessment evaluates selected identity and access management control objectives against the observations in the [Evidence Register](evidence-register.md). It is not a formal audit, compliance assessment or institutional maturity rating.

The investigation was self-initiated and was not institutionally authorised. The Microsoft portal review was read-only. The original environment is not an active testing target.

### Assessment labels

- **Partially evidenced:** Relevant observations exist, but they do not establish control design or operation.
- **Not assessed:** The available material does not support a judgment.
- **Not established:** A suspected weakness has not been demonstrated.

These labels describe the evidence available for this case, not the institution's overall control maturity. A partially evidenced objective is not automatically a failed control. A not-assessed objective is not evidence that a control is absent.

## Control assessment

| ID | Control objective | Evidence | Assessment | Evidence needed for a stronger conclusion |
|---|---|---|---|---|
| IAM-01 | Coordinate identity lifecycle and leaver deprovisioning across connected services. | UNI-032, UNI-033, UNI-034, UNI-035 | **Partially evidenced.** The student SSO account was reportedly deactivated a few days after the formal degree award. The account holder reports that webmail remained accessible and that the university email was used to register for student benefits. The reason for the different service outcomes and the applicable retention and eligibility rules are unknown. | Approved student leaver and retention procedures, identity-source map, service-specific deprovisioning records for SSO and webmail, benefit-provider eligibility terms and relevant existing authentication records. |
| IAM-02 | Govern account-level directory visibility and assigned permissions according to approved need. | UNI-019, UNI-020, UNI-022 | **Partially evidenced.** The account profile displayed Member and Enabled status, no listed group memberships, application assignments or assigned Entra directory roles. The Administrative units page displayed no administrative units. These views do not establish all effective permissions or access granted through other mechanisms. | Authoritative directory role assignments, group-derived access, delegated permissions, application permissions and relevant access policy records. |
| IAM-03 | Review privileged access and Azure resource permissions at the relevant scopes. | UNI-020, UNI-021, UNI-031 | **Partially evidenced.** The inspected PIM views displayed no active or eligible Entra role assignments, but also displayed a licensing notice. The Azure access-management setting was No, which Microsoft documents as removing the User Access Administrator assignment created through that specific per-user Global Administrator elevation switch. No subscriptions were visible in the selected directory context and the selected-subscription view returned no role assignments. The complete effective Azure permission set was not established. | Authoritative Entra privileged-role records and Azure RBAC assignments at relevant management-group, subscription and resource scopes, including direct, inherited and separately assigned permissions. |
| IAM-04 | Maintain accurate device inventory, ownership and lifecycle records. | UNI-023, UNI-036 | **Partially evidenced.** The 24 and 25 December screenshot sets displayed matching counts of 98 devices, 74 stale devices, 98 unmanaged devices and 2 noncompliant devices. The meanings, thresholds, ownership and policy context of these labels were not established. These values do not demonstrate device compromise or a control failure. | Inventory definitions and timestamps, asset ownership, device activity, management association, compliance policy and approved lifecycle records. |
| IAM-05 | Govern enterprise applications, ownership, permissions and credentials. | UNI-023, UNI-029, UNI-036 | **Not assessed.** One application was displayed in the tenant overview and a user-supplied inventory row identified a third-party document-integration application. Ownership, business purpose, API permissions, consent, credentials and activity were not reviewed. | Application and service principal records, accountable owners, configured API permissions, consent grants, credential metadata and sign-in activity. |
| IAM-06 | Govern user self-service capabilities and their compensating controls. | UNI-027 | **Partially evidenced.** The screenshot records displayed values for application registration, group creation, tenant creation and related settings. Effective behaviour, policy precedence, exceptions and business rationale are unknown. | Effective settings and policy precedence, approved rationale, exception records, application consent controls and group lifecycle governance. |
| IAM-07 | Make authentication and external access controls reviewable. | UNI-025, UNI-026, UNI-028 | **Not assessed.** The inspected account could not access recommendations, authentication methods or cross-tenant settings. External collaboration values were not reliably readable. These are evidence coverage limitations, not evidence of weak or absent controls. | Authorised, appropriately redacted configuration evidence for authentication methods, Conditional Access, external collaboration and cross-tenant policies. |

## Cross-reference to the risk register

| Control objective | Related risk scenario |
|---|---|
| IAM-01: identity lifecycle and leaver deprovisioning | R-01 |
| IAM-02: account-level directory visibility and assigned permissions | R-02 |
| IAM-03: privileged access and Azure resource permissions | R-02 |
| IAM-04: device inventory and lifecycle | R-03 |
| IAM-05: enterprise application governance | R-04 |
| IAM-06: user self-service governance | R-05 |
| IAM-07: authentication and external access reviewability | No risk scenario assigned; current issue is an assessment coverage limitation |

## Cross-cutting observations

**Ownership:** The supplied material does not identify accountable owners for the services, device records or application entry. This is unknown, not proof that ownership is absent.

**Logging:** Raw authentication records, directory audit logs, application sign-in records and configuration exports are not included. This limits independent reconstruction.

**Access reviews and separation of duties:** No evidence was supplied to assess their design, frequency or operation.

## Overall assessment

The strongest control question concerns identity lifecycle coordination after student status ends, including service-specific access and the account holder's subsequent discovery of an accessible Microsoft cloud environment. Account-level directory and privileged-access observations are limited to the portal views available during the review. Device, application and self-service observations identify areas for further examination by an authorised institutional reviewer.

The evidence does not support an overall IAM maturity score, a finding of excessive privilege or a conclusion that a control failed. The evidence requirements above describe what would be needed for a properly authorised assessment; they are not instructions to access or test the original environment.
