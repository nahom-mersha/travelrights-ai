# TravelRights AI — Requirements Specification

**Project:** TravelRights AI — Germany-Focused EU Rail Passenger Rights Assistant  
**Document:** `docs/requirements.md`  
**Version:** 1.1 — Requirements baseline with release assignments  
**Status:** Approved requirements baseline; implementation and verification pending

**Related documents:**
- `scope.md` — Defines the overall project scope and boundaries.
- `release-plan.md` — Defines the objectives, features and Definition of Done for V1–V4.
- `architecture.md` — System architecture and technical design.
- `decisions.md` — Engineering decisions and their rationale.

---

## 1. Purpose

TravelRights AI is a bilingual (English and German) RAG-based assistant that helps rail passengers understand potentially applicable EU rail passenger rights using verified official sources.

The system aims to provide clear, evidence-supported answers with traceable citations, preserve relevant legal conditions and exceptions, and ask for clarification or communicate uncertainty when necessary.

The project is an independent educational prototype for practising AI engineering and software development. It is not a legal-advice service.

This document defines the project's requirements across its intended development. Each requirement and acceptance criterion is assigned to a planned release to distinguish the long-term product vision from the capabilities expected in each delivery stage.

A release assignment indicates when a capability is planned. It does not mean that the capability has already been implemented or verified.

## 2. Primary user and interaction approach

### 2.1 Primary user

A rail passenger travelling within Germany or internationally between EU Member States who wants to understand their rights in a particular situation.

### 2.2 Interaction approach

The assistant uses a hybrid conversational approach:

- Passengers describe their situation in natural language.
- The assistant identifies the relevant passenger-rights topic and any essential missing information.
- It asks targeted clarification questions when necessary.
- It provides an evidence-supported answer or explains when the available information is insufficient.

The interaction approach will be introduced in V1 for the selected initial scenario and expanded in later releases.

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

The following user stories describe the main needs of the intended passengers. Release assignments indicate when each need is planned to be supported.

| ID | User story | Planned release |
|---|---|---|
| **US-01** | As a passenger, I want to understand my rights when my train is delayed. | V1 initially; expanded coverage in V2 |
| **US-02** | As a passenger, I want to understand my options when my train is cancelled. | V2 |
| **US-03** | As a passenger, I want to know whether I may be entitled to compensation. | V1 for the selected delay scenario; expanded coverage in V2 |
| **US-04** | As a passenger, I want to understand my rights after missing a connection. | V2 |
| **US-05** | As a passenger, I want to know whether the relevant passenger-rights rules apply to my journey. | V1 for the selected domestic scenario; expanded coverage in V2 and V3 |
| **US-06** | As a passenger, I want to ask questions and receive answers in English or German. | V1 |
| **US-07** | As a passenger, I want to see the official sources supporting the assistant's answer. | V1 |

## 5. Functional requirements

The application shall provide the following functionality.

| ID | Functional requirement | Planned release |
|---|---|---|
| **FR-01** | **Bilingual input:** Accept passenger-rights questions in English and German. | V1 |
| **FR-02** | **Situation identification:** Identify the relevant passenger-rights topic and information needed to address the question. | V1 initially; expanded scenarios in V2 and V3 |
| **FR-03** | **Information retrieval:** Retrieve relevant information from the curated collection of verified official sources. | V1; expanded source coverage in V2 and V3 |
| **FR-04** | **Grounded answer generation:** Generate answers based on retrieved source information. | V1; improved quality in V2–V4 |
| **FR-05** | **Conditions and exceptions:** Explain relevant legal conditions, exceptions and limitations. | V1 for the selected scenario; expanded coverage in V2 and V3 |
| **FR-06** | **Applicability assessment:** Assess whether the relevant passenger-rights rules may apply to the journey. | V1 for the selected domestic scenario; broader assessment in V2 and V3 |
| **FR-07** | **Clarification:** Ask for clarification when essential information is missing. | Basic behaviour in V1; expanded handling in V2 |
| **FR-08** | **Uncertainty and abstention:** Communicate uncertainty and abstain when the available evidence is insufficient. | V1; improved handling in V2–V4 |
| **FR-09** | **Citations:** Display traceable citations identifying the supporting sources and relevant articles, sections or pages. | V1; improved citation validation in V3 |
| **FR-10** | **Scope support:** Support the passenger-rights topics and journey types defined in the agreed project scope and release plan. | V1–V4, progressively expanded |

