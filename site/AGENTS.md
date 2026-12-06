# AGENTS.md — Project instructions

## Scope
Maintain a fictional, static student portfolio for John Doe. Never turn fictional profile details into claims about a real person.

## Commands
- Local preview: `cd site && python3 -m http.server 8000`
- Open: `http://localhost:8000`
- No build, package manager or backend is required.

## Conventions
- Keep semantic HTML in `site/index.html`.
- Keep responsive styles in `site/styles.css`.
- Keep all three translations in `site/script.js`.
- Use UTF-8 and preserve Kazakh and Cyrillic characters.
- Use stable `data-i18n` keys for translated content.
- Do not add analytics, trackers, secrets, private identifiers or unnecessary dependencies.
- Maintain keyboard focus visibility, meaningful link text, accessible labels and reduced-motion support.

## Acceptance criteria
- Main navigation reaches all five content sections.
- EN, ҚАЗ and РУС controls translate all essential visible content.
- Language selection updates the document `lang` attribute and persists locally.
- Layout works at narrow mobile widths and desktop widths without horizontal overflow.
- No essential content depends on external images or services.
- Fictional status and privacy notice remain visible.
- Test the deployed HTTPS site after upload; do not claim deployment until verified.
