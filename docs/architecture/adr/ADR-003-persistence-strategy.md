# ADR-003: Persistence Architecture

- **Status:** Accepted
- **Decision date:** 2026-12-07
- **Related ADRs:** ADR-001, ADR-002

## Context

The platform requires persistence for investigation records, evidence metadata, execution events, ADK sessions and cached results.

The architecture must support:
- Local-first development.
- Asynchronous investigation execution.
- Transactional consistency between investigation creation and execution dispatch.
- Persistent ADK sessions.
- Multiple independently deployed Cloud Run services.
- Usage-based GCP infrastructure with no fixed running costs.
- Cost control appropriate for a personal learning project.

## Decision

Adopt SQLite for local development and Google Cloud Firestore for GCP persistence.

### 1. Local persistence

SQLite will support local application persistence and durable execution dispatch.

### 2. GCP persistence

Firestore will provide persistence for:

- Investigation records and lifecycle state.
- Investigation evidence metadata and references.
- Transactional outbox records.
- ADK session persistence, using ADK FirestoreSessionService subject to pinned-version compatibility verification.

### 3. Transactional outbox

Investigation creation and its corresponding outbox event must be committed atomically in a Firestore transaction.

A dispatcher will retrieve pending outbox events, create Cloud Tasks and update dispatch state.

Cloud Tasks creation is an external operation and cannot participate in the Firestore transaction. Therefore, dispatch must tolerate retries and duplicate task creation.

### 4. ADK sessions

Use the ADK FirestoreSessionService for GCP session persistence, subject to verifying compatibility with the project's pinned Google ADK version.

Use the supported SQLite session implementation locally, subject to compatibility verification.

### 5. Caching

Start with an in-process TTL cache.

Do not introduce Redis or another separately provisioned caching service initially.

Cache keys must include the relevant customer and authorization context. Cached results must never bypass authorization checks.

### 6. Cost constraints

No continuously provisioned database or cache infrastructure is permitted.

Cloud SQL and Redis are excluded from the initial architecture.

Use Firestore's usage-based pricing model and implement:
- Billing alerts.
- Usage and cost monitoring.
- Appropriate quotas and bounded workloads.
- Data retention and lifecycle management.

This decision does not guarantee zero operating cost.

### 7. Storage boundaries

Cloud Run container filesystems must not be used for durable application persistence.

Firestore is the durable GCP persistence platform.

## Consequences

### Positive
- No continuously running database instance.
- Usage-based GCP persistence.
- Native Firestore transaction support for investigation and outbox consistency.
- ADK Firestore session integration can reduce custom implementation work.
- Clear local-to-cloud persistence boundary.

### Trade-offs
- Firestore requires document-oriented data modelling.
- Query patterns and indexes must be designed explicitly.
- Transaction and document-size constraints must be respected.
- Cloud Tasks dispatch remains an external operation requiring idempotency and recovery.
- Local SQLite and GCP Firestore require compatible repository abstractions and verification.

## Deferred decisions
- Final Firestore document and collection schema.
- Data retention and deletion policies.
- Exact ADK version and FirestoreSessionService compatibility.
- Cache invalidation and TTL values.
- Firestore indexes and query optimization.
- Detailed backup and recovery strategy.
- Data encryption and sensitive-data classification details.

## Approval

Approved by the project owner on 2026-12-07.