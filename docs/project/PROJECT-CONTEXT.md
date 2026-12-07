# Enterprise AI Insights Platform – Project Context

**Project:** Enterprise AI Insights Platform – Telecom Service Assurance  
**Document:** Project Context and Handover  
**Status:** Architecture decision baseline approved; documentation synchronization in progress  
**Last Updated:** 2026-12-07  
**Document Owner:** Project Owner

## 1. Project Overview

### 1.1 Business Objective

Build an enterprise-grade AI-powered Telecom Service Assurance Insights Platform using Python, FastAPI, Google ADK, Gemini, MCP, BigQuery and Google Cloud Platform.

The platform investigates telecom service issues by combining authoritative telecom data, deterministic business rules and AI-powered reasoning.

Investigation results must be structured, explainable and supported by traceable evidence.

### 1.2 Target Outcome

Deliver a secure, observable, reliable and cost-conscious cloud-native application demonstrating the capabilities required for a Backend and GCP AI Platform Developer role.

### 1.3 Initial Business Scenarios

- Customer service investigation.
- Subscription and service health analysis.
- Network health investigation.
- Incident and outage correlation.
- Evidence collection and correlation.
- Investigation findings and recommendations.
- Customer authorization and access restrictions.

## 2. Project Owner Background and Teaching Approach

The Project Owner has extensive enterprise software engineering and architecture experience, strong Java/Spring Boot and distributed systems knowledge, AWS Solutions Architect Associate certification, Google Cloud Professional Machine Learning Engineer certification, and hands-on GCP experience.

Python is a development area. Teach Python and FastAPI progressively using Java/Spring Boot comparisons.

For each learning task:

1. Explain the business requirement.
2. Explain the architecture.
3. Compare with Java/Spring Boot equivalents.
4. Explain relevant Python concepts.
5. Provide an exercise before the solution.
6. Implement in small increments.
7. Explain code line by line.
8. Review and verify the implementation.
9. Discuss security, reliability and cost.
10. Prepare the Project Owner to defend the design in interviews.

Teach one topic at a time. Challenge design decisions constructively.

## 3. Technology Stack

| Area | Technology |
|---|---|
| Programming language | Python |
| API framework | FastAPI |
| Agent framework | Google ADK |
| Model family | Gemini |
| Model integration | Vertex AI / Gemini integration path to be validated |
| Agent-to-tool protocol | MCP |
| Telecom data | BigQuery |
| Application runtime | Cloud Run |
| User authentication | Firebase Authentication |
| Workload identity | Google Cloud IAM and dedicated service accounts |
| Authorization data | Firestore |
| Application persistence | SQLite locally; Firestore on GCP |
| Asynchronous dispatch | SQLite-backed durable dispatch locally; Cloud Tasks on GCP |
| Secrets | Secret Manager where required |
| Observability | Cloud Logging and Cloud Monitoring |
| Infrastructure as code | Terraform |
| Containerization | Docker |
| CI/CD | GitHub Actions / GCP integration |
| Architecture diagrams | Mermaid |
| Development environment | IntelliJ IDEA and local development |

## 4. Approved Project Constraints

### 4.1 Cost and Environment

- Target monthly budget: €0–€20.
- The budget is a target, not a guaranteed spending ceiling.
- Avoid fixed running costs.
- Do not introduce continuously provisioned database or cache infrastructure.
- Use one GCP environment initially.
- Develop locally first; deploy to GCP later.
- Use synthetic telecom data.
- Prefer serverless and usage-based services.
- Apply quotas, bounded workloads, billing alerts and cost monitoring.

Cloud usage can still incur charges, including usage beyond free quotas.

### 4.2 Development Governance

- The Project Owner makes final architecture, security, specification and implementation decisions.
- No application implementation before the relevant specification, technical plan and tasks are approved.
- ChatGPT repository access is read-only.
- The Project Owner reviews and publishes all repository changes.
- No tests are run unless explicitly requested.
- No local or repository files are modified by ChatGPT.

## 5. Architecture Principles

1. Use domain-oriented service boundaries where justified.
2. Avoid unnecessary microservice proliferation.
3. Separate API, application, domain, infrastructure and security responsibilities.
4. Separate deterministic business logic from LLM reasoning.
5. Use explicit API and service contracts.
6. Apply least privilege and zero-trust security.
7. Prevent unrestricted LLM access to BigQuery.
8. Use approved MCP tools for controlled data access.
9. Design for reliability, observability and cost control.
10. Preserve investigation evidence and traceability.
11. Treat retrieved telecom data as untrusted evidence.
12. Enforce authorization deterministically outside the LLM.