## 6. Non-functional requirements

The application shall meet the following quality and engineering expectations.

| ID | Non-functional requirement | Planned release |
|---|---|---|
| **NFR-01** | **Groundedness:** Answers must be grounded in retrieved evidence and must not present unsupported legal claims as facts. | V1 baseline; improved evaluation in V3 and V4 |
| **NFR-02** | **Legal accuracy:** Relevant legal conditions, exceptions and limitations must be preserved. | V1 for the selected scenario; expanded coverage in V2 and V3 |
| **NFR-03** | **Citation accuracy:** Citations must accurately identify the supporting sources and relevant references. | V1 baseline; stronger validation in V3 |
| **NFR-04** | **Bilingual quality:** Answers must be understandable in both English and German. | V1 baseline; expanded evaluation in V3 and V4 |
| **NFR-05** | **Uncertainty communication:** The application must communicate uncertainty when evidence is insufficient or applicability cannot be established. | V1 baseline; improved handling in V3 |
| **NFR-06** | **Reliability:** Database and LLM-provider failures must be handled without exposing internal errors or sensitive configuration. | Basic handling in V1; more comprehensive testing in V4 |
| **NFR-07** | **Security:** API keys and other secrets must remain outside source code and version control. | V1 |
| **NFR-08** | **Data minimisation:** The application must not collect or persist unnecessary passenger information. | V1; reviewed again when conversation history is introduced in V2 |
| **NFR-09** | **Maintainability:** The application must have a modular structure that supports independent testing and maintenance. | V1 foundation; maintained throughout V2–V4 |
| **NFR-10** | **Reproducibility:** The development environment must be reproducible using documented setup instructions and Docker Compose. | V4 |
| **NFR-11** | **Error handling:** The application must provide useful error messages when a request cannot be processed. | Basic handling in V1; comprehensive verification in V4 |
| **NFR-12** | **Usability:** Answers, citations, limitations and errors must be presented clearly and readably. | V1; maintained throughout V2–V4 |

## 7. Constraints

The project is subject to the following constraints.

| ID | Constraint | Application across releases |
|---|---|---|
| **CON-01** | **Technology stack:** The application must use the agreed technology stack, including Python, Streamlit, FastAPI, LangChain, PostgreSQL with pgvector and the agreed supporting technologies. | Applies throughout. Individual supporting capabilities are introduced in their planned releases. |
| **CON-02** | **Project scope:** The application must remain focused on the agreed Germany-focused and EU rail passenger-rights scope. | Applied progressively from V1 to V4. |
| **CON-03** | **Official sources:** Answers must be based on a curated collection of verified official sources. | Applies from V1 and to all subsequent releases. |
| **CON-04** | **Regional and suburban services:** The application must not assume that EU passenger-rights rules apply identically to all regional and suburban services. | General legal caution applies throughout; selected regional and suburban scenarios are introduced in V3. |
| **CON-05** | **Legal limitations:** The application must not provide official decisions, legally binding assessments or individualized legal advice. | Applies to all releases. |
| **CON-06** | **Excluded features:** The project must exclude features outside the agreed scope, such as live train tracking, ticket booking and automated claim submission. | Applies to all releases unless the project scope is formally reconsidered. |

## 8. Assumptions

The project is based on the following assumptions, which must be validated during development.

| ID | Assumption | Planned validation |
|---|---|---|
| **ASM-01** | **Source coverage:** The selected official EU and German-relevant sources will provide sufficient information for the initial passenger-rights scenarios. | Validate the curated source collection against V1 scenarios; repeat when coverage expands in V2 and V3. |
| **ASM-02** | **Bilingual retrieval:** The selected embedding model will support sufficiently effective information retrieval in both English and German. | Evaluate bilingual retrieval in V1 and repeat with the expanded evaluation dataset in V3. |
| **ASM-03** | **LLM providers:** The selected LLM providers will offer API access suitable for generating bilingual answers. | Validate the first provider in V1 and the second configurable provider in V4. |
| **ASM-04** | **User input:** Passengers will generally be able to describe their journey and situation well enough for the assistant to identify missing information through follow-up questions. | Test basic clarification in V1 and more complex situations in V2. |
| **ASM-05** | **Development environment:** The development environment will have access to the internet and the external services required by the application. | Validate during V1 setup and verify reproducibility with Docker Compose in V4. |

