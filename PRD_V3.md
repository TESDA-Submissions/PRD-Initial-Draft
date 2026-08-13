# MonteAI — Product Requirements Document

**Client:** Colegio de Montalban
**Prepared for:** Research Head, Colegio de Montalban
**Prepared by:** Product Management Team
**Document Status:** Draft v1.0

---

## I. Executive Summary

### A. Product Name
**MonteAI** — a multi-platform research repository and AI-assisted literature discovery system for Colegio de Montalban.

### B. Problem Statement
Colegio de Montalban has no centralized digital system for managing, archiving, or surfacing its approved theses and capstone research. Documents live in fragmented, non-searchable formats — largely physical archives and disconnected files. Students must manually sift through these to conduct literature reviews, and administrative staff have no unified tool to manage submissions, track manuscript progress, schedule defenses, or communicate announcements. The result is duplicated research effort, slow administrative workflows, and lost institutional knowledge.

### C. Proposed Solution
MonteAI is a multi-platform system built around four pillars: (1) a public, searchable **Digital Repository** of approved research; (2) a desktop-only **Administrative Dashboard** for faculty and coordinators; (3) a **RAG-powered chatbot** that answers student research questions using only the institution's own repository, with citations to source documents; and (4) a **Thesis Status Tracker** giving research groups and admins shared visibility into where a manuscript stands in the review pipeline.

### D. Business Impact
MonteAI reduces the administrative burden of manual thesis tracking, shortens the time students spend on literature reviews, reduces duplicated research topics across cohorts, and positions the institution's research output as a discoverable, citable, and permanent institutional asset. It also strengthens the college's academic credibility by making its research corpus visible and searchable in a structured way.

---

## II. Goals & Objectives

### A. Business Goals
- Establish a single, permanent, institution-owned repository of approved research.
- Reduce administrative time spent on manual thesis submission tracking and defense scheduling.
- Reduce topic duplication across student cohorts by making prior research discoverable.
- Provide leadership with a defensible, citation-grounded AI system (avoiding hallucination risk associated with general-purpose LLMs).

### B. User Goals
- **Students:** Quickly find relevant prior research without manual archive searches; understand the real-time status of their manuscript.
- **Faculty/Research Coordinators:** Manage submissions, panelist assignments, and defense schedules from one dashboard; communicate announcements efficiently.
- **Research Groups:** Have clear, shared visibility into their manuscript's pipeline stage without needing to contact staff directly.

### C. Success Metrics
- % reduction in average time-to-find relevant prior research (student-reported or session-tracked).
- % of chatbot responses that include at least one valid document citation (target: 100%).
- Reduction in administrative hours spent on manual status updates/scheduling (coordinator-reported).
- Repository adoption rate: % of approved theses digitized and indexed within first 2 semesters.
- Student and faculty satisfaction scores (post-launch survey).

---

## III. Target Users

### A. Primary Users
- **Students** — browsing the repository and using the chatbot for literature review support; tracking their own group's thesis status.

### B. Secondary Users
- **Research Group Members** — a subset of students actively managing an in-progress manuscript through the status tracker.

### C. Internal Users
- **Faculty / Research Coordinators (Admins)** — manage repository content, defense schedules, panelist assignments, announcements, and manuscript status.
- **Panelists** — assigned to defense schedules by admins (view-level involvement; full account management TBD, see Open Questions).

---

## IV. MVP Scope

### A. In Scope
- Public, read-only, no-login digital repository of approved theses/capstones, indexed for search.
- Desktop-only administrative dashboard: document upload/management, defense scheduling, panelist assignment, announcement posting.
- RAG-powered chatbot (web + mobile) grounded exclusively in the repository, with mandatory source citation.
- Thesis status tracker (web + mobile) with four pipeline states: Pending, Under Review, Revision, Approved.
- Basic announcement visibility for students (posted via admin dashboard).

