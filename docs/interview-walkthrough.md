# Interview Walkthrough: Identity Lifecycle & Access Governance

## 1. Two-minute explanation

After graduating, I found that the university's student-facing SSO portal returned an account-not-found response while webmail continued accepting the same credentials. A later read-only Microsoft Entra portal review showed the associated directory account as enabled.

I treated these as separate service and directory observations. An earlier investigation handoff also reported successful POP3 authentication after the SSO failure, although the raw transcript is unavailable.

I reviewed the account profile, PIM and selected Azure role views, tenant settings, device inventory and an application inventory entry. I then documented the evidence and its limitations, assessed relevant IAM control objectives and mapped the issues to NIST, NIS2 and GDPR references.

My conclusion was not that I had proved a vulnerability or failed offboarding. The observations raised a cross-service identity lifecycle question that could not be resolved without internal architecture, retention requirements and authoritative records.

## 2. Technical points to explain

### What does “Recorded Observation” mean in the evidence register?

It means that a source reports an observation or a supplied screenshot displays a value or status. It does not mean I independently reproduced the original event. The provenance and limitation columns identify whether the record came from a user statement, handoff summary, screenshot transcription or another source. I kept those distinctions explicit because the original raw artefacts are not included in the repository.

### Why does SSO account-not-found not prove account deletion?

It establishes what the SSO service returned. It does not establish whether the underlying directory object was deleted, disabled or unavailable only through that authentication path. The later Entra screenshot displayed the associated account as enabled.

### Does an enabled Entra account prove Azure resource access?

No. The account profile and PIM views showed no assigned Entra directory roles or active/eligible PIM roles. No subscriptions were visible and the selected-subscription role assignment view returned no assignments. A separate tenant Properties statement said the account holder could manage access to subscriptions and management groups. I could not reconcile that statement, so I recorded it as unresolved rather than claiming broad Azure permissions.

### What did the tenant inventory show?

The later screenshot displayed 153 users, 18 groups, 98 devices, 74 stale devices, 98 unmanaged devices and 2 noncompliant devices. An earlier screenshot showed 97 devices, 73 stale devices, 97 unmanaged devices and 2 noncompliant devices. I retained both because they were separate snapshots and I could not explain the difference.

### Why are stale, unmanaged and noncompliant not interchangeable?

They describe different device properties or classifications. The screenshots do not provide the underlying definitions, thresholds, ownership or management context. The values justify questions about inventory governance, not a conclusion that devices were compromised.

### What did the supplementary POP3 client observations establish?

The later Thunderbird screenshots documented a POP3 client configuration using port 995 and SSL/TLS and a successful secure connection test. That test established secure transport connectivity at the time, not successful POP3 authentication or mailbox retrieval. The separate earlier handoff reports successful POP3 authentication after the SSO failure, but its raw transcript is unavailable. I kept these records distinct rather than treating them as one independently reproduced result.

### What about the “PowerBI to Word” application?

The inventory row included an UpSlide reference and a creation date. I did not have its ownership, API permissions, consent grants, credentials or activity. I therefore treated it as an application governance review topic, not a finding of misconfiguration.

## 3. Questions about the work

### Was this a professional audit or penetration test?

No. It is an independent educational case study based on user-reported observations, earlier handoffs and supplied screenshots from a limited read-only portal review.

### Was the inspection authorised by the university?

No. It was self-initiated and was not institutionally authorised. No institutional permission or endorsement is claimed.

### Did you change the environment?

No changes were made during the documented portal review. No further testing of the original environment is planned.

### Why did you not assign risk scores?

The evidence is incomplete and retrospective. There are no authoritative logs, internal policies, full configuration exports or validated impact data to support defensible likelihood and impact scores.

### How did you use NIS2 and GDPR?

As thematic governance references. I did not establish whether the university falls within NIS2 scope or determine the applicability of specific GDPR obligations. The mapping is not a legal opinion.

### What would be needed for a conclusive institutional assessment?

With appropriate institutional authorisation: the formal leaver and retention policy, identity source and service integration documentation, authoritative account lifecycle records, relevant authentication logs, service-specific deprovisioning records and application permission evidence.

## 4. Claims to avoid

Do not claim:
- The university failed offboarding.
- The account was deleted from Entra but remained active in email.
- You had Global Administrator or unrestricted Azure access.
- The application was malicious or overprivileged.
- Devices were compromised.
- The university violated GDPR or NIS2.
- You conducted a professional audit or penetration test.

## 5. Source documents

- [Portfolio case study](portfolio-case-study.md)
- [Final assessment report](final-assessment-report.md)
- [Evidence register](evidence-register.md)
- [Investigation findings](investigation-findings.md)
- [IAM control assessment](iam-control-assessment.md)
- [Risk register](risk-register.md)
