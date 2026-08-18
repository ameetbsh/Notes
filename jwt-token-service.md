# JWT Token Service

A centralized authentication service for issuing, validating, refreshing, and revoking JWTs across applications.

## Goals

- Issue short-lived access tokens.
- Issue and rotate refresh tokens securely.
- Support token revocation and logout.
- Track sessions and refresh-token activity.
- Provide a consistent authentication API for multiple clients and services.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Database:** SQL Server
- **Cache and fast state:** Redis
- **Authentication:** JWT access tokens with asymmetric signing keys
- **Deployment:** Docker, with optional Kubernetes support

## Core Features

1. User login and credential verification.
2. Access-token generation with configurable expiration.
3. Refresh-token rotation and reuse detection.
4. Logout from the current session or all sessions.
5. Token introspection for internal services.
6. Session listing and remote session termination.
7. Signing-key rotation and public-key discovery through JWKS.
8. Rate limiting and audit logging.
9. Optional claims, roles, permissions, and tenant support.

## Suggested API

- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `POST /api/auth/logout-all`
- `POST /api/auth/introspect`
- `GET /api/auth/sessions`
- `DELETE /api/auth/sessions/{sessionId}`
- `GET /.well-known/jwks.json`
- `GET /health`

## API Design Notes

- Add `POST /api/auth/revoke` for explicit token or session revocation and return `expires_in`, `token_type`, and a stable error code from token endpoints.
- Use one-time refresh semantics with a concurrency-safe response for duplicate requests; never return raw refresh tokens in logs or errors.
- Cache JWKS responses by key ID and expose key metadata needed by protected services without exposing private key material.

## Token Flow

1. The client submits credentials to `/api/auth/login`.
2. The service validates the credentials and creates a session in SQL Server.
3. The service returns a short-lived JWT access token and a long-lived refresh token.
4. The client uses the access token to call protected services.
5. When the access token expires, the client submits the refresh token.
6. The service validates and rotates the refresh token, invalidating the previous one.
7. Redis stores revocation and rate-limit data for fast checks.

## SQL Server Model

### Users

- `Id`
- `Subject`
- `Email`
- `PasswordHash`
- `Status`
- `CreatedAt`
- `UpdatedAt`

### Sessions

- `Id`
- `UserId`
- `ClientId`
- `DeviceName`
- `IpAddress`
- `UserAgent`
- `CreatedAt`
- `LastUsedAt`
- `ExpiresAt`
- `RevokedAt`

### RefreshTokens

- `Id`
- `SessionId`
- `TokenHash`
- `FamilyId`
- `CreatedAt`
- `ExpiresAt`
- `UsedAt`
- `RevokedAt`
- `ReplacedByTokenId`

Store only a hash of each refresh token. Never store the raw token in SQL Server.

## Data Model Notes

- Enforce unique subject and email identities, and index refresh-token hashes and session status for rotation checks.
- Keep refresh-token families linked by `FamilyId`; a reuse event should mark the family compromised atomically.
- Store timestamps in UTC and use explicit expiration and revocation states rather than deleting security history early.

## Redis Usage

- Revoked access-token identifiers keyed by `jti`.
- Session and refresh-token family revocation markers.
- Login and refresh rate-limit counters.
- Short-lived login or authorization state.
- Distributed locks during refresh-token rotation.

Example keys:

- `jwt:revoked:{jti}`
- `jwt:session:{sessionId}:revoked`
- `jwt:refresh-family:{familyId}:compromised`
- `jwt:ratelimit:login:{ip}`

## Security Decisions

- Use RSA or ECDSA signing keys rather than a shared symmetric secret.
- Keep access tokens short-lived, such as 5 to 15 minutes.
- Rotate refresh tokens on every successful refresh.
- Detect refresh-token reuse and revoke the entire token family.
- Use HTTPS for every environment outside local development.
- Apply password hashing with a slow, adaptive algorithm such as Argon2id or PBKDF2.
- Avoid placing sensitive personal data in JWT claims.
- Protect signing keys with a secret manager or key vault.
- Add issuer, audience, subject, issued-at, expiration, and unique token identifier claims.

## Project Structure

```text
src/
  JwtTokenService.Api/
  JwtTokenService.Application/
  JwtTokenService.Domain/
  JwtTokenService.Infrastructure/
tests/
  JwtTokenService.UnitTests/
  JwtTokenService.IntegrationTests/
```

## Implementation Details

- Keep login, refresh-token rotation, and revocation writes transactional.
- Use retryable background jobs for audit delivery and key cleanup.
- Add correlation IDs, structured security logs, health probes, and latency metrics.

## MVP Plan

Deliver the MVP in vertical slices: authentication first, token lifecycle second, then operational controls. Keep OAuth providers, multi-tenancy, and advanced claims outside the first release until the core refresh and revocation behavior is proven.

The MVP is complete when a client can log in, refresh exactly once per token, log out, list sessions, and receive consistent errors for expired or compromised credentials.

1. Create the ASP.NET Core API and configuration model.
2. Add SQL Server migrations for users, sessions, and refresh tokens.
3. Implement login and JWT access-token creation.
4. Implement hashed refresh-token storage and rotation.
5. Add Redis-backed revocation and rate limiting.
6. Add logout, session management, and health checks.
7. Add integration tests for login, refresh, logout, expiration, and reuse detection.
8. Add signing-key rotation and JWKS support.

## Important Test Cases

- Test concurrent refresh requests, clock skew, key rollover, and Redis unavailability.
- Verify revoked sessions, reused refresh tokens, and audience mismatches fail closed.

- Invalid credentials are rejected without revealing which field failed.
- Expired access tokens are rejected.
- Expired, revoked, or malformed refresh tokens are rejected.
- Reusing a rotated refresh token revokes its complete token family.
- Logout invalidates the intended session only.
- Logout-all invalidates every active session for the user.
- Redis outages fail according to an explicit availability policy.
- Key rotation allows old tokens to validate until their intended expiration.

## Future Extensions

- OAuth 2.1 and OpenID Connect compatibility.
- External identity providers such as Microsoft, Google, or GitHub.
- Multi-factor authentication.
- Tenant-specific policies and signing keys.
- Admin dashboard for sessions, users, keys, and audit events.
- Event publishing for login, logout, revocation, and suspicious activity.
