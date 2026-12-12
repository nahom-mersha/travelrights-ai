# TravelRights AI — Requirements Specification

**Project:** TravelRights AI — Germany-Focused EU Rail Passenger Rights Assistant  
**Document:** `docs/requirements.md`  
**Version:** 1.0 — Requirements baseline  
**Status:** Approved requirements baseline; implementation and verification pending  
**Related documents:**
- [`scope.md`](scope.md) — Defines the project boundaries and MVP scope.
- `architecture.md` — Planned system architecture documentation.
- `decisions.md` — Planned engineering decisions documentation.

---

## 1. Purpose

TravelRights AI is a bilingual (English and German) RAG-based assistant that helps rail passengers understand potentially applicable EU rail passenger rights using verified official sources.

The system aims to provide clear, evidence-supported answers with traceable citations, preserve relevant legal conditions and exceptions, and ask for clarification or communicate uncertainty when necessary.

The project is an independent educational prototype for practising AI engineering and software development. It is not a legal-advice service.

## 2. Primary user and interaction approach

### 2.1 Primary user

A rail passenger travelling within Germany or internationally between EU Member States who wants to understand their rights in a particular situation.

### 2.2 Interaction approach

The assistant uses a hybrid conversational approach:

- Passengers describe their situation in natural language.
- The assistant identifies the relevant passenger-rights topic and any essential missing information.
- It asks targeted clarification questions when necessary.
- It provides an evidence-supported answer or explains when the available information is insufficient.

## 3. Stakeholder analysis

### 3.1 Purpose

Stakeholder analysis identifies the people and groups involved in, affected by, or interested in TravelRights AI, including those relevant to its development and evaluation.

### 3.2 Identified stakeholders

| Stakeholder | Role and interest in the project |
|---|---|
| **Rail passengers** | Intended users who want to understand their passenger rights in situations such as delays, cancellations and missed connections. |
| **Project developer** | Responsible for requirements, design, implementation, source verification, testing and documentation. |
| **Academic reviewers and evaluators** | May assess the project's technical implementation, engineering decisions, documentation and results. |

### 3.3 External domain actors and information sources

| External actor | Relevance to TravelRights AI |
|---|---|
| **Railway operators** | Provide rail services and publish relevant passenger information and conditions of carriage. |
| **EU institutions and official authorities** | Publish legislation, regulations and official passenger-rights guidance used as information sources. |

These actors are part of the project's domain context. Their inclusion does not imply any partnership, involvement, supervision or endorsement.

### 3.4 Project context and limitations

TravelRights AI is an independent educational prototype developed to practise AI engineering and software development.

It is not an official passenger-rights service and is not affiliated with or endorsed by the European Commission, railway operators or government authorities.

The application provides explanations based on selected official sources. It does not issue official decisions, provide legally binding assessments or replace professional legal advice.

## 4. User stories

The following user stories describe the main needs of the intended passengers.

- **US-01 — Train delays:** As a passenger, I want to understand my rights when my train is delayed.
- **US-02 — Train cancellations:** As a passenger, I want to understand my options when my train is cancelled.
- **US-03 — Compensation:** As a passenger, I want to know whether I may be entitled to compensation.
- **US-04 — Missed connections:** As a passenger, I want to understand my rights after missing a connection.
- **US-05 — Applicability:** As a passenger, I want to know whether the relevant passenger-rights rules apply to my journey.
- **US-06 — Language support:** As a passenger, I want to ask questions and receive answers in English or German.
- **US-07 — Source transparency:** As a passenger, I want to see the official sources supporting the assistant's answer.

## 5. Functional requirements

The application shall provide the following functionality:

- **FR-01 — Bilingual input:** Accept passenger-rights questions in English and German.
- **FR-02 — Situation identification:** Identify the relevant passenger-rights topic and information needed to address the question.
- **FR-03 — Information retrieval:** Retrieve relevant information from the curated collection of verified official sources.
- **FR-04 — Grounded answer generation:** Generate answers based on retrieved source information.
- **FR-05 — Conditions and exceptions:** Explain relevant legal conditions, exceptions and limitations.
- **FR-06 — Applicability assessment:** Assess whether the relevant passenger-rights rules may apply to the journey.
- **FR-07 — Clarification:** Ask for clarification when essential information is missing.
- **FR-08 — Uncertainty and abstention:** Communicate uncertainty and abstain when the available evidence is insufficient.
- **FR-09 — Citations:** Display traceable citations identifying the supporting sources and relevant articles, sections or pages.
- **FR-10 — Scope support:** Support the passenger-rights topics and journey types defined in the agreed MVP scope.

