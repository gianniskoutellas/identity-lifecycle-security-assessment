# Post-Graduation Identity Lifecycle and Cloud Discovery

This diagram presents the account holder's reported sequence and the later read-only Microsoft portal observations. It distinguishes reported events from screenshot observations and does not assume a particular identity architecture.

```mermaid
flowchart TD
    A["MSc thesis presented and academic requirements completed (Feb 2026)"]
    B["Formal degree award; student ID returned (Jun 2026)"]
    C["Student SSO deactivated a few days later"]
    D["University webmail remains accessible using same credentials (reported)"]
    E["University email used to register for student benefits (reported)"]
    F["Azure portal sign-in attempted using university email credentials"]
    G["Accessible Microsoft cloud environment associated with university tenant discovered (reported)"]
    H["Limited read-only review of available portal views"]
    I["Account, roles, Azure access, tenant, device and application observations documented"]
    J["IAM control and conditional risk assessment"]
    K["Identity architecture, service dependencies and root cause remain unknown"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
    D --> K
    G --> K
```

## Interpretation

- February 2026 academic completion and June 2026 formal degree award are separate events.
- The university reportedly deactivated the student SSO account a few days after the June award and return of the student ID.
- Continued webmail access and student-benefit registrations are user-reported outcomes. They do not establish the applicable university retention policy or the terms of external benefit providers.
- The Azure portal discovery is the transition from the post-graduation identity question to the cloud access-governance investigation.
- The subsequent Microsoft portal observations are limited to the views available to the account holder during a read-only review.
- Azure portal access does not establish access to Azure subscriptions, resources or administrative functions.
- The account's apparently limited visible privileges do not establish the privilege posture of the entire tenant.
- The Microsoft Entra Properties page showed the “Access management for Azure resources” setting as No. Microsoft documents this as disabling the specific per-user Global Administrator elevation path that assigns User Access Administrator at Azure RBAC root scope. It does not exclude other direct, inherited or separately assigned Azure RBAC permissions.
- The identity architecture, service dependencies, formal retention requirements and cause of the observed access outcomes remain unknown.
- No further authentication attempts or interaction with the original environment are part of this project.
