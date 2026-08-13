Here is the draft Product Requirements Document (PRD) for MonteAI. It is structured to provide a clear strategic overview for the research head of Colegio de Montalban, while delivering the necessary technical specifications for the engineering and design teams.

---

# Product Requirements Document (PRD)

**Product:** MonteAI
**Document Version:** 1.0
**Date:** August 13, 2026

---

### I. Executive Summary

**A. Product Name**
MonteAI

**B. Problem Statement**
Colegio de Montalban currently lacks a centralized, accessible digital repository for approved thesis and capstone documents. Consequently, students struggle to discover relevant institutional literature to support their research, and administrators lack an efficient system for managing thesis submissions, defense schedules, and panelist assignments.

**C. Proposed Solution**
MonteAI is a multi-platform research assistant system powered by Retrieval-Augmented Generation (RAG). It provides a unified digital repository, an intelligent chatbot for literature discovery, a visual thesis status tracker, and a comprehensive desktop admin dashboard. By centralizing knowledge and utilizing AI to query it, MonteAI bridges the gap between past institutional research and current student academic endeavors.

**D. Business Impact**

* **Elevated Academic Quality:** Students can easily identify research gaps and build upon previous institutional studies.
* **Operational Efficiency:** Drastically reduces the administrative overhead of managing defense schedules, tracking manuscript statuses, and communicating announcements.
* **Institutional Modernization:** Establishes Colegio de Montalban as a forward-thinking institution utilizing AI for knowledge management.

### II. Goals & Objectives

**A. Business Goals**

* Digitize and index 100% of newly approved theses and capstone projects within the first academic year of launch.
* Centralize thesis management to reduce administrative processing time by 40%.

**B. User Goals**

* **Students:** Quickly find relevant literature and seamlessly track the approval status of their own manuscripts.
* **Administrators:** Effortlessly manage document pipelines, schedule defense panels, and broadcast announcements from a single desktop interface.

**C. Success Metrics**

* **Adoption:** 80% of active 4th-year students registered and using the platform.
* **Engagement:** Average of 5+ RAG Chatbot queries per user per week during thesis season.
* **Efficiency:** 100% of thesis status changes tracked digitally rather than via manual/paper processes.

### III. Target Users

**A. Primary Users**

* **Students (Web & Mobile):** Capstone and thesis writers looking for related literature, tracking their manuscript status, and viewing defense schedules.

**B. Secondary Users**

* **Faculty / Panelists (Web, Mobile & Desktop):** Instructors who need to view their defense schedules, read assigned manuscripts, and provide status updates.

**C. Internal Users**

* **Research Head / System Admins (Desktop Only):** The primary operators of the Admin Dashboard. They manage user roles, upload final thesis documents to the repository, schedule defenses, and broadcast announcements.

### IV. MVP Scope

**A. In Scope**

* **Digital Repository:** Secure archive of approved theses with public read-only access for authenticated students.
* **Admin Dashboard (Desktop only):** Tools for thesis ingestion, user management, scheduling, and announcements.
* **RAG Chatbot:** Conversational AI trained specifically on the ingested thesis repository to provide factual recommendations and citations.
* **Thesis Status Tracker:** A pipeline tracker reflecting manuscript states (Pending, Under Review, Revision, Approved).
* **Authentication:** Secure login for students, faculty, and admins.

**B. Out of Scope**

* Automated plagiarism detection (e.g., Turnitin integration).
* Native iOS/Android applications (MVP will utilize responsive web apps/PWAs for mobile access).
* Direct integration with external Learning Management Systems (LMS) like Canvas or Moodle.
* In-app messaging between students and advisers (outside of official announcements).

### V. Core Features

**1. Digital Repository (Web + Mobile)**
A searchable, read-only library for students. Documents are indexed with metadata including Title, Author(s), Year, Course/Department, and Keywords. The repository ensures that proprietary institutional research is preserved securely and accessible easily.

**2. Admin Dashboard (Desktop Only)**
A high-density control center for the Research Office. Features include:

* **Document Management:** Upload, categorize, and archive approved theses (which triggers vectorization for the RAG AI).
* **Scheduling Module:** A calendar interface to set defense dates, times, and locations, and assign faculty panelists.
* **Announcement Broadcaster:** A tool to push notifications (e.g., deadline reminders) to specific cohorts or all users.

