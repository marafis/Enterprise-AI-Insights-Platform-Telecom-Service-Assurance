# ADR-004: User Authentication and Identity Provider

- **Status:** Accepted
- **Decision date:** 2026-12-07
- **Related ADRs:** ADR-001, ADR-002, ADR-003

## Context

The platform requires secure authentication of frontend users accessing the FastAPI API Service.

The authentication mechanism must:
- Establish a trusted user identity.
- Support frontend integration.
- Allow backend token verification.
- Integrate with Python and FastAPI.
- Support future enterprise identity integration.
- Avoid implementing a custom authentication and token-issuance system.

## Decision

Adopt Firebase Authentication as the initial user identity provider.

The backend will use the Firebase Admin SDK for Python to verify Firebase ID tokens.

### Authentication flow

1. The frontend authenticates the user through Firebase Authentication.
2. Firebase issues an ID token.
3. The frontend sends the ID token using the HTTP Authorization Bearer scheme over HTTPS.
4. FastAPI verifies the token using the Firebase Admin SDK.
5. The API establishes an authenticated principal using the verified Firebase UID.
6. Application authorization is evaluated independently before protected operations are performed.

### Token verification

The API must verify token authenticity, signature, expiration and applicable issuer and audience claims through the supported Firebase verification implementation.

Invalid or expired tokens must be rejected.

Authentication failures must not expose sensitive token-validation details.

### Identity representation

The Firebase UID is the initial external user identifier.

The platform must not use frontend-supplied user identifiers as proof of identity.

The authenticated identity must be persisted with accepted investigation context so asynchronous execution retains traceability to the original caller.

### Security boundaries

- User authentication is separate from service-to-service authentication.
- A valid Firebase ID token does not establish customer-level authorization.
- Firebase UID alone does not grant access to investigations or customer data.
- The LLM and ADK agent must never make authoritative authentication or authorization decisions.
- Firebase custom claims must not replace the platform's customer-level authorization model.

### Credential management

Use Application Default Credentials and the attached workload identity when running on Google Cloud.

Avoid downloaded service-account keys in deployed workloads.

### Error handling

- Missing or invalid authentication: HTTP 401.
- Authenticated user without required permission: HTTP 403, subject to the authorization design in ADR-006.

## Alternatives considered

- Google OAuth/OIDC implemented directly: not selected for the initial implementation.
- Custom JWT authentication: rejected because it introduces unnecessary security and token-lifecycle responsibilities.

## Consequences

### Positive
- Managed user authentication.
- Supported frontend integration.
- Firebase Admin SDK verification in Python.
- Clear separation between user identity and business authorization.
- Reduced custom authentication implementation.

### Trade-offs
- Dependency on Firebase Authentication.
- Firebase project configuration and client integration are required.
- Token revocation and session-management policy require additional consideration.
- Enterprise identity-provider federation may require future extension.

## Deferred decisions

- Exact frontend sign-in methods.
- Token revocation-check policy.
- Custom claims usage.
- User lifecycle and account deactivation.
- Enterprise identity federation.
- Detailed API authorization policies.

## Approval

Approved by the project owner on 2026-12-07.