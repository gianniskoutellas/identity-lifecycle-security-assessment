# Evidence Register

## 1. Purpose

This register records retrospective observations from investigation handoffs dated 19 and 23 December 2026, user clarifications, supplementary mail-client observations supplied on 25 December 2026 and Microsoft Entra portal screenshots supplied during a read-only review on 24 December 2026. It distinguishes user-confirmed statements, screenshot-transcribed configuration, handoff summaries, interpretation and unresolved hypotheses.

The repository has not independently reproduced the original tests. The evidence records below are retrospective summaries, not a substitute for the original screenshots, protocol transcripts or raw exports. No identifying account, tenant, host or infrastructure details are included.

## 2. Classification and provenance

### Classification

- **Recorded Observation:** A source reports that an event or state was observed, or a supplied screenshot displays a value or status. The label records the observation in this register; it does not mean the underlying event was independently reproduced or the source artefact is available in this repository.
- **Potential Security Issue:** An observation that may indicate a weakness but requires further evidence. This is a review flag, not a confirmed vulnerability or control failure.
- **Unverified Hypothesis:** A possible explanation that has not been established and must not be presented as a finding.
- **Not Reproducible:** A test that was attempted but could not be reproduced under documented conditions. This does not establish that the reported result was false.
- **Lab Result:** Reserved for results from a separately documented lab exercise. No lab results are included in this retrospective case study.
- **Scope History:** An operational event recorded for transparency. It is not a security finding.

### Provenance labels

Provenance describes where a record came from. Classification describes how the record is treated in the analysis. Neither label is a numerical confidence score. Where the raw artefact is unavailable, the limitation must remain visible even when the account holder confirms the recollection.

- **Handoff summary:** Information recorded in the supplied investigation handoff, rather than a raw artefact reviewed in this repository.
- **Screenshot transcription:** A value or status transcribed from a screenshot described in the handoff.
- **User-confirmed statement:** A fact explicitly confirmed by the account holder.
- **Local archive report:** A result described from a locally retained copy or import. The underlying artefact is not included in this repository.
- **Configuration note:** A configuration detail reported in the handoff. It does not prove a successful connection or operation.
- **Portal screenshot transcription:** A value or access result visible in a portal screenshot supplied in the conversation. It is not an exported configuration record or independent tenant-side validation.
- **Not independently verified:** The original source artefact or raw output is unavailable for independent review in this repository.

## 3. Initial records

The classification **Recorded Observation** is deliberately source-neutral. The provenance and limitation columns determine whether a row is based on a screenshot transcription, handoff summary, user recollection, configuration note or local archive report. Readers should not interpret the classification as independent verification.

