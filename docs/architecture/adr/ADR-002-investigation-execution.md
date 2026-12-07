# ADR-002: Asynchronous Investigation Execution Model

- **Status:** Accepted
- **Decision date:** 2026-12-07
- **Decision owner:** Project Owner
- **Architecture area:** Investigation execution and reliability
- **Related requirements:** REQ-012, REQ-015, REQ-017, REQ-018, REQ-023
- **Related ADR:** ADR-001 – Service Boundaries and Deployment Topology

## 1. Context

Telecom service investigations may require multiple BigQuery data retrieval operations, MCP tool invocations, deterministic domain processing and Gemini model interactions.

Execution time is variable and may exceed the duration appropriate for a synchronous frontend API request.

The platform therefore requires an asynchronous execution architecture that supports:

- Immediate request acknowledgement.
- Independent investigation execution.
- Durable task delivery.
- Investigation status tracking.
- Retry and recovery.
- Duplicate execution protection.
- End-to-end observability.

## 2. Decision

Adopt asynchronous investigation execution.

The API Service will accept investigation requests and return HTTP 202 Accepted with an investigation identifier.

The Investigation Worker will execute accepted investigations independently of the original API request lifecycle.

Clients will retrieve investigation status and results through the API Service.

## 3. API Interaction

### Submit investigation

`POST /v1/investigations`

Expected behavior:

1. Authenticate and authorize the caller.
2. Validate the investigation request.
3. Persist the investigation record.
4. Create a durable execution handoff.
5. Return HTTP 202 Accepted with an investigation identifier.

### Retrieve investigation

`GET /v1/investigations/{investigation_id}`

Expected behavior:

- Verify that the caller is authorized to access the investigation.
- Retrieve its current execution status.
- Return the result when available.
- Return appropriate errors for missing or unauthorized investigations.

## 4. Local Development Execution

Use SQLite-backed durable task dispatch during local development.

The local execution architecture will:

- Persist investigation requests.
- Persist pending execution events.
- Dispatch work to the independently running Investigation Worker.
- Support retry and recovery.
- Prevent duplicate business execution.

Docker Compose is the proposed mechanism for coordinating the local services.

SQLite is approved for the local execution-dispatch implementation. The broader production persistence architecture remains subject to ADR-003.

## 5. GCP Execution Architecture

Use Google Cloud Tasks for asynchronous task delivery.

The proposed execution flow is:

1. API Service persists an investigation and its execution event.
2. API Service submits a task to Cloud Tasks through a reliable dispatch mechanism.
3. Cloud Tasks invokes an authenticated Investigation Worker HTTP endpoint.
4. Worker executes the investigation.
5. Worker persists the execution outcome.
6. Worker acknowledges successful task processing.
7. Cloud Tasks handles retry according to configured policies when delivery or execution fails.

Cloud Run is the target runtime for the API Service and Investigation Worker, subject to runtime validation.

## 6. Reliability Requirements

The execution architecture must support:

### Idempotency

Duplicate task delivery must not cause duplicate business execution or inconsistent investigation results.

### Transactional Outbox

Investigation state and the corresponding execution event must be committed atomically.

A dispatcher will subsequently deliver pending execution events.

### Retry Management

Retryable failures must support bounded retries and backoff.

Non-retryable failures, such as invalid requests or authorization failures, must not be retried indefinitely.

### Recovery

The system must identify investigations that remain in non-terminal states beyond their allowed execution period.

Recovery must avoid unsafe concurrent execution.

### Observability

Execution must support:

- Correlation IDs.
- Investigation identifiers.
- Execution attempt numbers.
- Structured error information.
- Processing duration.
- Retry and recovery metrics.

## 7. Investigation Lifecycle

Execution status and business outcome are separate concepts.

### Execution status

- ACCEPTED
- QUEUED
- RUNNING
- COMPLETED
- FAILED
- CANCELLED

### Business outcome

- SUCCESS
- PARTIAL
- FAILED
- ACCESS_DENIED

A completed execution does not necessarily mean a successful business investigation.

The final lifecycle and transition rules will be detailed in the API and domain specifications.

## 8. Execution Constraints

Google Cloud Tasks HTTP delivery has a maximum task dispatch deadline of 30 minutes.

The initial architecture will use bounded investigation execution units.

For investigations exceeding the initial execution constraint, future options include:

- Splitting work into smaller tasks.
- Persisting checkpoints and resuming execution.
- Evaluating Cloud Run Jobs for longer-running workloads.

These alternatives are not part of the initial implementation decision.

## 9. Alternatives Considered

### Synchronous HTTP execution

Rejected because variable AI and data retrieval execution times make it unsuitable as the primary investigation execution model.

### FastAPI BackgroundTasks

Rejected as the primary execution mechanism because it does not provide durable execution and recovery across application restarts.

### In-memory asyncio queue

Rejected as the primary execution mechanism because pending work can be lost when the process terminates.

### Google Cloud Tasks

Accepted for the initial GCP execution handoff because it provides directed HTTP task delivery and configurable retry behavior.

### Google Cloud Pub/Sub

Deferred because the initial architecture has one primary execution consumer. Pub/Sub may become appropriate when multiple independent consumers need to react to investigation events.

### Cloud Run Jobs

Deferred because the initial use case is directed asynchronous execution rather than batch processing or long-running job orchestration.

## 10. Consequences

### Positive consequences

- API requests return without waiting for investigation completion.
- Investigation execution is separated from the request lifecycle.
- Durable task delivery is supported.
- Retry and recovery mechanisms can be implemented.
- The architecture supports future scaling and operational monitoring.
- Local development can demonstrate asynchronous processing without requiring cloud queue infrastructure.

### Negative consequences

- Requires durable persistence.
- Introduces task dispatch and worker coordination.
- Requires idempotency and recovery logic.
- Introduces additional operational monitoring.
- Cloud Tasks has an execution timeout constraint that must be respected.

These consequences are accepted.

## 11. Decisions Explicitly Deferred

This ADR does not select:

- Production investigation persistence technology.
- ADK session persistence technology.
- Final database schema.
- Detailed API-Agent message schema.
- Final retry counts and backoff configuration.
- Detailed worker concurrency limits.
- Detailed authorization-context propagation.
- Cache technology.

These will be addressed through subsequent architecture decisions and specifications.

## 12. Related Architecture Documentation

The following documentation must reflect this decision:

- `docs/architecture/04-investigation-sequence.mmd`
- `docs/architecture/07-deployment-architecture.mmd`
- `docs/architecture/08-observability-architecture.mmd`
- `docs/architecture/adr/README.md`
- `docs/decisions/decision-log.md`
- `docs/project/PROJECT-CONTEXT.md`
- `docs/project/progress-tracker.md`

## 13. Decision Outcome

Asynchronous investigation execution is approved.

Local development will use SQLite-backed durable task dispatch.

The initial GCP execution architecture will use Cloud Tasks to deliver authenticated HTTP requests to the Investigation Worker.

The architecture must implement idempotency, transactional outbox, bounded retries, recovery and observability.

Production persistence technology remains subject to ADR-003.