## 6. Approved Architecture Baseline

### 6.1 Deployment Boundaries

ADR-001 approves three independently deployable services:

1. **API Service:** FastAPI REST API, authentication, request validation, initial authorization and investigation lifecycle APIs.
2. **Investigation Worker:** Google ADK, Gemini, orchestration, deterministic domain logic, evidence correlation and MCP client.
3. **MCP Data Access Service:** Approved business tools, independent authorization enforcement and controlled BigQuery access.

### 6.2 Investigation Execution

ADR-002 approves asynchronous investigation execution.

- API accepts an investigation request and returns HTTP 202 with an investigation identifier.
- Client retrieves status and results through the API.
- Local development uses SQLite-backed durable dispatch.
- GCP uses Cloud Tasks with authenticated HTTP delivery to the Worker.
- Use transactional outbox, idempotency, bounded retries, recovery and structured observability.
- Cloud Tasks delivery and execution must tolerate duplicate attempts.
- The Cloud Tasks HTTP task deadline is an initial 30-minute constraint.

Execution status is distinct from business outcome.

Execution statuses:

- ACCEPTED
- QUEUED
- RUNNING
- COMPLETED
- FAILED
- CANCELLED

Business outcomes:

- SUCCESS
- PARTIAL
- FAILED
- ACCESS_DENIED

### 6.3 Persistence

ADR-003 approves:

- SQLite for local application persistence and durable dispatch.
- Firestore for GCP application persistence.
- Firestore for investigation lifecycle, evidence metadata/references, transactional outbox and authorization data.
- Firestore ADK session persistence using the supported ADK Firestore session implementation, subject to version compatibility validation.
- Supported SQLite ADK session persistence locally, subject to compatibility validation.
- In-process TTL cache initially.
- No Cloud SQL or Redis initially.

### 6.4 User Authentication

ADR-004 approves Firebase Authentication as the initial user identity provider.

- FastAPI verifies Firebase ID tokens using the Firebase Admin SDK.
- Firebase UID is the initial external user identifier.
- Authentication is distinct from customer-level authorization.
- A valid token does not automatically grant access to a customer.

### 6.5 Service-to-Service Authentication

ADR-005 approves:

- Dedicated user-managed service accounts per Cloud Run service.
- Google-signed OIDC ID tokens for private service-to-service HTTP calls.
- Cloud Run Invoker permissions restricted to appropriate caller identities.
- Application-level customer authorization independent of workload authentication.
- No service-account JSON keys in deployed workloads.
- Application Default Credentials and attached service identity on GCP.

### 6.6 Customer-Level Authorization

ADR-006 approves:

- Firestore as the platform authorization data store.
- Hybrid RBAC and customer-level entitlements.
- Snapshot authorization context at investigation acceptance.
- Revalidate current user status and entitlements before sensitive execution.
- Enforce authorization independently at API, Worker and MCP boundaries.
- Persist trusted authorization context in Firestore.
- Cloud Tasks payload contains the investigation identifier, not user-supplied authorization claims.
- LLM/ADK cannot grant, revoke or expand permissions.

### 6.7 MCP and BigQuery Security

ADR-007 approves:

- Dedicated MCP workload identity.
- Approved parameterized SQL templates only.
- No arbitrary LLM-generated SQL.
- Customer-scoped service accounts for the initial synthetic dataset.
- MCP authorization plus BigQuery Row-Level Security.
- Narrow service-account impersonation permissions.
- Protected Firestore customer-to-execution-identity mapping.
- Terraform-managed IAM and infrastructure provisioning.
- Short-lived impersonated credentials with in-memory credential-object caching.
- Deterministic query budgets and safeguards.
- Explicit field allowlists and PII minimization.
- Structured security audit records and operational logs.
- Defense-in-depth MCP tool gateway and prompt-injection protections.
- Automated layered security verification using synthetic data.

The one-service-account-per-customer approach is an initial learning-project design and must be reassessed for large enterprise customer populations.

## 7. Investigation Outcome Contract

Business outcomes:

- SUCCESS
- PARTIAL
- FAILED
- ACCESS_DENIED

The application and deterministic domain rules determine these outcomes. The LLM cannot override authorization or authoritative business rules.

## 8. Outstanding Technical Validation

Approved architecture does not mean every implementation detail has already been validated.

The following must be resolved during technical planning:

