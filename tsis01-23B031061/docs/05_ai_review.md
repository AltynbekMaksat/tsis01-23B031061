# AI workflow and agentic review

## Context given to the agent
Agent: Claude (Claude Code session, model claude-sonnet-5-5). Context: the Bolt export (source), TSIS #01 Submission Guide PDF, lecture slides PDF, and the course repository template. The agent built the project, ran Playwright checks and compared the site against the "Website rules for automated checks". The author must personally verify each row below (guide requirement).

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | Add data-testid lang-kk/ru/en and menu to buttons | accepted | Required by automated checks | src App.tsx; T-01, T-03, T-12 |
| R-02 | Add data-section markers and a privacy statement in 3 languages | accepted | Required markers and required content | content.ts, App.tsx; T-11 |
| R-03 | Compress 6-9 MB PNG photos to JPEG | accepted | Hosting file-size limits and speed | public/*.jpg; T-10 |
| R-04 | Fix the 375 px overflow by shrinking text | corrected | Shrinking text hurts readability; instead let the card wrap on mobile | App.tsx course cards; T-06 FAIL then T-07 PASS |
| R-05 | Replace og:image bolt.new link with own image | corrected | No public own-image URL exists yet; the bolt.new tags were removed instead | index.html |
| R-06 | Remove the Google Fonts import to avoid external dependency | rejected | It is HTTPS, allowed by the rules, and gives the intended typography; fallback fonts exist | index.css kept |
