# Evidence Register

## 1. Purpose

This register records retrospective observations relevant to identity lifecycle and access governance. It is based on user-confirmed chronology and Microsoft Entra portal screenshots supplied for a limited read-only review. It distinguishes screenshot transcriptions from user statements and records the limitations of each source.

The repository does not contain the original screenshots or tenant exports. The observations have not been independently reproduced and must not be presented as a complete tenant audit.

## 2. Classification and provenance

- **Recorded Observation:** A value, status or event reported by the account holder or displayed in supplied source material. It is not necessarily independently reproduced.
- **Portal screenshot transcription:** A value or access result transcribed from a supplied portal screenshot. It is not an exported configuration record.
- **User-confirmed statement:** A fact explicitly confirmed by the account holder.
- **Not independently verified:** The underlying raw artefact is not included in this repository.

## 3. Entra portal observations supplied on 24 December 2026

| ID | Area | Observation | Classification | Provenance / verification | Evidential limitation |
|---|---|---|---|---|---|
| UNI-019 | Account access baseline | The account profile displayed Member and Enabled status, zero group memberships, zero application assignments, zero assigned directory roles and one assigned license. The license detail showed Microsoft Fabric (Free). | Recorded Observation | Portal screenshot transcription supplied 24 Dec 2026 | This is a point-in-time view of the account profile. It does not establish all effective permissions, application-level access or permissions granted outside the displayed profile. |
| UNI-020 | Entra role governance | The account's PIM My roles pages displayed no eligible and no active Microsoft Entra role assignments. The account's Assigned roles page displayed no directory roles. | Recorded Observation | Portal screenshot transcription supplied 24 Dec 2026 | PIM displayed a licensing notice requiring Entra ID P2 or Entra ID Governance. The screenshots do not prove that every possible role assignment or permission source was enumerated. |
| UNI-021 | Azure resource access | The portal showed zero visible subscriptions in the selected directory. The account's Azure role assignments view returned “No role assignments found for the selected subscription.” | Recorded Observation | Portal screenshot transcription supplied 24 Dec 2026 | The result applies to the selected subscription context. With no visible subscriptions, it does not establish absence of assignments at every possible Azure scope. |
| UNI-022 | Administrative units | The Administrative units page displayed “No administrative units found.” | Recorded Observation | Portal screenshot transcription supplied 24 Dec 2026 | This establishes what was returned in the account's portal view, not a separately exported tenant inventory. |
| UNI-023 | Tenant overview | The overview displayed 153 users, 18 groups, 98 devices and one application. A device overview displayed 74 stale devices, 98 unmanaged devices and 2 noncompliant devices. The overview displayed Microsoft Entra ID Basic for EDU as the tenant license. Microsoft Entra Connect was shown as not enabled, with sync never run. | Recorded Observation | Portal screenshot transcription supplied 24 Dec 2026 | These are point-in-time portal values transcribed from the 24 December 2026 screenshot. They are not independently verified or current measurements. |
| UNI-024 | Tenant properties | The Properties page displayed tenant country/region as Greece and primary data location as “EU Model Clause compliant datacenters”. Technical contact, global privacy contact and privacy statement URL fields appeared blank. | Recorded Observation | Portal screenshot transcription supplied 24 Dec 2026 | Portal labels and blank fields do not establish the underlying contractual data residency position, absence of contacts elsewhere or a privacy governance deficiency. |
| UNI-025 | Tenant recommendations | The Recommendations page denied access and stated that one of several privileged Entra roles was required to view the data. | Recorded Observation | Portal screenshot transcription supplied 24 Dec 2026 | Recommendations and their status were not visible. No conclusion about the presence or absence of recommendations is supported. |
| UNI-026 | External identity governance | The External collaboration settings page displayed guest access, guest invitation, self-service sign-up, external user leave and domain collaboration settings. The controls appeared unavailable or disabled in the screenshot. A separate attempt to open Cross-tenant access settings returned an insufficient-permissions message. | Recorded Observation | Portal screenshot transcription and user-reported access result supplied 24 Dec 2026 | The selected values on the external collaboration page are not sufficiently legible to transcribe reliably. Cross-tenant configuration was not assessed. |
| UNI-027 | Default user settings | The User settings page displayed application registration enabled, agent identity blueprint registration enabled, non-admin tenant creation restriction disabled, user security group creation enabled, limited guest directory access selected, Entra admin center access restriction disabled, LinkedIn account connections enabled and keep users signed in enabled. | Recorded Observation | Portal screenshot transcription supplied 24 Dec 2026 | The screenshot is a point-in-time configuration view. Effective behaviour, policy precedence, exceptions and business justification were not tested. No settings were changed. |
| UNI-028 | Authentication governance | An attempt to access Authentication methods returned error 401 with “Insufficient privileges to complete the operation.” | Recorded Observation | Portal error text supplied 24 Dec 2026 | Authentication method configuration was inaccessible. The error does not establish which methods are enabled or disabled. |
| UNI-029 | Enterprise application inventory | A user-supplied inventory row identified a third-party document-integration application. The application name, vendor, creation date and object identifiers are omitted. | Recorded Observation | User-supplied table entry, 24 Dec 2026 | The entry does not establish publisher verification, ownership, permissions, consent grants, credentials, assignments, sign-in activity or current business use. |
| UNI-030 | Authorisation context | The inspection was self-initiated. | Recorded Observation | User statement, 25 December 2026 | The inspection was not institutionally authorised. |
| UNI-031 | Azure access-management setting | The Microsoft Entra Properties page showed the “Access management for Azure resources” setting as No. | Recorded Observation | Tenant Properties screenshot supplied 24 Dec 2026; setting state clarified by account holder on 25 Dec 2026 | This records the displayed setting state. It does not establish the complete set of Azure RBAC assignments or permissions at every scope, nor does it prove the absence of other permission paths. |