## 6. Non-functional requirements

The application shall meet the following quality and engineering expectations:

- **NFR-01 — Groundedness:** Answers must be grounded in retrieved evidence and must not present unsupported legal claims as facts.
- **NFR-02 — Legal accuracy:** Relevant legal conditions, exceptions and limitations must be preserved.
- **NFR-03 — Citation accuracy:** Citations must accurately identify the supporting sources and relevant references.
- **NFR-04 — Bilingual quality:** Answers must be understandable in both English and German.
- **NFR-05 — Uncertainty communication:** The application must communicate uncertainty when evidence is insufficient or applicability cannot be established.
- **NFR-06 — Reliability:** Database and LLM-provider failures must be handled without exposing internal errors or sensitive configuration.
- **NFR-07 — Security:** API keys and other secrets must remain outside source code and version control.
- **NFR-08 — Data minimisation:** The application must not collect or persist unnecessary passenger information.
- **NFR-09 — Maintainability:** The application must have a modular structure that supports independent testing and maintenance.
- **NFR-10 — Reproducibility:** The development environment must be reproducible using documented setup instructions and Docker Compose.
- **NFR-11 — Error handling:** The application must provide useful error messages when a request cannot be processed.
- **NFR-12 — Usability:** Answers, citations, limitations and errors must be presented clearly and readably.

## 7. Constraints

The project is subject to the following constraints:

- **CON-01 — Technology stack:** The application must use the agreed technology stack, including Python, Streamlit, FastAPI, LangChain, PostgreSQL with pgvector and the agreed supporting technologies.
- **CON-02 — Project scope:** The application must remain focused on the agreed Germany-focused and EU rail passenger-rights scope.
- **CON-03 — Official sources:** Answers must be based on a curated collection of verified official sources.
- **CON-04 — Regional and suburban services:** The application must not assume that EU passenger-rights rules apply identically to all regional and suburban services.
- **CON-05 — Legal limitations:** The application must not provide official decisions, legally binding assessments or individualized legal advice.
- **CON-06 — Excluded features:** The MVP must exclude features outside the agreed scope, such as live train tracking, ticket booking and automated claim submission.

## 8. Assumptions

The project is based on the following assumptions, which must be validated during development:

- **ASM-01 — Source coverage:** The selected official EU and German-relevant sources will provide sufficient information for the initial passenger-rights scenarios.
- **ASM-02 — Bilingual retrieval:** The selected embedding model will support sufficiently effective information retrieval in both English and German.
- **ASM-03 — LLM providers:** The selected LLM providers will offer API access suitable for generating bilingual answers.
- **ASM-04 — User input:** Passengers will generally be able to describe their journey and situation well enough for the assistant to identify missing information through follow-up questions.
- **ASM-05 — Development environment:** The development environment will have access to the internet and the external services required by the application.

## 9. Acceptance criteria

Each criterion must be verified through an appropriate test, inspection
or evaluation activity before it is marked as satisfied.

### 9.1 Functional acceptance criteria

#### AC-01 --- Bilingual input

**Given** a passenger submits a question in English or German,\
**When** the application receives the question,\
**Then** it must accept and process the question without requiring the
passenger to translate it into another language.

**Verification:** Submit representative English and German questions and
verify that both are processed successfully.\
**Related requirements:** US-06, FR-01.

#### AC-02 --- Identification of the passenger's situation

**Given** a passenger describes a journey or passenger-rights problem,\
**When** the application processes the description,\
**Then** it must identify the relevant passenger-rights topic and
determine what additional information, if any, is needed to address the
question.

**Verification:** Test representative scenarios involving delays,
cancellations, compensation, missed connections and applicability.
Inspect whether the system identifies the intended topic and relevant
missing information.\
**Related requirements:** US-01 to US-05, FR-02.

#### AC-03 --- Retrieval of official evidence

**Given** a passenger asks an in-scope question,\
**When** the application performs retrieval,\
**Then** it must retrieve supporting passages from the curated
collection of verified official sources that are relevant to the
question.

