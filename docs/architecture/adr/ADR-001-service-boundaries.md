# ADR-001: Service Boundaries and Deployment Topology

- **Status:** Accepted
- **Decision date:** 2026-12-07
- **Decision owner:** Project Owner
- **Architecture area:** Application architecture and deployment
- **Related requirements:** REQ-001, REQ-002, REQ-007, REQ-009, REQ-010, REQ-012, REQ-020

## 1. Context

The Enterprise AI Insights Platform requires clear separation between API handling, AI-assisted investigation execution and controlled enterprise data access.

The architecture must support:

- Independent deployment and scaling.
- Secure service-to-service communication.
- Independent MCP security and reuse.
- Separation of deterministic business logic from LLM reasoning.
- Local-first development and cost control.
- Future evolution towards additional applications and AI capabilities.

The MCP service must be independently deployable and reusable by other applications without requiring those applications to depend on the Investigation Worker.

## 2. Decision

Adopt **Option C: Three independently deployable application services**.

### 2.1 API Service

**Technology:** Python and FastAPI.

Responsibilities:

- Expose versioned REST APIs.
- Authenticate callers and enforce API-level authorization.
- Validate investigation requests.
- Manage investigation submission and retrieval.
- Coordinate asynchronous investigation execution.
- Return structured API responses and errors.

The API Service must not execute complex AI reasoning or directly query BigQuery.

### 2.2 Investigation Worker

**Technology:** Python, Google ADK and Gemini.

Responsibilities:

- Execute accepted investigations.
- Coordinate agent workflows and tool invocation.
- Integrate with Gemini.
- Apply deterministic telecom domain rules.
- Correlate retrieved evidence.
- Manage investigation execution and session context.
- Produce structured and explainable investigation outcomes.

Deterministic business rules must remain outside the LLM reasoning process.

The Investigation Worker must not have unrestricted direct access to BigQuery.

### 2.3 MCP Data Access Service

**Technology:** Python, MCP and BigQuery client libraries.

Responsibilities:

- Expose approved MCP tools.
- Authenticate calling workloads.
- Enforce operation and resource-level authorization.
- Validate tool inputs.
- Execute approved and parameterized BigQuery queries.
- Return structured evidence.

The MCP service must not make AI-driven business decisions or expose arbitrary SQL execution.

It must remain independently deployable and reusable by other authorized applications.

## 3. Deployment decisions

The following deployment principles are approved:

1. Each application service has its own application entry point and deployment boundary.
2. Development starts locally.
3. Docker Compose is the proposed mechanism for coordinating the local development environment.
4. Cloud Run is the target GCP deployment platform, subject to runtime suitability validation.
5. The initial GCP deployment will use a single environment.
6. Independent deployment does not require continuously running infrastructure during local development.
7. Scale-to-zero should be considered where technically appropriate.

## 4. Security principles

Each service must have a clearly defined workload identity.

Proposed identities:

- API Service account.
- Investigation Worker service account.
- MCP Service account.

Service-to-service communication must be authenticated.

A valid workload identity does not automatically authorize access to every customer's data.

Customer-level authorization must be enforced independently of basic service authentication. Passing a customer identifier alone is not sufficient proof of authorization.

Detailed authorization-context propagation and enforcement will be specified in a separate security decision.

## 5. Service communication

The logical interaction model is:

1. Frontend communicates with the API Service through versioned REST APIs.
2. API Service accepts and records an investigation request.
3. API Service hands execution to a separately managed execution mechanism.
4. Investigation Worker executes the investigation.
5. Investigation Worker invokes approved MCP tools.
6. MCP retrieves authorized data from BigQuery.
7. Investigation Worker persists the investigation outcome.
8. Frontend retrieves investigation status and results through the API Service.

The execution handoff technology and persistence technology are intentionally not selected in this ADR.

## 6. Alternatives considered

### Option A – Single application service

Combine API, agent and MCP responsibilities.

Rejected because it does not provide the required independent MCP deployment and security boundary.

### Option B – Two application services

Combine API and Investigation Worker separately from the MCP capability, or embed MCP within the Worker.

Rejected because the MCP service must be independently deployable and reusable.

### Option C – Three independently deployable services

Separate API, Investigation Worker and MCP Data Access Service.

Accepted because it provides the required security boundaries, independent deployment, reuse and scaling capabilities.

## 7. Consequences

### Positive consequences

- Clear service responsibilities and ownership.
- Independent deployment and scaling.
- Independent MCP security and release lifecycle.
- Potential MCP reuse by other authorized applications.
- Separation of AI orchestration, domain logic and data access.
- Better architectural extensibility.

### Negative consequences

- Additional service-to-service authentication.
- More configuration and deployment management.
- Increased operational observability requirements.
- More integration and contract testing.
- Additional infrastructure complexity compared with a single service.

These consequences are accepted because they support the project's explicit architectural requirements.

## 8. Decisions explicitly deferred

This ADR does not decide:

- Execution queue or messaging technology.
- Persistence technology.
- ADK session persistence implementation.
- Detailed authorization-context propagation.
- Gemini Developer API versus Vertex AI integration.
- Final agent runtime implementation details.
- Cache technology.
- Detailed CI/CD implementation.

These decisions will be evaluated and recorded separately.

## 9. Related architecture documentation

The following documentation must reflect this decision:

- `docs/architecture/01-system-context.mmd`
- `docs/architecture/02-container-architecture.mmd`
- `docs/architecture/03-component-architecture.mmd`
- `docs/architecture/06-security-architecture.mmd`
- `docs/architecture/07-deployment-architecture.mmd`
- `docs/architecture/README.md`
- `docs/architecture/adr/README.md`
- `docs/decisions/decision-log.md`
- `docs/project/PROJECT-CONTEXT.md`
- `docs/project/progress-tracker.md`

## 10. Decision outcome

Option C is approved.

The platform will consist of three independently deployable application services: API Service, Investigation Worker and MCP Data Access Service.

This ADR establishes the service boundaries and deployment direction. Detailed implementation choices remain subject to subsequent architecture decisions and approval.