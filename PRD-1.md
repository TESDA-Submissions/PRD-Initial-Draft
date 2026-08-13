# MonteAI — Product Requirements Document (PRD)

**Document Version:** 1.0 — Draft  
**Prepared by:** Product Management  
**Client:** Colegio de Montalban — Research Office  
**Date:** August 13, 2026  
**Status:** For Client Review

---

## I. Executive Summary

### A. Product Name
**MonteAI** — Colegio de Montalban's AI-Integrated Thesis & Research Repository System

### B. Problem Statement
Colegio de Montalban currently lacks a centralized, digital-first system for managing the full lifecycle of student thesis and capstone research. Approved manuscripts are difficult to access and discover, with no structured public repository for students and researchers. Administrative processes for thesis tracking, defense scheduling, and panelist coordination are managed through fragmented, manual workflows that are prone to error and delay. Beyond access, students seeking relevant literature must conduct time-consuming searches with no intelligent guidance, and the absence of AI-assisted tools means that existing institutional knowledge locked within approved documents cannot be easily surfaced or queried. These gaps impede research quality, slow institutional processes, and reduce the academic value of accumulated research output.

### C. Proposed Solution
MonteAI is a multi-platform research assistant and digital repository system built on Retrieval-Augmented Generation (RAG) technology. It unifies four core capabilities into a single, cohesive platform:

1. **Public Digital Repository** — A searchable archive where approved thesis and capstone documents are publicly accessible to students and the academic community, viewable (not downloadable) within the platform.
2. **Administrative Dashboard** — A desktop-only management interface for administrators, research coordinators, and faculty that enables oversight of thesis submissions, defense and panelist scheduling, and institutional announcements.
3. **MonteAI Chatbot** — A web and mobile-accessible conversational AI assistant that uses RAG grounding on the institution's own document repository to provide accurate, factual, and reference-backed literature review assistance to student users.
4. **Thesis Status Tracker** — A transparent workflow tool that allows research groups and administrators to track the real-time status of submitted manuscripts across stages: Pending, Under Review, For Revision, and Approved.

### D. Business Impact
- **Institutional Efficiency:** Reduces administrative overhead by centralizing thesis management, scheduling, and communication in one system.
- **Research Quality:** Elevates the quality and reliability of student literature reviews by grounding AI recommendations in verified, institution-approved research.
- **Knowledge Preservation:** Converts accumulated thesis documents into a living, queryable knowledge base that grows in value over time.
- **Student Experience:** Provides students with a modern, accessible research tool aligned to their academic context, reducing research preparation time.
- **Transparency & Trust:** Gives research groups real-time visibility into their thesis submission status, reducing follow-up inquiries and improving faculty-student communication.

---

## II. Goals & Objectives

### A. Business Goals
1. Establish a centralized, institution-owned digital repository of all approved thesis and capstone documents at Colegio de Montalban.
2. Streamline administrative workflows for thesis management, defense scheduling, and panelist coordination through a unified dashboard.
3. Position Colegio de Montalban as a forward-leaning academic institution through the adoption of AI-assisted research tools.
4. Reduce manual, paper-based or fragmented digital processes in the Research Office by at least 60% within the first academic year of deployment.
5. Ensure the system is maintainable, scalable, and extensible to accommodate future academic programs and growing document volume.

### B. User Goals
1. **Students** can search and view approved theses relevant to their research topics without navigating external or unrelated databases.
2. **Students** can interact with MonteAI to receive literature review recommendations that are factually grounded in the institution's own approved research — with proper citations.
3. **Research Groups** can submit manuscripts through the system and monitor the real-time status of their submissions without needing to follow up manually with faculty.
4. **Administrators and Faculty** can manage thesis records, schedule defenses, assign panelists, and publish announcements from a single, organized dashboard.
5. **Panelists and Faculty** can view their scheduled defense assignments and related documents conveniently.

