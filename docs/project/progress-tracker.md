# Project Progress Tracker

**Project:** Enterprise AI Insights Platform – Telecom Service Assurance  
**Document Owner:** Project Owner  
**Status:** Architecture decision baseline approved  
**Last Updated:** 2026-12-07

## 1. Project Status

| Attribute | Current Status |
|---|---|
| Overall project status | Architecture baseline approved; specification preparation |
| Current phase | Architecture and documentation foundation |
| Current stage | Documentation synchronization |
| Development approach | Local-first |
| Initial data source | Synthetic telecom data in BigQuery |
| Initial GCP environments | One |
| Target monthly development budget | €0–€20 |
| Fixed running-cost constraint | Avoid fixed running costs |
| Application implementation | Not started |

The budget is a target, not a guaranteed spending ceiling.

## 2. Project Foundation Documents

The Project Owner previously confirmed publication of all four foundation documents.

| ID | Deliverable | Discussion approval | Publication |
|---|---|---|---|
| DOC-01 | `docs/project/project-charter.md` | Approved | Reported published |
| DOC-02 | `docs/project/objectives-and-scope.md` | Approved | Reported published |
| DOC-03 | `docs/project/roadmap.md` | Approved | Reported published |
| DOC-04 | `docs/project/progress-tracker.md` | Approved | Published; synchronization update pending |

## 3. Architecture Decision Progress

| ADR | Subject | Decision status | Publication status |
|---|---|---|---|
| ADR-001 | Service boundaries and deployment topology | Approved | Verified previously |
| ADR-002 | Asynchronous investigation execution | Approved | Verified previously |
| ADR-003 | Persistence strategy | Approved | Verified previously |
| ADR-004 | User authentication | Approved | Confirmed in project decision history |
| ADR-005 | Service-to-service authentication | Approved | Verified previously |
| ADR-006 | Customer-level authorization | Approved | Verified previously |
| ADR-007 | MCP and BigQuery security | Approved | Verified on 2026-12-07 |

ADR-007 requires a small metadata correction: change its status to Accepted and remove the duplicate Redis alternative.

## 4. Architecture Baseline

| Area | Approved position |
|---|---|
| Deployment boundaries | Three independently deployable services |
| API | FastAPI |
| Agent execution | Google ADK and Gemini |
| Data access | Independent MCP service |
| Investigation execution | Asynchronous |
| Local dispatch | SQLite-backed durable dispatch |
| GCP dispatch | Cloud Tasks |
| Local persistence | SQLite |
| GCP persistence | Firestore |
| User authentication | Firebase Authentication |
| Service authentication | Dedicated service accounts and OIDC |
| Customer authorization | Hybrid RBAC and customer entitlements |
| Authorization enforcement | API, Worker and MCP |
| BigQuery query model | Approved parameterized SQL templates |
| Customer data isolation | MCP authorization and customer-scoped identities with BigQuery RLS |
| Credential handling | Short-lived impersonated credentials |
| Cache | In-process TTL cache initially |
| Security verification | Layered automated tests using synthetic data |
| Infrastructure provisioning | Terraform and controlled workflow |

See ADR-001 through ADR-007 for detailed decisions.

## 5. Architecture Documentation

| Document | Purpose | Current repository state |
|---|---|---|
| `docs/architecture/README.md` | Architecture index | Empty; draft prepared |
| `01-system-context.mmd` | System context | Requires creation/population |
| `02-container-architecture.mmd` | Runtime and deployment boundaries | Previously observed empty |
| `03-component-architecture.mmd` | Internal component responsibilities | Requires creation/population |
| `04-investigation-sequence.mmd` | Investigation interactions | Requires creation/population |
| `05-data-architecture.mmd` | Data entities and relationships | Requires creation/population |
| `06-security-architecture.mmd` | Trust and identity boundaries | Requires creation/population |
| `07-deployment-architecture.mmd` | Deployment topology | Requires creation/population |
| `08-observability-architecture.mmd` | Logging, monitoring and telemetry | Requires creation/population |
| `docs/architecture/adr/README.md` | ADR index | Empty; draft prepared |

The diagrams will be populated incrementally from approved decisions and detailed technical design.

