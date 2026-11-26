# LAWBRIEFLY — PRODUCT & TECHNICAL BRIEF

**File:** `01_PRODUCT_AND_TECHNICAL.md`  
**Knowledge base:** LawBriefly Knowledge Base  
**Version:** 1.0  
**Context cut-off:** 25 November 2026  
**Document owner:** Product / Engineering founders (owner to be assigned)  
**Website:** https://lawbriefly.in/  
**Primary platform context:** Android app in early-access / alpha testing; Next.js website and application frontend/backend  
**Related documents:** `00_MASTER_CONTEXT.md`, `02_GROWTH_AND_GTM.md`, `03_BUSINESS_MODEL.md`, `04_VISION_AND_ROADMAP.md`, `05_DECISION_LOG.md`

> **Purpose**  
> This document is the detailed product and engineering handover for LawBriefly. It describes the product purpose, target users, current feature areas, demonstrated user journeys, known implementation context, distribution and testing history, and the technical facts that still need to be documented from the actual repository and engineering owners.
>
> **Accuracy rule**  
> This brief deliberately distinguishes (1) a capability demonstrated in an app screenshot, (2) a feature described on the public website or in founder discussions, (3) a feature reported as part of the current alpha, and (4) a proposed or future idea. These statuses are not interchangeable. No AI agent, developer, marketer, or founder should state that a feature is live in the public app unless the current build has been checked.

---

# 1. Executive Product Overview

**LawBriefly is a student-first legal-learning platform focused on making Indian legal knowledge easier to access, navigate, study, revise, and practise.** Its primary audience is law students in India, particularly undergraduate law students and students preparing for legal examinations such as the All India Bar Examination (AIBE).

The core brand line is:

# Indian Laws. Simplified.

The product is intended to bring several parts of the law student's learning workflow closer together:

- Accessing Indian Acts / Bare Acts in an organised format.
- Navigating Acts through chapters and sections.
- Searching for relevant legal material.
- Reading, saving, bookmarking, and revising statutory content.
- Accessing academic or study resources.
- Practising through mock examinations, including AIBE-oriented practice.
- Reviewing exam results, answers, and explanations.
- Staying informed about legal news and developments.
- Receiving additional learning assistance where the relevant feature is available.

The Android application has reached an early-access / alpha-testing stage. The founders report approximately **50–60 people have installed the test app and logged in**. This is a founder-reported install/login figure; it is not a confirmed count of active, retained, or regularly engaged users.

The web experience is associated with **Next.js for both frontend and backend**, based on founder-provided information. The exact implementation of the Android application and the underlying data, hosting, authentication, API, AI, analytics, storage, and payment systems is not documented sufficiently in the available handover context. Those details must be filled from the repository and the engineering founders, not guessed.

---

# 2. Product Principles

The product should be built around the following principles.

## 2.1 Student-first utility

Prioritise workflows that solve recurring student problems: finding a provision, reading an Act, organising important material, revising, practising, and understanding mistakes. Do not add features solely because they sound impressive in a marketing list.

## 2.2 Legal accuracy and source discipline

Legal content must be treated carefully. Act names, section numbers, amendment status, case names, exam questions, answer keys, explanations, and legal updates should be checked against trustworthy sources. The product must not create a false impression that generated explanations replace authoritative legal texts or professional legal advice.

## 2.3 Clear separation between legal information and legal advice

LawBriefly is an educational and legal-information product. It is not a law firm, legal representation service, or official government / Bar Council portal. Educational explanations should not be presented as individual legal advice. Product copy and in-app disclaimers should make this distinction clear where appropriate.

## 2.4 Accessibility and convenience

The product's public positioning includes a more convenient reading, navigation, search, and study experience. Core statutory information should be easy to access. Personalisation and advanced learning tools may add value without creating unnecessary barriers to basic legal material.

## 2.5 Trust over feature volume

A smaller set of dependable features is more valuable than a broad collection of incomplete or misleadingly described features. Product status, coverage, limitations, and content freshness should be communicated honestly.

## 2.6 Product-led learning loop

Every examination or study activity should help the student take a useful next step: read, save, revise, practise, review, or return. The product should not stop at showing a score if it can also help explain what to learn next.

