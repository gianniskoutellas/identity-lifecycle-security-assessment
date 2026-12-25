# Identity Lifecycle Observation Diagram

This diagram presents the reported post-graduation sequence and the later Entra account-state observation. It separates service outcomes from the unknown identity architecture. Dashed relationships are possible explanations, not confirmed infrastructure.

```mermaid
flowchart TD
    A["MSc academic requirements completed; completion document received (Feb 2026)"] --> A2["Formal degree award; student ID returned and student SSO deactivated (Jun 2026)"]
    A2 --> B["Later SSO login returns account-not-found (about one month after conferral)"]
    B --> C["User reports continued university webmail access with same credentials"]
    A2 --> E["Later read-only Entra portal review (Dec 2026)"]
    E --> F["Entra account displayed as enabled"]
    C --> G["Cross-service deprovisioning discrepancy"]
    B --> G
    F --> G
    G -. "Identity source, policy and service integration unknown" .-> H["Possible incomplete or service-specific deprovisioning"]
    H --> I["Root cause and formal control failure not established"]
```

## Interpretation

- The later Entra account status is based on a supplied read-only portal screenshot showing the account as enabled. The Microsoft Entra Properties page showed the “Access management for Azure resources” setting as No.
- The SSO account-not-found response and continued webmail access are separate reported service outcomes. The webmail observation is based on user recollection and is not independently verified by retained session logs or original screenshots.
- These observations support a question about service-specific identity lifecycle dependencies. They do not establish the university's formal retention requirements, internal identity architecture or root cause.
- An enabled Entra account does not establish access to Azure subscriptions or resources. The access-management setting was displayed as No. Microsoft documents this as disabling the specific per-user Global Administrator elevation path that assigns User Access Administrator at root scope; it does not exclude other direct, inherited or separately assigned Azure RBAC permissions.
- No further authentication attempts against the original environment are part of this project.
