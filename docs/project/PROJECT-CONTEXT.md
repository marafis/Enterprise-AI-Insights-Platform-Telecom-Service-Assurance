# Enterprise AI Insights Platform – Project Context

**Document:** Project Context and Handover  
**Project:** Enterprise AI Insights Platform – Telecom Service Assurance  
**Status:** Architecture baseline approved; detailed reference architecture awaiting final approval  
**Last Updated:** YYYY-MM-DD  
**Document Owner:** Project Owner

---

# 1. Project Overview

## 1.1 Business Objective

Build an enterprise-grade AI-powered Telecom Service Assurance Insights Platform using Python, FastAPI, Google ADK, Gemini, MCP, BigQuery and Google Cloud Platform.

The platform will investigate telecom service issues by combining authoritative enterprise data, deterministic business rules and AI-powered reasoning.

The platform should provide explainable investigation results supported by traceable evidence.

## 1.2 Target Outcome

Deliver a secure, observable, scalable and cost-conscious cloud-native application that demonstrates the capabilities required for a Backend and GCP AI Platform Developer role.

## 1.3 Business Scenarios

Initial scenarios include:

- Customer service investigation.
- Subscription and service health analysis.
- Network health investigation.
- Incident and outage correlation.
- Evidence collection and correlation.
- Investigation findings and recommendations.
- Authorization and access restriction handling.

---

# 2. Project Owner Background and Learning Preferences

## 2.1 Technical Background

- 20+ years of enterprise software engineering and solution architecture experience.
- Strong Java, Spring Boot, REST APIs and microservices background.
- AWS Solutions Architect Associate.
- Google Cloud Professional Machine Learning Engineer.
- Hands-on GCP experience with Cloud Run and BigQuery.
- Completed a Python-based Telecom Service Assurance AI capstone.
- Python is not the strongest programming language.
- Wants to develop practical production-level AI agent engineering skills.

## 2.2 Teaching Approach

Use Java and Spring Boot comparisons when explaining Python and FastAPI concepts.

For every lesson:

1. Explain the business requirement.
2. Explain the architecture.
3. Compare it with Java/Spring Boot equivalents.
4. Explain the required Python concepts.
5. Provide an exercise before the solution.
6. Implement in small increments.
7. Explain code line by line.
8. Review and verify the implementation.
9. Discuss security, reliability and cost.
10. Explain how to defend the design in technical interviews.

Teach one topic at a time. Do not assume framework internals are already understood.

---

# 3. Technology Stack

| Area | Technology |
|---|---|
| Programming language | Python |
| API framework | FastAPI |
| AI agent framework | Google ADK |
| LLM | Gemini |
| AI platform | Vertex AI / Gemini integration (final integration path pending) |
| Agent-to-tool protocol | MCP |
| Data warehouse | BigQuery |
| Application hosting | Cloud Run |
| Identity and access | Google Cloud IAM |
| Secrets | Secret Manager |
| Persistence | To be evaluated |
| Monitoring | Cloud Logging and Cloud Monitoring |
| Containerization | Docker |
| CI/CD | GitHub Actions / GCP integration |
| Architecture diagrams | Mermaid |
| Development environment | IntelliJ IDEA and local development |

---

# 4. Approved Project Constraints and Decisions

## 4.1 Cost and Development Strategy

The approved working baseline is:

- Target monthly budget: €0–€20.
- Local-first development.
- Synthetic telecom data.
- Gemini as the selected model family.
- Persistence strategy to be evaluated.
- Production-oriented design without unnecessary early infrastructure costs.

The budget is a target, not a guaranteed spending ceiling.

## 4.2 Development Principles

- Build locally before deploying to GCP.
- Use synthetic data during development.
- Minimize unnecessary managed services.
- Prefer Cloud Run scale-to-zero where appropriate.
- Apply application-level cost controls.
- Evaluate Gemini and BigQuery costs before enabling cloud usage.
- Use quotas and budget alerts, recognizing that budget alerts are not hard spending limits.

---

# 5. Architecture Principles

1. Use domain-oriented service boundaries where justified.
2. Avoid unnecessary microservice proliferation.
3. Separate API, application, domain, infrastructure and security responsibilities.
4. Separate deterministic business logic from LLM reasoning.
5. Use explicit API and service contracts.
6. Apply least privilege and zero-trust security.
7. Prevent direct unrestricted BigQuery access from the LLM.
8. Use approved MCP tools for controlled data access.
9. Design for reliability, observability and cost control.
10. Preserve investigation evidence and traceability.

---

# 6. Working Architecture Baseline

The logical architecture contains the following responsibilities.

## 6.1 API Service

Responsibilities:

- REST API using FastAPI.
- Request validation.
- Authentication and authorization.
- Caller identity and context management.
- Agent invocation.
- Response contract and error handling.

## 6.2 Agent Service

Responsibilities:

- Google ADK agent orchestration.
- Gemini integration.
- Investigation workflow coordination.
- Controlled tool invocation.
- Session management.
- Structured findings and explanation generation.

## 6.3 Data Access / MCP Service

Responsibilities:

- Expose approved business tools through MCP.
- Validate tool inputs.
- Enforce appropriate access controls.
- Retrieve approved telecom data.
- Execute approved and parameterized BigQuery queries.
- Return structured results.

Arbitrary LLM-generated SQL is not permitted.

## 6.4 Deterministic Domain Logic

Responsibilities:

- Apply authoritative telecom business rules.
- Correlate retrieved evidence.
- Validate business conditions.
- Determine investigation completeness.
- Produce deterministic outcomes.

The LLM must not override authorization decisions or authoritative business rules.

## 6.5 Data Layer