---

# 3. Target Users and Jobs to Be Done

## 3.1 Primary users

- BA LL.B students.
- BBA LL.B students.
- Three-year LL.B students.
- Other undergraduate law students in India.
- Students preparing for semester examinations.
- Students preparing for AIBE.

LLM students and other legal learners may also use relevant parts of the platform, but the current product and growth positioning is primarily student-oriented.

## 3.2 Secondary or adjacent users

Potential adjacent audiences include advocates, legal researchers, judicial-service aspirants, and other people who need a convenient legal reference or practice resource. These should not dilute the initial focus on law students unless the founders approve a different ICP.

## 3.3 User needs / jobs to be done

| User need | Product job | Expected outcome |
|---|---|---|
| Find a relevant Indian Act | Search or browse the Acts Library | Locate the relevant legal material more quickly |
| Understand the structure of an Act | Navigate Act → chapter → section | Read statutory material in context |
| Return to important provisions | Use bookmarks or notes, if available | Make revision more organised |
| Study when connectivity is limited | Use offline material, if supported in the current build | Reduce dependence on a continuous connection |
| Find academic support | Access study resources that are actually available | Support subject learning and revision |
| Test AIBE preparation | Attempt a mock examination | Understand current performance in that test |
| Learn from errors | Review answers and explanations | Identify mistakes and topics needing revision |
| Follow legal developments | Read legal news / updates where available | Stay connected to relevant legal developments |
| Ask questions while learning | Use the AI / learning assistant if confirmed available | Get additional explanation and study assistance |

## 3.4 Product success should be measured by meaningful use

Downloads alone do not establish that the product is useful. Product analytics should eventually distinguish:

- install / first open;
- successful registration or login;
- first meaningful action;
- first Act opened or section read;
- first search;
- first note or bookmark, if supported;
- first mock examination started;
- mock examination completed;
- answer review opened;
- second session / return use;
- repeat examination or repeated reading;
- feedback submitted.

The actual events and implementation must be chosen by the engineering/product owners. This table is a measurement recommendation, not a claim that analytics are already instrumented.

---

# 4. Product Feature Inventory and Status

The feature inventory below combines founder descriptions, earlier product context, a supplied app screenshot, the public website descriptions captured in the project context, and the co-founder handover. Each feature's live status must be checked against the current alpha / production build before being advertised as generally available.

## 4.1 Acts Library / Bare Acts Library

**Product purpose:** Provide a structured way for law students to access and navigate Indian statutory material.

### Described capability

The public website and previous product context describe a library of Indian Acts / Central Bare Acts, organised by a hierarchy such as:

**Act → Chapter → Section**

Described capabilities include:

- Browse or search Acts.
- Navigate chapters and sections.
- Read statutory text section by section.
- Search across legal material, including Acts, chapters, sections, legal phrases, or annotations, as described publicly.
- Use references or cross-references between older and newer criminal-law codes, where the current dataset supports them.
- Access downloaded statutory material offline, where implemented.

The earlier public website context listed **26+ Central Bare Acts** and **14,000+ provisions stored locally**. These are historical public website claims recorded in the prior handover. They must be rechecked against the current catalogue and app build before use in store listing copy, advertisements, or partner pitches. Do not treat them as verified live database counts without a current inventory.

### Questions that require product-owner confirmation

- Exact number and list of Acts currently included.
- Whether the library includes Central Acts only or also state legislation.
- Whether all Acts are current / consolidated and how amendments are reflected.
- How effective dates and repealed provisions are handled.
- Whether cross-references are available for every relevant Act or only selected provisions.
- Which search types are live in the alpha.
- How offline download and update behaviour works.
- Whether the app clearly shows source, version, last-updated date, and amendment status.

### Product quality requirements

- The Act title and section hierarchy should be unambiguous.
- Section numbering and text must be accurate.
- Search results should make it clear which Act and section a result belongs to.
- The product should show source / update information where available.
- Where content is incomplete or under review, the product should not imply exhaustive coverage.

## 4.2 Reading Experience

**Product purpose:** Make statutory reading easier to navigate and return to.

