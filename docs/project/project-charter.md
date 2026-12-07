# Project Charter

**Project:** Enterprise AI Insights Platform – Telecom Service Assurance  
**Document Owner:** Project Owner  
**Status:** Approved  
**Last Updated:** 2026-12-07

---

## 1. Executive Summary

The Enterprise AI Insights Platform – Telecom Service Assurance project will design and build an enterprise-oriented platform that assists telecom service-assurance investigations.

The platform will combine authoritative telecom data, deterministic business rules and AI-assisted reasoning. It will use Python, FastAPI, Google ADK, Gemini, MCP, BigQuery and Google Cloud Platform.

The intended result is an explainable investigation outcome supported by traceable evidence. The platform must preserve clear boundaries between API handling, agent orchestration, deterministic domain logic and controlled data access.

The project is also a practical engineering programme to demonstrate the capabilities expected of a Backend and GCP AI Platform Developer.

## 2. Business Problem and Opportunity

Telecom service assurance investigations can require information to be gathered and correlated across customers, subscriptions, network health, incidents and service relationships.

This project explores how an AI-assisted platform can coordinate those investigation steps while retaining enterprise controls:

- Data must be retrieved through approved interfaces.
- Deterministic business rules must remain authoritative.
- The LLM may reason over retrieved evidence and explain findings, but must not make authorization decisions or override business rules.
- Investigation outcomes must communicate success, partial completion, failure or access denial explicitly.
- Results should be explainable and traceable to supporting evidence.

The project is a technical demonstrator using synthetic data. It is not an authorization to connect to production telecom data or systems.

## 3. Vision

Deliver a secure, observable, cost-conscious and cloud-native telecom service-assurance platform that demonstrates how enterprise backend engineering and AI-agent orchestration can work together without surrendering deterministic controls to an LLM.

## 4. Project Objectives

1. Design and document a clear, domain-oriented reference architecture.
2. Build REST API capabilities using Python and FastAPI.
3. Integrate Google ADK and Gemini for controlled investigation orchestration.
4. Expose approved data operations through MCP.
5. Use BigQuery with synthetic telecom data as the initial analytical data source.
6. Separate deterministic telecom business rules from LLM reasoning.
7. Define explicit contracts, investigation outcomes and evidence traceability.
8. Apply least-privilege security and appropriate identity boundaries.
9. Develop reliable, testable and observable application components.
10. Demonstrate a practical local-first development path and evaluate a cost-conscious GCP deployment.
11. Build the project using the agreed GitHub Spec Kit workflow and maintain repository documentation as the source of truth.

## 5. Initial Business Capabilities

The initial capability scope includes investigation of:

- Customer service issues.
- Subscription and service health.
- Network health.
- Incidents and possible outage relationships.
- Evidence collection and correlation.
- Findings and recommendations supported by retrieved evidence.
- Authorization and access-restriction conditions.

The exact first end-to-end scenario and its acceptance criteria will be defined in the project specification before implementation.

## 6. High-Level Solution

The approved logical architecture baseline contains these responsibilities:

| Responsibility | Primary technology | Purpose |
|---|---|---|
| API Service | Python, FastAPI | Expose REST contracts, validate requests and manage caller-facing interactions |
| Agent Service | Google ADK, Gemini | Coordinate investigation steps and produce evidence-based explanations |
| Data Access / MCP Service | MCP, Python | Expose approved, validated data operations |
| Deterministic domain logic | Python | Apply authoritative telecom rules and correlate evidence |
| Analytical data | BigQuery | Store and query synthetic telecom data |
| Cloud runtime | Cloud Run | Candidate target for cloud-hosted application components |
| Platform security | Google Cloud IAM and Secret Manager | Support workload identity, access control and secret handling |
| Observability | Cloud Logging and Cloud Monitoring | Support operational visibility |

These are logical responsibilities. The number of independent deployments, process boundaries and final infrastructure choices remain subject to architecture review.

## 7. Project Constraints and Guardrails

### 7.1 Cost and development