### C. Success Metrics
| Metric | Target |
|---|---|
| Repository documents uploaded within the first semester | 80% of existing approved theses digitized and uploaded |
| Student chatbot adoption rate | ≥ 50% of enrolled research students actively using MonteAI within 2 semesters |
| Chatbot response accuracy (RAG grounding) | ≥ 85% of chatbot responses cite at least one verified repository document |
| Administrative task completion time reduction | ≥ 40% reduction in time spent on thesis scheduling and status communication |
| Thesis status inquiry rate reduction | ≥ 50% reduction in manual status inquiries to the Research Office |
| System uptime | ≥ 99% availability during academic calendar peak periods |
| User satisfaction (NPS or equivalent survey) | Score of ≥ 70 from both student and admin user groups after 1 semester of use |

---

## III. Target Users

### A. Primary Users
| User Type | Description | Primary Platform |
|---|---|---|
| **Students** | Enrolled undergraduate and graduate students at Colegio de Montalban who are conducting research or are part of thesis/capstone groups. They use the public repository to discover literature and interact with MonteAI for research assistance. | Web (browser) and Mobile App |
| **Research Groups** | Groups of students formally enrolled in a thesis or capstone subject. They submit manuscripts for review and monitor submission status through the tracker. | Web (browser) and Mobile App |

### B. Secondary Users
| User Type | Description | Primary Platform |
|---|---|---|
| **Faculty / Panelists** | Faculty members assigned as panelists or thesis advisers. They may view defense schedules, assigned manuscripts, and institutional announcements. | Desktop Web (Admin Dashboard — read or limited role) |
| **General Academic Community** | Other students, researchers, or affiliated parties who access the public repository for reference and knowledge discovery. | Web (browser) |

### C. Internal Users
| User Type | Description | Primary Platform |
|---|---|---|
| **Research Office Administrators** | Staff responsible for overseeing thesis submissions, updating manuscript status, managing defense schedules, publishing announcements, and maintaining document records. | Desktop Web (Admin Dashboard) |
| **System Administrators / IT** | Technical staff responsible for system maintenance, user account management, document upload oversight, and integration monitoring. | Desktop Web (Admin Dashboard) |

---

## IV. MVP Scope

### A. In Scope
The following capabilities are committed to the Minimum Viable Product (MVP) launch:

1. **Digital Repository (Public View)**
   - Upload, storage, and public display of approved thesis and capstone documents
   - Basic metadata per document (title, authors, program, year, abstract, keywords)
   - Search and filter functionality (by keyword, program, year, author)
   - In-platform document viewer (read-only; no download)

2. **Administrative Dashboard (Desktop Only)**
   - Secure, role-based login for administrators and authorized faculty
   - Thesis record management (add, update, archive records)
   - Defense schedule creation and management (date, time, venue, panelist assignment)
   - Panelist schedule view and conflict detection
   - Announcement creation and publication to student-facing interfaces

3. **MonteAI Chatbot (Web & Mobile)**
   - Conversational interface accessible on web browser and mobile application
   - RAG-based query response system grounded exclusively on the institution's document repository
   - Display of factual literature references with document title, authors, year, and relevant excerpt
   - Basic session memory within a single conversation (context retention)
   - Fallback messaging when no relevant repository document is found

4. **Thesis Status Tracker**
   - Status stages: Pending, Under Review, For Revision, Approved
   - Research group view of their own submission status
   - Administrator ability to update status and add review notes
   - Notification or alert when status changes (in-app or email)

5. **User Authentication & Access Control**
   - Student and research group accounts (via institutional credentials or manual registration)
   - Administrator and faculty accounts managed by system admin
   - Role-based access enforcement across all platform surfaces

### B. Out of Scope
The following are explicitly excluded from the MVP and deferred to future releases:

- Full-text document download capability for students
- Plagiarism detection or similarity checking on submitted manuscripts
- Automated grading or evaluation scoring tools for panelists
- Integration with the college's existing LMS or SIS (Student Information System)
- Mobile access for the Administrative Dashboard
- Peer-to-peer messaging or commenting between students and faculty within the platform
- Multi-institution or cross-campus repository federation
- Offline mode for the mobile application
- Payment processing for any research-related fees
- Automated AI summarization of newly uploaded thesis documents (post-MVP roadmap)

---

## V. Core Features

### Feature 1 — Digital Repository & Document Archive

The Digital Repository is the institutional backbone of MonteAI. It stores approved thesis and capstone documents uploaded by administrators, making them publicly accessible to students and the broader academic community via a clean, searchable interface.

- **Document Metadata:** Each record stores title, authors, program/department, academic year, abstract, keywords, adviser, and approval date.
- **Search & Discovery:** Full-text keyword search across titles, abstracts, and keywords. Filters by program, year, and document type (thesis vs. capstone).
- **In-Platform Viewer:** Documents are viewable in an embedded reader within the platform. No download option is presented to public users.
- **Access Control:** Viewing is publicly accessible without login. Only administrators can upload, edit metadata, or archive documents.

---

### Feature 2 — Administrative Dashboard

The Administrative Dashboard is a desktop-exclusive interface accessible only to authorized administrators and faculty. It serves as the operational hub for managing all research-related workflows at Colegio de Montalban.

- **Thesis Record Management:** Administrators can add new thesis records, update metadata, change thesis status, and attach uploaded documents.
- **Defense Schedule Management:** Create, update, and cancel defense schedules. Assign date, time, venue, and panelists. View scheduled defenses in a calendar or list format.
- **Panelist Schedule View:** Administrators and panelists can view upcoming defense assignments. The system flags scheduling conflicts when a panelist is double-booked.
- **Announcement Management:** Create and publish announcements visible to students on the web and mobile interfaces. Announcements can be categorized (e.g., General, Thesis-Related, Deadline Reminders).
- **User Management:** System administrators can create, deactivate, or assign roles to user accounts.

---

### Feature 3 — MonteAI Chatbot (RAG-Powered)

MonteAI is the AI-powered research assistant that distinguishes this platform from a standard repository. It uses Retrieval-Augmented Generation (RAG) to ground all responses in the institution's approved document corpus rather than relying solely on a general-purpose language model.

- **Query Processing:** Students type natural language research questions (e.g., "What studies from Colegio de Montalban have examined the effects of mobile learning on academic performance?").
- **RAG Retrieval:** The system performs a semantic search against the indexed repository, retrieves the most relevant document passages, and passes them as context to the language model.
- **Grounded Response Generation:** The LLM generates a literature review-style response using only retrieved content, ensuring factual accuracy tied to verified institutional sources.
- **Reference Display:** Each response includes structured citations — document title, authors, year, program, and the specific passage or section referenced.
- **Fallback Behavior:** If no sufficiently relevant documents are found in the repository, MonteAI clearly communicates this and may suggest broadening the query or consulting external databases.
- **Session Context:** The chatbot maintains conversational context within a single session, allowing follow-up questions without the user needing to restate prior context.
- **Cross-Platform Access:** Available on web browser and mobile application. The interface is responsive and optimized for both surfaces.

---

### Feature 4 — Thesis Status Tracker

The Thesis Status Tracker provides transparency and accountability to the thesis submission lifecycle. Research groups can see exactly where their manuscript stands without needing to contact the Research Office directly.

- **Status Stages:** Each submission progresses through: **Pending** → **Under Review** → **For Revision** → **Approved**.
- **Group View:** Research group members can log in and view the current status of their submission, along with any reviewer notes attached by the administrator.
- **Admin Control:** Administrators update the status and can attach notes, feedback summaries, or revision instructions (no raw manuscript annotations in MVP).
- **Status Change Notifications:** When an administrator updates a thesis status, the research group receives an in-app notification and/or email alert.
- **Submission History:** A log of status changes with timestamps is maintained for audit and transparency purposes.

---

## VI. User Stories

### Students & Research Groups

