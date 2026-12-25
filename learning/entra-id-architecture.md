# Entra ID and Azure: Permission Scope

This note supports the interpretation of UNI-019 to UNI-022 and UNI-031. It does not describe the tenant's complete configuration.

## Permission models

| Model | Scope | Relevant evidence |
|---|---|---|
| Microsoft Entra directory roles | Administrative operations over directory objects and supported Entra functions. | Role assignments, eligible roles, active PIM assignments and delegated permissions. |
| Azure RBAC | Azure resource access at management group, subscription, resource group or resource scope. | Direct and inherited role assignments, scope and applicable deny assignments. |
| Application permissions | An application's access to an API or resource. | App registration, service principal, configured permissions, consent grants, assignments and credentials. |

These are separate permission systems. A role in one does not automatically grant the permissions of another.

## Applying the distinction

The supplied account profile displayed no assigned Entra directory roles. The inspected PIM views showed no active or eligible Entra role assignments. No Azure subscriptions were visible, and the selected-subscription role-assignment view returned no assignments.

The tenant Properties page separately displayed a statement that the account holder could manage access to Azure subscriptions and management groups. The statement could not be reconciled with the other views.

The defensible conclusion is limited to what those views displayed. They do not establish the complete effective permission set or prove Global Administrator, Owner, User Access Administrator or unrestricted Azure access.

## Device inventory

The tenant overview displayed stale, unmanaged and noncompliant counts. These labels should not be treated as interchangeable:

- **Stale:** a service-defined classification, usually based on age or activity. The relevant threshold must be known.
- **Unmanaged:** the inventory does not show the relevant management association. This alone does not mean a device is unauthorised.
- **Noncompliant:** the device did not meet the requirements of the applicable compliance policy, assuming the displayed metric is correctly understood.
- **Enabled:** the directory device object is enabled. This does not establish whether the physical device is active or trusted.

The screenshots do not include the underlying definitions, policies or ownership records.

## Enterprise applications

An app registration describes an application's definition. A service principal is its identity in a tenant. An inventory entry alone does not show what the application can access.

For “PowerBI to Word”, ownership, API permissions, consent grants, credentials, user assignments and activity were not available.

## References

- Microsoft, [Understand Microsoft Entra role concepts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/concept-understand-roles): Entra roles and how they differ from other role systems.
- Microsoft, [Azure roles, Microsoft Entra roles and classic subscription administrator roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles): scope and interaction between role models.
- Microsoft, [Azure role-based access control overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview): role assignments, scope and inheritance.
- Microsoft, [Application objects and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals): application objects and tenant-local service principals.
- Microsoft, [Device identity overview](https://learn.microsoft.com/en-us/entra/identity/devices/overview): device identities and their states.
