# ADR-006: Customer-Level Authorization and Context Propagation

**Status:** Accepted  
**Decision date:** 2026-12-07  
**Related decisions:** ADR-001, ADR-002, ADR-003, ADR-004, ADR-005

## 1. Context

The platform must protect telecom customer data and ensure that authenticated users can investigate only customers, services and incidents for which they have explicit authorization.

The architecture uses asynchronous investigation execution. Therefore, user identity and authorization context must remain traceable across API acceptance, task dispatch, Worker execution and MCP data access.

Authentication of a user or workload does not automatically grant access to customer data.

## 2. Decision

Adopt a centralized application authorization capability backed by Firestore, using a hybrid Role-Based Access Control (RBAC) and customer-entitlement model.

Authorization is enforced independently of LLM reasoning and is evaluated at multiple service boundaries.

## 3. Authorization data store

Firestore is the initial authorization data store.

It holds platform authorization information, including:

- User account status.
- Role assignments and role definitions.
- User-to-customer entitlements.
- Permitted investigation capabilities.
- Authorization-related metadata.

Firestore does not become the authoritative source for telecom customer, subscription, network or incident data. BigQuery remains the initial telecom data store.

## 4. Authorization model

Adopt hybrid RBAC and customer-level entitlements.

Authorization requires all relevant checks to pass:

1. The user is authenticated.
2. The user account is active.
3. The user's assigned role permits the requested operation.
4. The requested customer is within the user's authorized scope.
5. The customer's entitlement permits the requested investigation capability.

A role alone never grants access to all customers.

## 5. Authorization lifecycle

### 5.1 API acceptance

The API Service:

- Verifies the Firebase ID token as defined in ADR-004.
- Establishes the authenticated Firebase UID.
- Evaluates user status, role permissions, customer entitlement and requested capability.
- Rejects unauthorized requests before accepting an investigation.
- Persists the verified identity and authorization decision/context with the investigation record.

### 5.2 Asynchronous dispatch

Cloud Tasks carries only the investigation identifier.

It does not carry frontend-supplied identity or authorization claims as trusted authorization evidence.

### 5.3 Worker execution

The Investigation Worker:

- Retrieves the trusted investigation and authorization context from Firestore.
- Revalidates current user status and customer entitlements before sensitive processing.
- Does not treat the original acceptance-time authorization snapshot as a permanent access grant.
- Stops execution when current authorization no longer permits the requested operation.

### 5.4 MCP data access

The MCP Data Access Service independently enforces customer-level authorization before retrieving telecom data.

It must establish the trusted investigation context and verify current authorization rather than blindly trusting customer IDs or authorization claims supplied by an upstream caller.

Only approved, authorized data-access operations may reach BigQuery.

## 6. Defense-in-depth enforcement

Authorization is enforced at three boundaries:

| Boundary | Responsibility |
|---|---|
| API Service | Initial user and request authorization |
| Investigation Worker | Revalidation before investigation processing |
| MCP Data Access Service | Independent authorization before data retrieval |

A successful check at one boundary does not eliminate the responsibility of subsequent boundaries.

## 7. Authorization context propagation

Authorization context is persisted in Firestore and retrieved by trusted services using their workload identities.

The context supports:

- Original authenticated Firebase UID.
- Investigation identifier.
- Requested customer and investigation capability.
- Acceptance-time authorization decision.
- Authorization metadata required for auditability.

The Worker-to-MCP OIDC token authenticates the Worker workload. It does not authenticate the original user or prove customer authorization.

The exact context schema, integrity controls and access permissions are defined in the detailed technical design.

## 8. LLM and ADK restrictions

Gemini and ADK agents must never:

- Grant or revoke user permissions.
- Make authoritative customer-access decisions.
- Override an authorization denial.
- Expand the customer or data scope authorized by deterministic application logic.

Authorization decisions remain deterministic application responsibilities.

## 9. Consequences

**Benefits**
- Clear separation of user authentication, workload authentication and customer authorization.
- Centralized authorization data.
- Customer-level access control.
- Revocation can take effect during asynchronous execution.
- Defense in depth across API, Worker and MCP.
- Improved investigation traceability and auditability.

**Trade-offs**
- Additional Firestore reads and authorization checks.
- Authorization consistency and cache invalidation require careful design.
- Additional service-to-service access controls.
- Detailed schema, policy versioning and audit retention must be designed.

## 10. Deferred decisions

- Exact Firestore authorization schema and indexes.
- Detailed role and permission catalogue.
- Authorization policy versioning and migration.
- Revocation propagation and cache invalidation.
- Authorization-context integrity and tamper protection.
- Exact MCP-to-Firestore access pattern.
- Denial audit events and retention.
- Detailed BigQuery and MCP security controls (ADR-007).

## 11. Alternatives considered

**Pure RBAC**

Rejected because roles alone do not provide sufficient customer-level access isolation.

**Pure relationship-based authorization**

Not selected initially because it introduces additional policy complexity.

**Hybrid RBAC and customer entitlements (Selected)**

Combines understandable enterprise roles with explicit customer-level permissions and investigation capabilities.