**Verification:** Use test questions with manually identified supporting
passages. Inspect retrieved results for relevance, source identity and
correct article or section references where available.\
**Related requirements:** US-01 to US-05, FR-03.

#### AC-04 --- Answers grounded in retrieved evidence

**Given** relevant source passages have been retrieved,\
**When** the application generates an answer,\
**Then** the answer must be supported by the retrieved evidence and must
not present unsupported legal claims as established facts.

**Verification:** Compare generated answers against the retrieved
passages. Include cases where the evidence supports an answer, supports
only part of an answer, or does not support the requested claim.\
**Related requirements:** US-01 to US-05, FR-04.

#### AC-05 --- Preservation of legal conditions and exceptions

**Given** the retrieved sources contain relevant legal conditions,
exceptions or limitations,\
**When** the application explains the applicable passenger rights,\
**Then** it must communicate those conditions, exceptions and
limitations whenever they materially affect the answer.

**Verification:** Test scenarios containing eligibility conditions,
exclusions and exceptions. Compare the answer with the relevant source
passages and check that material qualifications have not been omitted.\
**Related requirements:** US-01 to US-05, FR-05.

#### AC-06 --- Assessment of applicability

**Given** a passenger asks about rights for a particular journey,\
**When** the application assesses whether the relevant rules may apply,\
**Then** it must consider the available journey information and relevant
exemptions. It must not state that the rules apply when the available
information does not establish their applicability.

**Verification:** Test domestic and international journeys, different
rail-service categories and scenarios involving possible exemptions.
Check that the application distinguishes established applicability,
conditional applicability and unresolved applicability.\
**Related requirements:** US-05, FR-06.

#### AC-07 --- Clarification of missing information

**Given** essential information is missing and is necessary to assess
applicability or answer the question,\
**When** the application identifies that missing information,\
**Then** it must ask the passenger a relevant follow-up question before
providing an answer that depends on the missing information.

**Verification:** Submit scenarios with deliberately omitted essential
details. Check that the application asks an appropriate clarification
question instead of making unsupported assumptions.\
**Related requirements:** US-05, FR-07.

#### AC-08 --- Abstention when evidence is insufficient

**Given** the available sources do not provide sufficient evidence to
establish a reliable answer,\
**When** the application processes the question,\
**Then** it must communicate the limitation and refrain from inventing
or presenting unsupported information as fact.

**Verification:** Test questions outside the source collection,
questions with incomplete evidence and questions where retrieved
passages do not support the requested conclusion.\
**Related requirements:** US-01 to US-05, FR-08.

#### AC-09 --- Traceable citations

**Given** the application generates an answer using retrieved evidence,\
**When** it presents the answer,\
**Then** it must display citations that identify the supporting source
and the relevant article, section or page where that information is
available.

**Verification:** Compare displayed citations with the actual retrieved
passages and original source documents. Check that citations point to
the evidence supporting the associated claims.\
**Related requirements:** US-07, FR-09.

#### AC-10 --- Respect for the agreed project scope

**Given** a passenger submits a question,\
**When** the application determines whether it falls within the
supported MVP scope,\
**Then** it must address supported rail passenger-rights questions and
clearly communicate when a request falls outside the agreed scope.

**Verification:** Test supported domestic and international rail
scenarios, regional-service applicability scenarios and explicitly
excluded requests such as live train tracking or ticket booking.\
**Related requirements:** US-01 to US-07, FR-10.

### 9.2 Quality and engineering acceptance criteria

#### AC-11 --- Understandable bilingual answers

**Given** a passenger requests an answer in English or German,\
**When** the application generates its response,\
**Then** the answer must be understandable in the requested language and
preserve the essential meaning, conditions and limitations of the
supporting evidence.

**Verification:** Evaluate representative answers in both languages
against human-reviewed expected answers. Check language clarity, factual
meaning, legal conditions and important qualifications.\
**Related requirements:** NFR-04.

#### AC-12 --- Controlled handling of technical failures

**Given** an essential external dependency, such as the database or an
LLM provider, becomes unavailable or returns an error,\
**When** the application attempts to process a request,\
**Then** it must handle the failure in a controlled manner, provide an
appropriate user-facing error message and avoid exposing internal stack
traces, credentials or sensitive configuration.

