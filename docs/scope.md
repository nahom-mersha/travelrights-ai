
# TravelRights AI — Project Scope

**Project:** TravelRights AI — Germany-Focused EU Rail Passenger Rights Assistant  
**Document:** `docs/scope.md`  
**Version:** 1.0 — MVP scope baseline  
**Status:** Agreed scope baseline  
**Related documents:**
- [`requirements.md`](requirements.md) — Requirements baseline.
- `architecture.md` — Planned system architecture documentation.
- `decisions.md` — Planned engineering decisions documentation.

---

## 1. Project Purpose

Rail passengers may not know what their rights are when their train is delayed, cancelled or they miss a connection. Understanding these rights can be difficult because they depend on the journey, ticket conditions, applicable regulations and possible exemptions.

TravelRights AI is an independent, bilingual AI assistant that helps passengers understand potentially applicable EU rail passenger rights using a curated collection of verified official EU and German-relevant sources.

Passengers can ask questions in English or German and receive understandable, evidence-supported explanations with traceable citations.

The project is an educational prototype for practising AI engineering and software development, not a legal-advice service.

## 2. Objectives

The MVP aims to:

1. Help passengers understand potentially applicable rail passenger rights within the agreed journey types and topics.
2. Provide accessible explanations in English and German.
3. Demonstrate a complete RAG application using verified official information.
4. Preserve important legal conditions, exceptions and applicability limitations.
5. Handle uncertainty and missing information responsibly.
6. Demonstrate sound AI engineering practices through a modular, testable application.

Detailed functional and non-functional requirements are defined in [`requirements.md`](requirements.md).

## 3. Target Users

### Primary user

A rail passenger travelling within Germany or internationally between EU Member States who wants to understand their rights in a particular situation.

### Typical situations

- A passenger wants to understand possible compensation after a train delay.
- A passenger wants to understand their options following a cancellation.
- A passenger has missed a connection and wants to understand potentially applicable rights.
- A passenger is unsure whether passenger-rights regulations apply to their journey.
- A passenger wants an explanation in English or German supported by official sources.

## 4. Supported Journey Types

The MVP covers:

- **Long-distance domestic rail journeys within Germany.**
- **International rail journeys between EU Member States.**
- General EU rail passenger rights under Regulation (EU) 2021/782, where applicable.

### Regional and suburban services

Regional and suburban services may be subject to exemptions. The project does not assume that identical EU passenger-rights rules apply to every train service in Germany.

Where applicability depends on the service category, journey, ticket or an exemption, the assistant must handle that uncertainty appropriately.

The MVP does not promise complete coverage of every national exemption or national railway-law provision.

## 5. Supported Passenger-Rights Topics

The MVP includes the following topics, to the extent supported by the curated and verified official source collection:

| Topic | Intended coverage |
|---|---|
| **Train delays** | Relevant passenger rights and conditions following delays. |
| **Train cancellations** | Options and rights that may be available after cancellation. |
| **Compensation and reimbursement** | Eligibility conditions, thresholds, exclusions and relevant distinctions. |
| **Rerouting and assistance** | Relevant rights and conditions concerning rerouting and assistance. |
| **Missed connections and through-tickets** | Relevant protections and the importance of ticket and journey circumstances. |
| **Accessibility rights** | Selected rights and limitations supported by verified sources. |
| **Complaints and enforcement information** | General information about relevant complaint and enforcement routes. |
| **Applicability and exemptions** | Whether relevant passenger-rights rules may apply to a journey, including possible exemptions. |

This list defines the intended MVP coverage. It does not imply that every legal scenario or national rule is supported.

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

The MVP does not include:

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
- Production-scale deployment.
- A general travel-planning platform.

Technologies such as LangGraph and MCP may be explored as future extensions, but they are not prerequisites for the initial RAG application.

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
- The two LLM providers are configurable so they can be tested and compared.

The agreed stack and architecture are project constraints. Changes must be discussed and justified before implementation.

Detailed component design and data flows are maintained in [`architecture.md`](architecture.md).

## 9. Scope Acceptance and Change Control

### 9.1 Scope acceptance

The MVP is considered within its agreed scope when:

- It addresses the supported passenger-rights topics and journey types defined in this document.
- It supports English and German interaction.
- It handles regional and suburban service applicability cautiously.
- It communicates when a request falls outside the supported scope.
- It does not implement explicitly excluded features.
- It follows the agreed technology stack and frontend/backend/ingestion separation.

Detailed functional and non-functional acceptance criteria are maintained in [`requirements.md`](requirements.md).

### 9.2 Scope change control

A proposed feature or change must be reviewed before being added to the MVP.

The review should consider:

1. Does it directly support the project's purpose and target users?
2. Is it within the agreed journey types and passenger-rights topics?
3. Can it be supported by verified official sources?
4. Does it introduce legal, technical or evaluation complexity that changes the agreed boundaries?
5. Which existing requirements, acceptance criteria or deliverables would need to change?

Approved scope changes must be reflected in this document and reviewed against the requirements and traceability matrix.

Out-of-scope ideas may be recorded as future extensions without being added to the MVP.

## 10. Current Status

**Scope baseline:** Agreed for use as the starting point for system design.

**Important limitation:** Agreement on scope does not mean that the source corpus is complete or that every legal scenario has been verified. Source verification, ingestion checks, implementation and evaluation remain future project work.