| ID | As a… | I want to… | So that… |
|---|---|---|---|
| US-01 | Student | search the public repository by keyword, program, or year | I can discover relevant approved theses quickly |
| US-02 | Student | view a thesis document inside the platform without downloading it | I can read and reference it without needing a local copy |
| US-03 | Student | ask MonteAI a research question in natural language | I can receive literature review insights grounded in institutional research |
| US-04 | Student | see the specific thesis documents that MonteAI referenced in its response | I can verify the sources and cite them correctly |
| US-05 | Student | use MonteAI on both my phone and a web browser | I can access research assistance wherever I am |
| US-06 | Student | ask MonteAI follow-up questions within the same session | I don't have to restate my research topic every time I refine my query |
| US-07 | Research Group Member | view the current status of our thesis submission | I know whether it's pending, under review, for revision, or approved |
| US-08 | Research Group Member | receive a notification when our thesis status changes | I don't have to manually check and can respond quickly to revision requests |
| US-09 | Research Group Member | see reviewer notes attached to our submission status | I understand what revisions are required without directly contacting faculty |

### Administrators

| ID | As an… | I want to… | So that… |
|---|---|---|---|
| US-10 | Administrator | upload approved thesis documents with complete metadata | The repository grows with accurate, well-organized records |
| US-11 | Administrator | update the status of a thesis submission and add reviewer notes | Research groups are informed without requiring direct communication for every update |
| US-12 | Administrator | create and manage defense schedules with assigned panelists | Defense coordination is organized and conflicts are avoided |
| US-13 | Administrator | see when a panelist is double-booked for a defense schedule | I can reassign or resolve scheduling conflicts before they occur |
| US-14 | Administrator | publish announcements to the student-facing interface | Important information reaches students in a timely and organized way |
| US-15 | Administrator | manage user accounts and assign roles | Only authorized individuals have access to restricted platform functions |
| US-16 | Administrator | archive or deactivate thesis records without permanently deleting them | Historical records are preserved while keeping the active repository clean |

### Faculty / Panelists

| ID | As a… | I want to… | So that… |
|---|---|---|---|
| US-17 | Faculty / Panelist | view my upcoming defense schedule assignments | I can prepare in advance and manage my calendar |
| US-18 | Faculty / Panelist | view the thesis document assigned to my defense panel | I can review the manuscript before the scheduled defense |

---

