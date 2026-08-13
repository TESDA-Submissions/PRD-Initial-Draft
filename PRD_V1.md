# Product Requirements Document: MonteAI

**Version:** 1.0 (Draft)
**Prepared by:** Product Management Team
**Client:** Office of the Research Head, Colegio de Montalban
**Status:** Draft for Review

---

## I. Executive Summary

### A. Product Name
**MonteAI** — a multi-platform research assistant and thesis management system for Colegio de Montalban.

### B. Problem Statement
Colegio de Montalban currently manages thesis submission, review, and archiving through manual, fragmented processes (physical copies, spreadsheets, email threads, and shared drives). This creates several problems:
- Students have no centralized way to search or reference approved theses, slowing down their own research.
- Faculty and research staff spend significant time manually tracking thesis status, defense schedules, and panelist assignments.
- There is no single source of truth for thesis records, leading to version confusion, lost documents, and scheduling conflicts.
- Students repeatedly ask the research office the same procedural and reference questions, consuming staff time that could go toward higher-value work.

### C. Proposed Solution
MonteAI is an integrated system composed of four core components:
1. A **digital repository** of approved theses, publicly browsable (read-only) by students.
2. An **administrative dashboard** (desktop) for the research office to manage thesis records, defense and panelist scheduling, and announcements.
3. A **RAG-powered chatbot** (web and mobile) that answers student research questions using factual, citation-backed references drawn from the repository.
4. A **thesis status tracker** that gives thesis authors visibility into where their submission stands (Pending, Under Review, In Revision, Approved).

### D. Business Impact
- Reduces administrative workload for the research office by automating scheduling and status tracking.
- Improves student research quality and self-sufficiency by giving them direct, cited access to prior institutional research.
- Positions Colegio de Montalban as a technologically progressive institution, supporting accreditation and reputation goals.
- Reduces document loss/versioning risk by centralizing thesis records in a single managed repository.

---

## II. Goals & Objectives

### A. Business Goals
- Centralize thesis lifecycle management (submission → review → revision → approval → archival) under one system.
- Reduce time spent by research office staff on manual coordination and repetitive student queries.
- Establish a reusable, institution-owned knowledge base of approved research.
- Support future accreditation and quality-assurance reporting with reliable, auditable records.

### B. User Goals
- **Students:** Quickly find relevant, approved past theses and get accurate, referenced answers to research questions.
- **Thesis authors:** Know exactly where their submission stands at any time, without needing to ask staff directly.
- **Research office staff/admins:** Manage thesis records, defense schedules, panelist assignments, and announcements from one dashboard instead of scattered tools.
- **Panelists:** Have visibility into their assigned defense schedules.

### C. Success Metrics
| Metric | Target (Post-Launch, first 2 semesters) |
|---|---|
| % of thesis-related student queries handled by chatbot without staff escalation | ≥ 60% |
| Reduction in manual scheduling conflicts (defense/panelist) | ≥ 50% reduction vs. baseline |
| Repository search-to-result satisfaction (survey-based) | ≥ 80% positive |
| Average time to update thesis status (by admin) | < 2 minutes per update |
| System uptime (web/mobile chatbot, repository) | ≥ 99% during academic term |
| Chatbot answer factual accuracy (spot-check audit) | ≥ 90% correctly cited/sourced |

---

## III. Target Users

### A. Primary Users
- **Students** (undergraduate/graduate) seeking approved theses for reference and using the chatbot for research assistance.
- **Thesis authors/proponents** tracking the status of their own submissions.

### B. Secondary Users
- **Panelists/faculty evaluators** who need visibility into defense schedules relevant to them.
- **Thesis advisers** who may reference the repository or check advisee status.

### C. Internal Users
- **Research office administrators/staff** — manage repository entries, defense and panelist schedules, announcements, and thesis status.
- **Research head** — oversees the system, reviews aggregate reporting, sets policy on approvals.
- **IT/System administrators** — manage system accounts, uptime, and technical maintenance (assumed to exist even if not explicitly named by the client; see Open Questions).

---

## IV. MVP Scope

### A. In Scope
- Digital repository of **approved** theses with public, read-only student access (browse, search, view/download metadata and approved files per institutional policy).
- Admin dashboard (desktop-only) for:
  - Managing thesis records (upload, edit metadata, approve/reject, archive)
  - Managing defense schedules
  - Managing panelist schedules/assignments
  - Posting and managing announcements