| ID | Area | Observation | Classification | Provenance / verification | Evidential limitation |
|---|---|---|---|---|---|
| UNI-001 | Supplementary mail-service observation | The webmail interface displayed 28 Inbox messages while an authenticated POP3 status response reportedly reported one visible message. | Recorded Observation | Handoff summary, subsequently clarified by user; not independently verified | Retained for evidence provenance only, not used as a central IAM finding or risk scenario. The response and mailbox architecture are unavailable, and the reason for the discrepancy is unknown. |
| UNI-002 | Legacy email | POP3 authentication succeeded using the account's bare username with the configured secure connection. The user reported that this occurred after the SSO portal returned an account-not-found response; formal account deactivation across services was not established. | Recorded Observation | Earlier handoff summary; user-reported SSO outcome; raw protocol transcript unavailable | This records the earlier handoff's report of authentication to the tested POP3 service after the SSO account-not-found response. It does not establish why this was possible or the lifecycle architecture behind the service. |
| UNI-003 | Identity lifecycle | The SSO portal returned an account-not-found message; the user also reported that the separate password-management portal rejected the credentials. | Recorded Observation | User-confirmed recollection, supplemented by earlier handoff; raw response capture unavailable | The SSO response establishes what that service displayed, not whether the identity was deleted, disabled or removed from only that service. |
| UNI-004 | Email routing | Examined messages showed different forms of the recipient address in message headers and delivery information, with the examined examples delivered to the same webmail destination. | Recorded Observation | Handoff summary; original message headers unavailable | The examples do not establish the complete mail routing architecture or universal alias behaviour. |
| UNI-005 | Entra ID | The user could view user, group, device and application inventory information in the directory environment. | Recorded Observation | Handoff summary; original screenshots unavailable | The exact role assignments, object-level permissions and tenant configuration were not established. |
| UNI-006 | Device governance | An earlier tenant overview screenshot displayed 97 device records, 73 stale devices, 97 unmanaged devices and 2 noncompliant devices. | Recorded Observation | Earlier screenshot transcription in handoff; original screenshot unavailable in repository | This is an earlier point-in-time snapshot. The definitions, thresholds, reporting time, device ownership and policy context are unknown. It is retained separately from the later 24 December 2026 snapshot in UNI-023. |
| UNI-007 | Device governance | Two Windows device records were reported as enabled, without MDM association and noncompliant. | Recorded Observation | Screenshot transcription described in handoff; not independently verified | Device ownership, management design, policy context and operational significance are unknown. Enabled, unmanaged and noncompliant describe different properties. |
| UNI-008 | Mailbox architecture | Different mailbox mappings, storage locations or server-side retrieval configurations may explain the webmail and POP3 message-count discrepancy. | Unverified Hypothesis | Analytical hypothesis based on UNI-001 | No server-side configuration or authoritative root-cause evidence is available. |
| UNI-009 | Legacy email | The earlier handoff recorded a legacy mail-service banner. The product and version are intentionally omitted from this public case study. | Recorded Observation | Handoff summary; raw banner/transcript unavailable | The banner alone does not establish patch status, exposure, exploitability or vulnerability. |
| UNI-010 | Legacy email | A reported mail-service authentication attempt behaved differently depending on the username format. Exact formats are intentionally omitted. | Recorded Observation | Handoff summary; raw protocol transcript unavailable | The exact response and authentication configuration are not available. This does not establish the reason for the accepted username format. |
| UNI-011 | Mail connectivity | A mail protocol connectivity test was reported as unsuccessful. Endpoint and port details are intentionally omitted. | Recorded Observation | Handoff summary; raw network test output unavailable | The tested hostnames, network path, test time and precise failure mode are not preserved here. Unreachable does not establish that the service was universally disabled. |
| UNI-012 | Mail connectivity | An outgoing mail connectivity test was reported as unsuccessful. Endpoint and port details are intentionally omitted. | Recorded Observation | Handoff summary; raw network test output unavailable | The precise failure mode and whether other SMTP endpoints existed are unknown. |
| UNI-013 | Mail configuration | An outgoing mail endpoint was present in a client configuration, but successful authentication was not established. | Recorded Observation | Configuration note in handoff; no successful session evidence | A configured endpoint is not proof of reachability, authentication or successful message submission. |
| UNI-014 | Mail archive | Twenty-eight .eml files were reportedly imported into Thunderbird Local Folders. | Recorded Observation | Local archive report in handoff; files not included in repository | The files and their provenance have not been independently reviewed here. The import does not establish server-side mailbox contents. |
| UNI-015 | Webmail functionality | Legacy webmail account and message-management functions were reportedly visible. | Recorded Observation | Handoff summary; original screenshots unavailable | Visibility of these functions does not establish that settings were changed or that a filter operated. |
| UNI-016 | Webmail functionality | A legacy webmail retrieval function was observed and distinguished from automatic forwarding. | Recorded Observation | Handoff summary; original screenshots unavailable | The exact configuration and behaviour were not independently tested or preserved. Do not infer that forwarding was configured. |
| UNI-017 | Entra ID applications | A third-party document-integration application entry was reportedly visible in the application inventory. | Recorded Observation | Handoff summary; identifying tenant-specific details intentionally omitted | Application permissions, credentials, owners, consent grants, sign-in activity and configuration were not assessed. Visibility of the entry does not establish access to its secrets or privileged permissions. |

## 4. Additional portal observations supplied on 24 December 2026

The following records derive from screenshots supplied by the account holder during a read-only portal review. The screenshots are source material for this conversation but are not stored in the repository. Institution-specific identifiers, user identifiers, email addresses and other users' personal data are intentionally excluded.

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
| UNI-031 | Azure access-management setting | The tenant Properties page showed the “Access management for Azure resources” setting as disabled. | Recorded Observation | Tenant Properties screenshot supplied 24 Dec 2026; setting state clarified by account holder on 25 Dec 2026 | This records the displayed setting state. It does not establish the complete set of Azure RBAC assignments or permissions at every scope, nor does it prove the absence of other permission paths. |



## 5. Supplementary mail-client observations supplied on 25 December 2026

The following records preserve only the minimum supplementary mail-service context needed to explain the identity-lifecycle question. Nonessential protocol fingerprints, endpoint details, client configuration and named application/vendor details have been removed from this public register. These are retrospective user statements and screenshot transcriptions, not independently reproduced server tests.

