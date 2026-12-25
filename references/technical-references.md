# Technical and Regulatory References

**Reference check:** 25 December 2026

This catalogue lists the primary public sources used to interpret the observations and prepare the thematic control mapping. It does not imply that any framework or legal regime applies to the university or that a control has been implemented or breached.

## Microsoft identity and Azure authorization

1. Microsoft Learn, [Elevate access to manage all Azure subscriptions and management groups](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin). This describes the per-user Global Administrator elevation switch in Microsoft Entra Properties. Setting it to Yes assigns User Access Administrator at Azure RBAC root scope (/); setting it to No removes the assignment created through that switch. It does not enumerate other direct, inherited or separately assigned Azure RBAC permissions.
2. Microsoft Learn, [Azure roles, Microsoft Entra roles, and classic subscription administrator roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles). This explains the distinction between Azure RBAC and Microsoft Entra directory role systems.
3. Microsoft Learn, [Microsoft Entra licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing). This describes Microsoft Entra product licensing, including the requirement for Microsoft Entra ID P2 or Microsoft Entra ID Governance for Privileged Identity Management. The portal licensing notice recorded in the evidence register is a screenshot observation, not an independent tenant licensing audit.
4. Microsoft Learn, [Assign Microsoft Entra roles in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-add-role-to-user). This describes active and eligible role assignments and their distinction.

## NIST standards

5. NIST, [Cybersecurity Framework (CSF) 2.0](https://doi.org/10.6028/NIST.CSWP.29), NIST CSWP 29 (26 February 2024).
6. NIST, [Security and Privacy Controls for Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), SP 800-53 Rev. 5. NIST issued Release 5.2.0 on 27 August 2025. The release updated selected controls and discussion material; it did not replace the entire Rev. 5 catalogue.
7. NIST, [Release 5.2.0 announcement](https://csrc.nist.gov/News/2025/nist-releases-revision-to-sp-800-53-controls), 27 August 2025.

## European Union and Greek legal references

8. European Parliament and Council, [Directive (EU) 2022/2555 (NIS2)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng), particularly Article 21.
9. Hellenic Republic, [Law 5160/2024, Government Gazette A' 195/27.11.2024](https://adae.gov.gr/images/nomothetiko-plaisio/N.5160-2024.pdf), transposing Directive (EU) 2022/2555.
10. European Parliament and Council, [Regulation (EU) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng), particularly Articles 5, 25 and 32.

## Interpretation notes

- The standards and legal instruments are analytical reference points, not a selected institutional baseline or a compliance determination.
- NIST SP 800-53 control identifiers should be read with their current control statements and applicable enhancements in the NIST Cybersecurity and Privacy Reference Tool.
- Microsoft documentation explains product behaviour. It does not independently verify the university tenant's configuration or the account's effective permissions.
- The case study is not a legal opinion and does not determine NIS2 entity scope, GDPR controller/processor roles or infringement.
