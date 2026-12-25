# Identity Governance: Applying Control Concepts

## Access reviews

An access review tests whether access remains necessary and appropriate. A useful review defines the users, groups, applications or roles in scope, the accountable reviewer, the decision criteria, review frequency and remediation process.

No institutional access review records were supplied for this case. That means review activity was not assessed, not that it did not occur.

## Privileged Identity Management

Microsoft Entra PIM supports eligible and time-bound privileged role assignments, activation controls and review of privileged access. The supplied My roles views showed no active or eligible Entra role assignments for the account at the time represented.

This is an account-level observation. It does not establish the tenant's overall PIM configuration or exclude other permission paths.

## Least privilege and effective access

A permission review cannot rely on the visible directory-role list alone. Depending on the environment, it may need to consider direct and group-derived roles, delegated permissions, Azure RBAC at inherited scopes, application permissions and service-specific access.

That distinction matters to the unresolved tenant Properties statement recorded as UNI-031. The available screenshots were insufficient to determine its effective scope.

## Ownership

An old or unusual identity or application is not automatically orphaned. That conclusion requires evidence that no accountable owner or legitimate business purpose remains.

The “PowerBI to Word” inventory entry had no ownership or business-purpose information in the material reviewed. Its status therefore remains unknown.

## What evidence would support a fuller review?

With appropriate institutional authority, relevant records could include access-review outcomes, role assignments, group ownership, application owners, consent grants, exception approvals and remediation records. None should be inferred from the supplied portal screenshots.

## References

- Microsoft, [Access reviews in Microsoft Entra ID Governance](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview): review scope, reviewers, decisions and recurring reviews.
- Microsoft, [What is Privileged Identity Management?](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure): eligible assignments, activation and privileged role governance.
- Microsoft, [Microsoft Entra ID Governance documentation](https://learn.microsoft.com/en-us/entra/id-governance/): governance capabilities and related features.