- RAG-powered chatbot (web and mobile) that:
  - Answers student queries using only repository content as its factual source
  - Provides references/citations to the source thesis for its answers
- Thesis status tracker showing one of: **Pending, Under Review, In Revision, Approved**, visible to the relevant thesis author(s).
- Basic authentication/role-based access (student, admin, panelist read-access) — see Assumptions.

### B. Out of Scope (MVP)
- Plagiarism detection/originality checking.
- Online thesis defense hosting (video conferencing) — scheduling only, not conducting the defense itself.
- Payment or fee processing of any kind.
- Automated grading or evaluation of thesis quality.
- Mobile version of the admin dashboard.
- Multi-language support (assumed English/Filipino only, to confirm).
- Integration with external academic databases (e.g., Scopus, Google Scholar) for repository content beyond the institution's own theses.
- Public access outside the institution's student/faculty accounts (e.g., open internet access without login).

---

## V. Core Features

1. **Thesis Digital Repository** — Searchable, browsable catalog of approved theses with metadata (title, author, adviser, year, abstract, keywords, department/program) and read-only access for students.
2. **Admin Dashboard** — Centralized desktop interface for thesis lifecycle management, scheduling, and announcements.
3. **RAG Chatbot (Web & Mobile)** — Conversational assistant that retrieves and cites relevant content from the repository to answer student research questions.
4. **Thesis Status Tracker** — Visual, real-time status display for thesis authors reflecting current stage in the review pipeline.
5. **Defense & Panelist Scheduling** — Admin tools to create, edit, and publish defense schedules and assign panelists, with conflict detection.
6. **Announcements Module** — Admin-managed announcements visible to students (e.g., submission deadlines, defense schedule changes).

---

## VI. User Stories

| # | As a... | I want to... | So that... |
|---|---|---|---|
| 1 | Student | search the thesis repository by keyword, author, or program | I can find relevant prior research quickly |
| 2 | Student | ask the chatbot a research question | I get a factual, cited answer without manually searching the whole repository |
| 3 | Student | see citations/references in chatbot answers | I can verify the source and cite it properly in my own work |
| 4 | Thesis author | view my thesis submission status | I know whether I need to take further action |
| 5 | Thesis author | receive an updated status when my adviser/panel changes it | I don't have to repeatedly ask the research office |
| 6 | Research office admin | upload and approve theses into the repository | approved research becomes available to students |
| 7 | Research office admin | create and edit defense schedules | conflicts are avoided and panelists are informed |
| 8 | Research office admin | assign panelists to specific defense slots | the defense process runs smoothly |
| 9 | Research office admin | post announcements | students stay informed of deadlines and changes |
| 10 | Research head | view an overview of thesis statuses across the institution | I can monitor overall research pipeline health |
| 11 | Panelist | view my assigned defense schedule | I can prepare and attend on time |

---

## VII. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | System shall provide a searchable repository of approved theses accessible to authenticated students (read-only). | Must |
| FR-02 | System shall allow admins to upload, edit, and archive thesis records and associated metadata. | Must |
| FR-03 | System shall restrict repository visibility to only theses marked "Approved." | Must |
| FR-04 | System shall provide a chatbot interface on web and mobile that answers student queries using RAG over repository content. | Must |
| FR-05 | Chatbot responses shall include a citation/reference to the source thesis document(s) used. | Must |
| FR-06 | System shall display thesis status (Pending, Under Review, In Revision, Approved) to the relevant author(s). | Must |
| FR-07 | Admins shall be able to update thesis status, with the change reflected to the author in near real-time. | Must |
| FR-08 | Admin dashboard shall allow creation and editing of defense schedules (date, time, venue, thesis reference). | Must |
| FR-09 | Admin dashboard shall allow assignment of panelists to defense schedules and flag scheduling conflicts. | Must |
| FR-10 | Admin dashboard shall allow creation, editing, and deletion of announcements visible to students. | Must |
| FR-11 | System shall support role-based access control (student, admin, panelist). | Must |
| FR-12 | System shall log admin actions (uploads, status changes, schedule edits) for auditability. | Should |
| FR-13 | Students shall be able to filter/sort repository results by program, year, and keyword. | Should |
| FR-14 | Panelists shall be able to view (read-only) their own assigned defense schedule. | Should |
| FR-15 | Chatbot shall indicate when it cannot find a relevant answer within the repository, rather than fabricating one. | Must |
| FR-16 | System shall notify thesis authors (in-app and/or email) when their thesis status changes. | Could |
| FR-17 | Admin dashboard shall support bulk upload of thesis records. | Could |