## VII. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall allow administrators to upload thesis and capstone documents in PDF format with associated metadata (title, authors, program, year, abstract, keywords, adviser, approval date). | Must Have |
| FR-02 | The system shall provide a publicly accessible repository where approved documents can be searched by keyword, program, year, and document type. | Must Have |
| FR-03 | The system shall display thesis documents using an in-platform viewer that prevents file download by public users. | Must Have |
| FR-04 | The system shall index the full text and metadata of all uploaded documents to support semantic search for RAG retrieval. | Must Have |
| FR-05 | The system shall provide a conversational chatbot interface (MonteAI) accessible on web and mobile platforms. | Must Have |
| FR-06 | The chatbot shall process natural language queries and retrieve the most semantically relevant document passages from the repository using RAG. | Must Have |
| FR-07 | The chatbot shall generate responses grounded in retrieved repository content and display structured citations (title, authors, year, relevant excerpt) for each referenced document. | Must Have |
| FR-08 | The chatbot shall display a fallback message when no sufficiently relevant documents are found in the repository for a given query. | Must Have |
| FR-09 | The chatbot shall retain conversational context within a single user session to support follow-up questions. | Must Have |
| FR-10 | The system shall provide an administrative dashboard accessible exclusively via desktop web browsers. | Must Have |
| FR-11 | The administrative dashboard shall allow authorized users to create, view, update, and archive thesis records. | Must Have |
| FR-12 | The administrative dashboard shall allow administrators to create and manage defense schedules, including date, time, venue, and panelist assignments. | Must Have |
| FR-13 | The system shall detect and flag scheduling conflicts when a panelist is assigned to overlapping defense schedules. | Must Have |
| FR-14 | The administrative dashboard shall allow administrators to create and publish announcements visible on student-facing web and mobile interfaces. | Must Have |
| FR-15 | The system shall support thesis status tracking with four defined stages: Pending, Under Review, For Revision, and Approved. | Must Have |
| FR-16 | Administrators shall be able to update thesis status and attach reviewer notes visible to the corresponding research group. | Must Have |
| FR-17 | The system shall send in-app and/or email notifications to research group members when their thesis status is updated. | Must Have |
| FR-18 | Research group members shall be able to view the current status, reviewer notes, and status change history of their own submission only. | Must Have |
| FR-19 | The system shall implement role-based access control with distinct permission sets for: Student, Research Group Member, Faculty/Panelist, Administrator, and System Administrator. | Must Have |
| FR-20 | The system shall support institutional credential-based login or manual account registration for students and research groups. | Must Have |
| FR-21 | Faculty and panelists shall be able to view their defense schedule assignments and associated thesis documents. | Should Have |
| FR-22 | The system shall maintain a timestamped audit log of all thesis status changes for administrative reference. | Should Have |
| FR-23 | Administrators shall be able to deactivate user accounts without permanently deleting them. | Should Have |
| FR-24 | The system shall allow administrators to archive thesis records, making them inactive in public search while preserving the record internally. | Should Have |
| FR-25 | The repository search shall support partial keyword matching and return results ranked by relevance. | Should Have |
| FR-26 | The system shall allow administrators to filter and sort thesis records in the dashboard by status, program, year, and submission date. | Should Have |
| FR-27 | The mobile application shall support Android and iOS platforms. | Must Have |
| FR-28 | The system shall allow administrators to edit document metadata after initial upload without re-uploading the document. | Should Have |

---

## VIII. Non-Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-01 | The system shall maintain ≥ 99% uptime during the academic calendar's peak periods (thesis submission weeks, defense seasons). | Must Have |
| NFR-02 | The chatbot shall return a response to user queries within 5 seconds under normal load conditions. | Must Have |
| NFR-03 | Repository search queries shall return results within 3 seconds for datasets up to 10,000 indexed documents. | Must Have |
| NFR-04 | The system shall support at least 300 concurrent users without degradation in response time or availability. | Must Have |
| NFR-05 | All data in transit shall be encrypted using TLS 1.2 or higher. | Must Have |
| NFR-06 | All stored documents and sensitive user data shall be encrypted at rest. | Must Have |
| NFR-07 | Administrator authentication shall enforce strong password policies and support multi-factor authentication (MFA). | Must Have |
| NFR-08 | The system shall enforce role-based access controls such that no user can access data or functions outside their assigned permissions. | Must Have |
| NFR-09 | The web interface shall be responsive and accessible on major modern browsers (Chrome, Firefox, Safari, Edge — latest two major versions). | Must Have |
| NFR-10 | The mobile application shall be compatible with Android 10+ and iOS 15+. | Must Have |
| NFR-11 | The administrative dashboard shall be optimized for desktop screen resolutions (minimum 1280×768) and shall not be designed for or supported on mobile viewports. | Must Have |
| NFR-12 | The system shall comply with applicable data privacy regulations in the Philippines, including the Data Privacy Act of 2012 (Republic Act 10173) and NPC guidelines. | Must Have |
| NFR-13 | The RAG retrieval component shall achieve a precision-at-5 (P@5) of ≥ 80% on representative research query benchmarks drawn from the institution's subject domains. | Should Have |
| NFR-14 | The chatbot interface shall be usable by students with no prior experience with AI tools, requiring no tutorial or onboarding beyond a brief introductory prompt. | Should Have |
| NFR-15 | The system shall be designed with a modular architecture to allow independent scaling of the repository, chatbot, and administrative components. | Should Have |
| NFR-16 | The system's codebase shall follow documented coding standards and include inline documentation sufficient for future developers to maintain or extend the system without original developer involvement. | Should Have |
| NFR-17 | The document viewer shall correctly render standard academic PDF formats without loss of content or formatting. | Must Have |
| NFR-18 | The system shall log all administrative actions (document uploads, status changes, schedule modifications) with user ID and timestamp for audit purposes. | Must Have |
| NFR-19 | The system shall provide a mechanism for scheduled database backups with a Recovery Point Objective (RPO) of ≤ 24 hours. | Must Have |
| NFR-20 | The user interface shall follow accessibility best practices (WCAG 2.1 Level AA) to accommodate users with visual or motor accessibility needs. | Nice to Have |