The public website has described a reading interface for statutory material, including section-level reading. The co-founder marketing brief describes a clear, book-like reading format.

Potential product elements described in project context:

- readable statutory text;
- section-level navigation;
- chapter navigation;
- readable formatting on mobile;
- ability to locate or return to a section;
- integration with search, notes, or bookmarks where supported.

The exact current reading UI and available reading controls should be confirmed from the current app screens and repository.

## 4.3 Search

The public website has described searching across Acts, chapters, sections, legal phrases, and personal annotations.

Search should be documented from the actual implementation, including:

- searchable fields;
- exact-match / partial-match behaviour;
- ranking and sorting;
- search result metadata;
- behaviour when no result is found;
- whether search works offline;
- whether it includes personal notes or annotations;
- known limitations and supported languages.

Do not claim every search dimension is live merely because it appears on the website.

## 4.4 Notes and Bookmarks

The public website describes personal notes associated with provisions and bookmarks for frequently used provisions or articles.

The intended student value is to save important material for revision and return to it later.

Confirm the current build for:

- creating, editing, and deleting a note;
- attaching a note to an Act or section;
- displaying and retrieving saved notes;
- creating and removing bookmarks;
- synchronisation between devices, if any;
- offline behaviour;
- account requirements and data persistence.

These behaviours are not fully specified in the current engineering handover.

## 4.5 Offline Access

Offline or local access to downloaded Bare Acts has been described on the public website. Its exact scope requires confirmation.

Questions to document:

- Which data is downloaded locally?
- Is it all Acts or user-selected Acts?
- Can search work offline?
- Can notes and bookmarks be created or viewed offline?
- How does the app update local material after an amendment or content refresh?
- How does the app indicate that a local copy may be outdated?

Offline availability must not be promoted without a clearly understood update and freshness model for legal content.

## 4.6 Study Resources / Academic Material

The founders have described study resources and academic materials as a core value area for law students.

The available context does not include an exhaustive inventory of the actual resource catalogue. It does not establish all subjects, semesters, formats, authors, or coverage.

Until the catalogue is provided, use broad descriptions such as **“study resources”** or **“academic material”**. Do not invent subject lists, notes, guides, question banks, or downloadable resource types.

The product team should maintain a catalogue containing:

- resource title;
- subject / course / semester;
- resource type;
- author / source / rights status;
- last-reviewed date;
- availability (live, draft, archived);
- access level (free, premium, or undecided);
- content owner / reviewer.

## 4.7 AIBE Mock Examination / Practice Engine

**Product purpose:** Give students a way to practise in an exam-oriented format and review their performance.

AIBE mock examinations are one of the clearest product areas in the founder context. The public website has described an AIBE simulator / timed mock examinations and previous-year question practice. These specific capabilities must be checked in the current app before external claims are made.

### Demonstrated result-screen evidence

A screenshot shared by the founder shows an AIBE exam result screen with:

- “Exam Submitted” confirmation;
- score out of 100 and percentage;
- number of correct answers;
- number of incorrect answers;
- number of unanswered questions;
- a “View Answers & Explanations” action;
- a “Practice Again” action;
- a “Done & Return to Exams” action.

The screenshot displayed an illustrative result of **7/100**, with 7 correct, 15 incorrect, and 78 unanswered. This is only a screenshot example, not a benchmark, average score, or claim about user performance.

### User journey represented by the available evidence

1. A student opens an AIBE practice examination.
2. The student answers or skips questions.
3. The student submits the exam.
4. The app displays a score summary and correct / incorrect / unanswered counts.
5. The student can open answers and explanations.
6. The student can practise again or return to the exam list.

The screenshot confirms the result view and its listed actions. It does not by itself confirm the full exam-start flow, timer rules, question randomisation, negative marking, question bank coverage, or the exact scoring algorithm.

### Product questions to document

- Is the mock exam timed?
- How many questions are in each test?
- Which AIBE syllabus / exam pattern is represented?
- Are previous-year questions included, and how are they labelled?
- How are question sources and answer keys verified?
- Is there negative marking in the mock configuration?
- Can students pause or resume?
- Are answers revealed only after submission?
- Are explanations available for every question?
- Can a student retake the same paper?
- How are updated AIBE patterns reflected?
- Are tests free, paid, or subject to a future plan?

