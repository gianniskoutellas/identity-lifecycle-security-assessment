# Regulatory and Standards Mapping

## Purpose and limits

This document identifies thematic relationships between the investigation and selected cybersecurity standards and legal provisions. It is not a compliance assessment or legal opinion.

The case concerns post-graduation identity lifecycle, service-specific access and observations from a limited review of a university-associated Microsoft cloud environment. A thematic relationship does not establish that a control was implemented or failed. The project does not determine whether the university or a particular service is within NIS2 scope, nor does it assess the applicability of specific GDPR duties to a defined processing activity.

## NIST Cybersecurity Framework 2.0

| CSF 2.0 category | Case relevance |
|---|---|
| ID.AM, Asset Management | The tenant device and application inventory observations may inform asset governance review: UNI-023, UNI-029 and UNI-036. |
| PR.AA, Identity Management, Authentication and Access Control | The post-graduation access sequence, account state, role visibility and user settings are relevant to identity and access governance: UNI-019 to UNI-022 and UNI-027 to UNI-035. |
| DE.CM, Continuous Monitoring | Identity, authentication and service logs would help reconstruct service access and account lifecycle events. Their absence from this portfolio does not establish an organisational monitoring gap. |
| GV.PO, Policy | Relevant to student leaver procedures, service retention and self-service governance. No institutional policy was supplied. |
| GV.RR, Roles, Responsibilities and Authorities | Relevant to ownership of identity services, groups and applications. Ownership was not established. |

CSF categories organise the discussion. They are not a certification or maturity rating.

## NIST SP 800-53 Rev. 5

The following controls are useful reference points. They are not asserted as a selected baseline for the university. The current NIST publication and applicable control enhancements should be consulted when the work is reused.

| Control | Relevance to this case |
|---|---|
| AC-2, Account Management | Provisioning, modification, disabling and removal of accounts, including the coordination of account lifecycle across services. |
| AC-3, Access Enforcement | Enforcement of approved access decisions. |
| AC-6, Least Privilege | Limiting access to the minimum necessary functions and resources. |
| IA-2, Identification and Authentication | Authentication of organisational users and the distinction between service authentication outcomes. |
| IA-5, Authenticator Management | Management of authenticators and credentials. |
| AU-2, Event Logging | Defining events for which logging is required and supporting reconstruction of identity and service access events. |
| CM-8, System Component Inventory | Maintaining system component inventories. |
| PS-4, Personnel Termination | Primarily addresses personnel termination in an employment context. It is not directly mapped to the end of student status in this case. |
| SA-9, External System Services | Defining and monitoring security requirements for external services, where applicable. |

### Case-to-control crosswalk

| Case topic | Relevant NIST SP 800-53 controls | Evidence references | Interpretation boundary |
|---|---|---|---|
| Post-graduation identity lifecycle and service access | AC-2, IA-2, IA-5 | UNI-032 to UNI-035 | The reported SSO deactivation, continued webmail access and student-benefit registrations do not establish the applicable retention rules, identity architecture or a failed lifecycle process. |
| Account roles, directory visibility and Azure RBAC review | AC-2, AC-3, AC-6 | UNI-019 to UNI-022, UNI-031 | Portal observations are limited to the account and views inspected. They do not enumerate every permission source or Azure scope. |
| Device inventory and lifecycle | CM-8, AC-2 | UNI-023, UNI-036 | The point-in-time device labels require definitions and context; they do not establish compromise or control failure. |
| Enterprise application inventory | AC-2, AC-3, AC-6, SA-9 where applicable | UNI-029 | The inventory entry does not establish ownership, permissions or external-service risk. |
| Identity event reconstruction | AU-2 | UNI-032 to UNI-035 and evidence limitations across the register | Missing source logs from this portfolio are an evidence limitation, not proof that institutional logging is absent. |
| User self-service settings | AC-2, AC-6 | UNI-027 | Displayed settings do not establish effective behaviour, policy precedence or absence of compensating controls. |

The crosswalk identifies analytical relevance only. It is not a control test, implementation statement or compliance result.

## NIS2 Directive (EU) 2022/2555

Article 21(2) is relevant at a thematic level:
- **Article 21(2)(a):** policies on risk analysis and information system security.
- **Article 21(2)(f):** policies and procedures to assess the effectiveness of cybersecurity risk-management measures.
- **Article 21(2)(i):** human resources security, access control policies and asset management.

The reported post-graduation SSO and webmail access outcomes relate thematically to access control and identity lifecycle governance. The student-benefit registration context raises a separate question about how institutional email addresses are treated by external services; it does not establish a NIS2 issue. The human-resources security element is not treated as a direct finding from the end of student status. Device and application inventory observations relate to asset management. The available evidence is insufficient to evaluate the institution's measures.

Greek Law 5160/2024 transposes NIS2 into Greek law. The project does not establish whether the university is an essential or important entity, whether a particular service is in scope or whether any legal duty was breached.

## GDPR

| Provision | Possible analytical connection | Limit |
|---|---|---|
| Article 5(1)(c), data minimisation | Whether personal data visible through directory access is limited to what is necessary. | Exact attributes, purpose and effective access are unknown. |
| Article 5(1)(d), accuracy | Accuracy and currency of identity or device records where they contain personal data. | Underlying records and metric definitions were not available. |
| Article 25, data protection by design and by default | Design of access and visibility settings in processing activities. | Effective configuration and processing context were not assessed. |
| Article 32, security of processing | Appropriate technical and organisational security measures. | The observations do not establish an Article 32 deficiency. |

The project does not determine controller or processor roles for a specific activity, establish a personal data breach or conclude that GDPR was infringed.

## References

The primary Microsoft, NIST, EU and Greek legal sources are catalogued in [Technical and Regulatory References](../references/technical-references.md). The catalogue records the scope and interpretation limits of each source.

The mapping identifies why the observations may be relevant. It does not convert them into confirmed control deficiencies or legal violations.
