# Identity Lifecycle and Access Governance Assessment

**Type:** Independent educational portfolio case study  
**Evidence period:** December 2026  
**Control effectiveness:** Not rated

## Executive summary

### Background and objective

The case began with a reported post-graduation discrepancy: the student-facing SSO portal returned an account-not-found response while university webmail reportedly continued accepting the same credentials. A later Microsoft Entra portal screenshot displayed the associated directory account as enabled. The objective was to determine what these observations could support about identity lifecycle and access governance, while keeping unresolved questions explicit.

### Scope and method

The work used user-reported chronology, investigation handoffs, supplied portal screenshots from a limited read-only review and a user-supplied application inventory row. Observations were recorded with evidence IDs, provenance and limitations. The analysis separated authentication outcomes from directory state and distinguished Entra directory roles, Azure RBAC and application permissions.

### Principal observations

- The reported SSO and webmail outcomes differed. An earlier handoff separately reported POP3 authentication after the SSO failure; its raw transcript is unavailable.
- The supplied account profile displayed an enabled Member account with no listed group memberships, application assignments or assigned Entra directory roles. The inspected PIM views displayed no active or eligible role assignments.
- A tenant Properties statement about managing access to Azure subscriptions and management groups could not be reconciled with the other inspected views. Its effective meaning and scope remain unknown.
- Tenant inventory screenshots showed 153 users, 18 groups, 98 devices, 74 stale devices, 98 unmanaged devices and 2 noncompliant devices in the later snapshot. An earlier snapshot showed 97 devices, 73 stale devices, 97 unmanaged devices and 2 noncompliant devices. Both snapshots are retained and their difference is unresolved.
- Two Windows device records were reported enabled, without MDM association and noncompliant. An application inventory entry named “PowerBI to Word” referenced the vendor. Device ownership, application permissions and other relevant context were not assessed.

### Overall conclusion

The evidence supports further questions about cross-service identity lifecycle, permission-scope interpretation, device inventory governance and application ownership. It does not establish the cause of the access discrepancy, effective unrestricted Azure permissions, device compromise, application misconfiguration, a formal control failure or regulatory noncompliance.

### Important limitations

The inspection was self-initiated and was not institutionally authorised. The supplied portal review was read-only. Original screenshots, raw protocol transcripts, tenant exports, sign-in logs, device policy records and application permission records are not included. No further interaction with the original environment is planned.

### Executive assessment

This is an evidence-limited educational case study. Control effectiveness is not rated. The risk register records conditional scenarios and review priorities, not confirmed incidents or severity scores.

## Assessment basis

The inspection was self-initiated and was not institutionally authorised. The supplied portal review was read-only. No settings were changed and no further testing of the original environment is planned.

The evidence consists of user-reported outcomes, investigation handoffs and supplied portal screenshots. Original screenshots, raw protocol transcripts, tenant exports, sign-in logs, device policy records and application permission records are not included.

The [Investigation Findings](investigation-findings.md) contains the technical analysis. The [Evidence Register](evidence-register.md) is the source of record for individual observations and provenance.

## Conclusions by area

| Area | Conclusion |
|---|---|
| Post-graduation access | Different SSO and webmail outcomes, the later enabled Entra account status and the earlier POP3 handoff report warrant a review of service-specific lifecycle dependencies. Cause and retention requirements are unknown. |
| Effective permissions | The inspected account and PIM views did not show assigned Entra directory roles or active/eligible PIM roles. A separate tenant Properties statement about Azure access management remains unexplained. No broad Azure authority is established. |
| Device inventory | Two screenshots show different device totals. Two Windows device records were reported enabled, without MDM association and noncompliant. Definitions, ownership and management context are unavailable. |
| Application governance | The third-party document-integration application inventory entry was observed. Its ownership, permissions, consent, credentials and activity were not assessed. |
| Configuration coverage | Authentication and cross-tenant settings could not be fully reviewed from the available account context. |

## Recommendations for a properly authorised review

1. Compare the approved leaver policy with existing identity and service-specific deprovisioning records.
2. Map identity sources and authentication dependencies for SSO, webmail and legacy services.
3. Reconcile direct, group-derived, directory, application and Azure resource permissions separately.
4. Establish ownership and lifecycle context for device records and enterprise applications.
5. Review self-service settings alongside effective policy behaviour and compensating controls.
6. Preserve relevant identity, authentication and administrative audit records.

These are proposed review activities, not findings that the institution lacks the controls.

## Standards context

The [Regulatory and Standards Mapping](regulatory-and-standards-mapping.md) identifies relevant NIST, NIS2 and GDPR provisions. It is a thematic mapping, not a determination of legal applicability or compliance.

## Final statement

This project demonstrates evidence classification, interpretation of selected Entra portal views and analysis of identity lifecycle and access governance questions. It does not demonstrate professional implementation, a commissioned audit or a penetration test.

No confirmed vulnerability, compromise, excessive privilege, institutional control failure, GDPR infringement or NIS2 noncompliance was established.
