# Project Decision Log

## 1. Purpose

This document records significant decisions made during the design and implementation of the Enterprise AI Insights Platform – Telecom Service Assurance.

It provides a central reference for approved project decisions and their status.

Detailed architectural decisions should be documented in the corresponding Architecture Decision Records under:

`docs/architecture/adr/`

## 2. Decision Status Definitions

| Status | Meaning |
|---|---|
| Proposed | Decision has been suggested but not approved |
| Under Review | Decision is being evaluated |
| Approved | Explicitly approved by the project owner |
| Superseded | Replaced by a newer approved decision |
| Rejected | Evaluated and not accepted |

Only explicitly approved decisions should be treated as authoritative.

## 3. Decision Register

| ID | Decision | Status | Date |
|---|---|---|---|
| DEC-001 | Working architecture baseline | Approved | 2026-12-07 |
| DEC-002 | Mermaid architecture documentation convention | Approved | 2026-12-07 |
| DEC-003 | Repository documentation and task management approach | Approved | 2026-12-07 |
| DEC-004 | Documentation Synchronization Rule | Approved | 2026-12-07 |
| DEC-005 | Asynchronous investigation execution model | Proposed | 2026-12-07 |

## 4. Decision Records

### DEC-001 – Working Architecture Baseline

**Status:** Approved

**Decision:**

Establish a cost-conscious, local-first architecture baseline using Python, FastAPI, Google ADK, Gemini, MCP, BigQuery and Google Cloud.

**Approved constraints:**

- Target monthly budget: €0–€20.
- Local-first development.
- Synthetic telecom data.
- Gemini model family.
- Persistence strategy to be evaluated.

**Rationale:**

Develop production-oriented engineering capabilities while controlling development costs and avoiding premature infrastructure commitments.

### DEC-002 – Mermaid Architecture Documentation Convention

**Status:** Approved

**Decision:**

Use Mermaid source files within the repository as the authoritative representation of architecture diagrams.

**Location:**

`docs/architecture/`

**Rationale:**

Keep architecture diagrams version-controlled, reviewable and synchronized with implementation changes.

### DEC-003 – Repository Documentation and Task Management Approach

**Status:** Approved

**Decision:**

Maintain project context, architecture, specifications, decisions, tasks and progress within the GitHub repository.

Use GitHub Spec Kit for the formal specification and implementation workflow.

Use `docs/tasks/` for detailed learning and execution instructions.

**Rationale:**

Establish the repository as the project's single source of truth and maintain traceability throughout development.

### DEC-004 – Documentation Synchronization Rule

**Status:** Approved

**Approval Date:** 2026-12-07

**Decision:**

Documentation is a mandatory part of every architecture decision and implementation task.

Before implementing an approved change:

1. Evaluate the proposed change.
2. Obtain explicit project owner approval.
3. Identify affected documentation.
4. Update relevant architecture diagrams, ADRs, decision logs, project context, progress tracking and task documentation.
5. Review consistency across affected documents.
6. Present a summary of documentation changes.
7. Obtain any additional required approval before implementation.

**Rationale:**

Prevent architecture drift, undocumented decisions, inconsistent diagrams and specifications, and loss of project knowledge.

**Consequences:**

- Documentation updates are included in task scope and acceptance criteria.
- Approved decisions must be recorded in the repository.
- ChatGPT conversation history is not the authoritative project record.
- Repository modifications require explicit project owner authorization.

**Related documents:**

- `docs/project/PROJECT-CONTEXT.md`
- `docs/tasks/README.md`
- `docs/architecture/README.md`
- `docs/architecture/adr/README.md`

### DEC-005 – Asynchronous Investigation Execution Model

**Status:** Proposed

**Decision under evaluation:**

Execute telecom investigations asynchronously.

The proposed API behavior is:

- Accept an investigation request.
- Return HTTP 202 Accepted with an investigation identifier.
- Execute the investigation independently of the original HTTP request.
- Allow clients to retrieve investigation status and results.

**Still to be evaluated:**

- Background worker implementation.
- Persistence technology.
- Queue infrastructure.
- API-Agent contract.
- Deployment topology.
- Retry, timeout and recovery behavior.

**Rationale:**

AI-assisted investigations may involve multiple Gemini and MCP interactions with variable execution times.

**Approval:** Pending project owner approval.

---

## 5. Decision Governance

- Decisions must be evaluated before approval.
- The project owner is the final decision-maker.
- Proposed decisions must not be treated as approved architecture.
- Significant architectural decisions should have corresponding ADRs.
- Superseded decisions must remain traceable.
- Changes to approved decisions must be documented.
- The project context and progress tracker must reflect relevant approved decisions.

## 6. Review

Review this decision log whenever:

- A new architecture decision is approved.
- An existing decision is superseded.
- Project scope or constraints change.
- A significant implementation decision affects the architecture.