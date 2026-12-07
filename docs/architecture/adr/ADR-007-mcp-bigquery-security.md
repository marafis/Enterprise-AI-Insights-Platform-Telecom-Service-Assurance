# ADR-007: MCP and BigQuery Data Access Security

**Status:** Proposed — architectural decisions approved; publication pending  
**Decision date:** 2026-12-07  
**Related ADRs:** ADR-001, ADR-002, ADR-003, ADR-004, ADR-005, ADR-006

## 1. Context

The platform requires secure, controlled access to synthetic telecom data stored in BigQuery.

The Investigation Worker uses Google ADK and Gemini to coordinate investigations through MCP business tools.

The architecture must ensure that:
- Customer data is isolated.
- AI agents cannot bypass authorization.
- BigQuery access follows least privilege.
- Queries are restricted to approved business operations.
- Sensitive data is minimized before LLM invocation.
- All security-sensitive operations are auditable.
- Query execution and AI usage remain cost-controlled.

The platform is initially a personal learning project using one standalone GCP project, without a Google Cloud Organization.

## 2. Decision

Adopt defense-in-depth security across the MCP and BigQuery data-access boundary.

### 2.1 BigQuery workload identity

Use a dedicated MCP workload service account:

`sa-mcp-data-access`

Use Cloud Run attached service identity and Application Default Credentials.

Do not deploy service-account JSON keys.

### 2.2 Query execution model

Expose approved MCP business tools backed by predefined parameterized SQL templates.

Examples:
- `get_customer_overview(customer_id)`
- `get_customer_incidents(customer_id, time_range)`
- `get_service_health(customer_id, service_id)`
- `get_network_events(customer_id, time_range)`

Arbitrary LLM-generated SQL is prohibited.

### 2.3 Customer isolation and Row-Level Security

Use defense in depth:

1. MCP independently validates current customer authorization.
2. MCP retrieves trusted investigation context from Firestore.
3. MCP resolves the customer execution identity.
4. MCP impersonates the appropriate customer-scoped service account.
5. BigQuery executes queries using that identity.
6. BigQuery Row-Level Security restricts access to the corresponding customer's rows.

MCP authorization remains mandatory even when BigQuery RLS is enabled.

### 2.4 Customer-scoped service accounts

Create separate customer-scoped service accounts for the initial synthetic customers.

Examples:
- `sa-customer-001`
- `sa-customer-002`

Each customer identity receives:
- `roles/bigquery.jobUser` on the query project.
- `roles/bigquery.dataViewer` on explicitly approved tables.
- Appropriate BigQuery RLS policy membership.

The MCP workload identity does not receive direct data-reading permissions on protected customer tables under this execution model.

### 2.5 Impersonation permissions

Create a project-level custom IAM role:

`bigqueryCustomerImpersonator`

Required permission:

`iam.serviceAccounts.getAccessToken`

Grant this role to `sa-mcp-data-access` on individually approved customer service accounts.

Do not grant impersonation permissions broadly at project level.

Validate custom-role support and the restricted impersonated-credentials flow before implementation.

### 2.6 Customer execution identity mapping

Maintain customer-to-service-account mappings in a dedicated Firestore collection:

`customer_execution_identities`

Each record contains:
- Canonical customer ID.
- Approved service-account resource name.
- Lifecycle status.
- Relevant provisioning metadata.

MCP has read-only access.

Administrative provisioning identities have restricted write permissions.

Missing, disabled or invalid mappings must fail closed.

The LLM cannot read, modify or select execution identity mappings.

### 2.7 Provisioning and lifecycle management

Use Terraform to manage:
- Customer service accounts.
- IAM permissions.
- BigQuery security infrastructure.
- Relevant infrastructure configuration.

Use a controlled administrative provisioning workflow to:
- Validate infrastructure configuration.
- Register customer identity mappings in Firestore.
- Verify IAM and RLS configuration.
- Activate customer execution identities.

Deprovisioning must disable execution before removing infrastructure permissions.

Partially provisioned identities must never become active.

### 2.8 Impersonated credential lifecycle

Use short-lived impersonated credentials with an in-memory cache per MCP instance.

- Cache credential objects rather than raw access-token strings.
- Isolate cache entries by target service-account identity.
- Use Google authentication libraries to manage token expiration and refresh.
- Never persist access tokens in Firestore or SQLite.
- Never expose credentials in application logs.
- Revalidate customer authorization for each investigation.

No Redis or external credential cache is required initially.

### 2.9 Query execution safeguards

Implement comprehensive deterministic query budgets.

Controls include:
- Approved SQL templates only.
- Maximum bytes billed.
- Query execution deadlines.
- Dry-run validation where appropriate.
- Bounded time ranges.
- Maximum result rows.
- Maximum response size.
- Controlled pagination.
- Maximum MCP tool calls per investigation.
- Total query budget per investigation.
- Query usage and cost telemetry.