- Exact ADK version and session-service compatibility.
- Gemini integration path and model selection.
- API/Worker/MCP service contracts.
- Firestore document and collection schemas.
- Transactional outbox and dispatcher implementation details.
- Cloud Tasks identity and retry configuration.
- Firebase revocation-check policy.
- Custom IAM role support and impersonated credential behavior.
- BigQuery table-level permissions and RLS policy implementation.
- Terraform resource and module design.
- Query budget thresholds.
- PII classification and redaction rules.
- Audit retention and deletion policies.
- Detailed API error and response schemas.
- Cache TTL and invalidation behavior.
- Backup and recovery strategy.

These are technical planning and verification items, not unapproved changes to the architectural baseline.

## 9. Architecture Documentation Standards

Mermaid source files are authoritative architecture diagrams.

Location: `docs/architecture/`

Expected diagrams:

- System context.
- Container architecture.
- Component architecture.
- Investigation sequence.
- Data architecture.
- Security architecture.
- Deployment architecture.
- Observability architecture.

ADRs are maintained in `docs/architecture/adr/`.

Rendered diagrams are not separately maintained sources of truth.

## 10. Repository Documentation Standards

The repository is the single source of truth.

- `docs/project/` — project context, scope, roadmap and progress.
- `docs/architecture/` — diagrams and architecture documentation.
- `docs/architecture/adr/` — approved and proposed ADRs.
- `docs/decisions/` — central project decision log.
- `docs/spec-kit/` — formal specifications, plans and tasks, following adopted Spec Kit conventions.
- `docs/tasks/` — detailed execution and learning tasks.

Every implementation task must include business context, architecture impact, relevant diagrams, Java comparison, Python concepts, implementation steps, security, reliability, cost, acceptance criteria, verification and interview preparation.

## 11. Engineering Workflow

Use GitHub Spec Kit:

1. Constitution.
2. Specification.
3. Clarification.
4. Technical plan.
5. Tasks.
6. Implementation.
7. Analysis and verification.

Require Project Owner approval for architecture, security, specifications, technical plans and implementation.

Repository collaboration:

1. Inspect before proposing changes.
2. Preserve existing work.
3. Treat designated reference material as read-only.
4. Never expose credentials, tokens or secrets.
5. ChatGPT provides proposed changes and complete content.
6. Project Owner reviews and publishes.
7. ChatGPT verifies published content read-only.
8. Do not run tests without explicit authorization.

## 12. Current Project Progress

**Current stage:** Architecture decision baseline approved; documentation synchronization in progress.

| Workstream | Status |
|---|---|
| Project foundation documents | Published, previously reported by Project Owner |
| Working architecture baseline | Approved |
| ADR-001 service boundaries | Approved and published |
| ADR-002 asynchronous execution | Approved and published |
| ADR-003 persistence | Approved and published |
| ADR-004 user authentication | Approved |
| ADR-005 service-to-service authentication | Approved and published |
| ADR-006 customer authorization | Approved and published |
| ADR-007 MCP and BigQuery security | Approved and published |
| Architecture documentation synchronization | In progress |
| GitHub Spec Kit Constitution | Not started |
| GitHub Spec Kit Specification | Not started |
| Application implementation | Not started |
| Testing | Not started |
| GCP deployment | Not started |

## 13. Next Actions

1. Complete documentation synchronization.
2. Review and approve the consolidated architecture baseline.
3. Create and approve the GitHub Spec Kit Constitution.
4. Create the initial platform specification.
5. Resolve specification clarifications.
6. Create the technical plan.
7. Break the plan into detailed implementation tasks.
8. Obtain approval for the first implementation task.

No application implementation has started.

## 14. Change History

| Date | Change |
|---|---|
| 2026-12-07 | Initial project context established |
| 2026-12-07 | Working architecture baseline approved |
| 2026-12-07 | Mermaid documentation convention approved |
| 2026-12-07 | Repository documentation governance approved |
| 2026-12-07 | ADR-001 through ADR-007 architecture decisions reviewed and approved |

## 15. Instructions for Future Project Conversations

Before continuing work:

1. Read this document.
2. Read the progress tracker.
3. Read the current specification or task.
4. Review relevant diagrams and ADRs.
5. Check repository state if repository access is available.
6. Identify the last completed task.
7. Identify outstanding technical validations and blockers.
8. Propose the next action without bypassing required approvals.

Treat the repository as the authoritative source of published project decisions and progress.

Never treat an unapproved proposal as an accepted architectural decision.