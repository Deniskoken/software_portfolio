# Requirements baseline & Agile plan

## Product goal and audience
Create a distinctive, credible personal portfolio for academic assessment, potential internship/employer contacts, collaborators and peers. Communicate a balanced identity: aspiring IT Project Manager, technical foundation, leadership/communication and entrepreneurial product curiosity.

## Scope
Single-page portfolio with anchored sections, featured case/project summaries, education/awards/skills/interests/contact, EN/RU/KZ full authored copy, responsive navigation, external GitHub/LinkedIn links and public email contact. Static hosting.

## Constraints and exclusions
- InfinityFree free hosting/subdomain per assignment; no paid host/domain.
- No backend, auth, database, analytics, contact form or private area.
- Avoid exposing personal phone, street address, grades, account credentials or sensitive documents.
- Do not fabricate metrics, results, leadership titles or project implementation status.
- Student must inspect/explain code and verify deployment/testing evidence.

## Functional requirements
- FR-01: Render an introduction and clear EN/RU/KZ selector on initial page.
- FR-02: Provide navigation to About, Work, Journey and Contact sections.
- FR-03: Switch all authored essential content among English, Russian and Kazakh without navigation loss.
- FR-04: Persist selected locale locally when storage is available; gracefully continue if blocked.
- FR-05: Show education, technical interests, awards, extracurricular evidence and career direction.
- FR-06: Present AromaFlow and JetFood with current status and bounded contribution descriptions.
- FR-07: Provide working GitHub, LinkedIn and email contact links.
- FR-08: Provide a mobile menu with keyboard-operable toggle and accurate expanded state.
- FR-09: Offer an accessible skip-to-content link and meaningful portrait alternative text.
- FR-10: Respect reduced-motion preference and avoid requiring animation for information.

## Non-functional requirements
- NFR-01 Responsiveness: usable at 320px mobile through desktop widths; no horizontal overflow.
- NFR-02 Accessibility: semantic landmarks, keyboard access, visible focus, text alternatives, reduced motion.
- NFR-03 Privacy: data minimization; no phone/address/grades, trackers or form data collection.
- NFR-04 Security: static content only, HTTPS at deployment, no credentials/secrets or unsafe input sinks.
- NFR-05 Performance: no framework bundle; optimize portrait; avoid blocking scripts.
- NFR-06 Maintainability: content translations centralized in JS dictionary; styles in CSS; semantic sections.
- NFR-07 Dependability: essential content works without JS except locale switching/mobile menu; localStorage failures caught.
- NFR-08 Compatibility: use standard HTML/CSS/JS and modern evergreen browsers; verify real browser coverage.

## User stories & acceptance criteria (Given / When / Then)
- US-01 Language choice: Given any main section, when visitor selects RU/KZ/EN, then all translated strings change and visitor remains on same page position. (AC-01)
- US-02 Mobile browsing: Given viewport <=620px, when visitor opens menu and selects a section, then menu opens, navigation works and closes. (AC-02)
- US-03 Profile review: Given a recruiter, when they scan the page, then education, direction, evidence, selected work and contact are findable. (AC-03)
- US-04 Project credibility: Given a visitor, when reading a project card, then current maturity and role are clearly stated without unsupported impact metrics. (AC-04)
- US-05 Contact: Given a potential collaborator, when they select email/GitHub/LinkedIn, then the appropriate external profile or mail client opens. (AC-05)
- US-06 Accessibility: Given keyboard-only or reduced-motion settings, when navigating, then content remains reachable and motion is reduced. (AC-06)

## Prioritized backlog and iterations
### Iteration 1 — baseline/prototype
1. Define audience, scope, content, privacy boundaries.
2. Establish semantic one-page sitemap and responsive wireframe through section hierarchy.
3. Build visual identity, hero, profile, project summaries and contact.
4. Populate evidence-supported content and personal links.
### Iteration 2 — functionality/quality
5. Implement complete EN/RU/KZ dictionary and locale persistence.
6. Add mobile navigation, reduced-motion behavior and progressive reveal.
7. Run static checks, manual test matrix, peer review and fixes.
8. Publish on required free host, verify HTTPS, capture evidence and reflect.

## Risks
- CV details may be outdated (education year/languages/role); review before publishing.
- Kazakh translations should be personally proofread by fluent speaker.
- Third-party Google Fonts creates an external request.
- Hosting may differ in HTTPS activation and upload workflow.
- Assignment deadline is stated in brief as Dec 06, 2026; check course submission timezone/platform.
