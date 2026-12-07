# Architecture Decision Records

**Project:** Enterprise AI Insights Platform – Telecom Service Assurance  
**Owner:** Project Owner

## 1. Purpose

This directory contains Architecture Decision Records (ADRs) documenting significant architecture choices.

Each ADR captures the context, decision, consequences, alternatives and deferred technical considerations.

The Project Owner is the final decision-maker.

## 2. ADR Register

| ADR | Title | Status |
|---|---|---|
| ADR-001 | Service Boundaries and Deployment Topology | Accepted |
| ADR-002 | Asynchronous Investigation Execution Model | Accepted |
| ADR-003 | Persistence Architecture | Accepted |
| ADR-004 | User Authentication and Identity Provider | Accepted |
| ADR-005 | Service-to-Service Authentication and Workload Identity | Accepted |
| ADR-006 | Customer-Level Authorization and Context Propagation | Accepted |
| ADR-007 | MCP and BigQuery Data Access Security | Accepted |

## 3. Decision Summary

### ADR-001 — Service Boundaries and Deployment Topology

Three independently deployable services:

- API Service.
- Investigation Worker.
- MCP Data Access Service.

Local-first development and Cloud Run as the target GCP runtime, subject to runtime validation.

### ADR-002 — Asynchronous Investigation Execution

- HTTP 202 acceptance model.
- SQLite-backed durable dispatch locally.
- Cloud Tasks on GCP.
- Transactional outbox, idempotency, bounded retries and recovery.
- Execution status separated from business outcome.

### ADR-003 — Persistence Architecture

- SQLite locally.
- Firestore on GCP.
- Firestore for investigation state, outbox, authorization data and ADK session persistence subject to compatibility verification.
- In-process TTL cache initially.
- No Cloud SQL or Redis initially.

### ADR-004 — User Authentication

- Firebase Authentication.
- Firebase Admin SDK token verification.
- Firebase UID as initial external user identity.
- Authentication remains distinct from customer-level authorization.

### ADR-005 — Service-to-Service Authentication

- Dedicated workload service account per service.
- Google-signed OIDC ID tokens for private service-to-service calls.
- Cloud Run Invoker permissions restricted to authorized callers.
- No deployed service-account JSON keys.

### ADR-006 — Customer-Level Authorization

- Firestore authorization data.
- Hybrid RBAC and customer-level entitlements.
- Authorization snapshot at acceptance and revalidation before sensitive execution.
- Independent enforcement at API, Worker and MCP.
- Trusted authorization context retrieved from Firestore.
- LLM cannot grant or expand permissions.

### ADR-007 — MCP and BigQuery Security

- Dedicated MCP workload identity.
- Approved parameterized SQL templates.
- Customer-scoped service accounts and BigQuery RLS.
- Narrow service-account impersonation.
- Protected Firestore execution-identity mapping.
- Terraform and controlled provisioning.
- Deterministic query budgets.
- PII minimization, security audit records and MCP tool protections.
- Layered automated security verification using synthetic data.

## 4. ADR Lifecycle

| Status | Meaning |
|---|---|
| Proposed | Draft under review |
| Accepted | Explicitly approved by the Project Owner |
| Rejected | Evaluated and not accepted |
| Superseded | Replaced by a newer decision |

An ADR must not be marked Accepted before explicit approval.

Publication status is separate from decision status.

## 5. ADR Governance

1. Identify the architectural question.
2. Document the context and constraints.
3. Evaluate realistic alternatives.
4. Explain consequences and trade-offs.
5. Obtain explicit Project Owner approval.
6. Publish the accepted ADR through the Project Owner.
7. Verify the published version read-only.
8. Synchronize related diagrams, project context, decision log and progress tracker.

## 6. Technical Validation

An accepted ADR establishes the approved architectural direction. It does not imply that all implementation details have been validated.

Technical validation, library compatibility, exact IAM permissions, resource configuration, numerical limits and implementation details belong in the technical plan and relevant tasks.

## 7. Repository Governance

ChatGPT repository access is read-only.

The Project Owner reviews and publishes all changes.

No tests or implementation actions are performed without explicit authorization.