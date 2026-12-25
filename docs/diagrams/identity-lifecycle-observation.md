# Identity Lifecycle Observation Diagram

This diagram presents the reported post-graduation sequence and the later Entra account-state observation. It separates service outcomes from the unknown identity architecture. Dashed relationships are possible explanations, not confirmed infrastructure.

```mermaid
flowchart TD
    A["Graduation and student status ends"] --> B["SSO / portal returns account-not-found response"]
    B --> C["Webmail remains accessible"]
    C --> D["Webmail continues accepting the same credentials"]
    A --> E["Approximately one month after degree conferral"]
    E --> F["Entra account displayed as enabled"]
    D --> G["Cross-service deprovisioning discrepancy"]
    F --> G
    G -. "Identity source, policy and service integration unknown" .-> H["Possible incomplete or service-specific deprovisioning"]
    H --> I["Root cause and formal control failure not established"]
```

## Interpretation

- Student-facing SSO/portal access termination and continued webmail access are user-reported outcomes.
- The later Entra account status is based on a supplied read-only portal screenshot showing the account as enabled.
- These observations support a difference in access and account states across the services examined. They do not establish the university's formal retention requirements, internal identity architecture or root cause.
- An enabled Entra account does not establish access to Azure subscriptions or resources. The reviewed evidence did not establish unrestricted Azure resource access.
- An earlier handoff separately reports successful POP3 authentication after the SSO account-not-found response. The raw transcript is unavailable, and the identity relationship between the services remains unknown.
- No further authentication attempts against the original environment are part of this project.