**Verification:** Simulate database and LLM-provider failures. Inspect
API responses, application logs and the user interface.\
**Related requirements:** NFR-06, NFR-11.

#### AC-13 --- Secure secret management

**Given** the application requires API keys or other credentials,\
**When** the project is configured, executed and committed to version
control,\
**Then** secrets must be supplied through configuration or environment
variables rather than hardcoded in source files, and must be excluded
from version control.

**Verification:** Inspect the configuration implementation,
`.gitignore`, `.env.example` and repository contents. Confirm that
actual credentials are not committed.\
**Related requirements:** NFR-07.

#### AC-14 --- Data minimisation

**Given** a passenger interacts with the application,\
**When** the application processes or stores information,\
**Then** it must not collect or persist personal information that is
unnecessary for the application's agreed functionality.

**Verification:** Inspect request and response schemas, logging, session
handling and database persistence. Confirm that unnecessary passenger
information is not stored.\
**Related requirements:** NFR-08.

#### AC-15 --- Modular and independently testable architecture

**Given** the application is organised into ingestion, retrieval,
generation and API components,\
**When** the project is tested,\
**Then** these components must have sufficiently clear responsibilities
and interfaces to allow their relevant behaviour to be tested
independently.

**Verification:** Inspect the project structure and execute
component-level tests without requiring the entire application to run
for every test.\
**Related requirements:** NFR-09.

#### AC-16 --- Reproducible development environment

**Given** a developer has access to the project repository and its
documentation,\
**When** the developer follows the documented setup instructions in a
compatible development environment,\
**Then** the application must be configurable and runnable using the
documented dependencies and Docker Compose setup.

**Verification:** Follow the documented setup in a clean environment.
Confirm that the required services start and the documented application
checks succeed.\
**Related requirements:** NFR-10.

#### AC-17 --- Readable presentation of answers and supporting information

**Given** the application displays an answer, clarification request,
limitation or error,\
**When** the passenger views the response in the interface,\
**Then** the answer and its relevant supporting citations, limitations
or error information must be presented clearly and distinguishably.

**Verification:** Inspect representative interface states, including
normal answers, citations, clarification requests, insufficient-evidence
responses and technical errors.\
**Related requirements:** NFR-12.

## 10. Requirements Traceability Matrix (RTM)

**Version:** 1.0 --- Requirements baseline\
**Status:** Approved mapping; implementation and test verification
pending.

### 10.1 User stories → functional requirements → acceptance criteria

| User story | User need | Functional requirements | Acceptance criteria |
|---|---|---|---|
| **US-01** | Understand rights when a train is delayed. | FR-02, FR-03, FR-04, FR-05, FR-06, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-04, AC-05, AC-06, AC-08, AC-09, AC-10 |
| **US-02** | Understand options when a train is cancelled. | FR-02, FR-03, FR-04, FR-05, FR-06, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-04, AC-05, AC-06, AC-08, AC-09, AC-10 |
| **US-03** | Understand possible entitlement to compensation. | FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-04, AC-05, AC-06, AC-07, AC-08, AC-09, AC-10 |
| **US-04** | Understand rights after missing a connection. | FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-04, AC-05, AC-06, AC-07, AC-08, AC-09, AC-10 |
| **US-05** | Establish whether relevant passenger-rights rules apply to the journey. | FR-02, FR-03, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-05, AC-06, AC-07, AC-08, AC-09, AC-10 |
| **US-06** | Ask questions and receive answers in English or German. | FR-01 | AC-01, AC-11 |
| **US-07** | See official sources supporting the answer. | FR-03, FR-04, FR-09 | AC-03, AC-04, AC-09 |

### 10.2 Functional requirements → acceptance criteria

| Requirement | Description | Acceptance criteria |
|---|---|---|
| **FR-01** | Accept questions in English and German. | AC-01 |
| **FR-02** | Identify the relevant topic and information needed. | AC-02 |
| **FR-03** | Retrieve information from verified official sources. | AC-03 |
| **FR-04** | Generate answers grounded in retrieved information. | AC-04 |
| **FR-05** | Explain relevant conditions, exceptions and limitations. | AC-05 |
| **FR-06** | Assess whether the relevant rules may apply. | AC-06 |
| **FR-07** | Ask for clarification when essential information is missing. | AC-07 |
| **FR-08** | Communicate uncertainty and abstain when evidence is insufficient. | AC-08 |
| **FR-09** | Display traceable citations. | AC-09 |
| **FR-10** | Support the agreed MVP topics and journey types. | AC-10 |

