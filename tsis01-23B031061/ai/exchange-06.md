---
id: 6
date: 2026-12-06
tool: Claude Code
model: claude-sonnet-5-5
stage: review
---
## Prompt summary
Review site against the submission guide

## Exact prompt
Same user prompt as exchange-04

## Complete response
Found missing data-testid, data-section, privacy statement, metadata per language, huge PNGs, bolt.new og:image, unused supabase dependency; fixed. See docs/05_ai_review.md.
TODO (author): paste the complete response text from the chat export if the course requires it verbatim.

## Output used
See docs and src of this repository.

## Problems found
See docs/04_testing.md and docs/05_ai_review.md.

## Changes made
See src/ and docs/.

## Verification sources
Playwright run results (docs/tests.csv), typecheck and build output
