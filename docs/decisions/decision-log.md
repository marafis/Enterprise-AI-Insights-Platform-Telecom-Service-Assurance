# Project Decision Log

**Project:** Enterprise AI Insights Platform – Telecom Service Assurance  
**Last Updated:** 2026-12-07  
**Owner:** Project Owner

## 1. Purpose

This document provides a central register of significant project decisions.

Detailed architecture decisions are maintained in `docs/architecture/adr/`.

Only explicitly approved decisions are authoritative.

## 2. Decision Status Definitions

| Status | Meaning |
|---|---|
| Proposed | Suggested but not approved |
| Under Review | Being evaluated |
| Approved | Explicitly approved by the Project Owner |
| Superseded | Replaced by a newer approved decision |
| Rejected | Evaluated and not accepted |

## 3. Project Decision Register

| ID | Decision | Status | Date |
|---|---|---|---|
| DEC-001 | Working architecture baseline | Approved | 2026-12-07 |
| DEC-002 | Mermaid architecture documentation convention | Approved | 2026-12-07 |
| DEC-003 | Repository documentation and task management approach | Approved | 2026-12-07 |
| DEC-004 | Documentation Synchronization Rule | Approved | 2026-12-07 |
| DEC-005 | Asynchronous investigation execution model | Approved | 2026-12-07 |

## 4. Project Decisions

### DEC-001 – Working Architecture Baseline

**Status:** Approved

Establish a cost-conscious, local-first Telecom Service Assurance AI platform using Python, FastAPI, Google ADK, Gemini, MCP, BigQuery and Google Cloud.

Approved constraints:

- Target monthly budget €0–€20.
- Avoid fixed running costs.
- One GCP environment initially.
- Local-first development.
- Synthetic telecom data.
- Gemini model family.
- Deterministic business rules separated from LLM reasoning.

The budget is a target, not a guaranteed spending ceiling.

### DEC-002 – Mermaid Architecture Documentation Convention

**Status:** Approved

Use Mermaid source files within `docs/architecture/` as the authoritative architecture diagrams.

Rendered images are not separately maintained sources of truth.

### DEC-003 – Repository Documentation and Task Management Approach

**Status:** Approved

Maintain project context, architecture, specifications, decisions, tasks and progress in the GitHub repository.

Use GitHub Spec Kit for formal specification and implementation workflow.

Use `docs/tasks/` for detailed learning and execution instructions.

The repository is the single source of truth.

### DEC-004 – Documentation Synchronization Rule

**Status:** Approved

Documentation is mandatory for every architecture decision and implementation task.

Before implementing an approved change:

1. Evaluate the proposed change.
2. Obtain explicit Project Owner approval.
3. Identify affected documentation.
4. Update relevant diagrams, ADRs, decision log, project context, progress tracker and task documentation.
5. Review consistency.
6. Present the documentation change summary.
7. Obtain any additional required approval before implementation.

Repository modifications require explicit Project Owner authorization.

### DEC-005 – Asynchronous Investigation Execution Model

**Status:** Approved

**Related ADR:** ADR-002

Execute investigations asynchronously.

The API accepts an investigation request and returns HTTP 202 Accepted with an investigation identifier. Clients retrieve status and results through a separate API operation.

Local execution uses SQLite-backed durable dispatch. GCP execution uses Cloud Tasks with authenticated HTTP delivery to the Worker.

Reliability requirements include:

- Transactional outbox.
- Idempotent execution.
- Bounded retries.
- Recovery of stuck investigations.
- Structured observability.
- Separation of execution status from business outcome.

Cloud Tasks is the initial GCP dispatch mechanism. Pub/Sub and Cloud Run Jobs remain deferred until justified by future requirements.

## 5. Architecture Decision Record Register

| ADR | Subject | Status |
|---|---|---|
| ADR-001 | Service boundaries and deployment topology | Accepted |
| ADR-002 | Asynchronous investigation execution | Accepted |
| ADR-003 | Persistence strategy | Accepted |
| ADR-004 | User authentication and identity provider | Accepted |
| ADR-005 | Service-to-service authentication and workload identity | Accepted |
| ADR-006 | Customer-level authorization and context propagation | Accepted |
| ADR-007 | MCP and BigQuery data-access security | Accepted |

See `docs/architecture/adr/README.md` for the ADR index.

## 6. Architecture Baseline Summary

The approved architecture has three independently deployable services:

1. API Service — FastAPI.
2. Investigation Worker — ADK, Gemini and deterministic domain logic.
3. MCP Data Access Service — approved business tools and BigQuery access.

The approved platform decisions include:

- Asynchronous execution using local SQLite-backed dispatch and Cloud Tasks on GCP.
- SQLite locally and Firestore on GCP for application persistence.
- Firebase Authentication for end-user identity.
- Dedicated service identities and OIDC for private service-to-service calls.
- Hybrid RBAC and customer-level entitlements.
- Independent authorization enforcement at API, Worker and MCP.
- Approved parameterized BigQuery query templates.
- Customer-scoped service accounts and BigQuery RLS for initial customer isolation.
- Deterministic query budgets, data minimization, audit logging and security testing.

The detailed requirements are defined in ADR-001 through ADR-007.

## 7. Decision Governance

- The Project Owner is the final decision-maker.
- Proposed decisions must not be treated as approved architecture.
- Significant architectural decisions require ADRs.
- Superseded decisions remain traceable.
- Approved decisions must be reflected in project context and progress documentation.
- Changes to approved decisions require review and documentation.

## 8. Review

Review this log whenever a project decision is approved, superseded or rejected, or when project scope and constraints change.