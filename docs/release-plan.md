# TravelRights AI — Release Plan

**Project:** TravelRights AI – RAG Engineering  
**Document:** `docs/release-plan.md`  
**Version:** 1.0 — Initial staged-release plan  
**Status:** Approved release plan

**Related documents:**
- `scope.md` — Overall project scope and boundaries.
- `requirements.md` — Functional and non-functional requirements, constraints and acceptance criteria.

---

## 1. Purpose

This document defines the staged development strategy for TravelRights AI.

Instead of implementing the entire project vision in one large release, development is divided into four progressive releases (V1–V4). Each release introduces a working set of capabilities and builds on the foundation established by previous releases.

The initial priority is to deliver a small but functional RAG application for a clearly defined passenger-rights scenario. Subsequent releases will expand the supported situations, legal coverage, reliability and engineering maturity.

This document defines the goals, main features and Definition of Done for each release. Detailed system requirements and acceptance criteria remain in `requirements.md` and are not duplicated here.

## 2. Release Overview

| Release | Name | Main objective |
|---|---|---|
| V1 | First Working Prototype | Build an end-to-end bilingual RAG assistant for delayed long-distance domestic journeys in Germany. |
| V2 | Expanded Passenger-Rights Assistant | Support additional domestic passenger situations and conversational context. |
| V3 | Broader Legal Coverage and Reliability | Extend coverage to international and selected regional journeys while improving retrieval and evaluation. |
| V4 | Complete Original MVP Vision | Consolidate the broader project scope with additional capabilities, testing and reproducibility. |

## 3. V1 — First Working Prototype

### Goal

Build the first functional, end-to-end version of TravelRights AI, demonstrating that the complete RAG pipeline works for a clearly defined passenger-rights scenario.

### Supported scenario

Delayed long-distance domestic rail journeys within Germany.

### Main features

- English and German user questions and answers.
- A small, curated collection of verified official sources relevant to the selected scenario.
- Document ingestion, text extraction, chunking and embedding generation.
- Vector-based retrieval using PostgreSQL and pgvector.
- Grounded answer generation using one configurable LLM provider.
- Preservation of relevant legal conditions and exceptions.
- Traceable citations containing source titles, URLs and relevant legal articles or sections where available.
- Basic clarification when essential information is missing.
- Basic handling of insufficient evidence and out-of-scope questions.
- Streamlit frontend communicating with a separate FastAPI backend over HTTP.
- Pydantic validation, pytest tests, basic error handling and secure configuration of secrets.
- A small manually reviewed English and German evaluation set covering retrieval, answer groundedness, citations and insufficient-evidence handling.

### Definition of Done

V1 is complete when a passenger can ask a supported question about a delayed long-distance domestic journey in English or German and receive an understandable answer in the same language.

The application must retrieve relevant official evidence, generate an answer grounded in that evidence, preserve relevant legal conditions and exceptions, and provide traceable citations.

It must also demonstrate basic clarification and abstention behaviour when information or evidence is insufficient. The main application flow must run successfully, and its core functionality must have basic test and evaluation evidence.

The supported scenario, source coverage, known limitations and evaluation results must be documented.

## 4. V2 — Expanded Passenger-Rights Assistant

### Goal

Expand the assistant beyond the initial delay scenario and introduce more complete conversational interaction.

### Expanded coverage

- Train cancellations.
- Missed connections, including relevant through-ticket situations.
- Broader delay-related questions.
- Additional compensation and reimbursement situations.
- Rerouting and assistance where supported by verified official sources.

### Main features

- Expanded official source collection and ingestion.
- More comprehensive handling of applicability conditions and legal exceptions.
- Improved clarification for essential journey information.
- Persistent conversation history stored in PostgreSQL.
- Conversation continuity across multiple user messages.
- Reuse of relevant information from previous turns to avoid unnecessarily repeating clarification questions.
- Expanded English and German test scenarios.

### Definition of Done

V2 is complete when the assistant can handle the newly supported domestic passenger situations using relevant official sources.

