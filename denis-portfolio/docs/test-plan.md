# Test plan & traceability

**Status:** planned/not yet executed on a live host. Mark results only after actually running them. Screenshots and a peer test are required by assignment and cannot be truthfully simulated here.

| Test | Requirement / AC | Steps | Expected result | Result/evidence |
|---|---|---|---|---|
| T-01 | FR-01 | Open fresh site | English default, selector visible | Pending |
| T-02 | FR-03 / AC-01 | Switch EN→RU→KZ | Authored content updates; location preserved | Pending |
| T-03 | FR-04 | Select RU, reload | Locale restored if storage available | Pending |
| T-04 | FR-04 | Block localStorage and reload | Site remains usable; no uncaught error | Pending |
| T-05 | FR-02 | Click each nav anchor | Correct section reached | Pending |
| T-06 | FR-08 / AC-02 | At 375px open mobile menu, choose Work | Menu toggles, link works and menu closes | Pending |
| T-07 | NFR-01 | Inspect at 320, 375, 768, 1280px | No horizontal overflow or clipped content | Pending |
| T-08 | FR-07 / AC-05 | Click GitHub | Correct profile opens in new tab | Pending |
| T-09 | FR-07 / AC-05 | Click LinkedIn | Correct profile opens in new tab | Pending |
| T-10 | FR-07 / AC-05 | Click email CTA | mailto address is correct | Pending |
| T-11 | FR-09 | Keyboard Tab through page | Skip link, nav, locale controls and links reachable | Pending |
| T-12 | NFR-02 / AC-06 | Enable reduced motion | reveal transitions effectively reduced | Pending |
| T-13 | NFR-02 | Inspect portrait with image disabled | Meaningful alt text available | Pending |
| T-14 | NFR-03 | Inspect source/network | No phone, analytics, form submission or secrets | Pending |
| T-15 | NFR-04 | Search source for external scripts and unsafe sinks | No external JS, eval or user-controlled innerHTML | Pending |
| T-16 | NFR-06 | Check locale dictionary keys | All visible authored data-i keys translated in all locales | Pending |
| T-17 | NFR-08 | Test Chrome/Firefox or Edge | Layout and behavior remain functional | Pending |
| T-18 | Deployment | Open deployed HTTPS URL and assets | No mixed content, 404 or missing portrait | Pending |
| T-19 | Peer test | Ask one peer to find projects/contact and switch language | Record task completion, confusion and fixes | Pending |
| T-20 | Content | Owner fact-check each claim and translations | No stale or inaccurate profile claim | Pending |

## Manual quality gate
- Validate HTML (W3C validator or equivalent), inspect console/network, and run link checks.
- Verify page at common mobile and desktop sizes, with keyboard and reduced motion.
- Have at least one other person use the site; record date, anonymous role, observed issue and remediation.
- After InfinityFree deployment, repeat key checks against public HTTPS origin and attach screenshots.