### Legal and assessment disclaimer

LawBriefly's AIBE engine is **practice / mock preparation**, not the official AIBE examination. It does not qualify a student to practise law, guarantee a passing result, or issue an official Bar Council qualification. Any certificate associated with a LawBriefly mock test must clearly identify it as a LawBriefly practice achievement.

## 4.8 Exam Results, Performance Analysis, and Achievement Engine

### Current demonstrated result summary

The current screenshot shows basic performance reporting: score, percentage, correct answers, incorrect answers, unanswered questions, answer explanations, and a route to practise again.

This is the current evidence-backed baseline for the result experience.

### Proposed richer performance analysis

The founder has explored a more engaging result experience with:

- performance summary;
- personal best and score progression;
- identification of weak areas;
- next-milestone guidance;
- comparison with peers, if reliable cohort data exists;
- a clearer path from result to answer review and another practice attempt.

These should be treated as product concepts until implementation is confirmed.

### Proposed LawBriefly Achievement Engine

A proposed recognition system has been discussed, including these working labels and thresholds:

| Proposed tier | Working score range | Proposed recognition |
|---|---:|---|
| Below first threshold | 0–44 | No formal certificate; possibly a participation / first-attempt badge |
| Practice Qualifier | 45–69 | LawBriefly Practice Qualification Certificate |
| Juris Merit | 70–89 | Certificate of Merit |
| Juris Distinction | 90–94 | Certificate of Distinction |
| Lex Laureate | 95–100 | Exceptional Achievement recognition |

**Status: proposed, not approved as a released feature.** The exact title spelling, mark boundaries, eligibility conditions, retake policy, issue rules, verification method, and fee policy require founder approval. The founders have also used a spelling close to “Lex Laurie”; “Lex Laureate” was later suggested as a working name. Do not lock in the name without approval.

Further proposed elements:

- First Brief / first attempt badge.
- Rising Scholar / improvement badge.
- Consistent Learner badge.
- Accuracy or subject-specialist badges.
- Personal-best history.
- College or all-India leaderboards.
- Weekly mock challenges.
- Downloadable certificate PDF.
- LinkedIn and WhatsApp sharing cards.
- Unique certificate ID and QR verification, if the verification service is implemented.

The system should reward learning progress, not only high marks. The social-comparison features should use real, comparable test data and protect students who do not want public ranking.

### Important distinction

A paid LawBriefly mock-exam achievement certificate, if introduced, is separate from:

- an official AIBE pass;
- a Bar Council of India Certificate of Practice;
- a university qualification;
- an internship completion certificate.

Do not make these appear equivalent in wording or design.

## 4.9 Legal News and Updates

Legal news and updates have been described as part of LawBriefly's product proposition and public website. The public features description referred to significant legal developments, Supreme Court judgments, and legislative notifications.

Before a launch claim, confirm:

- whether the section is live in the current app;
- exact coverage and sources;
- publication frequency;
- how content is selected and reviewed;
- whether notifications are sent;
- whether content links to primary or reliable sources;
- how corrections and outdated stories are handled.

Do not claim “real-time”, “daily”, “comprehensive”, or “all legal updates” unless the operation genuinely supports those words.

## 4.10 AI-Powered Learning Assistant / Chat

Earlier founder conversations described an AI chatbot / chat feature for students to ask questions and get assistance understanding difficult legal concepts.

However, the co-founder marketing handover and public website context label AI-assisted learning as upcoming / under development rather than a confirmed current feature.

**Status: needs founder confirmation against the current alpha.**

Until confirmed:

- do not say that AI chat is generally available to all users;
- do not promise legal research, citations, case-law retrieval, document analysis, or personalised legal advice unless specifically implemented and verified;
- do not invent model providers, context limits, retrieval sources, or AI safeguards;
- describe AI assistance as a planned or developing area where appropriate.

If the feature is live in alpha, the technical owner should document its current scope, limits, data sources, safety handling, disclaimers, cost, rate limits, and availability.

