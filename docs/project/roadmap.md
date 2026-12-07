# Project Roadmap

**Project:** Enterprise AI Insights Platform – Telecom Service Assurance  
**Document Owner:** Project Owner  
**Status:** Approved  
**Last Updated:** 2026-12-07

---

## 1. Purpose

This roadmap describes the proposed delivery sequence from project foundation through implementation and GCP deployment.

It is a planning baseline, not a commitment to calendar dates. Work may be refined as architecture decisions, specifications, dependencies and verification results become available.

No implementation phase may bypass the required Project Owner approvals.

## 2. Delivery Strategy

The project will follow these principles:

1. Establish project governance and the reference architecture before application implementation.
2. Use GitHub Spec Kit for the formal specification and implementation workflow.
3. Develop locally first and use synthetic telecom data.
4. Build and verify small increments.
5. Keep deterministic domain logic independent of LLM reasoning.
6. Design security, observability, reliability and cost controls throughout the project.
7. Introduce GCP services only when needed and after reviewing cost, identity and operational implications.
8. Update diagrams, ADRs, decisions, tasks and progress as part of each milestone.

## 3. Roadmap Overview

| Stage | Focus | Key deliverables | Exit condition |
|---|---|---|---|
| 0 | Architecture and specification readiness | Approved reference architecture, ADRs, Spec Kit artifacts | Project Owner approves architecture and implementation specification |
| 1 | Foundation and project setup | Local development foundation, repository conventions, configuration approach | Reproducible local foundation accepted |
| 2 | API Service | FastAPI application structure and approved REST contracts | API behavior meets approved acceptance criteria |
| 3 | AI Agent Service | ADK/Gemini orchestration and controlled agent workflow | Agent behavior and tool boundaries verified |
| 4 | MCP Data Access | MCP tools and approved BigQuery data operations | Data access behavior and authorization controls verified |
| 5 | Persistence | Investigation, session and evidence persistence as approved | Persistence lifecycle and recovery behavior verified |
| 6 | Security | Authentication, authorization, workload identity and secret handling | Security requirements and threat scenarios verified |
| 7 | Testing and Quality | Unit, integration, contract and end-to-end verification | Required verification evidence reviewed |
| 8 | GCP Deployment | Cost-conscious Cloud Run and supporting GCP deployment | Deployment, IAM and cost controls reviewed |
| 9 | Observability and CI/CD | Logging, monitoring, delivery automation and operational guidance | Operational and delivery acceptance criteria met |

Security, observability, reliability, documentation and cost reviews are cross-cutting activities in every stage. Their dedicated stages consolidate and verify the corresponding implementation.

## 4. Stage Details

### Stage 0 — Architecture and Specification Readiness

**Current stage.**

Activities:

- Complete project charter, objectives and scope, roadmap and progress tracker.
- Finalize service boundaries and deployment topology.
- Resolve investigation execution model and API-Agent interaction.
- Define investigation lifecycle, business outcomes and API contracts.
- Evaluate persistence and ADK session requirements.
- Define MCP and BigQuery data-access boundaries.
- Define identity, authentication and authorization responsibilities.
- Evaluate Gemini integration options.
- Complete relevant Mermaid diagrams and ADRs.
- Create and approve the GitHub Spec Kit Constitution, specification, technical plan and task breakdown.

Exit criteria:

- Architecture diagrams are consistent with approved decisions.
- Significant decisions are recorded in ADRs and the decision log.
- The initial specification and technical plan are approved.
- The first implementation task is approved.

### Stage 1 — Foundation and Project Setup

Candidate activities:

- Establish the local Python project and dependency-management approach.
- Define application configuration and environment handling.
- Establish code organization and development conventions.
- Establish local execution and container strategy where justified.
- Define safe handling of local credentials and environment variables.
- Document developer setup and operational commands.

Exit criteria:

- A reproducible local development foundation exists.
- Configuration and secret-handling conventions are documented.
- The foundation meets its approved task acceptance criteria.

### Stage 2 — API Service

Candidate activities:

- Create the FastAPI application structure.
- Implement approved request and response schemas.
- Implement request validation and error mapping.
- Implement caller identity and authorization integration according to the approved security design.
- Implement the approved investigation submission and retrieval contract.

Exit criteria:

- API contracts are implemented and verified.
- Invalid and unauthorized requests are handled as specified.
- API behavior is traceable through documented verification.

### Stage 3 — AI Agent Service

Candidate activities:

- Define Google ADK agent structure and responsibilities.
- Integrate the approved Gemini endpoint and model.
- Define agent instructions and controlled tool usage.
- Implement orchestration and structured result handling.
- Apply execution limits, timeouts and failure handling.

Exit criteria:

- Agent orchestration follows the approved workflow.
- Agent cannot bypass approved tools or deterministic business controls.
- Results conform to the approved application contract.

### Stage 4 — MCP Data Access

Candidate activities:

- Define MCP server and tool contracts.
- Implement validated, narrowly scoped telecom data tools.
- Connect to the synthetic BigQuery dataset.
- Use approved parameterized query patterns.
- Return structured data and evidence references.
- Enforce the approved data authorization model.

Exit criteria:

- Only approved data operations are exposed.
- Query inputs and access controls are verified.
- Data retrieval and failure behavior meet the specification.

### Stage 5 — Persistence

Candidate activities:

- Implement the approved investigation persistence model.
- Integrate ADK session persistence as required.
- Persist evidence and relevant execution metadata.
- Define idempotency, lifecycle transitions, retention and recovery behavior.

Exit criteria:

- Investigation and agent state behavior is documented and verified.
- Recovery and consistency requirements are addressed.

### Stage 6 — Security

Security design begins in Stage 0 and is applied in every implementation stage.

Consolidated activities:

- Verify authentication and authorization boundaries.
- Verify service identity and least-privilege IAM.
- Verify user-level data authorization.
- Verify secret handling and sensitive-data logging controls.
- Review MCP tool exposure and BigQuery permissions.
- Review trust boundaries and threat scenarios.

Exit criteria:

- Approved security requirements have verification evidence.
- No unresolved critical security issue is accepted without explicit review.

### Stage 7 — Testing and Quality

Candidate activities:

- Unit-test deterministic domain logic.
- Verify API and service contracts.
- Verify MCP tool behavior and data access.
- Verify agent behavior with controlled test cases.
- Verify failure, timeout, partial-result and access-denial scenarios.
- Perform integration and end-to-end verification.

Tests will only be run when explicitly requested by the Project Owner.

Exit criteria:

- Required test scenarios and results are documented.
- Known limitations and outstanding defects are visible.
- Acceptance criteria are met or formally dispositioned.

### Stage 8 — GCP Deployment

Candidate activities:

- Confirm deployment topology and supported GCP services.
- Configure service accounts and least-privilege IAM.
- Configure required secrets and environment settings.
- Deploy approved components to Cloud Run.
- Configure required network and service-to-service access.
- Review quotas, budgets, cost drivers and scale-to-zero behavior.

Exit criteria:

- Deployment is reproducible and documented.
- Access controls and runtime configuration are reviewed.
- Actual cost and operational implications are understood.

### Stage 9 — Observability and CI/CD

Observability requirements and instrumentation are introduced throughout implementation.

Consolidated activities:

- Establish structured logging and correlation identifiers.
- Establish service and investigation metrics.
- Measure Gemini usage and BigQuery query cost drivers.
- Establish operational dashboards and alerting where justified.
- Implement approved CI/CD workflows.
- Document release, rollback and operational procedures.

Exit criteria:

- Delivery workflow is reproducible.
- Operational signals support investigation and troubleshooting.
- Cost and reliability indicators are visible.

## 5. Dependencies and Sequencing Notes

- Stage 0 must reach its approval gate before application implementation begins.
- API and Agent contracts must be agreed before their integration is implemented.
- The investigation execution model affects persistence, worker lifecycle, API behavior and recovery design.
- MCP tool contracts and data authorization must be defined before exposing BigQuery operations to the agent.
- Persistence technology must be selected based on investigation lifecycle and ADK session requirements.
- Security is not deferred until Stage 6; Stage 6 is a consolidation and verification stage.
- Testing is planned throughout implementation, even though Stage 7 consolidates quality verification.
- GCP deployment follows local-first development and a cost review.

## 6. Planning and Change Control

No calendar estimates are assigned at this stage. Estimates can be added after task decomposition and dependency review.

The roadmap must be updated when:

- A stage is completed or materially re-planned.
- An approved architecture decision changes sequencing.
- A dependency or risk changes.
- Scope is added, removed or deferred.

Related documents:

- `docs/project/project-charter.md`
- `docs/project/objectives-and-scope.md`
- `docs/project/progress-tracker.md`
- `docs/tasks/README.md`
- `docs/decisions/decision-log.md`