### 10.3 Non-functional requirements → acceptance criteria

| Requirement | Description | Acceptance criteria |
|---|---|---|
| **NFR-01** | Answers grounded in retrieved evidence. | AC-04, AC-08 |
| **NFR-02** | Preserve legal conditions, exceptions and limitations. | AC-05 |
| **NFR-03** | Accurate and traceable citations. | AC-09 |
| **NFR-04** | Understandable English and German answers. | AC-01, AC-11 |
| **NFR-05** | Communicate uncertainty appropriately. | AC-06, AC-08 |
| **NFR-06** | Handle database and LLM-provider failures safely. | AC-12 |
| **NFR-07** | Secure secret management. | AC-13 |
| **NFR-08** | Minimise unnecessary personal data. | AC-14 |
| **NFR-09** | Modular and independently testable components. | AC-15 |
| **NFR-10** | Reproducible development environment. | AC-16 |
| **NFR-11** | Useful error messages. | AC-12 |
| **NFR-12** | Readable presentation of answers and supporting information. | AC-17 |

### 10.4 Constraints → related requirements and acceptance criteria

Constraints are not user stories. They restrict the solution and therefore connect directly to relevant requirements and acceptance criteria.

| Constraint | Related requirements | Acceptance criteria |
|---|---|---|
| **CON-01 — Use the agreed technology stack.** | NFR-09, NFR-10 | AC-15, AC-16 |
| **CON-02 — Focus on the agreed Germany/EU rail passenger-rights scope.** | FR-10 | AC-10 |
| **CON-03 — Use curated, verified official sources.** | FR-03, FR-04, FR-09; NFR-01, NFR-03 | AC-03, AC-04, AC-09 |
| **CON-04 — Do not assume identical rules apply to all regional and suburban services.** | FR-05, FR-06, FR-07, FR-08 | AC-05, AC-06, AC-07, AC-08 |
| **CON-05 — Do not provide official decisions, legally binding assessments or individual legal advice.** | FR-04, FR-08 | AC-04, AC-08 |
| **CON-06 — Exclude features outside the agreed MVP.** | FR-10 | AC-10 |

### 10.5 Assumptions → validation activities

Assumptions are different from requirements: they describe things we currently expect to be true but have not yet established.

| Assumption | How we will validate it |
|---|---|
| **ASM-01 — Selected official sources provide sufficient information for initial scenarios.** | Review source coverage against the evaluation scenarios. Identify unsupported scenarios and source gaps. |
| **ASM-02 — The embedding model supports sufficiently good English and German retrieval.** | Evaluate bilingual retrieval using manually labelled relevant passages and retrieval metrics such as Recall@K and Precision@K. |
| **ASM-03 — Both LLM providers offer suitable bilingual API access.** | Integrate and test both providers with representative English and German questions. |
| **ASM-04 — Passengers can describe their situation sufficiently for follow-up clarification.** | Test incomplete and ambiguous journey descriptions and review whether clarification questions resolve the missing information. |
| **ASM-05 — The development environment has access to required external services.** | Verify connectivity and configuration during environment setup and integration testing. |

### 10.6 Acceptance criteria → planned verification references

The following IDs are placeholders for organising future test work. They do not mean the tests have already been implemented.

| Acceptance criterion | Planned verification reference | Verification focus |
|---|---|---|
| **AC-01** | V-AC-01 | English and German input |
| **AC-02** | V-AC-02 | Identification of passenger situation |
| **AC-03** | V-AC-03 | Retrieval relevance and source provenance |
| **AC-04** | V-AC-04 | Grounded answer generation |
| **AC-05** | V-AC-05 | Legal conditions and exceptions |
| **AC-06** | V-AC-06 | Journey applicability |
| **AC-07** | V-AC-07 | Clarification behaviour |
| **AC-08** | V-AC-08 | Insufficient-evidence abstention |
| **AC-09** | V-AC-09 | Citation accuracy |
| **AC-10** | V-AC-10 | Scope handling |
| **AC-11** | V-AC-11 | Bilingual answer quality |
| **AC-12** | V-AC-12 | Dependency failures and user-facing errors |
| **AC-13** | V-AC-13 | Secret management and repository inspection |
| **AC-14** | V-AC-14 | Data minimisation inspection |
| **AC-15** | V-AC-15 | Architecture and independent component tests |
| **AC-16** | V-AC-16 | Clean-environment setup |
| **AC-17** | V-AC-17 | Interface presentation and readability |

