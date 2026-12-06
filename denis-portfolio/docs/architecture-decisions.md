# Architecture & design decisions

## Sitemap / information architecture
Single-page anchored structure: Home/Hero → About → Selected Work (AromaFlow, JetFood) → Journey (education, credential, awards, skills) → Personal interests → Contact. Header links jump to major sections; footer provides return-to-top.

## Architecture
Static presentation: `index.html` semantic structure; `styles.css` responsive visual layer; `script.js` interaction and locale dictionary; `assets/` owned media. No backend or database. Locale dictionaries map stable `data-i` keys to translated copy; `setLang()` updates document language, button pressed states and localStorage best-effort. Static hosting reduces attack surface and fits InfinityFree.

## Design decisions and trade-offs
1. **Static HTML/CSS/JS over React/Vite:** zero build/dependency installation and direct InfinityFree upload; trade-off: translation/content interactions need disciplined vanilla JS and page is not componentized.
2. **One-page anchor navigation instead of multi-route app:** fast scan and simple mobile experience; trade-off: case studies are concise sections rather than separate SEO-rich routes. Expand to dedicated pages only if actual evidence and content justify.
3. **Central translation dictionary:** consistent locale switching and easier completeness audit; trade-off: HTML strings use innerHTML for authored formatting, so dictionary must remain trusted static content and never accept visitor input.
4. **No contact form/authentication:** avoids collection of personal data and cosmetic/insecure backend; trade-off: email link depends on visitor mail client.
5. **Editorial premium minimalism:** paper/charcoal/olive palette and strong typography communicate calm leadership; trade-off: Google Fonts external request. Can remove import for local system fallback.
6. **No skill percentage bars:** percentages would be arbitrary and imply measured proficiency; use named skills and evidence instead.

## UML / Mermaid source
See `sitemap.mmd`, `use-case.mmd` and `component.mmd` for editable source.
