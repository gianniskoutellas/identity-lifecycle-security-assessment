# Authentication Paths and Access Decisions

## Why the distinction matters here

The student-facing SSO portal reportedly returned an account-not-found response while webmail continued accepting the same credentials. A later Entra screenshot showed the associated directory account as enabled. An earlier handoff separately reported POP3 authentication after the SSO failure.

The services' identity architecture is unknown. The observations do not show whether they used one identity store, separate credentials or a common deprovisioning process.

## Analyse the path, not just the error

For each service, identify:

1. **Identity source:** Which directory or local account store is authoritative?
2. **Authentication path:** Does the service use a central identity provider, local authentication, a legacy protocol or an existing session?
3. **Credential handling:** Where are credentials validated and how are they disabled or rotated?
4. **Authorisation:** What resources and actions are available after authentication?
5. **Lifecycle dependency:** Which process removes the account, service-specific access, credentials and active sessions?

These are the questions the case raised. The available evidence does not answer them for the university services.

## Evidence boundary

| Observation | What it supports | What it does not prove |
|---|---|---|
| SSO account-not-found | The portal returned that response at the reported time. | The directory object was deleted everywhere. |
| Continued webmail access | The user reported successful access. | Webmail used the same identity store as SSO. |
| POP3 success in earlier handoff | The handoff reports authentication to the tested service. | Independent reproduction or the underlying authentication design. |
| Entra account displayed enabled | The screenshot showed the object as enabled at that time. | Successful authentication to every connected service. |

## OAuth 2.0 and OpenID Connect

OAuth 2.0 is an authorisation framework. OpenID Connect adds an authentication and identity layer. SSO may use OIDC, SAML or another mechanism. This project contains no protocol trace or configuration evidence identifying the university's SSO protocol.

Do not infer OAuth or OIDC from the presence of SSO alone.

## Application access

An application inventory record does not show effective API access. A review would need the app registration and service principal, configured permissions, consent grants, assignments, credentials and relevant activity.

The “PowerBI to Word” inventory entry does not contain that information.

## References

- Microsoft, [OAuth 2.0 and OpenID Connect protocols](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols): protocol roles, tokens and flows.
- Microsoft, [OpenID Connect on the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc): OIDC sign-in flow, ID tokens and discovery metadata.
- Microsoft, [Permissions and consent in the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/permissions-consent-overview): delegated permissions, application permissions and consent.