- Target monthly development budget: €0–€20.
- The target is not a guaranteed spending ceiling.
- Development is local-first.
- Synthetic data is used initially.
- Gemini is the selected model family; the integration path and model selection remain to be finalized.
- Persistence technology remains to be evaluated.
- Avoid unnecessary managed services and premature infrastructure.
- Evaluate actual service pricing, quotas and cost controls before enabling paid cloud usage.
- Budget alerts must not be treated as hard spending caps.

### 7.2 Engineering

- Use domain-oriented service boundaries where justified.
- Avoid unnecessary microservice proliferation.
- Separate API, application, domain, infrastructure and security responsibilities.
- Keep deterministic business logic independent of LLM reasoning.
- Use explicit API and service contracts.
- Do not permit arbitrary LLM-generated SQL.
- Use approved MCP tools for controlled data access.
- Design for reliability, observability, testing and cost control.

### 7.3 Governance

- The Project Owner is the final decision-maker.
- Architecture, security, specification, technical-plan and implementation decisions require the appropriate explicit approval.
- Proposed decisions must not be represented as approved.
- The repository is the single source of truth.
- Documentation updates are part of each decision and implementation deliverable.
- Do not modify repository files without explicit authorization.
- Do not run tests unless explicitly requested.
- Preserve existing work and never expose credentials, tokens or secrets.

## 8. Success Criteria

The project will be considered successful when it can demonstrate the following, against approved specifications and acceptance criteria:

- A documented and approved reference architecture.
- A working API-to-investigation-to-data-access flow using the selected technology stack.
- Controlled tool access and no unrestricted LLM access to BigQuery.
- Deterministic business rules that cannot be overridden by the LLM.
- Structured investigation outcomes that distinguish SUCCESS, PARTIAL, FAILED and ACCESS_DENIED.
- Findings that can be traced to supporting evidence.
- Appropriate authentication, authorization and least-privilege controls for the selected deployment model.
- Automated verification appropriate to the project scope.
- Operational logging and monitoring sufficient to investigate failures and understand cost drivers.
- Reproducible local development and documented deployment instructions.
- A clear technical explanation of architecture choices, trade-offs, security and cost.

No numeric availability, latency or throughput SLO is approved at this stage. Such targets require explicit requirements and architecture review.

## 9. Key Risks and Responses

| Risk | Response |
|---|---|
| LLM output is treated as authoritative business truth | Keep authorization and deterministic business rules outside LLM control |
| Unrestricted or unsafe data queries | Expose approved MCP operations and use validated, parameterized query patterns |
| Sensitive data crosses an incorrect trust boundary | Define identity propagation and data authorization before enterprise data integration |
| Async processing introduces lifecycle and recovery complexity | Define API contract, persistence, idempotency, timeout and recovery behavior before implementation |
| Gemini or BigQuery usage exceeds the cost target | Measure usage, apply quotas and application safeguards, and validate pricing before cloud use |
| Architecture becomes overcomplicated | Justify each deployment and managed service against a concrete requirement |
| Project knowledge is lost between conversations | Keep decisions, diagrams, tasks and progress current in the repository |

## 10. Major Deliverables

1. Project documentation and governance baseline.
2. Approved reference architecture and architecture decision records.
3. GitHub Spec Kit Constitution, specification, plan and task artifacts.
4. Local development foundation.
5. API Service.
6. Investigation Agent Service.
7. MCP Data Access capability.
8. Synthetic BigQuery data model and integration.
9. Persistence and security capabilities.
10. Verification and quality artifacts.
11. Cost-conscious GCP deployment.
12. Observability and CI/CD documentation and implementation.
13. Technical demonstration and interview-readiness material.

Deliverable sequencing and detailed acceptance criteria are maintained in the project roadmap and task documentation.

## 11. Approval and Change Control

This charter captures the currently approved project purpose, constraints and working logical architecture baseline. It does not approve unresolved architecture decisions.

Changes to project objectives, scope, constraints or major deliverables must be discussed with the Project Owner, explicitly approved where required, and reflected in the relevant repository documentation.

Related documents:

- `docs/project/PROJECT-CONTEXT.md`
- `docs/project/objectives-and-scope.md`
- `docs/project/roadmap.md`
- `docs/project/progress-tracker.md`
- `docs/decisions/decision-log.md`
- `docs/tasks/README.md`