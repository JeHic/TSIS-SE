# T2 — Content, privacy and ethical review

## Content inventory and ownership
| Content item | Language coverage | Source / owner | Publication status |
|---|---|---|---|
| Name and biography | EN / KK / RU | Fictional text authored for this assignment | Public demo; explicitly fictional |
| KBTU and Alatau school profile | EN / KK / RU | Fictional scenario; institution names are real-world names but attendance is not claimed | Public demo with fiction caveat |
| Coursework list | EN / KK / RU | Illustrative list authored for this assignment | Public demo; not a transcript |
| Project descriptions | EN / KK / RU | Fictional concepts authored for this assignment | Public demo; no external links |
| Interests and activities | EN / KK / RU | Fictional text authored for this assignment | Public demo; not verified achievements |
| Icons / visual assets | N/A | Text symbols and CSS only | No third-party image assets |
| Fonts | N/A | Google Fonts stylesheet (Manrope, DM Mono), with system fallbacks | External resource; remove import for fully offline mode |

## Classification of details
- **Public:** fictional display name, generic study path, illustrative subjects, fictional project summaries and generic interests.
- **Private:** no real home address, phone number, personal email, grades, student ID, login, personal photograph or private document is included.
- **Omitted:** actual person's identifying information, real credentials, account details and sensitive information.

## Privacy and ethical risks
1. **Oversharing:** a real student might accidentally publish a student ID, address, phone number, grades or private documents. Mitigation: the demo omits these and the README warns against adding them.
2. **Copyright:** copied photos, logos, certificates, icons or code may be used without permission. Mitigation: no third-party images or logos are used; code and documentation have an MIT license; Google Fonts is an external dependency and should be checked against its applicable license if redistributed.
3. **False claims:** fictional education, coursework and activities could be mistaken for real credentials. Mitigation: fiction notices appear in the page and documentation; no awards or grades are claimed.
4. **Generated-text bias or error:** AI-generated translations or descriptions may be inaccurate or culturally awkward. Mitigation: human review is required; translation review remains a submission task.
5. **Account security:** hosting passwords or tokens could leak through repository commits. Mitigation: no credentials are stored in source; use hosting dashboard/FTP securely and never commit credentials.
6. **External dependency:** Google Fonts may reveal a visitor's request to a third party. Mitigation: system font fallbacks are provided; remove the `@import` for a fully self-contained deployment.

## Contact and data handling
The displayed `john.doe@example.com` is a reserved sample address and is not a monitored inbox. No contact form, analytics, cookies for tracking, or backend data collection is implemented. The only browser storage used is local storage for the visitor's language preference.

## Ethical review outcome
The current demo is intentionally low-data and transparent about its fictional nature. Before replacing the fictional profile with a real person's content, obtain their permission, verify every claim and remove any detail they do not consent to publish.