## 9. Acceptance criteria

Each criterion must be verified through an appropriate test, inspection or evaluation activity before it is marked as satisfied.

Release assignments define when verification is expected. Where an acceptance criterion covers broader functionality than an individual release supports, verification in that release must be limited to its supported scenarios.

### 9.1 Functional acceptance criteria

#### AC-01 — Bilingual input

<text>**Planned release:** V1</text>

**Given** a passenger submits a question in English or German,  
**When** the application receives the question,  
**Then** it must accept and process the question without requiring the passenger to translate it into another language.

**Verification:** Submit representative English and German questions and verify that both are processed successfully.  
**Related requirements:** US-06, FR-01.

#### AC-02 — Identification of the passenger's situation

<text>**Planned release:** V1 initially; expanded in V2 and V3</text>

**Given** a passenger describes a journey or passenger-rights problem,  
**When** the application processes the description,  
**Then** it must identify the relevant passenger-rights topic and determine what additional information, if any, is needed to address the question.

**Verification:** In V1, test representative delayed long-distance domestic journey scenarios. In V2, extend testing to cancellations and missed connections. In V3, include international and selected regional/suburban scenarios. Inspect whether the system identifies the intended topic and relevant missing information.  
**Related requirements:** US-01 to US-05, FR-02.

#### AC-03 — Retrieval of official evidence

<text>**Planned release:** V1 initially; expanded in V2 and V3</text>

**Given** a passenger asks an in-scope question,  
**When** the application performs retrieval,  
**Then** it must retrieve supporting passages from the curated collection of verified official sources that are relevant to the question.

**Verification:** Use test questions with manually identified supporting passages. In V1, limit the test set to the selected delayed domestic journey scenario. Expand the test set as new scenarios and sources are introduced. Inspect retrieved results for relevance, source identity and correct article or section references where available.  
**Related requirements:** US-01 to US-05, FR-03.

#### AC-04 — Answers grounded in retrieved evidence

<text>**Planned release:** V1 initially; maintained and improved in V2–V4</text>

**Given** relevant source passages have been retrieved,  
**When** the application generates an answer,  
**Then** the answer must be supported by the retrieved evidence and must not present unsupported legal claims as established facts.

**Verification:** Compare generated answers against the retrieved passages. Include cases where the evidence supports an answer, supports only part of an answer, or does not support the requested claim. Begin with the selected V1 scenario and expand testing in later releases.  
**Related requirements:** US-01 to US-05, FR-04.

#### AC-05 — Preservation of legal conditions and exceptions

<text>**Planned release:** V1 for the selected scenario; expanded in V2 and V3</text>

**Given** the retrieved sources contain relevant legal conditions, exceptions or limitations,  
**When** the application explains the applicable passenger rights,  
**Then** it must communicate those conditions, exceptions and limitations whenever they materially affect the answer.

**Verification:** Test scenarios containing eligibility conditions, exclusions and exceptions. Compare the answer with the relevant source passages and check that material qualifications have not been omitted. Expand the tested legal scenarios as coverage grows.  
**Related requirements:** US-01 to US-05, FR-05.

#### AC-06 — Assessment of applicability

<text>**Planned release:** V1 for the selected domestic scenario; expanded in V2 and V3</text>

**Given** a passenger asks about rights for a particular journey,  
**When** the application assesses whether the relevant rules may apply,  
**Then** it must consider the available journey information and relevant exemptions. It must not state that the rules apply when the available information does not establish their applicability.

**Verification:** In V1, test the applicability conditions relevant to delayed long-distance domestic journeys in Germany. In V2, extend domestic scenarios. In V3, test international journeys, different rail-service categories and scenarios involving possible regional or suburban exemptions. Check that the application distinguishes established applicability, conditional applicability and unresolved applicability.  
**Related requirements:** US-05, FR-06.

#### AC-07 — Clarification of missing information

<text>**Planned release:** Basic behaviour in V1; expanded handling in V2</text>

**Given** essential information is missing and is necessary to assess applicability or answer the question,  
**When** the application identifies that missing information,  
**Then** it must ask the passenger a relevant follow-up question before providing an answer that depends on the missing information.