---

## VIII. Non-Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-01 | The chatbot shall return responses within 5 seconds under normal load. | Must |
| NFR-02 | The system shall maintain 99% uptime during the academic term. | Must |
| NFR-03 | All user data and thesis files shall be encrypted in transit (TLS) and at rest. | Must |
| NFR-04 | The admin dashboard shall be accessible only via authenticated desktop sessions with role-based permissions. | Must |
| NFR-05 | The repository and chatbot shall be responsive/usable on standard mobile screen sizes (for mobile chatbot access). | Must |
| NFR-06 | The system shall be able to scale to support the institution's full student population concurrently during peak periods (e.g., enrollment, defense season). | Should |
| NFR-07 | The chatbot's retrieval component shall only draw from the approved repository, not external/general internet sources, to preserve factual grounding. | Must |
| NFR-08 | The system shall comply with applicable data privacy regulations (e.g., Philippine Data Privacy Act of 2012) for handling student and thesis data. | Must |
| NFR-09 | The system shall provide audit logs retained for a minimum of 1 academic year. | Should |
| NFR-10 | UI shall follow accessibility best practices (readable contrast, keyboard navigation for dashboard). | Could |

---

## IX. Future Roadmap
- Plagiarism/originality detection integration.
- In-app video conferencing for thesis defenses.
- Analytics dashboard for research trends (popular topics, program output over time).
- Multi-language chatbot support.
- Mobile version of the admin dashboard.
- Integration with the institution's existing LMS or student information system.
- Advanced chatbot capabilities (e.g., comparing multiple theses, summarizing research gaps).

---

## X. Assumptions
- Only theses marked "Approved" by the research office are exposed to the chatbot and repository; documents in earlier states remain internal.
- Students, panelists, and admins already have or will be issued institutional accounts for authentication.
- The institution will provide (or approve sourcing of) the initial corpus of approved theses to populate the repository and power the RAG chatbot at launch.
- "Desktop-only" for the admin dashboard means no dedicated mobile app or mobile-optimized layout is required for MVP, though basic browser access is not explicitly excluded.
- The research head's office is the final approval authority for thesis status changes to "Approved."
- Internet/network infrastructure at the institution is sufficient to support real-time chatbot and dashboard usage.

---

## XI. Dependencies
- Availability of an initial, cleaned dataset/corpus of approved theses (digitized, with consistent metadata) for repository seeding and RAG indexing.
- Institutional identity/authentication system (or agreement to build one) for role-based login.
- Hosting/infrastructure decision (cloud provider, on-premise, or hybrid) to be finalized before technical architecture (ARD) is drafted.
- Legal/compliance sign-off regarding data privacy handling of student and thesis records.
- Availability of research office staff for admin dashboard training and initial data entry/migration.

---

## XII. Open Questions
1. Who is responsible for digitizing and migrating existing/historical approved theses into the repository — the research office, IT, or the development team?
2. Should the repository allow full-text download of theses, or only abstract/metadata viewing, per the institution's IP/copyright policy?
3. Is there an existing student information system (SIS) or LMS that MonteAI should integrate with for authentication, or will a standalone login be built?
4. Who has authority to change a thesis status (adviser, panel chair, research office only, or multiple roles)?
5. Should panelists have a login/account for MVP, or is publishing schedules via the admin dashboard (viewed by students/panelists without dedicated accounts) sufficient?
6. What is the expected initial size of the thesis corpus (for RAG indexing and infrastructure sizing)?
7. Are there specific data retention or privacy policies from the institution that override general Data Privacy Act compliance (NFR-08)?
8. What languages should the chatbot support at launch (English only, or English and Filipino)?

---

## XIII. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | Draft | Product Management Team | Initial PRD draft for client and development team review |