---

## IX. Future Roadmap

The following capabilities are planned for post-MVP releases, sequenced by anticipated value and complexity:

### Phase 2 — Intelligent Repository Enhancements (Semester 2, Year 1)
- **AI Document Summarization:** Automatic generation of structured summaries for newly uploaded thesis documents, reducing manual abstract effort.
- **Citation Graph Visualization:** Visual display of how theses cite or relate to each other, surfacing research lineages and topic clusters.
- **Advanced Analytics Dashboard:** Metrics on repository usage, most-queried topics, chatbot query trends, and student engagement for the Research Office.

### Phase 3 — Institutional Integration (Year 2)
- **LMS / SIS Integration:** Synchronization with the college's existing Learning Management System or Student Information System for seamless authentication, enrollment validation, and program-level data alignment.
- **Plagiarism/Similarity Detection:** Integration with a plagiarism detection service during the manuscript review stage to assist panelists and administrators.
- **Panelist Evaluation Module:** Digital evaluation forms and rubric scoring for panelists to complete during or after thesis defenses, replacing paper-based evaluation sheets.

### Phase 4 — Mobile & Accessibility Expansion (Year 2–3)
- **Offline Mobile Support:** Allow students to cache previously viewed documents and recent chatbot conversations for offline access.
- **Multilingual Support:** Support for Filipino (Tagalog) in the chatbot interface to improve accessibility for non-English-dominant users.
- **Mobile Administrative Features:** Selective administrative functions (e.g., status updates, announcement viewing) extended to mobile for on-the-go faculty.

### Phase 5 — Cross-Institutional & External Features (Year 3+)
- **Inter-Institutional Repository Federation:** Allow Colegio de Montalban's repository to link with partner institutions or national academic repositories.
- **Public API for Research Data:** A documented API allowing external researchers or accreditation bodies to query the repository metadata (not full documents).

---

## X. Assumptions

1. Colegio de Montalban will provide or procure hosting infrastructure (cloud or on-premise) adequate for storing academic documents and serving concurrent users at the expected scale.
2. The institution will designate at least one (1) technical administrator and one (1) research office administrator to manage the platform post-deployment.
3. All thesis and capstone documents to be ingested into the repository are available in PDF format (physical documents will be scanned and converted prior to upload).
4. The institution holds the rights or appropriate permissions to digitize, store, and make accessible all thesis documents to be uploaded to the system.
5. Student and research group user accounts will be created using institutional credentials (e.g., student ID or school email), which the institution's IT department can provision.
6. The development team will be provided with a representative sample corpus of existing thesis documents during development for RAG training, testing, and evaluation.
7. The institution accepts that the chatbot's responses are grounded only in the documents available in the repository; responses will improve in depth and accuracy as the repository grows.
8. Administrators will be responsible for the accuracy and completeness of metadata entered for each thesis record.
9. Internet connectivity is reasonably available to the target users on campus.
10. The client will provide timely feedback during review cycles within agreed project milestones.

---

## XI. Dependencies