**Verification:** In V1, submit delayed domestic journey scenarios with deliberately omitted essential details. In V2, extend testing to more complex cancellation and missed-connection scenarios. Check that the application asks an appropriate clarification question instead of making unsupported assumptions.  
**Related requirements:** US-05, FR-07.

#### AC-08 — Abstention when evidence is insufficient

<text>**Planned release:** V1; maintained and improved in V2–V4</text>

**Given** the available sources do not provide sufficient evidence to establish a reliable answer,  
**When** the application processes the question,  
**Then** it must communicate the limitation and refrain from inventing or presenting unsupported information as fact.

**Verification:** Test questions outside the source collection, questions with incomplete evidence and questions where retrieved passages do not support the requested conclusion. Begin with V1 source coverage and expand the tests in subsequent releases.  
**Related requirements:** US-01 to US-05, FR-08.

#### AC-09 — Traceable citations

<text>**Planned release:** V1; improved citation validation in V3</text>

**Given** the application generates an answer using retrieved evidence,  
**When** it presents the answer,  
**Then** it must display citations that identify the supporting source and the relevant article, section or page where that information is available.

**Verification:** Compare displayed citations with the actual retrieved passages and original source documents. Check that citations point to the evidence supporting the associated claims. In V3, introduce more systematic citation validation across the expanded source collection.  
**Related requirements:** US-07, FR-09.

#### AC-10 — Respect for the agreed project scope

<text>**Planned release:** V1 initially; expanded with each release</text>

**Given** a passenger submits a question,  
**When** the application determines whether it falls within the supported project scope,  
**Then** it must address supported rail passenger-rights questions and clearly communicate when a request falls outside the agreed scope.

**Verification:** In V1, test the selected delayed long-distance domestic journey scenario and explicitly excluded requests such as live train tracking or ticket booking. Expand the supported scenario tests in V2 and V3. Verify that excluded features remain outside the application scope.  
**Related requirements:** US-01 to US-07, FR-10.

### 9.2 Quality and engineering acceptance criteria

#### AC-11 — Understandable bilingual answers

<text>**Planned release:** V1; expanded evaluation in V3 and V4</text>

**Given** a passenger requests an answer in English or German,  
**When** the application generates its response,  
**Then** the answer must be understandable in the requested language and preserve the essential meaning, conditions and limitations of the supporting evidence.

**Verification:** Evaluate representative answers in both languages against human-reviewed expected answers. Begin with the selected V1 scenario and expand the evaluation dataset in later releases. Check language clarity, factual meaning, legal conditions and important qualifications.  
**Related requirements:** NFR-04.

#### AC-12 — Controlled handling of technical failures

<text>**Planned release:** Basic handling in V1; comprehensive verification in V4</text>

**Given** an essential external dependency, such as the database or an LLM provider, becomes unavailable or returns an error,  
**When** the application attempts to process a request,  
**Then** it must handle the failure in a controlled manner, provide an appropriate user-facing error message and avoid exposing internal stack traces, credentials or sensitive configuration.

**Verification:** In V1, simulate basic database and LLM-provider failures and inspect user-facing behaviour. In V4, extend failure testing and verify the behaviour across the integrated application. Inspect API responses, application logs and the user interface.  
**Related requirements:** NFR-06, NFR-11.

#### AC-13 — Secure secret management

<text>**Planned release:** V1</text>

**Given** the application requires API keys or other credentials,  
**When** the project is configured, executed and committed to version control,  
**Then** secrets must be supplied through configuration or environment variables rather than hardcoded in source files, and must be excluded from version control.

**Verification:** Inspect the configuration implementation, `.gitignore`, `.env.example` and repository contents. Confirm that actual credentials are not committed.  
**Related requirements:** NFR-07.

#### AC-14 — Data minimisation

<text>**Planned release:** V1; additional review in V2</text>

**Given** a passenger interacts with the application,  
**When** the application processes or stores information,  
**Then** it must not collect or persist personal information that is unnecessary for the application's agreed functionality.

**Verification:** Inspect request and response schemas, logging, session handling and database persistence. Confirm that unnecessary passenger information is not stored. Repeat the review when persistent conversation history is introduced in V2.  
**Related requirements:** NFR-08.

#### AC-15 — Modular and independently testable architecture

<text>**Planned release:** V1; maintained throughout V2–V4</text>

**Given** the application is organised into ingestion, retrieval, generation and API components,  
**When** the project is tested,  
**Then** these components must have sufficiently clear responsibilities and interfaces to allow their relevant behaviour to be tested independently.

