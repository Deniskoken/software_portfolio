# Denis Tursynbayev — Personal Portfolio

Static, multilingual personal portfolio designed for the KBTU Software Engineering TSIS #01 brief. It is intentionally compatible with simple shared hosting (including InfinityFree): HTML, CSS and vanilla JavaScript; no build step, server runtime, database, login or secret keys.

## Run locally

Open `index.html` in a modern browser. For a more realistic local HTTP preview, run `python -m http.server 8000` from this directory and visit `http://localhost:8000`.

## Deploy (InfinityFree)

1. Create the required free InfinityFree account and free subdomain (no paid domain/hosting).
2. Upload the contents of this directory—not the enclosing directory—to `htdocs` using File Manager or FTP.
3. Confirm `index.html` is at the document root and `assets/denis.webp` remains in `assets/`.
4. Enable/use HTTPS for the subdomain; open the HTTPS URL and test all three languages on desktop and phone.
5. Save the actual public URL, final Git commit hash, launch date, screenshots and verified test outcomes in `docs/launch-evidence.md`.

## Structure

- `index.html` — semantic page sections and content
- `styles.css` — responsive design, contrast, reduced-motion support
- `script.js` — EN/RU/KK translation dictionaries, language persistence, mobile menu and progressive reveal
- `assets/denis.webp` — user-supplied portrait
- `docs/` — requirements, content/privacy review, architecture decisions, backlog, editable Mermaid diagrams, test plan and launch evidence template

## Languages

English (default), Russian and Kazakh. Language selector changes all authored interface/content strings in place and preserves preference in localStorage when available. No external translation API is used. The browser document language changes to `en`, `ru` or `kk`.

## Accessibility and privacy notes

- Skip link, semantic landmarks, keyboard-operable controls, descriptive portrait alt text, focusable links, responsive navigation and `prefers-reduced-motion` support.
- No phone number, home address, grades, private certificates, authentication, tracking or third-party form embeds.
- Google Fonts is an external request; if privacy/offline independence is a priority, remove the `@import` and use system fonts.
- Email is exposed as a public contact address; replace it with a dedicated portfolio address if preferred.

## Claims policy

Project descriptions distinguish an evolving product concept (AromaFlow) from an academic team project (JetFood). No invented metrics, fabricated product outcomes, fabricated hackathon project name or unverified team-lead title is asserted. CV-listed awards/workshops and hackathon win are attributed to the supplied CV; verify their exact public wording before submission.

## Quality status

This is a first implementation candidate, not a verified deployed release. See `docs/test-plan.md`. Manual cross-browser, peer usability and hosted HTTPS tests still need to be executed and recorded by the student; do not mark them passed without evidence.
