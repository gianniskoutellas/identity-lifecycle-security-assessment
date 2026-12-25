# Identity Lifecycle: Leaver Controls

## Case connection

The reported sequence was: SSO returned account-not-found; webmail continued accepting the credentials; a later Entra screenshot showed the account as enabled; and an earlier handoff separately reported POP3 authentication after the SSO failure.

The sequence raises a question about service-specific lifecycle dependencies. It does not establish the university's retention requirements or prove failed offboarding.

## What a leaver process may need to cover

Depending on the organisation's architecture and policy, a leaver process may need to address:
- The authoritative identity record and central identity provider.
- Federated and application-local accounts.
- Group memberships, application assignments and resource permissions.
- Legacy authentication paths, service-specific credentials and active sessions.
- Mailbox retention, forwarding and legal or operational holds.
- Device ownership, recovery and return.

Mailbox retention can legitimately differ from sign-in entitlement. Continued mailbox availability alone does not prove that a leaver process failed.

## Preserve the timeline and source

| Event | Source in this case | Limitation |
|---|---|---|
| Degree conferral, June 2026 | User-confirmed statement | No institutional student-record extract. |
| SSO account-not-found | User-reported outcome around one month later | Original response capture unavailable. |
| Continued webmail access | User-reported outcome | Original authentication logs unavailable. |
| POP3 authentication | Earlier handoff summary | Raw protocol transcript unavailable. |
| Entra account enabled | Supplied portal screenshot | Point-in-time screenshot transcription. |

Do not merge these into one event or assume a common identity source.

## Lifecycle terminology

Use the state reported by the relevant system. **Enabled**, **disabled**, **deleted** and **expired** are not interchangeable. **Stale** is a system-defined classification whose threshold must be established. **Orphaned** requires evidence that no accountable owner or legitimate business purpose remains.

An SSO error is not proof of directory deletion. An enabled directory object is not proof that every connected service accepts authentication.

## References

- Microsoft, [What are lifecycle workflows?](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows): joiner, mover and leaver workflows and automated tasks.
- Microsoft, [Understanding lifecycle workflows](https://learn.microsoft.com/en-us/entra/id-governance/understanding-lifecycle-workflows): workflow structure, triggers and task execution.
- Microsoft, [Lifecycle workflows licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals): feature licensing and prerequisites.
