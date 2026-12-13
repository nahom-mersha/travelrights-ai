# TravelRights AI — Project Scope

**Project:** TravelRights AI — Germany-Focused EU Rail Passenger Rights Assistant  
**Document:** `docs/scope.md`  
**Version:** 1.0 — Staged-release scope  
**Status:** Approved scope baseline

**Related documents:**
- [`requirements.md`](requirements.md) — Functional and non-functional requirements and acceptance criteria.
- [`release-plan.md`](release-plan.md) — Planned release scope, deliverables and requirements mapping.
- [`architecture.md`](architecture.md) — System architecture and technical design.
- [`decisions.md`](decisions.md) — Significant engineering decisions and rationale.

---

## 1. Project Purpose

Rail passengers may not know what their rights are when their train is delayed, cancelled or they miss a connection. Understanding these rights can be difficult because they depend on the journey, ticket conditions, applicable regulations and possible exemptions.

TravelRights AI is an independent, bilingual AI assistant that helps passengers understand potentially applicable EU rail passenger rights using a curated collection of verified official EU and German-relevant sources.

Passengers can ask questions in English or German and receive understandable, evidence-supported explanations with traceable citations.

The project is an educational prototype for practising AI engineering and software development. It is not a legal-advice service and is not affiliated with any railway company or public authority.

## 2. Project Objectives

The project aims to:

1. Help passengers understand potentially applicable rail passenger rights within the agreed project scope.
2. Provide accessible explanations in English and German.
3. Demonstrate a complete RAG application using verified official information.
4. Preserve important legal conditions, exceptions and applicability limitations.
5. Handle uncertainty and missing information responsibly.
6. Demonstrate sound AI engineering practices through a modular, testable and reproducible application.

Development will follow a staged-release approach. The release-specific deliverables and implementation priorities are defined in [`release-plan.md`](release-plan.md).

## 3. Target Users

### Primary users

Rail passengers travelling within Germany or internationally between EU Member States who want to understand their rights in a particular situation.

### Typical situations

- A passenger wants to understand possible compensation after a train delay.
- A passenger wants to understand their options following a cancellation.
- A passenger has missed a connection and wants to understand potentially applicable rights.
- A passenger is unsure whether passenger-rights regulations apply to their journey.
- A passenger wants an explanation in English or German supported by official sources.

## 4. Supported Journey Types

The overall project covers:

- Long-distance domestic rail journeys within Germany.
- International rail journeys between EU Member States.
- Selected regional and suburban rail journeys in Germany, where applicable passenger-rights rules can be established.

The project focuses on EU passenger rights under Regulation (EU) 2021/782, subject to its scope, conditions and applicable exemptions.

### Regional and suburban services

Regional and suburban services may be subject to exemptions. The project does not assume that identical EU passenger-rights rules apply to every train service in Germany.

Where applicability depends on the service category, journey, ticket or an exemption, the assistant must handle that uncertainty appropriately.

The project does not promise complete coverage of every national exemption or national railway-law provision.

## 5. Supported Passenger-Rights Topics

The overall project intends to cover the following topics, to the extent supported by the curated and verified official source collection:

- Train delays.
- Train cancellations.
- Compensation and reimbursement.
- Rerouting and assistance.
- Missed connections and through-tickets.
- Selected accessibility rights.
- General complaints and enforcement information.
- Applicability of passenger-rights regulations and possible exemptions.

The inclusion of a topic does not imply complete coverage of every legal scenario or national rule. The availability and depth of coverage will depend on the project's verified source collection and staged implementation plan.

## 6. Evidence and Source Boundaries

The application uses a curated collection of verified official sources. The collection must preserve source provenance, relevant dates and legal authority.

The main source categories are:

- **Regulation (EU) 2021/782:** Primary legal authority for the project's core EU rail passenger-rights coverage.
- **Your Europe rail passenger-rights guidance and FAQs:** Official explanatory information that helps communicate the legislation but does not replace it.
- **European Commission national-exemptions table:** Supplementary information relevant to applicability and possible exemptions.

These sources must not be treated as having equal legal authority.

The application must not present information as established fact when the available sources do not support it. Its coverage is limited by the completeness, currency, language availability and extraction quality of the curated source collection.

Detailed requirements for retrieval, answer grounding, citations, clarification and abstention are defined in [`requirements.md`](requirements.md).

## 7. Explicitly Out of Scope

The project does not include:

- Air, bus or ship passenger rights.
- Live train departure or arrival information.
- Live train tracking or disruption feeds.
- Booking or ticket purchasing.
- Submitting compensation claims or complaints on behalf of passengers.
- Individualised legal advice or legal representation.
- Official decisions or legally binding assessments.
- Comprehensive national railway-company policies.
- Full coverage of every EU country's national railway legislation.
- Authentication and user accounts.
- Image recognition or image-based ticket/document processing.
- Multi-agent systems.
- A general travel-planning platform.

Production-scale deployment is not an objective of the initial educational prototype.

Technologies such as LangGraph and MCP may be explored as future extensions, but they are not prerequisites for the agreed application architecture.

## 8. Product and Technical Boundaries

The project uses the following agreed technology stack:

| Area | Technology |
|---|---|
| Main language | Python |
| Frontend | Streamlit |
| Backend API | FastAPI |
| RAG framework | LangChain |
| Database | PostgreSQL with pgvector |
| LLM integration | Two configurable providers |
| Validation | Pydantic |
| Testing | pytest |
| Tracing and evaluation | LangSmith |
| Containers | Docker Compose |
| CI | GitHub Actions |
| Version control | Git and GitHub |

The application follows a separated frontend/backend architecture:

- Streamlit communicates with a separate FastAPI backend over HTTP.
- The backend orchestrates the RAG pipeline.
- Document ingestion runs separately from normal chat requests.
- PostgreSQL with pgvector stores source documents or chunks, metadata and embeddings.

Some stack capabilities will be introduced progressively across releases. The agreed technology choices and architectural boundaries remain project constraints. Changes must be discussed and justified before implementation.

Detailed component design and data flows are maintained in [`architecture.md`](architecture.md).

## 9. Scope Acceptance and Change Control

The project scope defines the overall boundaries of TravelRights AI. Individual releases have their own deliverables and completion criteria, documented in [`release-plan.md`](release-plan.md).

A release is not considered complete merely because its code has been written. Its agreed functionality must also be tested and its limitations documented.

Proposed scope changes must be reviewed before implementation. The review should consider:

1. Does the change support the project's purpose and target users?
2. Is it within the agreed journey types and passenger-rights topics?
3. Can it be supported by verified official sources?
4. Does it introduce legal, technical or evaluation complexity?
5. Which requirements, acceptance criteria or release deliverables would need to change?

Approved changes must be reflected in the relevant project documentation, including the requirements and release plan where necessary.

## 10. Current Status

**Scope baseline:** Approved scope baseline

The overall project vision and technical boundaries are retained, with implementation organised into staged releases.

Agreement on this scope does not mean that the source corpus is complete or that every legal scenario has been verified. Source verification, ingestion checks, implementation and evaluation remain project work to be completed.