### 10.7 Traceability rules

1. Every user story must link to at least one functional requirement.
2. Every functional and non-functional requirement must link to at least one acceptance criterion.
3. Every acceptance criterion must have a defined verification method.
4. Each implemented test case must reference the requirement or acceptance criterion it verifies.
5. Requirements that change must have their related acceptance criteria and tests reviewed.
6. A requirement is not considered implemented or satisfied merely because it appears in this matrix.

## 11. Requirements validation review

This review assesses the requirements for completeness, consistency, clarity, testability and traceability before system design and implementation.

### 11.1 Review findings and decisions

| Review area | Finding | Decision / treatment |
|---|---|---|
| **Completeness** | The major product behaviours are represented: bilingual interaction, retrieval, grounded answers, legal conditions, applicability, clarification, abstention and citations. | The requirements provide a good foundation. Continue validating coverage against the evaluation scenarios. |
| **Consistency** | No major internal contradictions requiring a change to the project direction were identified in this review. | Retain the approved requirements baseline and review consistency again as the design and implementation develop. |
| **Clarity** | Some terms may require further refinement as implementation details become known. | Clarify terminology through source definitions, data models and test cases where necessary. |
| **Testability** | Some acceptance criteria are qualitative and cannot yet be assessed using numerical targets. | Define verification methods for each criterion. Establish numerical targets only after a baseline has been measured. |
| **Traceability** | Requirements, user stories and acceptance criteria are linked in the traceability matrix. | Maintain the matrix as requirements, implementation and tests evolve. |

### 11.2 Specific review decisions

- **Stakeholders:** The stakeholder analysis in Section 3 is the agreed version. Railway operators and EU institutions/authorities are external domain actors, not project partners or endorsers.

- **Acceptance criteria:** All 17 acceptance criteria are approved as the requirements baseline. Their verification methods are documented in Section 9, with planned verification references provided in Section 10.6.

- **Performance:** Measure response latency during evaluation, but do not set a strict MVP response-time target until a baseline exists.

- **Source authority:** Preserve the distinction between binding legislation and explanatory or supplementary official information. Regulation (EU) 2021/782 is the primary legal authority for the project's core EU rail-rights coverage. Your Europe guidance and FAQs are explanatory sources. The European Commission exemptions table is supplementary applicability information. These sources must not be treated as having equal legal authority.

- **Applicability:** Assessment may depend on whether a journey is domestic or international, the type of rail service, through-ticket status, journey and ticket circumstances, and possible exemptions. Follow the agreed hybrid interaction approach and ask only for essential missing information.

- **Overlapping requirements:** Similar wording between functional requirements, non-functional requirements and acceptance criteria is intentional where they serve different roles: capability, quality expectation and verification.

### 11.3 Limitations of this review

This was an AI-assisted review of the requirements document, not proof that the requirements are complete or correct. Real passengers have not been interviewed, and every legal scenario has not yet been independently verified against the complete official source corpus.

The review therefore provides an initial assessment of the requirements baseline, not independent validation of passenger needs or legal correctness. These limitations must be represented honestly in project reporting.

## 12. Verification and change management

- Verification results must be recorded as evidence rather than relying only on assumptions or visual inspection.
- Legal correctness must be evaluated against the applicable official source passages, including relevant conditions, exceptions and applicability limitations.
- Bilingual quality must be assessed in both English and German.
- Numerical quality targets, such as retrieval Recall@K, citation accuracy and response latency, will be established through evaluation once a baseline is available.
- Acceptance criteria may be refined if implementation or evaluation reveals a genuine requirement gap. Changes must be documented and reviewed.
- Each implemented test case must reference the requirement or acceptance criterion it verifies.
- A change to a requirement must trigger a review of its linked acceptance criteria, tests and scope.

## 13. Current status

**Requirements baseline:** Approved for use as the starting point for system design.

**Not yet complete:** Implementation, individual test-case creation, source-corpus validation, evaluation and verification evidence.

The presence of a requirement or acceptance criterion in this document does not mean that the application already satisfies it.