### B. Out of Scope (Deferred Post-MVP)
- Student or panelist login accounts / authenticated personalization (beyond what's required for status tracking — see Open Questions on group identification).
- Automated plagiarism or similarity detection.
- In-app messaging between students and faculty.
- Analytics dashboards for institutional research trends.
- Multi-institution or multi-campus support.
- Native mobile apps (MVP mobile access assumed to be responsive web unless clarified — see Open Questions).
- Panelist-specific accounts/portals beyond schedule visibility set by admins.
- Version history / redlining for revised manuscript submissions.

---

## V. Core Features

### A. Digital Repository
**Purpose:** Serve as the permanent, searchable archive of institution-approved research and as the grounding knowledge base for the chatbot.
**Behavior:** Approved theses/capstones are uploaded by admins via the dashboard, processed and indexed automatically, and become browsable and searchable by the public within a defined processing window.
**Platform:** Public-facing web (responsive; students may access via mobile browser).
**Access Control:** Read-only, public, no login required. Write access restricted to admins via the dashboard.
**Key Interactions:** Keyword/metadata search (title, author, year, program, keywords), document preview, document download (subject to institutional policy — see Open Questions), and automatic indexing into the RAG pipeline upon approval.

### B. Administrative Dashboard (Desktop-Only)
**Purpose:** Central management console for faculty and research coordinators.
**Behavior:** Authenticated admins upload and manage repository documents, create and update defense schedules, assign panelists to defenses, and post/manage student-facing announcements.
**Platform:** Desktop browser only; not optimized or supported for mobile/tablet.
**Access Control:** Role-based login required (Admin/Faculty/Research Coordinator roles); not accessible to students.
**Key Interactions:** Document upload with metadata tagging, defense calendar management, panelist assignment forms, announcement composer, and manuscript status updates (feeding the Thesis Status Tracker).

### C. MonteAI Chatbot (Web + Mobile)
**Purpose:** Give students a conversational research assistant that answers literature-review questions using only verified institutional research.
**Behavior:** On query submission, the system performs semantic retrieval against the indexed repository, uses the top-matching documents as grounding context for the LLM, and generates a response that cites the specific source document(s) used. If no sufficiently relevant document exists, the chatbot must indicate that it cannot answer from the repository rather than falling back to general knowledge.
**Platform:** Web and mobile (responsive).
**Access Control:** Public, read-only use; no login required (consistent with repository access), unless usage-limiting requires lightweight session identification (see Open Questions).
**Key Interactions:** Natural-language query input, cited response with linked source document(s), and the ability to view/open the cited source directly.

### D. Thesis Status Tracker (Web + Mobile)
**Purpose:** Give research groups and admins shared, real-time visibility into a manuscript's position in the review pipeline.
**Behavior:** Each submitted manuscript is assigned one of four statuses — Pending, Under Review, Revision, Approved — updated by admins as the manuscript progresses. On reaching Approved, the document is queued for repository indexing.
**Platform:** Web and mobile (responsive).
**Access Control:** Students can view only their own group's manuscript status; admins can view and update all manuscripts' statuses.
**Key Interactions:** Status view per manuscript, revision feedback display (if provided by admin), and status-change notifications (channel TBD — see Open Questions).

---

## VI. User Stories

### Student
- As a student, I want to search the repository by keyword or topic so that I can find prior research relevant to my own study without visiting the physical archive.
- As a student, I want to ask MonteAI a research question in plain language so that I get a synthesized, cited answer instead of reading multiple full documents myself.
- As a student, I want every chatbot answer to show its source document so that I can verify the information and cite it properly in my own work.
- As a student, I want to read posted announcements so that I stay informed about defense schedules, deadlines, and institutional updates.

### Admin / Faculty
- As an admin, I want to upload approved theses with metadata so that they become searchable in the repository and available to the chatbot.
- As an admin, I want to schedule thesis defenses and assign panelists so that the defense process is organized and conflict-free.
- As an admin, I want to post announcements visible to students so that I can communicate updates without relying on manual channels.
- As an admin, I want to update a manuscript's status as it moves through review so that students always see an accurate pipeline stage without contacting me directly.

### Research Group Member
- As a research group member, I want to check my manuscript's current status at any time so that I know whether action is needed on my end.
- As a research group member, I want to see revision feedback attached to my manuscript's status so that I understand what changes are required.
- As a research group member, I want to access the status tracker from my phone so that I don't need to be at a desktop to check progress.

---

## VII. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | The system shall allow public users to browse the digital repository without requiring login. | High |
| FR-002 | The system shall allow public users to search the repository by title, author, year, program, and keyword. | High |
| FR-003 | The system shall allow public users to preview a document before downloading it. | Medium |
| FR-004 | The system shall automatically index an approved document into the RAG knowledge base upon admin approval. | High |
| FR-005 | The system shall restrict repository write access (upload, edit, delete) to authenticated admin users. | High |
| FR-006 | The system shall require admin authentication to access the Administrative Dashboard. | High |
| FR-007 | The system shall render the Administrative Dashboard only on desktop browser viewports and block or degrade access on mobile/tablet. | Medium |
| FR-008 | The system shall allow admins to upload thesis/capstone documents with required metadata fields. | High |
| FR-009 | The system shall allow admins to edit or remove previously uploaded documents. | Medium |
| FR-010 | The system shall allow admins to create, edit, and cancel thesis defense schedule entries. | High |
| FR-011 | The system shall allow admins to assign one or more panelists to a scheduled defense. | High |
| FR-012 | The system shall allow admins to create, edit, and remove student-facing announcements. | Medium |
| FR-013 | The system shall display active announcements to all students on the web and mobile interfaces. | Medium |
| FR-014 | The system shall accept a natural-language query from a student via the chatbot interface. | High |
| FR-015 | The system shall retrieve the most semantically relevant repository documents for a given chatbot query using RAG. | High |
| FR-016 | The system shall generate chatbot responses using only retrieved repository content as grounding context. | High |
| FR-017 | The system shall include at least one specific, traceable document citation in every chatbot response that answers from repository content. | High |
| FR-018 | The system shall inform the student when no sufficiently relevant repository document exists, rather than generating an ungrounded answer. | High |
| FR-019 | The system shall allow a student to open or view the specific source document cited in a chatbot response. | Medium |
| FR-020 | The system shall assign every submitted manuscript one of four statuses: Pending, Under Review, Revision, or Approved. | High |
| FR-021 | The system shall allow admins to change a manuscript's status. | High |
| FR-022 | The system shall allow a research group to view their own manuscript's current status. | High |
| FR-023 | The system shall restrict a research group's status view to their own manuscript(s) only. | High |
| FR-024 | The system shall allow admins to attach revision feedback/notes to a manuscript when its status is set to Revision. | Medium |
| FR-025 | The system shall automatically queue an Approved manuscript for repository indexing. | High |
| FR-026 | The system shall make the chatbot accessible on both web and mobile responsive interfaces. | High |
| FR-027 | The system shall make the Thesis Status Tracker accessible on both web and mobile responsive interfaces. | High |

---

## VIII. Non-Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-001 | Chatbot responses shall be returned within an acceptable response time (target: under 5 seconds for typical queries, pending infrastructure validation). | High |
| NFR-002 | Repository search results shall return within 2 seconds for typical queries under normal load. | Medium |
| NFR-003 | Admin authentication shall use secure, industry-standard practices (e.g., hashed credentials, session expiration). | High |
| NFR-004 | All document transmission and storage shall be encrypted in transit and at rest. | High |
| NFR-005 | The repository and chatbot shall be architected to scale to the institution's full historical archive without redesign. | Medium |
| NFR-006 | The system shall support incremental addition of new documents each academic term without downtime. | Medium |
| NFR-007 | Public-facing interfaces (repository, chatbot, status tracker) shall meet WCAG 2.1 AA accessibility guidelines. | Medium |
| NFR-008 | The Administrative Dashboard shall be fully functional on current versions of major desktop browsers (Chrome, Edge, Firefox, Safari). | High |
| NFR-009 | The chatbot and status tracker shall be fully functional on current versions of major mobile browsers (iOS Safari, Android Chrome). | High |
| NFR-010 | The system shall maintain 99.5% uptime during institutional business hours. | Medium |
| NFR-011 | The system shall log all admin actions (uploads, status changes, deletions) for auditability. | Medium |
| NFR-012 | The RAG pipeline shall be architected to minimize hallucinated or unsupported claims in chatbot output. | High |

---

## IX. Future Roadmap

**Phase 2 — Engagement & Personalization**
- Authenticated student accounts with saved searches and reading history.
- Status-change notifications via email or SMS.
- In-app messaging between research groups and faculty.

**Phase 3 — Institutional Intelligence**
- Analytics dashboard for research trend tracking (popular topics, submission volume, turnaround time).
- Automated plagiarism/similarity detection against the repository.
- Advanced chatbot features: multi-turn research assistance, citation export (APA/MLA formats).

**Phase 4 — Scale**
- Multi-campus or multi-institution repository federation.
- Native mobile applications (iOS/Android).
- Public API for repository access by partner institutions or research databases.

---

## X. Assumptions

- The institution will provide (or digitize) existing approved theses/capstones in a format suitable for ingestion (e.g., PDF).
- Admin users (faculty, research coordinators) have institutional email accounts suitable for authentication.
- The institution has, or will establish, a policy on public document downloadability vs. preview-only access.
- "Research group" identification for status tracking does not require full individual student login for MVP; a group-level access mechanism (e.g., submission code) will be used unless clarified otherwise.
- The institution's existing thesis approval workflow (review → panel → revision → approval) maps directly onto the four defined status states with no additional intermediate states needed for MVP.
- Internet connectivity and device access (desktop for admins, mobile/web for students) are sufficient across the user base to support the platform split as defined.

---

## XI. Dependencies

- **LLM Provider:** A third-party large language model API for chatbot response generation (provider selection pending — see Open Questions).
- **Vector/Embedding Infrastructure:** A vector database or embedding service to support semantic retrieval for RAG.
- **Document Storage:** Cloud or institutional storage infrastructure for repository files.
- **Authentication Provider:** Identity/authentication mechanism for admin accounts (institutional SSO vs. standalone auth — TBD).
- **Hosting/Infrastructure:** Cloud hosting provider for web, mobile-responsive, and backend services.
- **Institutional Processes:** Existing thesis review and approval workflow, which the status tracker and repository ingestion depend on remaining stable.

---

## XII. Open Questions

1. Will the repository support full document downloads for students, or preview/read-only access only (institutional IP/copyright policy)?
2. How will research groups access their own manuscript status without full student accounts — a shared group login, submission code, or another mechanism?
3. Is MVP mobile access limited to responsive web, or does the client expect native iOS/Android apps within this phase?
4. Which LLM provider and embedding/vector infrastructure should be used, and are there data residency or privacy constraints given the RAG pipeline processes institutional documents?
5. Do panelists need any dashboard access of their own (e.g., to view their assigned schedule), or is all panelist-facing information communicated by admins outside the system?
6. What is the institution's expected volume of historical documents to digitize and ingest at launch, and who is responsible for that digitization effort?
7. Should chatbot usage be fully anonymous, or is lightweight session tracking needed (e.g., for rate-limiting or usage analytics)?
8. What is the required or preferred channel for status-change notifications to research groups (in-app only, email, SMS) for MVP vs. later phases?
9. Are there existing branding, accessibility, or data-privacy compliance requirements (e.g., Philippine Data Privacy Act) that must shape the design beyond the NFRs listed here?

---

## XIII. Revision History

| Version | Date | Author | Summary of Changes |
|---|---|---|---|
| 1.0 | 2026-08-13 | Product Management Team | Initial PRD draft based on client-provided core feature requirements. |