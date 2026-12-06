# T6 — Test plan and requirements traceability

## Execution status
The package was generated as a local static prototype. The checks below distinguish source inspection from tests that still require an actual browser, another tester or a deployed HTTPS site. Do not mark pending checks as passed without executing them and recording evidence.

## Traceability matrix
| Acceptance criterion | Requirement | Test | Current evidence / status |
|---|---|---|---|
| AC-01 fictional identity visible | FR-01 | T01 inspect home | Source contains fictional-profile label; local browser confirmation pending |
| AC-02 section navigation works | FR-02, FR-09 | T02 click each nav link | Pending browser test |
| AC-03 all three languages translate content | FR-03, FR-04 | T03 inspect each section in EN/KK/RU | Dictionaries included; full visual review pending |
| AC-04 language persists after reload | FR-05 | T04 change language and reload | localStorage implementation included; browser test pending |
| AC-05 education and fiction caveats visible | FR-06 | T05 inspect education section | Source content included; browser confirmation pending |
| AC-06 projects and plans visible | FR-07 | T06 inspect projects/interests | Source content included; browser confirmation pending |
| AC-07 contact and privacy safe | FR-08 | T07 inspect contact and source for form/PII | Sample email and privacy notice included; source review pending |
| AC-08 keyboard access | FR-10 | T08 keyboard-only navigation | Skip link and controls included; manual test pending |

## At least 12 required tests
| Test | Procedure | Expected result | Status |
|---|---|---|---|
| T01 Home content | Open `index.html` | Fictional identity and intro appear | Pending browser execution |
| T02 Desktop navigation | Activate all header links | Correct section is reached | Pending |
| T03 English content | Select EN and inspect sections | All essential content is English | Pending visual review |
| T04 Kazakh content | Select ҚАЗ and inspect sections | Kazakh text appears; no missing labels | Pending native-speaker review |
| T05 Russian content | Select РУС and inspect sections | Russian text appears; no missing labels | Pending |
| T06 Language persistence | Select RU, reload | RU remains selected | Pending browser execution |
| T07 Responsive layout | Inspect at 1440px, 768px, 390px | No horizontal overflow; content reflows | Pending browser execution |
| T08 Mobile menu | At narrow width, open menu and select link | Menu opens, closes and reaches section | Pending browser execution |
| T09 Keyboard accessibility | Tab through controls and use skip link | Focus is visible; controls are reachable | Pending manual execution |
| T10 Link integrity | Activate navigation and email link | Anchors resolve; email opens mail handler | Pending manual execution |
| T11 Privacy/security source review | Search source for secrets, forms and trackers | No credentials, analytics or personal data | Static source inspection still required |
| T12 Browser compatibility | Test current Firefox, Chrome and Safari/Edge if available | Layout and controls work consistently | Pending |
| T13 Error handling | Disable local storage and reload | Page still renders; language defaults to EN if storage unavailable (verify; current script may require guarded storage in restrictive contexts) | Pending; hardening recommended |
| T14 Deployed-site check | Open actual HTTPS URL on desktop and phone | Assets, languages and navigation work on host | Pending deployment |

## Manual user testing
The assignment requires at least one other person. No external tester has reviewed this prototype yet. Ask a classmate to complete T02, T03–T05, T07 and T09; record their device/browser, date, observations and corrections here. Do not invent tester identity or results.

## Security and dependability review
- HTTPS: required after InfinityFree deployment; not yet verified.
- Input validation: no user input or form exists.
- Secret handling: no secrets or credentials are required by the source.
- Authentication: not implemented because no private content or user account is needed.
- Graceful failure: static content remains available if JavaScript fails, but language switching and mobile-menu behavior require JavaScript.
- Backup: keep the source ZIP and repository clone in separate locations.
- External font: Google Fonts may fail; system fallbacks are provided.

## Defect log
No browser-executed defects have been confirmed. Record each discovered issue with ID, severity, steps to reproduce, fix and retest result. Do not treat the absence of recorded defects as proof that no defects exist.