**Verification:** Inspect the project structure and execute component-level tests without requiring the entire application to run for every test.  
**Related requirements:** NFR-09.

#### AC-16 — Reproducible development environment

<text>**Planned release:** V4</text>

**Given** a developer has access to the project repository and its documentation,  
**When** the developer follows the documented setup instructions in a compatible development environment,  
**Then** the application must be configurable and runnable using the documented dependencies and Docker Compose setup.

**Verification:** Follow the documented setup in a clean environment. Confirm that the required services start and the documented application checks succeed.  
**Related requirements:** NFR-10.

#### AC-17 — Readable presentation of answers and supporting information

<text>**Planned release:** V1; maintained throughout V2–V4</text>

**Given** the application displays an answer, clarification request, limitation or error,  
**When** the passenger views the response in the interface,  
**Then** the answer and its relevant supporting citations, limitations or error information must be presented clearly and distinguishably.

**Verification:** Inspect representative interface states, including normal answers, citations, clarification requests, insufficient-evidence responses and technical errors.  
**Related requirements:** NFR-12.

## 10. Requirements Traceability Matrix (RTM)

**Version:** 1.1 — Requirements baseline with release assignments  
**Status:** Release assignments are approved; implementation and test verification pending.

### 10.1 User stories → functional requirements → acceptance criteria

| User story | Functional requirements | Acceptance criteria | Planned release |
|---|---|---|---|
| **US-01 — Train delays** | FR-02, FR-03, FR-04, FR-05, FR-06, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-04, AC-05, AC-06, AC-08, AC-09, AC-10 | V1 initially; expanded in V2 |
| **US-02 — Train cancellations** | FR-02, FR-03, FR-04, FR-05, FR-06, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-04, AC-05, AC-06, AC-08, AC-09, AC-10 | V2 |
| **US-03 — Compensation** | FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-04, AC-05, AC-06, AC-07, AC-08, AC-09, AC-10 | V1 for selected delay scenario; expanded in V2 |
| **US-04 — Missed connections** | FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-04, AC-05, AC-06, AC-07, AC-08, AC-09, AC-10 | V2 |
| **US-05 — Applicability** | FR-02, FR-03, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | AC-02, AC-03, AC-05, AC-06, AC-07, AC-08, AC-09, AC-10 | V1 initially; expanded in V2 and V3 |
| **US-06 — Language support** | FR-01 | AC-01, AC-11 | V1 |
| **US-07 — Source transparency** | FR-03, FR-04, FR-09 | AC-03, AC-04, AC-09 | V1 |

### 10.2 Functional requirements → acceptance criteria

| Requirement | Acceptance criteria | Planned release |
|---|---|---|
| **FR-01** — Bilingual input | AC-01 | V1 |
| **FR-02** — Situation identification | AC-02 | V1 initially; V2 and V3 expansion |
| **FR-03** — Information retrieval | AC-03 | V1 initially; V2 and V3 expansion |
| **FR-04** — Grounded answer generation | AC-04 | V1; maintained and improved in V2–V4 |
| **FR-05** — Conditions and exceptions | AC-05 | V1 initially; V2 and V3 expansion |
| **FR-06** — Applicability assessment | AC-06 | V1 initially; V2 and V3 expansion |
| **FR-07** — Clarification | AC-07 | V1 basic; V2 expanded |
| **FR-08** — Uncertainty and abstention | AC-08 | V1; improved in V2–V4 |
| **FR-09** — Citations | AC-09 | V1; validation improvements in V3 |
| **FR-10** — Scope support | AC-10 | V1–V4, progressively expanded |

### 10.3 Non-functional requirements → acceptance criteria

| Requirement | Acceptance criteria | Planned release |
|---|---|---|
| **NFR-01** — Groundedness | AC-04, AC-08 | V1; improved evaluation in V3 and V4 |
| **NFR-02** — Legal accuracy | AC-05 | V1 initially; V2 and V3 expansion |
| **NFR-03** — Citation accuracy | AC-09 | V1; improved validation in V3 |
| **NFR-04** — Bilingual quality | AC-01, AC-11 | V1; expanded evaluation in V3 and V4 |
| **NFR-05** — Uncertainty communication | AC-06, AC-08 | V1; improved in V3 |
| **NFR-06** — Reliability | AC-12 | V1 basic; V4 comprehensive verification |
| **NFR-07** — Security | AC-13 | V1 |
| **NFR-08** — Data minimisation | AC-14 | V1; additional review in V2 |
| **NFR-09** — Maintainability | AC-15 | V1; maintained throughout |
| **NFR-10** — Reproducibility | AC-16 | V4 |
| **NFR-11** — Error handling | AC-12 | V1 basic; V4 comprehensive verification |
| **NFR-12** — Usability | AC-17 | V1; maintained throughout |