Numerical limits will be established during technical planning.

Gemini cannot modify or bypass these limits.

### 2.10 Sensitive data protection

Apply defense-in-depth data minimization.

Controls include:
- Explicit field allowlists for MCP tools.
- PII exclusion and redaction before LLM invocation.
- Sensitive-field classification.
- Validation and sanitization of free-text incident descriptions.
- Structured response validation.
- Separation of technical evidence from customer-identifying information.

Credentials, access tokens and secrets must never enter LLM prompts or responses.

BigQuery policy tags and column-level security remain future hardening capabilities.

### 2.11 Audit logging

Use dedicated Firestore security audit records and Cloud Logging.

Record relevant events:
- Authentication and authorization decisions.
- Customer execution identity resolution.
- Impersonation attempts.
- BigQuery query execution.
- Tool invocations.
- LLM usage and execution metrics.
- Investigation outcomes.
- Security failures.

Use investigation IDs and correlation IDs for traceability.

Do not log secrets, raw tokens or unrestricted customer records.

Firestore audit records require restricted write permissions, administrative controls and explicit retention policies. Firestore is not assumed to be inherently immutable.

### 2.12 Error handling

Implement structured error handling across API, Worker and MCP.

Requirements:
- Consistent internal error categories.
- Safe external API error responses.
- Correlation and investigation identifiers.
- No sensitive infrastructure information in client responses.
- No retries for authorization failures.
- Bounded retries for transient infrastructure failures.
- Fail closed when authorization cannot be verified.
- Controlled handling of Firestore, IAM, BigQuery and Gemini failures.

Execution status remains separate from business outcome.

### 2.13 MCP tool security

Implement a defense-in-depth MCP tool gateway.

Requirements:
- Explicit tool allowlists.
- Strict input schemas.
- Independent authorization for every invocation.
- Trusted investigation context retrieved from Firestore.
- Customer scope determined by trusted backend context.
- No arbitrary SQL.
- No infrastructure administration tools exposed to Gemini.
- Audit sensitive tool invocations.

Gemini proposes tool calls; deterministic MCP application logic decides whether they are permitted.

### 2.14 Prompt injection protection

Treat retrieved telecom data as untrusted evidence.

Controls:
- Separate trusted instructions from retrieved evidence.
- Never treat instructions embedded in retrieved records as authoritative.
- Prevent retrieved content from expanding customer scope.
- Validate tool arguments and outputs.
- Validate final findings against evidence references.
- Record relevant suspicious activity.

Prompt instructions are not considered a sufficient security boundary.

### 2.15 Security verification

Implement layered automated security verification using Python and pytest.

Test coverage includes:
- Firebase authentication.
- Customer authorization.
- Service-account impersonation.
- BigQuery RLS isolation.
- MCP tool validation.
- Arbitrary SQL rejection.
- Prompt injection.
- Sensitive data leakage.
- Infrastructure failures.
- Audit record correctness.

Use synthetic customer data.

Cross-customer isolation must be a critical acceptance criterion.

Tests must not be executed without explicit authorization.

## 3. Consequences

### Positive consequences

- Strong separation between application authorization and BigQuery IAM.
- Customer-level database isolation.
- Reduced impact of unauthorized tool requests.
- Controlled AI access to telecom data.
- Improved auditability and traceability.
- Cost-aware query execution.
- Reusable MCP data-access boundary.
- Demonstration of enterprise security engineering practices.

### Trade-offs

- Additional customer-scoped service accounts.
- More complex IAM configuration.
- Impersonation and credential lifecycle management.
- Terraform and provisioning workflow complexity.
- Firestore mapping consistency requirements.
- Additional operational and security testing effort.

A service account per customer is appropriate for the initial synthetic learning dataset but must be reassessed for large enterprise deployments.

## 4. Deferred technical decisions

The following will be resolved during technical planning:

- Exact Firestore collection and document schemas.
- Exact RLS policy definitions and lifecycle.
- IAM role definitions and bindings.
- Service-account provisioning implementation.
- Credential cache concurrency and expiration behavior.
- Query budget numerical thresholds.
- PII classification and redaction rules.
- Audit retention and deletion policies.
- Detailed error codes and API response schemas.
- Security test fixtures and acceptance thresholds.
- Terraform module structure.

## 5. Alternatives considered

- Shared MCP service account with MCP-only filtering.
- Direct Google OAuth for end-user BigQuery access.
- Workforce Identity Federation.
- Dataset-wide rather than table-level permissions.
- Broad Token Creator role instead of a narrow custom role.
- Arbitrary SQL generated by the LLM.
- External Redis credential cache.
- External Redis credential cache.

These alternatives were not selected for the initial architecture.

## 6. Approval

All architectural decisions in this ADR have been reviewed and approved individually during the GAP-04.4 decision process.

Repository publication remains subject to final document review by the project owner.