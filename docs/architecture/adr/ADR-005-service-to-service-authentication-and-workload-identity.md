# ADR-005: Service-to-Service Authentication and Workload Identity

**Status:** Accepted  
**Decision date:** 2026-12-07  
**Related decisions:** ADR-001, ADR-002, ADR-003, ADR-004

## 1. Context

The platform consists of independently deployable API, Investigation Worker and MCP Data Access services.

These services communicate across service boundaries and require secure authentication. The architecture must support least privilege, avoid long-lived credentials and provide a clear distinction between workload authentication and customer-level authorization.

## 2. Decision

Adopt Google Cloud native workload identity and service-to-service authentication using:

- A dedicated user-managed service account for each Cloud Run service.
- Google-signed OpenID Connect (OIDC) ID tokens for private service-to-service HTTP requests.
- Cloud Run IAM Invoker permissions to restrict access to authorized calling identities.
- Application Default Credentials (ADC) to obtain credentials from the runtime environment.
- No downloaded service-account JSON keys in deployed workloads.

## 3. Workload identities

The initial service identities are:

| Service | Proposed service account |
|---|---|
| API Service | `sa-api-service` |
| Investigation Worker | `sa-investigation-worker` |
| MCP Data Access Service | `sa-mcp-data-access` |

The exact IAM permission matrix and any additional task-invoker identity will be finalized in the detailed security design.

## 4. Communication security

### API to Cloud Tasks

The API Service uses its workload identity to authenticate calls to the Cloud Tasks API. Its permissions are restricted to the required queue operations.

### Cloud Tasks to Investigation Worker

Cloud Tasks invokes the Worker through an authenticated HTTP request using a Google-signed OIDC ID token.

The receiving Cloud Run service grants Invoker permission only to the designated task-calling identity.

### Investigation Worker to MCP Data Access

The Worker obtains a Google-signed OIDC ID token with the MCP service as its audience and invokes the private MCP endpoint.

The MCP service restricts Cloud Run Invoker permission to the authorized Worker identity.

### Frontend to API

User authentication remains based on Firebase Authentication, as defined in ADR-004.

The API verifies the Firebase ID token independently. Cloud Run workload identity does not replace user authentication.

## 5. Authorization separation

Successful workload authentication establishes which service is calling another service.

It does not establish whether the original user may access a particular customer, subscription, service or incident.

Customer-level authorization must be enforced independently by the application and relevant data-access boundaries.

The LLM and ADK agent must never make authoritative authorization decisions.

## 6. Security requirements

- Apply least-privilege IAM permissions.
- Use separate service identities for independently deployed services.
- Keep internal services private where appropriate.
- Validate OIDC token audience and rely on Google Cloud IAM verification.
- Do not embed service-account keys, access tokens or credentials in source code.
- Use attached workload identity and ADC in deployed GCP workloads.
- Keep customer-level authorization separate from service identity.
- Record authenticated workload identity and investigation correlation context in operational logs without logging tokens or secrets.

## 7. Consequences

**Benefits**
- Native GCP authentication and authorization.
- No long-lived service-account keys in deployed workloads.
- Clear service identity boundaries.
- Least-privilege control over private Cloud Run endpoints.
- Consistent authentication for asynchronous Worker invocation and Worker-to-MCP communication.

**Trade-offs**
- Additional service accounts and IAM configuration.
- OIDC audience and token handling must be configured correctly.
- Local development requires a compatible authentication approach.
- Cloud Tasks requires additional IAM configuration to mint OIDC tokens using the designated service account.

## 8. Deferred decisions

- Exact service-account permission matrix.
- Whether Cloud Tasks uses the API service account or a dedicated task-invoker identity.
- Local service-to-service authentication implementation.
- Token audience configuration and endpoint ingress settings.
- Customer-level authorization and asynchronous authorization-context propagation (ADR-006).
- MCP and BigQuery data-access security (ADR-007).
- Audit logging and token revocation considerations.

## 9. Alternatives considered

**Option A — Google-signed OIDC ID tokens and Cloud Run IAM (Selected)**

Native GCP authentication for private service-to-service HTTP calls, integrated with workload identity and least-privilege IAM.

**Option B — Application-managed JWT**

Rejected for the initial architecture because it introduces additional token issuance, signing-key management, validation and rotation responsibilities.

**Option C — API keys or shared secrets**

Rejected because shared secrets provide weaker workload identity guarantees and introduce secret distribution and rotation concerns.
