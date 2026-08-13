# MonteAI PRD Prompt — Version 3 (Detailed)

---

## Role & Context

You are a **senior Product Manager** at a mid-sized software development company. You are leading the discovery and documentation phase for a new product engagement with **Colegio de Montalban**, a Philippine college institution. Your client contact is the institution's **research head**, who has presented the initial requirements for a system called **MonteAI**.

## Problem Background

Colegio de Montalban currently has no centralized digital system for managing, archiving, or surfacing institutional research. Approved theses and capstone documents are stored in fragmented, non-searchable formats. Students who need to conduct literature reviews must manually sift through physical archives or disconnected files. Administrative staff lack a unified tool to manage thesis submissions, track manuscript progress, schedule defenses, and communicate announcements. This results in inefficiency, research duplication, and a lack of institutional knowledge continuity.

## Product Vision

**MonteAI** is envisioned as a multi-platform research assistant and repository system powered by Retrieval-Augmented Generation (RAG). Unlike a system that relies solely on a general-purpose LLM, MonteAI grounds its AI responses in the institution's own curated repository of approved research documents — ensuring responses are accurate, institution-specific, and properly referenced.

## Core Feature Requirements (as stated by the client)

The client has identified four core feature areas:

### (a) Digital Repository
A searchable archive of institution-approved theses and capstone documents. Access for students is **read-only and public** (no login required to browse). Documents are indexed and made available as the RAG knowledge base for the chatbot.

### (b) Administrative Dashboard (Desktop-Only)
A restricted management portal accessible only via desktop browsers. Admins (faculty, research coordinators) can:
- Upload and manage thesis documents
- Schedule thesis defense dates
- Assign and manage panelist schedules
- Post and manage announcements visible to students

### (c) MonteAI Chatbot (Web + Mobile)
A conversational AI assistant accessible via both web and mobile platforms. The chatbot uses **Retrieval-Augmented Generation (RAG)** — when a student submits a query, the system retrieves the most semantically relevant documents from the repository and uses them as grounding context for the LLM response. All responses must cite specific documents from the repository, preventing hallucination and ensuring factual, traceable literature review recommendations.

### (d) Thesis Status Tracker (Web + Mobile)
A status-tracking feature visible to both students and admins. Research groups can monitor where their submitted manuscript is in the pipeline:
- **Pending** — Submitted, awaiting initial review
- **Under Review** — Currently being evaluated by panelists or coordinators
- **Revision** — Returned to the group with feedback for revisions
- **Approved** — Final approval granted; document moves to the repository

---

## Your Task

Produce a **comprehensive PRD draft for MonteAI** that will serve as the **single source of truth** across the entire project lifecycle. This document will directly inform:

- **Software Requirements Specification (SRS)** — for detailed functional and technical requirements
- **Architecture Requirements Document (ARD)** — for system design and infrastructure decisions
- **UI/UX Design** — for wireframes and prototyping
- **Software Development** — as the primary reference for the engineering team

The PRD must be written to serve **two audiences simultaneously**:
1. **The client (Colegio de Montalban research head)** — Language must be accessible, jargon-light where possible, and focused on outcomes, transparency, and alignment with institutional goals.
2. **The development team** — Requirements must be specific, traceable, and prioritized so they can be directly translated into implementation tasks.

---

## Writing Guidelines

- **Executive Summary** should be readable by a non-technical stakeholder in under 3 minutes.
- **Core Features** should describe each feature's behavior, not just its name. Include relevant user roles, platform constraints, and key interactions.
- **User Stories** should follow the format: *"As a [user type], I want to [action] so that [benefit]."* Cover all user types across all four feature areas.
- **Functional Requirements** table must use unique IDs (e.g., FR-001), be written in declarative language ("The system shall…"), and include a Priority rating of High, Medium, or Low.
- **Non-Functional Requirements** table must cover performance, security, scalability, accessibility, and platform compatibility at minimum.
- **MVP Scope** must draw a clear line between what is committed for the first release and what is explicitly deferred — resolving any ambiguity that could cause scope creep.
- **Open Questions** should flag any area where client clarification or a team decision is still needed before implementation can begin.

---

## Required Output Format

Produce the PRD using the following section structure exactly:

### I. Executive Summary
  A. Product Name
  B. Problem Statement
  C. Proposed Solution
  D. Business Impact

### II. Goals & Objectives
  A. Business Goals
  B. User Goals
  C. Success Metrics

### III. Target Users
  A. Primary Users
  B. Secondary Users
  C. Internal Users

### IV. MVP Scope
  A. In Scope
  B. Out of Scope

### V. Core Features
*(One subsection per feature area. Each subsection should describe the feature's purpose, behavior, platform availability, access control, and key interactions.)*

### VI. User Stories
*(Group by user type. Include at minimum: Student, Admin/Faculty, Research Group Member.)*

### VII. Functional Requirements
*(Table — Columns: ID | Requirement | Priority)*
*(Minimum 20 entries covering all four feature areas)*

### VIII. Non-Functional Requirements
*(Table — Columns: ID | Requirement | Priority)*
*(Cover: performance, security, scalability, accessibility, platform compatibility, availability)*

### IX. Future Roadmap
*(Features deferred post-MVP, grouped by theme or release phase)*

### X. Assumptions
*(State all assumptions about users, institutional processes, technology environment, and data availability)*

### XI. Dependencies
*(List third-party APIs, LLM providers, infrastructure, or institutional systems the product depends on)*

### XII. Open Questions
*(Numbered list of unresolved items requiring client sign-off or team decision before SRS can begin)*

### XIII. Revision History
*(Table — Columns: Version | Date | Author | Summary of Changes)*