| ID | Area | Observation | Classification | Provenance / verification | Evidential limitation |
|---|---|---|---|---|---|
| UNI-032 | Identity lifecycle chronology | The account holder completed the MSc academic requirements and received the thesis grade and an MSc completion document in February 2026. The formal degree award took place in June 2026, when the university requested return of the student ID and deactivated the student SSO account. Approximately one month after formal degree conferral, a later login attempt to the university SSO portal returned an account-not-found message. The administrative action in June and the later portal response are separate events. | Recorded Observation | User recollection supplied 25 Dec 2026 | Exact dates, the portal response capture and the university's internal account status record are unavailable. The response does not prove that the identity was purged from every university service. |
| UNI-033 | Webmail access | After the SSO login failure, the account holder continued to access university webmail using the same credentials and reported that webmail remained fully functional for reading messages, opening attachments, sending and receiving mail. | Recorded Observation | User recollection supplied 25 Dec 2026 | No raw login/session logs or original webmail screenshots are included. The observation does not identify the identity store or authentication mechanism used by webmail. |
| UNI-034 | POP3 client configuration | Thunderbird was manually configured for POP3 using the university mail host, port 995, SSL/TLS, normal-password authentication and the bare account username. Automatic message checking and downloading were enabled; “Leave messages on server” was enabled. | Recorded Observation | Thunderbird Server Settings screenshot supplied 25 Dec 2026 | The screenshot documents client settings, not server-side configuration or proof of successful POP3 authentication. Account identifiers are excluded. |
| UNI-035 | POP3 connectivity | Thunderbird's connection test reported that a secure connection to the configured mail endpoint was established. | Recorded Observation | Result text supplied 25 Dec 2026 | This supports successful secure transport connectivity at the time of the test. It does not establish successful POP3 authentication, mailbox enumeration or message retrieval. |
| UNI-036 | Mailbox retrieval | The account holder reported that Thunderbird downloaded only the thesis-related email during initial account setup. Webmail showed 28 readable messages in the Inbox and additional messages in Sent and Trash. Subsequent Thunderbird “Get Messages” attempts displayed “There are no new messages.” | Recorded Observation | User recollection supplied 25 Dec 2026; Thunderbird response text supplied in conversation | The result describes what the client downloaded. It does not establish that the POP3 server contained only one message or explain why other webmail messages were not retrieved. The exact server response transcript is unavailable. |
| UNI-037 | POP3 username format | The account holder tested both the bare username and the full university email address. The full address did not work; the bare username was retained in the client configuration. | Recorded Observation | User recollection and Thunderbird screenshot supplied 25 Dec 2026 | No raw authentication response or server-side authentication configuration is available. |
| UNI-038 | IMAP connectivity | The account holder reported attempting IMAP access using troubleshooting settings discussed during the investigation; the connection did not succeed. | Recorded Observation | User recollection supplied 25 Dec 2026 | The exact endpoint, port, test time and failure response are not preserved. This does not establish that IMAP was globally disabled. |
| UNI-039 | SMTP client configuration | Thunderbird's outgoing-server settings displayed the university mail host, port 465, SSL/TLS and normal-password authentication using the bare account username. | Recorded Observation | Thunderbird outgoing-server settings screenshot supplied 25 Dec 2026 | Configuration does not prove SMTP reachability, successful authentication or successful message submission. |

## 6. Evidence source notes


The supplied handoffs describe:
- Webmail interface observations and local message handling.
- POP3 authentication, server banner and status responses.
- Connectivity tests against mail service endpoints.
- Email header inspection.
- Microsoft Entra ID portal screenshots and application inventory visibility.
- A failed resource deletion attempt, retained only as scope history.

The original screenshots, message files, raw protocol transcripts and raw network test outputs are not included in this repository baseline. Their contents should not be represented as independently reviewed artefacts here.

## 7. Questions and hypotheses requiring further evidence

The following remain unresolved:

1. Why did webmail continue accepting the same credentials after the SSO portal returned an account-not-found response?
2. Were the legacy email service and SSO portal backed by separate identity stores, credentials or lifecycle processes?
3. What directory role and object permissions were assigned to the account?
4. Which directory objects and properties were visible, and were any sensitive attributes exposed?
5. What definitions and thresholds produced the reported stale and unmanaged device metrics?
6. What management and compliance policies applied to the two device records?
7. What configuration, permissions and ownership applied to the visible application entry?

The following hypotheses are retained without being treated as findings. HYP-001 is a supplementary mail-service hypothesis and is outside the central portfolio analysis:

- **HYP-001:** Different mailbox mappings, storage locations or retrieval configurations may explain the message-count discrepancy.
- **HYP-002:** Legacy email authentication and modern SSO may have used different identity stores or lifecycle processes.
- **HYP-003:** Directory permissions may have exposed information beyond what was necessary for the account's intended role. Effective permissions and data sensitivity have not been established.
- **HYP-004:** Stale device records may indicate lifecycle or inventory-governance weaknesses. Their status and operational significance are unknown.
- **HYP-005:** Application ownership or permissions may warrant governance review. No application configuration assessment has been completed.
- **HYP-006:** Legacy email authentication may have persisted independently of modern-service SSO account-not-found response. The mechanism is unknown; this is not proof of an orphaned account or failed offboarding control.

These questions are not findings. The original environment will not be probed further under the current project scope.

## 8. Evidence quality and handling

- Preserve the distinction between raw system output, screenshot transcription, handoff summary, user-confirmed statement, configuration note and local archive report.
- Record observation dates only where known. Do not invent timestamps.
- Treat all records in this register as not independently verified unless the underlying artefact is added and reviewed.
- Do not infer successful authentication from a configured endpoint or successful service access from portal visibility.
- Do not conflate stale, unmanaged, enabled and noncompliant device properties.
- Do not upload unredacted screenshots, headers, message files, usernames, tenant identifiers or infrastructure details.
- Add lab evidence under separate LAB identifiers. Never merge lab results into the original environment's evidence records.

## 9. Register status

This is a retrospective register derived from the supplied 19 and 23 December 2026 handoffs, user-reported chronology and portal screenshots supplied on 24 December 2026. The repository has not independently reproduced the original tests or reviewed the underlying raw artefacts. Update it only when additional source material is reviewed or new authorised lab work is completed.