It must demonstrate appropriate clarification, maintain relevant conversational context across turns, and continue providing grounded answers with traceable citations.

Legal conditions, exceptions and insufficient-evidence handling must remain reliable across the expanded scenarios. The new functionality must be covered by tests and documented evaluation examples.

## 5. V3 — Broader Legal Coverage and Reliability

### Goal

Expand the assistant's legal and geographical coverage while improving the reliability and evaluation of the RAG pipeline.

### Expanded coverage

- International rail journeys between EU Member States.
- Selected regional and suburban rail scenarios.
- Relevant exemptions and limitations affecting the application of passenger rights.

### Main features

- Expanded official source collection covering the newly supported journey types.
- More comprehensive applicability assessment.
- Explicit handling of legal exemptions, conditions and uncertain applicability.
- Improvements to retrieval quality, citation validation and abstention.
- A larger manually reviewed bilingual evaluation dataset.
- LangSmith tracing and systematic evaluation.
- Regression testing when sources, retrieval logic or generation behaviour change.
- English and German answer consistency checks, particularly for legal meaning.
- Documented evaluation results and remaining coverage gaps.

### Definition of Done

V3 is complete when the assistant can handle selected international and regional journey scenarios using appropriate official evidence.

It must distinguish between established applicability, conditional applicability and situations where the available evidence is insufficient to determine applicability.

Retrieval quality, citation support and abstention behaviour must be evaluated using an expanded bilingual dataset. Evaluation results, limitations and unsupported scenarios must be documented.

## 6. V4 — Complete Original MVP Vision

### Goal

Consolidate the broader project vision into a well-tested, maintainable and reproducible application.

### Main features

- Integration of a second configurable LLM provider.
- Comparison of the two LLM providers using selected evaluation scenarios.
- Expansion towards the remaining agreed passenger-rights topics, including selected accessibility rights and complaints or enforcement information where official source coverage permits.
- Comprehensive unit, integration and API testing.
- Reproducible local environment using Docker Compose.
- GitHub Actions for automated quality checks.
- Review of configuration, API validation and secret management.
- Complete setup, architecture and evaluation documentation.
- Updated requirements traceability reflecting actual implementation and verification status.

### Definition of Done

V4 is complete when the broader supported application can be set up and run reproducibly using the documented instructions.

Both LLM providers must be configurable, and their behaviour must be compared using documented evaluation scenarios.

Implemented capabilities must have appropriate test and evaluation evidence. Any requirements that remain incomplete or cannot be reliably supported must be explicitly identified, with their limitations and reasons documented.

## 7. Release Dependencies and Sequencing

Each release builds on the foundation of the previous release.

| Release | Dependency and focus |
|---|---|
| V1 | Establishes the complete RAG application foundation and first supported scenario. |
| V2 | Builds on V1 by expanding domestic passenger situations and adding conversational context. |
| V3 | Builds on the expanded application by introducing broader legal coverage and systematic evaluation. |
| V4 | Consolidates the application, adds remaining agreed capabilities and strengthens reproducibility and testing. |

The development sequence should be followed unless a technical or legal reason justifies a change.

The architecture should support future extensions without introducing unnecessary complexity or requiring avoidable rewrites.

No fixed release deadlines are defined at this stage. Priorities and estimates can be established as implementation progresses.

## 8. Progress Tracking and Change Management

Progress should be recorded separately for each release using the following statuses:

- **Not started** — Work has not begun.
- **In progress** — Work is currently being developed.
- **Implemented** — Functionality has been developed but may not yet be verified.
- **Verified** — Functionality has passed the relevant tests or evaluation.
- **Partially complete** — Some expected functionality is implemented, but the release objective is not fully achieved.
- **Deferred** — Work has been intentionally moved to a later release.

A release must not be considered complete merely because its features have been implemented. Its Definition of Done must be satisfied, and relevant verification evidence must be recorded.

Changes to release scope should be reviewed for their impact on project objectives, legal source coverage, technical dependencies and the requirements baseline. Relevant project documentation should be updated when an approved change affects it.