# Architecture Documentation

**Project:** Enterprise AI Insights Platform – Telecom Service Assurance

## 1. Purpose

This directory contains the authoritative architecture documentation for the platform.

Architecture documentation includes:

- System and runtime views.
- Component responsibilities.
- Investigation interactions.
- Data architecture.
- Security and identity boundaries.
- Deployment architecture.
- Observability architecture.
- Architecture Decision Records.

Mermaid source files are maintained in Git and are the authoritative diagram representations.

## 2. Architecture Baseline

The approved architecture contains three independently deployable services:

1. **API Service:** FastAPI-based REST interface.
2. **Investigation Worker:** Google ADK, Gemini, deterministic domain logic and MCP client.
3. **MCP Data Access Service:** Controlled telecom business tools and BigQuery integration.

Investigation execution is asynchronous.

Local development uses SQLite-backed durable dispatch. GCP execution uses Cloud Tasks.

Local application persistence uses SQLite. GCP application persistence uses Firestore.

The detailed decisions are recorded in ADR-001 through ADR-007.

## 3. Diagram Catalogue

| File | Architecture view | Main purpose |
|---|---|---|
| `01-system-context.mmd` | System context | Actors, external systems and platform boundary |
| `02-container-architecture.mmd` | Container architecture | Independently deployable services and data stores |
| `03-component-architecture.mmd` | Component architecture | Internal responsibilities and layers |
| `04-investigation-sequence.mmd` | Sequence | Asynchronous investigation lifecycle |
| `05-data-architecture.mmd` | Data architecture | Investigation, authorization, evidence and telecom data |
| `06-security-architecture.mmd` | Security architecture | Identity, authorization, trust boundaries and data isolation |
| `07-deployment-architecture.mmd` | Deployment architecture | Local and GCP deployment topology |
| `08-observability-architecture.mmd` | Observability architecture | Logs, metrics, tracing, audit and cost telemetry |

## 4. Architecture Decision Records

ADRs are maintained under `docs/architecture/adr/`.

See `docs/architecture/adr/README.md` for the full register.

## 5. Documentation Rules

1. Mermaid source is authoritative.
2. Diagrams must reflect approved architecture decisions.
3. Do not introduce unapproved technology or deployment boundaries into authoritative diagrams.
4. Link diagrams to relevant ADRs and implementation tasks.
5. Update diagrams when approved architecture changes.
6. Keep diagram scope focused and avoid duplicating information unnecessarily.
7. Distinguish approved architecture from proposed technical details.
8. The Project Owner reviews and publishes repository changes.

## 6. Current State

The architecture decision baseline has been approved through ADR-001 to ADR-007.

The detailed Mermaid diagrams remain to be populated as part of the architecture documentation and technical planning work.

No application implementation has started.