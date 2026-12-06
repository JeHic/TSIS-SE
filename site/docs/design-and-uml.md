# T3 — Software design and UML

## Sitemap
```text
Home / John Doe
├── About
├── Education & coursework
├── Projects
├── Interests & future plans
└── Contact & privacy
Language selector (EN / ҚАЗ / РУС) is available in the persistent header.
```

## Low-fidelity wireframes

### Desktop
```text
+------------------------------------------------------------------+
| JD.      About Education Projects Interests Contact     EN ҚАЗ РУС|
+------------------------------------------------------------------+
| FICTIONAL PROFILE                                                |
| Curious by nature.                     +----------------------+  |
| Building by practice.                  | JD                   |  |
| Introductory paragraph                 | Current focus        |  |
| [Explore my work]  Get in touch        | Learning by building |  |
+------------------------------------------------------------------+
| About: short lead                         biography / fiction   |
+------------------------------------------------------------------+
| Education timeline + completed subject grid                     |
+------------------------------------------------------------------+
| Three project cards                                              |
+------------------------------------------------------------------+
| Interests / future plan / activities                             |
+------------------------------------------------------------------+
| Contact / privacy                                                |
+------------------------------------------------------------------+
```

### Mobile
```text
+------------------------------+
| JD.              Menu EN ҚАЗ РУС|
+------------------------------+
| FICTIONAL PROFILE            |
| Curious by nature.           |
| Building by practice.        |
| Introductory paragraph       |
| [Explore my work]            |
| Get in touch                 |
| +--------------------------+ |
| | JD / Current focus       | |
| +--------------------------+ |
+------------------------------+
| About (stacked text)         |
| Education (vertical)         |
| Subjects (one/two columns)   |
| Projects (stacked cards)     |
| Interests (stacked)          |
| Contact                      |
+------------------------------+
```

## Architecture
The website is a static client-side application. `index.html` contains semantic sections and translation keys. `styles.css` defines the visual system, breakpoints and reduced-motion behavior. `script.js` contains translation dictionaries, language persistence and the mobile menu. There is no server-side code, database or authentication. Browser local storage stores only the selected language.

## Design decisions and trade-offs
1. **Single-page structure:** visitors can scan the whole profile without losing context, and language switching remains consistent. Trade-off: a long page may be less suitable as content grows; a multi-page structure would be preferable for a larger portfolio.
2. **Vanilla HTML/CSS/JS:** avoids framework dependencies and build complexity, making static hosting simple. Trade-off: more manual work is required for advanced state management and component reuse.
3. **Client-side translation dictionary:** all three languages are available without a backend. Trade-off: the full content dictionary is downloaded on initial load and requires careful synchronization when content changes.
4. **No contact form or analytics:** minimizes personal-data collection and security obligations. Trade-off: the demo cannot receive messages or measure visitor behavior.

## Use-case diagram (PlantUML)
```plantuml
@startuml
left to right direction
actor Visitor
rectangle "John Doe Portfolio" {
  usecase "View introduction" as U1
  usecase "Browse education and projects" as U2
  usecase "Switch language" as U3
  usecase "View contact and privacy note" as U4
  usecase "Navigate on mobile" as U5
}
Visitor --> U1
Visitor --> U2
Visitor --> U3
Visitor --> U4
Visitor --> U5
@enduml
```

## Component diagram (PlantUML)
```plantuml
@startuml
package "Browser" {
  [index.html] as HTML
  [styles.css] as CSS
  [script.js] as JS
  database "localStorage
(language only)" as STORE
}
HTML --> CSS : loads
HTML --> JS : loads
JS --> STORE : read/write selected language
@enduml
```

## Reuse and licensing
No third-party UI framework, icon pack, image or code component is bundled. Google Fonts is loaded as an optional external font resource. The original project code and documentation are licensed under MIT; the font files remain hosted by Google and are not redistributed in this source package.