| Dependency | Type | Description |
|---|---|---|
| Cloud / Hosting Infrastructure | Infrastructure | Reliable server or cloud environment (e.g., AWS, GCP, or institutional server) for hosting the application, database, and document storage. |
| PDF Document Corpus | Content | Initial batch of approved thesis and capstone documents in PDF format required for repository population and RAG index bootstrapping. |
| Embedding Model / Vector Database | Technical | A text embedding model (e.g., OpenAI Ada, open-source alternatives) and a vector store (e.g., Pinecone, Weaviate, pgvector) for semantic search in the RAG pipeline. |
| Large Language Model (LLM) API | Technical | Access to an LLM provider API (e.g., Anthropic Claude, OpenAI GPT) for chatbot response generation grounded in RAG-retrieved context. |
| Institutional Credentials / SSO | Integration | Access to the college's student and staff credential system for authentication integration. |
| Email Notification Service | Integration | An SMTP server or email service (e.g., SendGrid, AWS SES) for thesis status change notifications. |
| PDF Rendering Library | Technical | A reliable PDF rendering library or service to power the in-platform document viewer without enabling download. |
| Mobile Development Framework | Technical | A cross-platform mobile framework (e.g., React Native, Flutter) for building the iOS and Android mobile application from a shared codebase. |
| IT Department Coordination | Organizational | Active coordination with the college's IT department for network access, domain provisioning, credential integration, and deployment support. |
| Client Review & Content Approvals | Organizational | Regular client availability for sprint reviews, user acceptance testing (UAT), and content approval decisions during development cycles. |

---

## XII. Open Questions

| # | Question | Owner | Target Resolution |
|---|---|---|---|
| OQ-01 | Will student authentication use existing institutional email/ID credentials (SSO), or will the system manage its own registration flow? | Client + IT Department | Before Sprint 1 |
| OQ-02 | What is the estimated total volume of existing approved thesis documents to be migrated into the repository at launch? | Research Office | Before Sprint 1 |
| OQ-03 | Are there copyright or intellectual property policies at the institution that restrict full public viewability of all thesis documents, or will all approved documents be made accessible by default? | Client + Legal/Admin | Before Sprint 2 |
| OQ-04 | What is the preferred hosting environment — cloud-based (and which provider) or on-premise institutional servers? | IT Department | Before Architecture Design |
| OQ-05 | Will the system need to support multiple academic programs with distinct thesis workflows, or is the thesis submission process uniform across all programs? | Research Office | Before Sprint 2 |
| OQ-06 | Should the panelist view in the dashboard be a read-only role, or will panelists need to take any actions (e.g., mark attendance, submit scores) in MVP? | Client | Before Sprint 3 |
| OQ-07 | What notification channels are preferred for thesis status updates — in-app only, email, or both? Is SMS notification a consideration? | Research Office | Before Sprint 3 |
| OQ-08 | Should the chatbot's scope be limited to thesis and capstone documents only, or should it eventually include other research materials such as faculty publications or journal articles? | Client | Before RAG Design |
| OQ-09 | Is there a branding guideline (color palette, logo, typography) that the MonteAI interface must conform to? | Client | Before UI/UX Design |
| OQ-10 | What is the institutional policy for thesis document retention — are there documents that must be permanently archived and never deleted from the system? | Research Office + Admin | Before Sprint 4 |
| OQ-11 | Will the announcements feature require approval workflow (draft → approve → publish) or can administrators publish directly? | Research Office | Before Sprint 3 |
| OQ-12 | What is the expected maximum size of individual PDF thesis documents to be uploaded? This affects storage planning and viewer performance. | IT Department | Before Architecture Design |

---

## XIII. Revision History

| Version | Date | Author | Description of Change |
|---|---|---|---|
| 1.0 | August 13, 2026 | Product Management | Initial draft prepared based on client discovery session with the Colegio de Montalban Research Head. Submitted for client review and development team alignment. |

---

*This document is a living artifact. All subsequent changes must be logged in Section XIII — Revision History with version number, date, author, and a description of what changed and why.*

*For questions regarding this PRD, contact the Product Manager. For technical clarifications, refer the relevant section to the Software Requirements Specification (SRS) owner.*
