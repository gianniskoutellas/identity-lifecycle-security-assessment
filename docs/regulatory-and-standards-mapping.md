# Regulatory and Standards Mapping

## Purpose and limits

This document maps selected observations to relevant control and legal references. It is not a compliance assessment or legal opinion.

A thematic relationship does not establish that a control was implemented or failed. The project does not determine whether the university or a particular service is within NIS2 scope, nor does it assess the applicability of specific GDPR duties to a defined processing activity.

## NIST Cybersecurity Framework 2.0

| CSF 2.0 category | Case relevance |
|---|---|
| ID.AM, Asset Management | Tenant device and application inventory observations: UNI-006, UNI-007, UNI-017 and UNI-023. |
| PR.AA, Identity Management, Authentication and Access Control | Reported service authentication outcomes, account state, role visibility and user settings: UNI-002, UNI-003, UNI-005, UNI-019 to UNI-022, UNI-027 and UNI-028. |
| DE.CM, Continuous Monitoring | Relevant to the types of identity and service logs that would support reconstruction. Their absence from this portfolio does not establish an organisational monitoring gap. |
| GV.PO, Policy | Relevant to leaver processes and self-service governance. No institutional policy was supplied. |
| GV.RR, Roles, Responsibilities and Authorities | Relevant to ownership of identity services, groups and applications. Ownership was not established. |

CSF categories organise the discussion. They are not a certification or maturity rating.

## NIST SP 800-53 Rev. 5

The following controls are useful reference points. The current NIST catalogue is SP 800-53 Release 5.2.0 (published 27 August 2025). They are not asserted as a selected baseline for the university. The listed control identifiers and their current statements should be checked against the NIST Cybersecurity and Privacy Reference Tool when the work is reused.

| Control | Relevance |
|---|---|
| AC-2, Account Management | Provisioning, modification, disabling and removal of accounts. |
| AC-3, Access Enforcement | Enforcement of approved access decisions. |
| AC-6, Least Privilege | Limiting access to the minimum necessary functions and resources. |
| IA-2, Identification and Authentication | Authentication of organisational users. |
| IA-5, Authenticator Management | Management of authenticators and credentials. |
| AU-2, Event Logging | Defining events for which logging is required. |
| CM-8, System Component Inventory | Maintaining system component inventories. |
| PS-4, Personnel Termination | Primarily addresses personnel termination in an employment context. It is not directly mapped to the end of student status in this case. |
| SA-9, External System Services | Defining and monitoring security requirements for external services, where applicable. |

The cited control identifiers should be read with their control statements and applicable enhancements in the NIST publication. This project does not assess control implementation.

### Case-to-control crosswalk

| Case topic | Relevant NIST SP 800-53 controls | Evidence references | Interpretation boundary |
|---|---|---|---|
| Student identity lifecycle across SSO, webmail and reported legacy mail access | AC-2, IA-2, IA-5 | UNI-002, UNI-003, UNI-019, UNI-032, UNI-033 | AC-2 is the more direct account-lifecycle reference. IA-5 may be relevant where service-specific authenticators or credentials are involved. PS-4 is not treated as a direct student-status control mapping. The observations do not establish the applicable retention rule or a failed lifecycle process. |
| Role visibility and Azure RBAC review limitations | AC-2, AC-3, AC-6 | UNI-005, UNI-019 to UNI-022, UNI-031 | Microsoft documents this switch as a per-user Global Administrator elevation path: setting it to Yes assigns User Access Administrator at Azure RBAC root scope (/), while setting it to No removes that elevation assignment. The supplied screenshot showed No. This does not exclude other direct, inherited or separately assigned Azure RBAC permissions. |
| Device inventory and lifecycle | CM-8, AC-2 | UNI-006, UNI-007, UNI-023 | The two snapshots and device labels require context; they do not establish compromise or control failure. |
| Enterprise application inventory | AC-2, AC-3, AC-6, SA-9 where applicable | UNI-017, UNI-029 | The inventory entry does not establish ownership, permissions or external-service risk. |
| Identity event reconstruction | AU-2 | Evidence limitations across the register | Missing source logs from this portfolio are an evidence limitation, not proof that institutional logging is absent. |
| User self-service settings | AC-2, AC-6 | UNI-027 | Displayed settings do not establish effective behaviour, policy precedence or absence of compensating controls. |

The crosswalk identifies analytical relevance only. It is not a control test, implementation statement or compliance result.

## NIS2 Directive (EU) 2022/2555

Article 21(2) is relevant at a thematic level:
- **Article 21(2)(a):** policies on risk analysis and information system security.
- **Article 21(2)(f):** policies and procedures to assess the effectiveness of cybersecurity risk-management measures.
- **Article 21(2)(i):** human resources security, access control policies and asset management.

The reported post-graduation access outcomes relate thematically to access control and identity lifecycle governance. The human-resources security element is not treated as a direct finding from the end of student status. Device and application inventory observations relate to asset management. The available evidence is insufficient to evaluate the institution's measures.

Greek Law 5160/2024 transposes NIS2 into Greek law. The project does not establish whether the university is an essential or important entity, whether a particular service is in scope or whether any legal duty was breached.

## GDPR

| Provision | Possible analytical connection | Limit |
|---|---|---|
| Article 5(1)(c), data minimisation | Whether personal data visible through directory access is limited to what is necessary. | Exact attributes, purpose and effective access are unknown. |
| Article 5(1)(d), accuracy | Accuracy and currency of identity or device records where they contain personal data. | Underlying records and metric definitions were not available. |
| Article 25, data protection by design and by default | Design of access and visibility settings in processing activities. | Effective configuration and processing context were not assessed. |
| Article 32, security of processing | Appropriate technical and organisational security measures. | The observations do not establish an Article 32 deficiency. |

The project does not determine controller or processor roles for a specific activity, establish a personal data breach or conclude that GDPR was infringed.

## Microsoft technical references

- Microsoft Learn, [Elevate access to manage all Azure subscriptions and management groups](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin). The setting is per-user; enabling it as a Global Administrator assigns User Access Administrator at root scope (`/`), while setting it to No removes that elevation assignment. This explains the meaning of the observed toggle only; it does not establish other role assignments.
- Microsoft Learn, [Microsoft Entra licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing). Microsoft documents the licensing requirements for PIM, including Microsoft Entra ID P2 or Microsoft Entra ID Governance. The licensing notice in the supplied portal screenshot is recorded as an observation, not an independent tenant licensing audit.
- Microsoft Learn, [Azure roles, Microsoft Entra roles, and classic subscription administrator roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles). Azure RBAC and Microsoft Entra directory role assignments are separate authorization systems by default.

## References

1. NIST, [Cybersecurity Framework (CSF) 2.0](https://doi.org/10.6028/NIST.CSWP.29), NIST CSWP 29 (2024). See the CSF Core for category and subcategory definitions.
2. NIST, [Security and Privacy Controls for Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), SP 800-53 Release 5.2.0. NIST announced the release on 27 August 2025; the control catalogue and publication notes are available from the landing page.
3. European Parliament and Council, [Directive (EU) 2022/2555 (NIS2)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng), particularly Article 21.
4. Hellenic Republic, [Law 5160/2024, Government Gazette A' 195/27.11.2024](https://adae.gov.gr/images/nomothetiko-plaisio/N.5160-2024.pdf), transposing Directive (EU) 2022/2555.
5. European Parliament and Council, [Regulation (EU) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng), particularly Articles 5, 25 and 32.

The mapping identifies why the observations may be relevant. It does not convert them into confirmed control deficiencies or legal violations.