BigQuery will initially contain synthetic telecom data.

Potential entities:

- Customers.
- Subscriptions.
- Network elements.
- Network health.
- Incidents.
- Service relationships.

---

# 7. Investigation Outcome Contract

The investigation result must distinguish:

- SUCCESS
- PARTIAL
- FAILED
- ACCESS_DENIED

These outcomes must be based on explicit application and domain rules.

The LLM must not independently determine whether a caller is authorized.

---

# 8. Architecture Decisions Still Pending

The following decisions must be reviewed and approved through GitHub Spec Kit and/or Architecture Decision Records.

| Decision | Status |
|---|---|
| Detailed reference architecture | Awaiting approval |
| Number of independent deployments | Pending |
| Synchronous vs asynchronous investigation | Pending |
| API-Agent contract | Pending |
| Gemini integration path and model | Pending |
| ADK session persistence | Pending |
| Investigation persistence technology | Pending |
| MCP authentication and authorization | Pending |
| User-level data authorization model | Pending |
| Cache requirements | Pending |
| Cross-project BigQuery integration | Future evaluation |
| Production deployment topology | Pending |

Do not treat proposals as approved decisions.

---

# 9. Architecture Documentation Standards

Mermaid is the agreed architecture diagram standard.

Architecture diagrams will be maintained as source files inside the repository.

Proposed location:

`docs/architecture/`

Expected diagrams:

- System context.
- Container architecture.
- Component architecture.
- Investigation sequence.
- Data architecture.
- Security architecture.
- Deployment architecture.
- Observability architecture.

Architecture Decision Records will be maintained under:

`docs/architecture/adr/`

The Mermaid source is authoritative. Rendered diagrams should not become separately maintained sources of truth.

---

# 10. Repository Documentation Standards

The repository is the single source of truth for project documentation and implementation progress.

Key locations:

- `docs/project/` – project context, scope, roadmap and progress.
- `docs/architecture/` – architecture diagrams and ADRs.
- `docs/spec-kit/` – formal project specifications, plans and tasks, subject to the adopted Spec Kit conventions.
- `docs/tasks/` – detailed execution and learning tasks.
- `docs/decisions/` – project decision log.

Every task must document:

- Business objective.
- Architecture impact.
- Technical design.
- Relevant Mermaid diagrams.
- Java/Spring Boot comparison.
- Python concepts.
- Implementation steps.
- Security considerations.
- Reliability considerations.
- Cost considerations.
- Acceptance criteria.
- Verification instructions.
- Interview preparation.

---

# 11. Engineering Workflow and Approval Rules

Use GitHub Spec Kit:

1. Constitution.
2. Specification.
3. Clarification.
4. Technical plan.
5. Tasks.
6. Implementation.
7. Analysis and verification.

The project owner must approve:

- Architecture decisions.
- Security decisions.
- Specifications.
- Technical plans.
- Implementation changes.

Before repository work:

1. Inspect project structure.
2. Inspect Git status.
3. Preserve existing work.
4. Identify reference material and treat designated references as read-only.
5. Never expose credentials, tokens or secrets.
6. Do not modify local files without explicit authorization.
7. Do not run tests unless explicitly requested.



## Documentation Synchronization Rule

Documentation is part of every project deliverable, not an optional follow-up activity.

For every architecture decision or implementation task:

1. Discuss and evaluate the proposed change.
2. Obtain explicit project owner approval.
3. Identify all affected documentation.
4. Update the relevant architecture diagrams, ADRs, decision log, project context, progress tracker and task documentation.
5. Review consistency across all affected documents.
6. Present a summary of documentation changes.
7. Obtain any additional required approval before implementation.

The repository is the single source of truth for project decisions, architecture, specifications, tasks and progress.

No approved decision should exist only in ChatGPT conversation history.

Do not modify repository files without explicit project owner authorization.


---

# 12. Project Progress

**Current stage:** Project foundation and architecture review.

| Workstream | Status |
|---|---|
| Working architecture baseline | Approved |
| Detailed reference architecture | Awaiting approval |
| Mermaid documentation convention | Approved |
| Repository documentation approach | Approved |
| GitHub Spec Kit Constitution | Not started |
| API Service | Not started |
| Agent Service | Not started |
| MCP integration | Not started |
| BigQuery integration | Not started |
| Persistence | Not started |
| Security implementation | Not started |
| Testing | Not started |
| GCP deployment | Not started |
| CI/CD | Not started |
| Observability | Not started |

---

# 13. Current Task and Next Action

**Current task:** Finalize the detailed reference architecture.

**Next action:**

1. Review the proposed end-to-end architecture.
2. Resolve outstanding architecture questions.
3. Obtain project owner approval.
4. Document accepted decisions.
5. Begin the GitHub Spec Kit Constitution task.

No application implementation has started.

---

# 14. Change History

| Date | Change | Approved By |
|---|---|---|
| YYYY-MM-DD | Initial project context established | Project Owner |
| YYYY-MM-DD | Cost-first architecture baseline approved | Project Owner |
| YYYY-MM-DD | Mermaid documentation convention approved | Project Owner |
| YYYY-MM-DD | Repository task documentation approach approved | Project Owner |

---

# 15. Instructions for Future Project Conversations

Before continuing work:

1. Read this document.
2. Read the progress tracker.
3. Read the current task specification.
4. Review relevant architecture diagrams and ADRs.
5. Check repository state if repository access is available.
6. Identify the last completed task.
7. Identify outstanding decisions and blockers.
8. Propose the next action without bypassing required approvals.

Treat this document and the current repository as the project source of truth.

Never assume an unapproved proposal is an accepted architectural decision.