## 4.11 Internship and Contributor Initiative

The public website has included a separate internship / contributor initiative. The earlier public website context indicated that a Winter 2026 session was full or closed and a waitlist for future cohorts was available. The exact current status must be checked before reuse.

This initiative must be treated separately from the app's core academic features. The product must not imply that every app user or WhatsApp member receives an internship.

Programme details requiring documentation:

- role and work description;
- eligibility;
- application process;
- selection criteria;
- cohort size;
- duration and expected time commitment;
- supervision and review;
- whether a certificate is issued and on what criteria;
- whether the opportunity is paid or unpaid;
- applicable terms and privacy handling.

## 4.12 YouTube / Curated Learning Content

The founder has discussed adding a section in a future version where curated YouTube videos or playlists, including educational videos created by other creators, can be surfaced or embedded in the app.

**Status: future idea.** It is not a confirmed current feature. Before implementation, document:

- content selection and editorial policy;
- attribution and creator/source links;
- YouTube embed requirements and platform rules;
- whether the app embeds public videos or uses an approved player flow;
- how unavailable or removed videos are handled;
- how playlists are organised by subject or exam.

Do not imply that the videos are produced by LawBriefly unless they actually are.

---

# 5. Product Experience and Interface Context

## 5.1 Current visual direction

The co-founder marketing handover describes a black, white, and restrained-grey direction with an editorial, clear, disciplined, modern, credible feel. The founder also requested a premium monochrome style for the Play Store introduction video.

The current result-screen screenshot uses a dark interface with:

- very dark background;
- dark charcoal result card;
- light text;
- green success indicator and correct-answer count;
- red incorrect-answer count;
- muted unanswered count;
- orange primary / secondary actions.

The product's exact design-system tokens and official palette have not been supplied. The monochrome direction for brand marketing does not automatically mean the app UI must be recoloured. Use actual approved UI as the source of truth.

## 5.2 Result screen improvement opportunity

The founder considers the current exam result screen insufficiently engaging. A more expressive performance-analysis flow was discussed, intended to make students feel rewarded, understand their standing, and want to improve.

Potential improvements include:

- explain what the score means without shaming low scorers;
- show next learning actions;
- reveal the closest next achievement tier, once implemented;
- show improvement against personal history;
- show peer percentile only when reliable comparison data exists;
- make answer review a strong next action;
- make certificates and share cards available only when award rules are real and implemented.

A student with a low score should receive constructive guidance rather than a fake celebration or humiliating leaderboard position.

## 5.3 Product screenshots and reference assets

A supplied screenshot shows the AIBE exam result screen. The project context also refers to a set of app screen references covering onboarding, home, library, Act navigation, section detail, search, notes, exam and results flows. The underlying complete screenshot pack is not included in this specific handover.

The engineering/product owner should maintain a current screenshot set with:

- screen name;
- build/version;
- device size;
- feature demonstrated;
- whether the screen is current or outdated;
- permission to use in marketing / app-store assets.

---

# 6. Platform and Technical Architecture — Confirmed Facts

This section is intentionally short on technology names because the current source material does not establish a complete architecture.

## 6.1 Web frontend and backend

A founder has explicitly stated that **the web frontend and backend use Next.js**.

Known:

- Next.js is the stated framework for frontend and backend.
- Public website: https://lawbriefly.in/.

Not established:

- Next.js version;
- App Router or Pages Router;
- server components / client components usage;
- API route / route-handler structure;
- server actions;
- database and ORM;
- external services;
- deployment provider;
- environment management;
- build and release workflow.

These must be documented from the source repository and project owner.

## 6.2 Android application

Known:

- An Android app exists.
- The app's first alpha version has been distributed through Google Play testing invitations.
- A public website listing previously showed package identifier `com.adityabhise.lawbriefly`. Confirm it against the live Play Console record.
- The founder has described recipients accepting a Google Play internal-testing invitation, installing the app, opening it, and logging in.

Not established:

- Native Android, Flutter, React Native, Capacitor, WebView, or other implementation framework;
- whether the Android app shares code with the Next.js web application;
- Android project structure;
- minimum SDK / target SDK current values;
- signing / key-management method;
- release variant and build configuration;
- push-notification provider;
- local storage technology;
- offline data model.

