# Identity and Access Management System

A centralized platform for managing identities, authentication, authorization, sessions, and access policies across applications and organizations.

## Goals

- Provide secure user and organization account management.
- Centralize authentication and authorization for connected applications.
- Support role-based and policy-based access control.
- Track sessions, devices, administrative changes, and security events.
- Offer standards-based integration through OAuth 2.1 and OpenID Connect.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery for an administrative console
- **Database:** SQL Server
- **Cache and coordination:** Redis
- **Authentication:** ASP.NET Core Identity with asymmetric signing keys
- **Deployment:** Docker, with optional Kubernetes support

## Core Features

1. User registration, invitation, profile, and account lifecycle management.
2. Password authentication, email verification, password reset, and account lockout.
3. Multi-factor authentication using authenticator apps and recovery codes.
4. Organizations, teams, roles, permissions, and tenant boundaries.
5. Policy evaluation for resource- and action-based authorization.
6. Application registration with OAuth client credentials and redirect URIs.
7. Single sign-on using OAuth 2.1 and OpenID Connect.
8. Session listing, device tracking, remote sign-out, and token revocation.
9. Administrative audit logs and security-event notifications.
10. Signing-key rotation and public-key discovery through JWKS.

## Suggested API

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `POST /api/auth/mfa/challenge`
- `GET /api/users/me`
- `GET /api/users/{id}/sessions`
- `POST /api/organizations/{id}/members/invite`
- `GET /api/roles`
- `PUT /api/roles/{id}/permissions`
- `GET /api/audit-events`
- `GET /.well-known/openid-configuration`
- `GET /.well-known/jwks.json`
- `GET /health`

## API Design Notes

- Add `POST /api/auth/verify-email`, `POST /api/auth/password-reset`, `POST /api/sessions/{id}/revoke`, and OAuth authorization and token routes.
- Return standard OAuth errors for authorization flows and `ProblemDetails` for administrative APIs.
- Require organization and application scopes on member, role, client, and audit-event routes.

## SQL Server Model

- `Users(Id, Subject, Email, PasswordHash, Status, CreatedAt, UpdatedAt)`
- `Organizations(Id, Name, Slug, Status, CreatedAt)`
- `OrganizationMembers(Id, OrganizationId, UserId, Status, JoinedAt)`
- `Applications(Id, OrganizationId, ClientId, ClientSecretHash, Name, RedirectUrisJson)`
- `Roles(Id, OrganizationId, Name, Description, IsSystemRole)`
- `Permissions(Id, Resource, Action)`
- `RolePermissions(RoleId, PermissionId)`
- `MemberRoles(MemberId, RoleId)`
- `Sessions(Id, UserId, ApplicationId, DeviceName, IpAddress, CreatedAt, LastUsedAt, RevokedAt)`
- `MfaMethods(Id, UserId, Type, SecretReference, VerifiedAt, RevokedAt)`
- `AuditEvents(Id, OrganizationId, ActorId, EventType, TargetType, TargetId, MetadataJson, CreatedAt)`

Store only hashes of passwords, client secrets, and refresh tokens. Keep MFA secrets and signing keys in a secret manager or key vault rather than in application tables.

## Data Model Notes

- Enforce unique email or subject values according to the identity-provider boundary and unique `(OrganizationId, UserId)` membership.
- Hash client secrets and refresh tokens; never use raw credentials as lookup keys or log values.
- Keep role assignments and audit events append-oriented so authorization changes can be reconstructed.

## Redis Usage

- Store short-lived login, MFA, and password-reset state.
- Cache permission evaluations and application configuration.
- Track login, invitation, and recovery rate limits.
- Store session and refresh-token revocation markers.
- Coordinate distributed jobs and security-event notifications.

Example keys:

- `iam:ratelimit:login:{ip}`
- `iam:mfa:{challengeId}`
- `iam:session:{sessionId}:revoked`
- `iam:permissions:{subject}:{applicationId}`

## Security Decisions

- Use short-lived access tokens and rotate refresh tokens on every use.
- Require exact redirect-URI matching and PKCE for public OAuth clients.
- Validate issuer, audience, nonce, state, and token signatures during OIDC flows.
- Hash credentials with a slow, adaptive algorithm such as Argon2id or PBKDF2.
- Enforce least privilege, deny-by-default policies, and tenant isolation.
- Apply HTTPS, secure cookies, CSRF protection, rate limits, and consistent login errors.
- Record security-sensitive changes in tamper-evident audit logs.
- Rotate signing keys without invalidating valid tokens before their expiration.

## Project Structure

```text
src/
  IdentityAccess.Api/
  IdentityAccess.Application/
  IdentityAccess.Domain/
  IdentityAccess.Infrastructure/
tests/
  IdentityAccess.UnitTests/
  IdentityAccess.IntegrationTests/
```

## Implementation Details

- Separate identity, organization membership, and application authorization records.
- Make provisioning, invitation, and webhook jobs idempotent and observable.
- Cache permission evaluations briefly, but invalidate them immediately after role changes.

## MVP Plan

Make password login, organization membership, roles, and sessions the first vertical slice. Defer federation, policy language, passkeys, and delegated administration until the authorization boundary is tested.

The MVP is complete when an organization can invite a member, assign a role, revoke a session, and prove through tests that tenants cannot cross-read data.

1. Create the API, configuration model, and user and organization schema.
2. Implement registration, login, password recovery, and session management.
3. Add roles, permissions, tenant boundaries, and authorization policies.
4. Add refresh-token rotation, revocation, MFA, and audit logging.
5. Register OAuth clients and expose OIDC discovery and JWKS endpoints.
6. Build the administrative console for users, roles, applications, and events.
7. Add integration tests for authentication, authorization, isolation, and recovery.

## Important Test Cases

- Test concurrent login and refresh, MFA expiry, invitation reuse, role removal, and cross-tenant identifiers.
- Verify cache invalidation, webhook retries, and audit writes fail safely during outages.

- Invalid credentials return the same response regardless of which field failed.
- Locked, disabled, and unverified accounts cannot authenticate.
- MFA challenges expire, cannot be reused, and enforce retry limits.
- Users cannot access resources or roles belonging to another organization.
- A revoked session cannot refresh tokens or access protected resources.
- OAuth authorization requests reject invalid redirect URIs, state, nonce, and PKCE values.
- Removing a permission takes effect after the cache is invalidated or expires.
- Audit events are created for administrative and security-sensitive changes.
- Key rotation validates both current and still-valid previous tokens.

## Future Extensions

- SCIM provisioning and deprovisioning.
- SAML 2.0 enterprise federation.
- Adaptive risk-based authentication and breached-password checks.
- Just-in-time access, approval workflows, and privileged-access management.
- Passkeys with WebAuthn.
- Delegated administration, access reviews, and compliance exports.
- Event streaming for security information and event management systems.