## 4. Identity lifecycle chronology

| ID | Area | Observation | Classification | Provenance / verification | Evidential limitation |
|---|---|---|---|---|---|
| UNI-032 | Identity lifecycle chronology | The account holder completed the MSc academic requirements and received the thesis grade and an MSc completion document in February 2026. The formal degree award took place in June 2026, when the university requested return of the student ID and deactivated the student SSO account. Approximately one month after formal degree conferral, a later login attempt to the university SSO portal returned an account-not-found message. The administrative action in June and the later portal response are separate events. | Recorded Observation | User recollection supplied 25 Dec 2026 | Exact dates, the portal response capture and the university's internal account status record are unavailable. The response does not prove that the identity was purged from every university service. |
| UNI-033 | Webmail access after SSO deactivation | After the SSO login failure, the account holder continued to access university webmail using the same credentials. The account holder reported that webmail remained functional for reading messages, opening attachments, sending and receiving mail. | Recorded Observation | User recollection supplied 25 Dec 2026 | No raw login/session logs or original webmail screenshots are included. The observation does not identify the identity store or authentication mechanism used by webmail, establish the university's retention policy or prove a control failure. |

## 5. Evidence handling and limitations

- These records are retrospective summaries and screenshot transcriptions, not independently reproduced tests.
- UNI-023 is the sole authoritative tenant inventory snapshot used by this assessment. Earlier inventory figures are excluded.
- Do not infer effective permissions beyond the specific account and portal views recorded.
- Do not conflate Entra directory roles, Azure RBAC, application permissions or device status categories.
- Do not infer compromise or control failure from stale, unmanaged or noncompliant device labels.
- Account, tenant and object identifiers and personal data are excluded from this public register.

## 6. Register status

This register covers identity lifecycle and service-access observations, Microsoft Entra account and tenant observations, privileged access visibility, device governance, application inventory and relevant tenant configuration. UNI-033 preserves only the high-level reported webmail access outcome; detailed mail-service investigation records and technical configuration are excluded. 