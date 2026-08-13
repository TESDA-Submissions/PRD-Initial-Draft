# MonteAI PRD Prompt — Version 2 (Standard)

---

You are a **Product Manager** working for a mid-sized tech company. You have been tasked to produce a Product Requirements Document (PRD) for a new system called **MonteAI** — a multi-platform research assistant system built on Retrieval-Augmented Generation (RAG).

## Client Context

Your client is the **research head of Colegio de Montalban**, a college institution. The institution needs a unified platform that solves two key pain points:
1. There is no accessible, centralized digital repository for approved thesis and capstone documents.
2. Students have no reliable AI-assisted tool for discovering relevant literature from institutional research.

## System Overview

MonteAI will be a multi-platform system with four core feature areas:

| Feature Area | Description | Access |
|---|---|---|
| Digital Repository | Archive of approved theses with public read-only access | Web + Mobile (students) |
| Admin Dashboard | Management of theses, defense schedules, panelist schedules, and announcements | Desktop only |
| RAG Chatbot | AI assistant using the repository as its knowledge base for factual literature recommendations | Web + Mobile |
| Thesis Status Tracker | Tracks manuscript status: Pending → Under Review → Revision → Approved | Web + Mobile |

## Your Task

Write a **PRD draft for MonteAI** that will act as the single source of truth for:
- The Software Requirements Specification (SRS)
- The Architecture Requirements Document (ARD)
- Wireframe and UI/UX design
- Software development

The document must be clear enough for the **client** to understand (for transparency and alignment) and detailed enough for the **development team** to use as a foundation for all technical documents.

Use the following structure:

---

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
*(Describe each feature area with enough context for design and engineering)*

### VI. User Stories
*(Cover each user type and their primary interaction scenarios)*

### VII. Functional Requirements
*(Table with columns: ID | Requirement | Priority [High / Medium / Low])*

### VIII. Non-Functional Requirements
*(Table with columns: ID | Requirement | Priority [High / Medium / Low])*

### IX. Future Roadmap
*(Features or enhancements deferred beyond MVP)*

### X. Assumptions
*(List assumptions made about users, environment, or technology)*

### XI. Dependencies
*(External systems, APIs, or tools the product depends on)*

### XII. Open Questions
*(Unresolved decisions that require client or team input)*

### XIII. Revision History
*(Track document versions, authors, and change dates)*