# John Doe — Fictional Student Portfolio

A static, responsive, trilingual (English, Kazakh, Russian) portfolio created as a Software Engineering TSIS demonstration.

> **Fiction notice:** John Doe, his educational timeline, school, coursework, projects, activities and achievements are fictional placeholders. Do not present them as real credentials or evidence about an actual person. The sample email is not monitored.

## Run locally
No build step or package installation is required. Open `site/index.html` in a browser, or run a local server from the `site` directory:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Structure
- `site/index.html` — semantic page structure and portfolio content
- `site/styles.css` — responsive visual system and accessibility styles
- `site/script.js` — language switching and mobile navigation
- `docs/` — requirements, design notes, UML source, test plan and traceability
- `evidence/` — AI workflow record and deployment checklist

## Languages
Use the EN / ҚАЗ / РУС controls in the header. The selected language is stored in browser local storage. Essential navigation, labels, page content and subject names are translated. The page's `lang` attribute changes with the selected language.

## Design and implementation
- Static client-side architecture; no backend, database, analytics or authentication.
- No contact form and no collection of personal data.
- CSS uses responsive breakpoints and a reduced-motion preference.
- The only external resource is Google Fonts; system fonts are fallbacks. For fully offline hosting, remove the `@import` in `styles.css`.
- Language content is stored in `script.js` and presentation is separated into `styles.css`.

## Deployment
Upload the **contents** of the `site/` folder to the web root of an InfinityFree free subdomain. Enable/use HTTPS, then test the public URL. This package has **not** been uploaded to InfinityFree and has no public URL yet. Record the actual URL, release commit and launch date in `04_Demo.txt` only after completing deployment.

## Verification
See `docs/test-plan-and-traceability.md`. Automated file checks are not a substitute for browser testing, accessibility review or a test by another person. Record actual results and evidence before submission.

## License
The original HTML, CSS, JavaScript and documentation in this package are provided under the MIT License. See `LICENSE`.
