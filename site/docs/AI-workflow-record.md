# T7 — AI workflow evidence record

## Tool disclosure
AI assistant: ChatGPT (OpenAI), model family GPT-6, used in this conversation on 5 December 2026. The following entries document the prompts used to plan and generate this deliverable. They are concise prompt-and-output records, not fabricated screenshots or a claim that six independent sessions occurred. The full conversation can be retained as supporting evidence if the instructor requests it.

## Exchange 1 — Requirements analysis
**Prompt:** “Read the TSIS Week 14 brief and turn it into a requirements baseline for a fictional John Doe portfolio. Preserve all assessed tasks and identify what cannot be truthfully completed without hosting access.”

**Output used:** Eight-task project structure, functional/non-functional requirements, user stories, acceptance criteria, prioritized backlog and checkpoint list.

**Evaluation / action:** Used the assignment's eight assessed tasks. Hosting and teacher checkpoint approvals are explicitly marked pending rather than invented.

## Exchange 2 — Content and ethics
**Prompt:** “Create a fictional student profile for John Doe with KBTU education, coursework, projects, interests and future plans. Clearly distinguish fictional examples from real credentials and avoid private personal data.”

**Output used:** Fictional biography, illustrative school and coursework, sample project descriptions, activities, future plan and privacy notice.

**Evaluation / action:** Kept the fictional disclosure visible on the website and in the README. No grades, student number, phone number, home address, personal photograph or real achievement claim was added.

## Exchange 3 — Design and architecture
**Prompt:** “Design a simple, dark, responsive, single-page portfolio and provide a sitemap, desktop/mobile wireframes, architecture explanation and editable UML source.”

**Output used:** Single-page information architecture, layout wireframes, PlantUML use-case and component diagrams, and design trade-off notes.

**Evaluation / action:** Chose a static architecture to avoid a backend and reduce deployment complexity. UML source is included in `docs/design-and-uml.md`.

## Exchange 4 — Implementation
**Prompt:** “Implement the portfolio with semantic HTML, maintainable CSS and vanilla JavaScript. It must support English, Kazakh and Russian, responsive navigation, language persistence and accessibility basics.”

**Output used:** `site/index.html`, `site/styles.css` and `site/script.js`.

**Evaluation / action:** No framework or package manager was added. Translation dictionaries and presentation styles are separate. A manual browser review is still required.

## Exchange 5 — Testing and security review
**Prompt:** “Create a requirements traceability matrix and at least 12 tests covering navigation, languages, responsive layout, links, accessibility, browser compatibility, privacy and deployment. Do not invent test results.”

**Output used:** `docs/test-plan-and-traceability.md`.

**Evaluation / action:** Pending tests are labelled pending. This avoids claiming browser, tester or live-host results that have not occurred.

## Exchange 6 — Documentation and launch review
**Prompt:** “Prepare README and AGENTS instructions, deployment checklist and a final reflection. Identify deployment, teacher review and manual testing as pending if they cannot be verified.”

**Output used:** `README.md`, `AGENTS.md`, `04_Demo.txt` and the reflection in `01_Report.pdf`.

**Evaluation / action:** Deployment is not claimed. The user must create their own free InfinityFree account/subdomain, upload the site and verify the public HTTPS URL.

## Agentic review record
This package has not been reviewed by an independent coding agent. The following are self-review findings from inspecting the generated implementation and requirements:

### Accepted suggestions
1. Keep personal content fictional and visibly disclosed — reduces risk of false claims.
2. Use a static site without a backend or contact form — reduces security and privacy scope.
3. Keep translations in a single dictionary and update the document language — supports consistent language switching.

### Corrected suggestion
A draft test-plan idea treated static source inspection as if it proved all browser behavior. It was corrected: browser, responsive, keyboard, cross-browser and deployment checks are marked pending until actually executed.

### Rejected suggestion
A login page was not added. Authentication is optional in the brief, and a cosmetic login without real access control would add risk without serving the public portfolio's goals.

## Limitations
- These records are a generated evidence summary, not screenshots of six separate chat sessions.
- The implementation and translations require human review.
- No independent agent review, external user test, teacher checkpoint or live deployment has been completed.