### 10.4 Constraints → related requirements and acceptance criteria

| Constraint | Related requirements | Acceptance criteria | Application |
|---|---|---|---|
| **CON-01 — Technology stack** | NFR-09, NFR-10 | AC-15, AC-16 | All releases; supporting capabilities introduced progressively |
| **CON-02 — Project scope** | FR-10 | AC-10 | All releases |
| **CON-03 — Official sources** | FR-03, FR-04, FR-09; NFR-01, NFR-03 | AC-03, AC-04, AC-09 | All releases |
| **CON-04 — Regional and suburban services** | FR-05, FR-06, FR-07, FR-08 | AC-05, AC-06, AC-07, AC-08 | General caution throughout; selected scenarios in V3 |
| **CON-05 — Legal limitations** | FR-04, FR-08 | AC-04, AC-08 | All releases |
| **CON-06 — Excluded features** | FR-10 | AC-10 | All releases |

### 10.5 Assumptions → validation activities

| Assumption | Planned validation | Release |
|---|---|---|
| **ASM-01 — Source coverage** | Review source coverage against supported scenarios and identify source gaps. | V1 initially; repeat in V2 and V3 |
| **ASM-02 — Bilingual retrieval** | Evaluate English and German retrieval using manually labelled relevant passages and appropriate retrieval metrics. | V1 baseline; expanded evaluation in V3 |
| **ASM-03 — LLM providers** | Test the first provider with representative bilingual questions; integrate and compare the second provider later. | V1 and V4 |
| **ASM-04 — User input** | Test incomplete and ambiguous journey descriptions and review whether clarification resolves missing information. | V1 basic; V2 expanded |
| **ASM-05 — Development environment** | Verify required external-service access and configuration; test clean-environment reproducibility later. | V1 initial setup; V4 Docker Compose verification |

### 10.6 Acceptance criteria → planned verification references

The following IDs are placeholders for organising future test work. They do not mean the tests have already been implemented.

| Acceptance criterion | Planned verification reference | Planned release |
|---|---|---|
| **AC-01** | V-AC-01 | V1 |
| **AC-02** | V-AC-02 | V1 initially; V2 and V3 expansion |
| **AC-03** | V-AC-03 | V1 initially; V2 and V3 expansion |
| **AC-04** | V-AC-04 | V1; maintained throughout |
| **AC-05** | V-AC-05 | V1 initially; V2 and V3 expansion |
| **AC-06** | V-AC-06 | V1 initially; V2 and V3 expansion |
| **AC-07** | V-AC-07 | V1 basic; V2 expanded |
| **AC-08** | V-AC-08 | V1; maintained throughout |
| **AC-09** | V-AC-09 | V1; validation improvements in V3 |
| **AC-10** | V-AC-10 | V1–V4 |
| **AC-11** | V-AC-11 | V1; expanded evaluation in V3 and V4 |
| **AC-12** | V-AC-12 | V1 basic; V4 comprehensive |
| **AC-13** | V-AC-13 | V1 |
| **AC-14** | V-AC-14 | V1; additional review in V2 |
| **AC-15** | V-AC-15 | V1; maintained throughout |
| **AC-16** | V-AC-16 | V4 |
| **AC-17** | V-AC-17 | V1; maintained throughout |

### 10.7 Traceability rules

1. Every user story must link to at least one functional requirement.
2. Every functional and non-functional requirement must link to at least one acceptance criterion.
3. Every acceptance criterion must have a defined verification method.
4. Each implemented test case must reference the requirement or acceptance criterion it verifies.
5. Requirements that change must have their related acceptance criteria and tests reviewed.
6. A requirement is not considered implemented or satisfied merely because it appears in this matrix.
7. Release assignments must remain consistent with `release-plan.md`.
8. A requirement assigned to a later release remains part of the longer-term product vision unless it is explicitly deferred, changed or removed.

