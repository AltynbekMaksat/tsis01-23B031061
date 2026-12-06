# Testing, security and quality

## Automated checks
Playwright (Chromium) against the local production build, desktop 1366 px and mobile 375 px, languages kk/ru/en: language switching, html lang, title, required markers, alt text, broken images, http:// requests, horizontal overflow, mobile menu. Results: tests.csv (T-01 ... T-14). Screenshots: docs/evidence/. These were run by an AI agent (Claude) in a cloud sandbox, not on the hosted site. Google Fonts could not load in the sandbox (network proxy), so font rendering was not verified there.

## Manual user testing
NOT DONE when this file was generated. TODO (author): test with at least one other person (T-15) and record their name/role, findings and fixes here.

## Defects and corrections
- D-01 (T-06): in Russian on a 375 px screen, course cards were wider than the viewport (scrollWidth 397 > 375). Fixed by letting the card wrap and removing nowrap on the badge below the sm breakpoint; re-tested T-07 PASS.
- D-02: photos were 6-9 MB PNG each; compressed to JPEG (67-154 KB) to fit hosting limits and speed.
- D-03: no data-testid / data-section markers and no privacy statement; added.

## HTTPS, input validation, secrets, authentication, failure handling, backup
- HTTPS: local test found no http:// assets; hosted check pending (T-13). Google Fonts is loaded via https.
- Input validation: no user input (no forms).
- Secrets: unused @supabase/supabase-js dependency removed; no keys in source.
- Authentication: none (has_auth=false).
- Failure handling: static site; if fonts fail, system sans-serif is used.
- Backup: source in GitHub; Bolt project kept on the platform.
