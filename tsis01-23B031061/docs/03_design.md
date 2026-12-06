# Design

## Sitemap and wireframes
diagrams/sitemap.mmd, diagrams/wireframes.md (desktop and mobile, low-fidelity).

## UML diagrams
diagrams/usecase.mmd (visitor use cases, sequence of language switching) and diagrams/components.mmd (component structure).

## Architecture and page structure
Single-page React app built by Vite into static files. `App.tsx` renders sections from the `content` object in `content.ts`; `InterestPhotoSlider` is the only stateful widget besides language and mobile menu state.

## Navigation
Sticky header with anchor links (#education, #courses, #learning, #interests, #plans, #contacts); on mobile the links collapse into a menu button (data-testid="menu"). Language buttons stay visible on mobile.

## Language switching
`lang` state (kk/ru/en, default ru). Selecting a language re-renders all text from `content[lang]` and updates `<html lang>`, `<title>` and the meta description. Choice is not persisted.

## Storage
None. No cookies, localStorage or backend; all content is static in the bundle.

## Design decisions and trade-offs
1. Single page with anchors instead of several HTML pages: simpler language switching and no broken inter-page links; trade-off: one long page and less separate-page SEO.
2. All translations in one typed `content.ts` instead of external JSON/CMS: compile-time check that all three languages have the same keys; trade-off: editing text requires a rebuild.
3. Language not persisted: no storage, less privacy risk; trade-off: reload returns to Russian.

## Reused components
React, Vite, Tailwind CSS, lucide-react, Inter font - licenses in LICENSES.md.