## 11. Requirements validation review

This review assesses the requirements for completeness, consistency, clarity, testability and traceability before system design and implementation.

### 11.1 Review findings and decisions

| Review area | Finding | Decision / treatment |
|---|---|---|
| **Completeness** | The major product behaviours are represented: bilingual interaction, retrieval, grounded answers, legal conditions, applicability, clarification, abstention and citations. | The requirements provide a foundation. Continue validating coverage against the evaluation scenarios. |
| **Consistency** | No major internal contradictions requiring a change to the project direction were identified in the original review. | Retain the approved requirements baseline and review consistency as design and implementation develop. |
| **Clarity** | Some terms may require further refinement as implementation details become known. | Clarify terminology through source definitions, data models and test cases where necessary. |
| **Testability** | Some acceptance criteria are qualitative and cannot yet be assessed using numerical targets. | Define verification methods for each criterion. Establish numerical targets only after a baseline has been measured. |
| **Traceability** | Requirements, user stories and acceptance criteria are linked in the traceability matrix. | Maintain the matrix as requirements, implementation, tests and release assignments evolve. |
| **Release alignment** | The original requirements describe the broader product vision and should not all be treated as V1 commitments. | Assign requirements and acceptance criteria to releases while preserving their original IDs and long-term intent. |

### 11.2 Specific review decisions

- **Stakeholders:** The stakeholder analysis in Section 3 is the agreed version. Railway operators and EU institutions/authorities are external domain actors, not project partners or endorsers.

- **Acceptance criteria:** All 17 acceptance criteria remain part of the requirements baseline. Their release assignments indicate when and within what scenario coverage they are planned for verification.

- **Performance:** Measure response latency during evaluation, but do not set a strict MVP response-time target until a baseline exists.

- **Source authority:** Preserve the distinction between binding legislation and explanatory or supplementary official information. Regulation (EU) 2021/782 is the primary legal authority for the project's core EU rail-rights coverage. Your Europe guidance and FAQs are explanatory sources. The European Commission exemptions table is supplementary applicability information. These sources must not be treated as having equal legal authority.

- **Applicability:** Assessment may depend on whether a journey is domestic or international, the type of rail service, through-ticket status, journey and ticket circumstances, and possible exemptions. Follow the agreed hybrid interaction approach and ask only for essential missing information.

- **Overlapping requirements:** Similar wording between functional requirements, non-functional requirements and acceptance criteria is intentional where they serve different roles: capability, quality expectation and verification.

- **Release assignments:** Release assignments do not reduce the long-term product vision. They establish the planned delivery sequence. V1 must still satisfy the legal and evidence-quality expectations for the scenarios it claims to support.

### 11.3 Limitations of this review

The original review was an AI-assisted review of the requirements document, not proof that the requirements are complete or correct. Real passengers have not been interviewed, and every legal scenario has not yet been independently verified against the complete official source corpus.

The release assignments in this revision are also planning decisions, not evidence of implementation or verification.

The review therefore provides an initial assessment of the requirements baseline, not independent validation of passenger needs or legal correctness. These limitations must be represented honestly in project reporting.

## 12. Verification and change management

- Verification results must be recorded as evidence rather than relying only on assumptions or visual inspection.
- Legal correctness must be evaluated against the applicable official source passages, including relevant conditions, exceptions and applicability limitations.
- Bilingual quality must be assessed in both English and German.
- Numerical quality targets, such as retrieval Recall@K, citation accuracy and response latency, will be established through evaluation once a baseline is available.
- Acceptance criteria may be refined if implementation or evaluation reveals a genuine requirement gap. Changes must be documented and reviewed.
- Each implemented test case must reference the requirement or acceptance criterion it verifies.
- A change to a requirement must trigger a review of its linked acceptance criteria, tests, release assignment and project scope.
- Release assignments should be reviewed when implementation findings, legal-source coverage or evaluation results justify a change.
- Requirements that are not planned for the current release must not be treated as completed or removed simply because they are deferred.

## 13. Current status

**Requirements baseline:** Approved as the starting point for system design.

**Release assignments:** Approved.

**Not yet complete:** Implementation, individual test-case creation, source-corpus validation, evaluation and verification evidence.

The presence of a requirement or acceptance criterion in this document does not mean that the application already satisfies it. Likewise, assigning a requirement to a release does not mean that the release has been implemented.