**Do not infer that the Android app is built with Next.js.** The confirmed Next.js statement applies to the web frontend/backend only unless the engineering owner says otherwise.

## 6.3 Other infrastructure not documented

The following are unknown in the current handover:

- database vendor, schema, and migrations;
- authentication provider and session management;
- file and media storage;
- hosting / cloud provider;
- CDN and caching;
- API authentication and authorization;
- AI model provider and orchestration;
- search implementation;
- analytics / event tracking;
- crash reporting and performance monitoring;
- email delivery provider (the campaign tool was referred to as “Mailmeter”; do not assume this is the product's transactional email service);
- payment provider;
- background jobs and queues;
- CI/CD;
- source-control branching and release process;
- automated test framework;
- backup and disaster recovery;
- security monitoring;
- privacy and retention implementation.

No technology should be added to the brief as confirmed without repository evidence or founder confirmation.

---

# 7. Engineering History and Known Release Context

## 7.1 Google Play release preparation

Previous project discussions involved:

- generating / uploading an Android App Bundle (AAB);
- preparing a Play Store listing;
- uploading phone screenshots and discussing other device categories;
- choosing app listing graphics;
- creating internal-testing or closed-testing releases;
- tester invitation and opt-in process;
- release errors involving upgrade compatibility.

These reflect historical release work. They do not establish the current production track or current Play Console status.

## 7.2 Internal testing versus closed testing

The present reported alpha distribution uses a Google Play internal-testing invitation flow. Separately, the founders discussed Google Play closed-testing requirements involving 12 testers over 14 days.

These are different testing tracks and must not be conflated. The current testing track, tester requirement, eligibility, and release status should be read from the active Play Console configuration and current policy.

## 7.3 Historical upgrade / rollout error

A previous Play Console release displayed an error along the lines of:

> “You can't roll out this release because it doesn't allow any existing users to upgrade to the ...”

The complete error context and confirmed root cause are not available in this handover. Do not assert that it was caused by duplicate releases, version-code mismatch, signing, package identity, or any other specific issue without inspecting the actual release configuration and error details.

## 7.4 Client-side scoring discussion

A past project discussion was titled **“Client Side Scoring Architecture.”** The exact final architecture, trust model, anti-tampering controls, and implementation decisions are not captured in the context available here.

The product/engineering owner should document:

- where answers are evaluated;
- whether correct answers are delivered to the client;
- how exam integrity is protected;
- whether scores are recalculated or verified server-side;
- how offline attempts are handled;
- how repeated submissions are prevented;
- what data is persisted and when.

Do not infer the final design from the discussion title alone.

---

# 8. Current App Distribution and Alpha-Testing Journey

The founder-reported flow is:

1. A student is identified through the Early Access community, Founding 200 form, or direct outreach.
2. The team collects the student's email address where required for the Google Play test invitation.
3. The team sends an email campaign using a tool referred to as **Mailmeter** (exact service name should be confirmed if this is being documented as a system integration).
4. The email includes the internal-testing link / opt-in route.
5. The student accepts the testing invitation.
6. The user is redirected to Google Play.
7. The user installs the alpha test app.
8. The user opens the application and logs in.
9. The team expects the user to explore the app and provide feedback.

Reported figures:

- 500+ members in the main Early Access WhatsApp group.
- Approximately 50–60 Founding 200 Google Form responses.
- Approximately 50–60 people reported to have installed and logged into the alpha app.

The figures should not be combined. The current number of users who have completed a meaningful feature workflow, tested multiple sessions, submitted feedback, or returned after the first use is not verified.

---

# 9. Product Analytics and Feedback Requirements

These are recommendations for the product team. They are not assertions that analytics are already implemented.

## 9.1 Suggested product funnel

**Acquisition → Install → First open → Sign-in / registration → First meaningful action → Repeat use → Feedback / referral**

## 9.2 Suggested activation events

Pick a small number of meaningful activation events based on the feature that represents the first product value. Possible events:

- first Act opened;
- first section read;
- first search completed;
- first note or bookmark saved;
- first study resource opened;
- first mock exam started;
- first mock exam completed;
- first answer explanation reviewed.

Do not count a screen view alone as meaningful activation if it does not show that the student experienced value.

## 9.3 Suggested retention measures

- D1 / D7 / D30 return rate, if instrumentation and user consent support the measurement;
- weekly active users;
- repeat Acts or section-reading sessions;
- repeat search / bookmark use;
- repeat mock-exam attempts;
- percentage of exam completers who review answers;
- users who return after feedback or a content notification.

## 9.4 Feedback collection

The team has used Google Forms for the Founding 200 initiative and has a separate WhatsApp Ideas and Discussions group. Product feedback should be structured around:

- what the student was trying to do;
- what they expected to happen;
- what actually happened;
- where they got stuck;
- how useful the result was;
- what they would use again;
- whether they would recommend it and why.

Separate feature requests from bugs, usability issues, content errors, and commercial requests.

---

# 10. Engineering and Product Documentation That Must Be Added

The following information is needed to turn this handover into a precise implementation reference. The team should fill it from actual source code, deployment settings, Play Console, and founder decisions.

## 10.1 Repository and application map

- Git repository URL / access owner.
- Main branch and release branch.
- Web application directory structure.
- Android application directory structure.
- Shared packages / libraries, if any.
- Local development instructions.
- Build and test commands.

## 10.2 Next.js architecture

- Next.js version.
- Router approach.
- Pages / route groups.
- Server / client component conventions.
- API routes / route handlers.
- Middleware and server actions, if used.
- Environment variables and secrets management (document names and purpose, never values).
- Deployment provider and environments.

## 10.3 Data architecture

- Database provider and version.
- Schema / ER diagram.
- ORM / query layer.
- Migrations and seed data.
- Content catalogue structure.
- User and profile data.
- Exam, question, answer, score and attempt data.
- Notes, bookmarks and sync records.
- Audit / event records.

## 10.4 Identity and access

- Sign-up / login methods.
- Authentication provider.
- Session handling.
- Password reset / account recovery.
- Role / access levels.
- Admin workflows.
- Account deletion and data export approach.

## 10.5 Android application

- Framework and version.
- Android Studio / Gradle versions.
- Package ID and app signing ownership.
- Minimum / target SDK.
- Build variants and bundle process.
- API integration and base URL configuration.
- Local/offline persistence.
- Notification handling.
- Crash / performance reporting.

## 10.6 AI and content systems

If AI features are live or planned for the current release, document:

- provider / model;
- prompt and orchestration approach;
- grounding sources;
- retrieval / indexing method;
- citation behaviour;
- refusal and safety behaviour;
- request limits;
- user-data handling;
- expected cost per interaction;
- known failure modes.

For legal content, document source and editorial review. AI-generated explanations should not be treated as authoritative statutory text.

## 10.7 Operations and release

- Environments: local, development, staging, production.
- Deployment owner and release checklist.
- Database backup / restore.
- Monitoring and alerting.
- Incident handling.
- Rollback procedure.
- Play Console track and release status.
- App version / version code convention.
- Store listing owner.
- Privacy policy and terms owner.

---

# 11. Product Priorities and Status Separation

Use these labels in issue trackers and future product discussions.

| Label | Meaning | Example in LawBriefly context |
|---|---|---|
| Live / confirmed | Verified in the current build | The result screen elements visible in the supplied screenshot |
| Alpha / testing | Available to selected testers | Current first Android test version distributed through Google Play testing |
| Website-described | Appears on the public website but current build status needs confirmation | Some Acts Library, offline, search, notes, or legal-news claims |
| Founder-described | Reported in founder conversations; current implementation needs confirmation | Study resources and earlier AI chat description |
| In progress | Work is underway but not released | Must be confirmed by owner |
| Proposed | Discussed but not implemented / approved | Achievement Engine, paid certificates, leaderboards |
| Future idea | A longer-term possible direction | Embedded YouTube learning playlists |
| Unknown | Not established by current source material | Database provider, mobile framework, analytics provider |

## 11.1 Current product areas requiring explicit confirmation

1. AI assistant: earlier founder context versus website / co-founder handover status.
2. Acts Library: exact catalogue and current alpha coverage.
3. Search: exact supported search fields.
4. Notes and bookmarks: current implementation and sync/offline behaviour.
5. Offline access: actual scope and freshness mechanism.
6. Study resources: current catalogue and access method.
7. AIBE mock engine: timer, question count, scoring rules, test catalogue, answer explanations.
8. Legal news: current availability and editorial frequency.
9. Internship initiative: current cohort status and programme terms.
10. Certificates / achievement features: proposed only until confirmed implemented.

---

# 12. Product and Engineering Open Questions

| Priority | Question | Owner to confirm |
|---|---|---|
| Critical | What exact features are available in the current alpha build? | Product / Engineering |
| Critical | Is AI chat live in the app, limited to testers, or still upcoming? | Product / Engineering |
| Critical | What is the exact Android framework and architecture? | Android owner |
| Critical | What database and hosting services are used? | Backend owner |
| Critical | What is the current Google Play track and release status? | Release owner |
| High | What is the exact Acts catalogue and content update process? | Content / Product |
| High | How are questions and explanations reviewed for accuracy? | Exam / Content owner |
| High | Are exam submissions and scores persisted and auditable? | Engineering |
| High | What product analytics are implemented? | Engineering / Growth |
| High | What are the current known bugs and user friction points? | Product / QA |
| High | What are the current privacy, account deletion, and data handling processes? | Engineering / Operations |
| Medium | What features are candidates for freemium / paid access? | Product / Business |
| Medium | What is the final design system and current screenshot pack? | Product / Design |

---

# 13. Instructions for Product / Technical AI Agents

Any AI agent working on LawBriefly product or engineering tasks must follow these instructions.

1. Read `00_MASTER_CONTEXT.md` first, then use this file for product and technical details.
2. Inspect the actual repository before suggesting code changes or asserting architecture.
3. Treat the founder-confirmed Next.js frontend/backend statement as the only established framework detail for the web application unless repository evidence supplies more.
4. Do not infer the Android framework from the web stack.
5. Do not invent the database, auth provider, hosting, API architecture, model provider, payment service, or analytics tools.
6. Clearly separate live, alpha, website-described, founder-described, in-progress, proposed, future, and unknown features.
7. Do not advertise a proposed feature as live.
8. Do not describe LawBriefly mock exams as official AIBE tests or official qualifications.
9. Treat the supplied result screenshot as evidence only for the result elements visible in that screenshot.
10. For legal content or question banks, preserve source attribution and ask for human review when accuracy is uncertain.
11. When proposing a product change, state the student problem, user flow, expected value, edge cases, risks, and measurement approach.
12. When proposing a technical change, inspect the current code conventions and dependencies first; avoid unnecessary architectural changes.
13. Never place API keys, passwords, private tokens, signing credentials, or secrets in this knowledge base.
14. Record founder-approved architectural and product decisions in `05_DECISION_LOG.md`.
15. If a source conflicts with this file, identify the conflict and request confirmation rather than silently choosing a version.

---

# 14. Source Basis and Limitations

This document is based on:

1. Founder-provided discussions about LawBriefly's product, features, Android alpha, Google Play setup, AIBE result screen, Next.js frontend/backend, and technical history.
2. The earlier LawBriefly Master Product & Company Context Brief dated 25 November 2026.
3. The current `00_MASTER_CONTEXT.md`.
4. The co-founder handover **“Context Number 2, Adit Nikam — LawBriefly Marketing, Growth, Brand & Founder Handover”**.
5. The supplied AIBE exam result screenshot dated 20 November 2026.
6. Website/product descriptions captured in earlier project context. Public claims such as Act/provision counts and offline capabilities are not independently revalidated in this document.

The source code repository, live database, Play Console, analytics dashboard, deployment environment, and current app build have not been inspected as part of writing this document. Therefore, this file is a founder-context handover, not a technical audit or an implementation specification. The engineering team must complete the open architecture fields from primary project records.

---

**End of `01_PRODUCT_AND_TECHNICAL.md`**
