# TravelRights AI — Project Roadmap

## 1. Project Overview

TravelRights AI is an independent, bilingual (English and German) RAG-based assistant designed to help rail passengers understand their rights under applicable EU passenger-rights rules, with a focus on Germany.

The application retrieves information from a curated collection of verified official sources and generates evidence-grounded answers with traceable citations.

The project focuses on building a complete AI application while applying sound software engineering practices, from requirements engineering and system design to evaluation and deployment.

## 2. Project Scope

**Supported areas**
- Long-distance domestic rail journeys within Germany.
- International rail journeys between EU Member States.
- Relevant EU rail passenger-rights provisions.
- Selected regional and suburban rail scenarios, with attention to applicable exemptions.

**Core capabilities**
- Accept questions in English and German.
- Retrieve relevant information from official sources.
- Explain rights, conditions, exceptions and limitations.
- Ask clarifying questions when essential information is missing.
- Provide traceable citations to supporting sources.
- Communicate uncertainty and abstain when evidence is insufficient.

**Out of scope**
- Air, bus and ship passenger rights.
- Live train tracking and ticket booking.
- Automated claim submission.
- Official decisions or individualized legal advice.
- Production-scale travel services.

TravelRights AI is an educational prototype, not an official or legally authoritative passenger-rights service.

## 3. Technology Stack

| Area | Technology |
|---|---|
| Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| RAG framework | LangChain |
| Database and vector search | PostgreSQL + pgvector |
| LLM integration | Two configurable providers |
| Tracing and evaluation | LangSmith |
| Validation | Pydantic |
| Testing | pytest |
| Containers | Docker Compose |
| CI | GitHub Actions |
| Version control | Git and GitHub |

## 4. System Architecture

The application follows a separated frontend/backend architecture.

- **Streamlit:** Provides the user interface.
- **FastAPI:** Exposes the application API and orchestrates requests.
- **RAG pipeline:** Handles retrieval, evidence assessment and grounded answer generation.
- **PostgreSQL + pgvector:** Stores document chunks, metadata and embeddings.
- **LLM providers:** Generate answers using retrieved evidence.
- **LangSmith:** Supports tracing, debugging and evaluation.

Document ingestion is performed separately from normal chat requests.

**Ingestion flow**

Official sources → Text extraction → Cleaning → Structure-aware chunking → Metadata preservation → Embeddings → PostgreSQL/pgvector.

**Question-answering flow**

User question → Query embedding → Retrieval → Evidence assessment → Grounded prompt → LLM generation → Answer with citations.

## 5. Development Roadmap

The project is organised into three development phases.

### Phase 1 — Engineering Foundations and Data Pipeline

**Goal:** Establish the project foundation and make verified official information searchable.

Key activities:
- Requirements engineering and scope definition.
- System architecture and repository setup.
- Official source collection and verification.
- Text extraction, cleaning and structure-aware chunking.
- Embedding generation and PostgreSQL/pgvector integration.

**Expected milestone:** Verified official source passages are processed, stored and searchable.

### Phase 2 — RAG and API Development

**Goal:** Build the bilingual retrieval and generation pipeline.

Key activities:
- Implement retrieval using LangChain.
- Integrate two configurable LLM providers.
- Generate evidence-grounded answers with citations.
- Handle missing information, uncertainty and applicability.
- Expose the functionality through FastAPI.

**Expected milestone:** The backend can answer supported English and German questions using retrieved official evidence.

### Phase 3 — Interface, Evaluation and Engineering Quality

**Goal:** Complete and verify the application.

Key activities:
- Build the Streamlit interface and connect it to FastAPI over HTTP.
- Develop a bilingual evaluation dataset.
- Evaluate retrieval, groundedness, citation accuracy and abstention.
- Integrate LangSmith tracing.
- Implement unit, integration and API tests.
- Add logging, error handling and configuration management.
- Containerise the application with Docker Compose.
- Configure automated checks with GitHub Actions.
- Complete technical documentation.

**Expected milestone:** A tested, documented and reproducible RAG application.

## 6. Evaluation Strategy

The application will be evaluated using representative English and German passenger-rights scenarios.

Evaluation will cover:

- Retrieval relevance and coverage.
- Answer correctness and groundedness.
- Citation accuracy and source coverage.
- Preservation of legal conditions and exceptions.
- Applicability and exemption handling.
- Clarification and abstention behaviour.
- Latency and approximate request cost.
- Differences between LLM providers and languages.

Evaluation results and known limitations will be documented. Performance claims will be based on measured results rather than assumptions.

## 7. Engineering Practices

Development follows an iterative software development lifecycle:

**Requirements → Design → Implementation → Testing → Review → Documentation → Iteration**

The project uses:
- Git branches and descriptive commits.
- Pull Requests and code review.
- Requirements-to-test traceability.
- Unit, integration and API testing.
- Secure configuration and secret management.
- Documented architectural and technical decisions.
- Reproducible development and deployment workflows.

The repository uses a Python `src/` layout with the `travelrights_ai` package.

## 8. Definition of Done

The MVP is considered complete when:

- English and German questions are supported.
- Relevant information is retrieved from verified official sources.
- Answers are grounded in retrieved evidence and include traceable citations.
- Important legal conditions, exceptions and applicability limitations are preserved.
- The assistant can clarify missing information and abstain when evidence is insufficient.
- Both LLM providers are configurable and evaluated.
- FastAPI and Streamlit operate as separate components.
- PostgreSQL/pgvector stores and retrieves document embeddings.
- Evaluation results are documented.
- Relevant automated tests pass.
- Docker Compose provides a reproducible application setup.
- GitHub Actions runs the project's automated checks.
- Documentation explains the architecture, setup, results and limitations.

## 9. Project Evolution

This roadmap represents the current development baseline. Changes may be made when implementation findings, evaluation results, source verification or technical constraints justify them.

Significant changes will be documented with their rationale.

The MVP scope and agreed technology stack will remain stable unless a change is explicitly reviewed and agreed upon.

**Guiding principle:** Build a working TravelRights AI RAG application while developing the engineering skills and understanding required to design, implement, evaluate and maintain reliable AI applications.