## 6. GitHub Spec Kit Progress

| Stage | Status | Next action |
|---|---|---|
| Constitution | Not started | Define governance and engineering principles |
| Specification | Not started | Define business and functional requirements |
| Clarification | Not started | Resolve ambiguities |
| Technical plan | Not started | Define implementation architecture and technology choices |
| Tasks | Not started | Create detailed implementation tasks |
| Implementation | Not started | Requires approved plan and tasks |
| Analysis and verification | Not started | Verify implementation against approved requirements |

## 7. Technical Validation Backlog

These are validation tasks under the approved architecture, not pending architecture decisions.

| ID | Validation | Priority |
|---|---|---|
| TV-001 | Verify ADK session-service compatibility with selected version | High |
| TV-002 | Validate Firebase token verification and revocation policy | High |
| TV-003 | Validate custom IAM role and impersonated credentials | High |
| TV-004 | Verify BigQuery table permissions and RLS behavior | High |
| TV-005 | Validate Firestore transactional outbox design | High |
| TV-006 | Define Cloud Tasks authentication, retry and deadline configuration | High |
| TV-007 | Define API, Worker and MCP service contracts | High |
| TV-008 | Define query budgets and usage limits | High |
| TV-009 | Define PII classification and redaction rules | High |
| TV-010 | Define audit retention and recovery requirements | Medium |
| TV-011 | Validate Terraform resource and module design | Medium |
| TV-012 | Select Gemini integration path and model | High |

## 8. Implementation Progress

| Workstream | Status |
|---|---|
| Local project foundation | Not started |
| API Service | Not started |
| Investigation Worker | Not started |
| MCP Data Access Service | Not started |
| BigQuery synthetic data integration | Not started |
| Persistence implementation | Not started |
| Security implementation | Not started |
| Automated verification | Not started |
| GCP deployment | Not started |
| Observability | Not started |
| CI/CD | Not started |

No application implementation should begin before the relevant specification, technical plan and task have been approved.

## 9. Risks and Controls

| Risk | Mitigation |
|---|---|
| Technical compatibility differs from architectural assumptions | Validate library and GCP behavior before implementation |
| Customer data isolation is incorrectly configured | Make cross-customer isolation a critical security acceptance criterion |
| AI behavior bypasses deterministic controls | Enforce authorization and query restrictions in application code |
| Cloud usage exceeds budget target | Use quotas, budgets, bounded execution and cost telemetry |
| Architecture documentation diverges | Synchronize diagrams, ADRs and context after decisions |
| Service boundaries create excessive complexity | Review deployment and operational overhead during technical planning |

## 10. Current Next Actions

| Order | Action | Status |
|---|---|---|
| 1 | Synchronize project context | Draft prepared |
| 2 | Synchronize decision log | Draft prepared |
| 3 | Synchronize progress tracker | Draft prepared |
| 4 | Populate architecture README | Draft prepared |
| 5 | Populate ADR README | Draft prepared |
| 6 | Correct ADR-007 status and duplicate entry | Correction identified |
| 7 | Project Owner reviews and publishes documentation | Pending |
| 8 | Verify all synchronized documents read-only | Pending |
| 9 | Review consolidated architecture baseline | Pending |
| 10 | Start Spec Kit Constitution | Pending approval |

## 11. Progress Update Rules

Distinguish these states:

- **Discussed:** covered in a project conversation.
- **Proposed:** recommended but not approved.
- **Approved:** explicitly accepted by the Project Owner.
- **Published:** committed to GitHub.
- **Verified:** read back from GitHub and checked.

Update this tracker whenever a document, decision, task, milestone, risk or dependency changes.

## 12. Project Owner Governance

1. The Project Owner retains final authority.
2. ChatGPT repository access is read-only.
3. ChatGPT may inspect and analyze existing repository content.
4. ChatGPT provides complete proposed document and code content.
5. The Project Owner reviews and publishes changes.
6. ChatGPT verifies published changes using read-only access.
7. No tests are executed without explicit authorization.
8. No local or repository files are modified by ChatGPT.

The GitHub repository remains the single source of truth for published project artifacts.

---

**Last progress review:** 2026-12-07