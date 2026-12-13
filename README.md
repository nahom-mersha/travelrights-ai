# TravelRights AI

A bilingual (English/German) RAG assistant that helps rail passengers understand potentially applicable EU passenger rights using verified official sources.

TravelRights AI is an independent AI engineering project focused on building a reliable, evidence-grounded application with traceable citations, legal conditions and exceptions, clarification handling and responsible abstention.

**Project status:** V1 — First Working Prototype (system design)

## Project Scope

The long-term project covers:
- Long-distance domestic rail journeys in Germany.
- International rail journeys between EU Member States.
- Selected regional and suburban services, where applicable.
- Passenger rights under Regulation (EU) 2021/782, subject to its scope and exemptions.

**Initial implementation priority (V1):** Delayed long-distance domestic journeys in Germany.

The project is an educational prototype, not a legal-advice service or an official passenger-rights service.

## Development Roadmap

Development is organised into four progressive releases:

| Release | Focus |
|---|---|
| V1 — First Working Prototype | Bilingual RAG assistant for delayed long-distance domestic journeys in Germany. |
| V2 — Expanded Assistant | Additional domestic situations and persistent conversation history. |
| V3 — Broader Coverage and Reliability | International and selected regional journeys, improved retrieval and systematic evaluation. |
| V4 — Complete Original MVP Vision | Second LLM provider, broader capabilities, Docker Compose and more comprehensive CI. |

See [`docs/release-plan.md`](docs/release-plan.md) for release features and Definitions of Done.

## Technology Stack

| Area | Technology |
|---|---|
| Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| RAG | LangChain |
| Database and vector search | PostgreSQL + pgvector |
| LLM integration | Two configurable providers (introduced in stages) |
| Validation | Pydantic |
| Testing | pytest |
| Tracing and evaluation | LangSmith (V3) |
| Containers | Docker Compose (V4) |
| CI | GitHub Actions (expanded in V4) |

Streamlit communicates with a separate FastAPI backend over HTTP. The backend orchestrates the RAG pipeline, while document ingestion runs separately from chat requests.

## Engineering Priorities

- Verified official sources and source provenance.
- Retrieval quality and preservation of legal context.
- Evidence-grounded answers and traceable citations.
- Correct handling of legal conditions, exceptions and applicability.
- Clarification when essential information is missing.
- Abstention when available evidence is insufficient.
- Bilingual behaviour and systematic testing.
- Maintainable architecture and reproducible development.

## Project Documentation

| Document | Purpose |
|---|---|
| [`scope.md`](docs/scope.md) | Project purpose, scope and boundaries |
| [`requirements.md`](docs/requirements.md) | Requirements and acceptance criteria |
| [`release-plan.md`](docs/release-plan.md) | Release features and Definitions of Done |
| [`architecture.md`](docs/architecture.md) | Technical stack and system architecture |
| [`decisions.md`](docs/decisions.md) | Significant technical decisions and rationale |
| [`roadmap.md`](docs/roadmap.md) | Public project roadmap |

The detailed execution roadmap is maintained separately as `TravelRights_AI_Roadmap.md`.

## Development Approach

The project follows an iterative software development lifecycle: requirements, design, implementation, testing, review and documentation.

Each release must satisfy its Definition of Done before being considered complete. Planned functionality is not presented as implemented until it has been verified.

## Learning and Career Development

TravelRights AI is part of my journey towards becoming an AI Engineer. It provides practical experience in Python, RAG engineering, APIs, databases, software architecture, testing, evaluation and professional development workflows.