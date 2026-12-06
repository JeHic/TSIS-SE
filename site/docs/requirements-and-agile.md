# T1 — Requirements baseline and Agile plan

## Project identity
**Name:** John Doe — Student Portfolio  
**Type:** Static, public, multilingual personal portfolio  
**Profile:** Entirely fictional student profile created for an academic demonstration.

## Target audience and goals
Primary audience: university instructors, classmates, internship reviewers and visitors interested in the fictional student's learning path. Visitors should be able to understand the profile, inspect education and sample projects, switch language and find a safe contact route.

## Scope
Included: one-page portfolio; introduction; education; illustrative subjects; projects; interests; future plans; contact and privacy note; English/Kazakh/Russian switching; responsive layout; keyboard-accessible navigation.

Excluded: real identity claims, grades/transcripts, personal identifiers, real contact inbox, contact form, authentication, private media, database, analytics, payment, admin panel and external project integrations.

## Constraints and assumptions
- Static hosting on an InfinityFree free subdomain is required by the brief.
- No paid hosting, domain or vibe-coding subscription.
- No personal hosting credentials are included in the package.
- The website must support desktop and mobile browsers.
- All biography details are clearly labelled fictional.
- A local static server is sufficient for development; production deployment remains a separate manual step.

## Functional requirements
| ID | Requirement |
|---|---|
| FR-01 | The home section shall introduce John Doe and identify the profile as fictional. |
| FR-02 | The site shall provide About, Education, Projects, Interests and Contact sections. |
| FR-03 | The site shall provide a visible language selector for English, Kazakh and Russian. |
| FR-04 | Selecting a language shall translate essential page content and navigation labels. |
| FR-05 | The selected language shall persist across reloads in the same browser. |
| FR-06 | The page shall expose education, previous school and illustrative coursework. |
| FR-07 | The page shall show sample projects, interests, activities and future plans. |
| FR-08 | The contact section shall provide a non-sensitive contact method and privacy statement. |
| FR-09 | The navigation shall work on both desktop and mobile layouts. |
| FR-10 | The page shall provide a skip link and semantic landmarks. |

## Non-functional requirements
| ID | Requirement |
|---|---|
| NFR-01 | Responsive: content shall reflow for narrow mobile screens and desktop screens. |
| NFR-02 | Usable: navigation and language controls shall have clear labels and states. |
| NFR-03 | Accessible: semantic landmarks, keyboard focus, skip link and reduced-motion support shall be provided. |
| NFR-04 | Privacy: no analytics, trackers, personal data collection or contact form shall be included. |
| NFR-05 | Security: no secrets, credentials, backend endpoints or unnecessary third-party scripts shall be present. |
| NFR-06 | Performance: no large image assets or framework downloads shall be required. |
| NFR-07 | Maintainability: translations, structure and styles shall be separated into distinct files. |
| NFR-08 | Compatibility: implementation shall use standard HTML, CSS and JavaScript supported by modern browsers. |

## User stories and acceptance criteria
- **US-01 — Visitor introduction.** Given a visitor opens the home page, when the page loads, then the fictional identity and short introduction are visible. **AC-01:** FR-01; inspect the home section.
- **US-02 — Navigate content.** Given the page is open, when a visitor selects a navigation link, then the corresponding section is reached. **AC-02:** FR-02/09; activate every navigation link at desktop and mobile widths.
- **US-03 — Change language.** Given the site is open, when the visitor selects ҚАЗ or РУС, then essential content changes language. **AC-03:** FR-03/04; inspect all sections in all three languages.
- **US-04 — Remember language.** Given a language is selected, when the page reloads, then that language remains selected. **AC-04:** FR-05; reload after selecting each language.
- **US-05 — Review education.** Given a visitor opens Education, when they inspect the section, then institution, previous school and illustrative subjects are shown with fiction caveats. **AC-05:** FR-06; verify labels and note.
- **US-06 — Review projects and plans.** Given a visitor opens Projects or Interests, when they read the content, then sample work, interests and future plans are available. **AC-06:** FR-07; inspect both sections.
- **US-07 — Contact safely.** Given a visitor opens Contact, when they inspect it, then the sample email and privacy warning are visible. **AC-07:** FR-08; confirm no form or personal identifier exists.
- **US-08 — Keyboard access.** Given a visitor uses only a keyboard, when they navigate the page, then the skip link and controls can receive focus. **AC-08:** FR-10; manual keyboard test.

## Prioritized backlog and iterations
| Priority | Item | Iteration |
|---|---|---|
| Must | Semantic page and required content | 1 |
| Must | English/Kazakh/Russian translations | 1 |
| Must | Responsive desktop/mobile layout | 1 |
| Must | Privacy and fiction notices | 1 |
| Should | Persistent language preference | 2 |
| Should | Mobile navigation toggle | 2 |
| Should | Reduced-motion and keyboard refinements | 2 |
| Should | Traceability and test documentation | 2 |
| Must before submission | InfinityFree upload and live HTTPS verification | 2 / pending |

## Supervision checkpoints
No teacher checkpoint feedback was supplied. Do not invent approvals. Record actual changes after each meeting:
- CP-01 requirements approval: pending teacher review.
- CP-02 design approval: pending teacher review.
- CP-03 prototype review: local prototype package prepared; teacher review pending.
- CP-04 quality review: test execution evidence pending.
- CP-05 launch review: hosting and public URL pending.