**3. RAG Chatbot (Web + Mobile)**
An AI assistant interface where students can ask natural language questions (e.g., *"What studies have been done on flood control in Montalban?"*). The system uses Retrieval-Augmented Generation to search the digital repository, synthesize an answer, and provide direct citations/links to the source manuscripts. *Crucial:* The AI is strictly constrained to the repository to prevent hallucinations.

**4. Thesis Status Tracker (Web + Mobile)**
A visual, Kanban-style or timeline tracker for active research groups. It displays the current phase of their manuscript: **Pending → Under Review → Revision → Approved**. State changes trigger automatic notifications to the authors.

### VI. User Stories

* **Student:** As a student researcher, I want to ask the chatbot for past capstone projects related to web development so that I can ensure my proposed topic is unique.
* **Student:** As a student, I want to see my manuscript's status change from "Under Review" to "Approved" on my mobile phone so I know I can proceed to binding.
* **Admin:** As the Research Head, I want to upload a batch of approved PDFs to the repository so that the AI can instantly read and recommend them.
* **Admin:** As an administrator, I want to assign three panelists to a specific defense schedule so that they are automatically notified of their duties.
* **Panelist:** As a faculty panelist, I want to view my upcoming defense schedule on my dashboard so that I can prepare my questions in advance.

### VII. Functional Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | The system shall allow Admins to upload PDF documents and extract text for vector database ingestion. | High |
| FR-02 | The RAG Chatbot shall answer user queries exclusively using data from the uploaded thesis repository. | High |
| FR-03 | The Chatbot shall provide clickable citation links to the source document(s) used to generate its answer. | High |
| FR-04 | The system shall restrict Admin Dashboard access to Desktop-class viewport widths. | Medium |
| FR-05 | Admins shall be able to update a thesis status (Pending, Under Review, Revision, Approved). | High |
| FR-06 | The system shall display a read-only list of approved repository documents to authenticated students. | High |
| FR-07 | Admins shall be able to create, edit, and delete defense schedules and assign up to 4 panelists per defense. | High |

### VIII. Non-Functional Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-01 | **Performance:** Chatbot responses must begin streaming within 3 seconds of the user submitting a query. | High |
| NFR-02 | **Responsiveness:** Student-facing modules (Repository, Tracker, Chat) must be fully responsive on mobile devices. | High |
| NFR-03 | **Security:** Thesis PDFs must be stored securely and protected from unauthorized public internet access (authentication required). | High |
| NFR-04 | **Scalability:** The vector database must support the ingestion of at least 5,000 documents without performance degradation. | Medium |
| NFR-05 | **Accuracy:** The RAG system must implement a strict low-temperature prompt to prevent hallucinations and external data generation. | High |

### IX. Future Roadmap

* **Version 1.5:** Integration with external academic databases (e.g., Google Scholar APIs, Directory of Open Access Journals) for extended literature recommendations.
* **Version 2.0:** Digital signature integrations for faculty approval workflows directly inside the Thesis Status Tracker.
* **Version 2.5:** Automated metadata extraction (AI auto-tagging keywords and abstracts upon PDF upload).

### X. Assumptions

* Colegio de Montalban possesses digital copies (text-searchable PDFs) of historical theses to populate the initial repository.
* The target user base has reliable internet access and modern web browsers (Chrome, Safari, Edge) on their mobile and desktop devices.
* The institution will provide official student and faculty lists for secure onboarding and role assignments.

### XI. Dependencies

* **Cloud Hosting:** AWS, Google Cloud, or Azure for hosting the web applications and PDF storage.
* **LLM Provider:** OpenAI API, Anthropic API, or Google Gemini API for the generative text capabilities of the chatbot.
* **Vector Database:** Pinecone, Weaviate, or Qdrant for storing and querying document embeddings.
* **Authentication:** OAuth 2.0 provider (e.g., Google Workspace) if the institution utilizes school-issued email addresses.

### XII. Open Questions

1. **Data Privacy:** Are there specific guidelines under the Philippine Data Privacy Act (DPA) regarding the display of student names and signatures in the digital repository?
2. **Historical Data:** How many historical theses (backlog) will need to be digitized and ingested prior to the MVP launch?
3. **Authentication:** Will users log in using an existing school email system (SSO), or does the system need a standalone registration/approval workflow?

### XIII. Revision History

| Version | Date | Author | Description |
| --- | --- | --- | --- |
| 1.0 | August 13, 2026 | Product Manager | Initial PRD Draft for MonteAI |