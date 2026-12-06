# Agent instructions

## Scope
Trilingual (kk/ru/en) personal website of one student. Static site, no backend. Do not add pages with login, forms or tracking.

## Commands
- `npm install` / `npm run build` (Vite) in the source project; output `dist/` = contents of `src/` here.
- `npm run typecheck` must pass before build.

## Conventions
- All text lives in `content.ts` (kk, ru, en objects with identical keys); components only render it.
- Required markers: `data-testid="lang-kk|lang-ru|lang-en"`, `data-testid="menu"`, `data-section` = intro, education, subjects, activities, projects, plans, contact, privacy.
- `<html lang>` and `<title>` change with the language; every image has alt text in the active language.
- No phone, address, grades or documents. No `http://` assets.

## Acceptance criteria
See docs/requirements.csv (AC-01 ... AC-07) and docs/tests.csv.

- Public repository: no secrets or private data.
- All hosting platforms, URLs and assets use HTTPS.
