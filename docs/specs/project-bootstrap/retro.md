# project-bootstrap — retro

- Date: 2026-07-18 · Stage verified against: requirements.md (BOOT-1..7, OUT-1/2) + adr-007/008

## What held up
- All three paths verified: automatic scaffold (python, `<project-name>` substitution, entry
  point runs), unsupported-stack fallback (haskell — no invented files, no external tool), manual
  decline (no files created).
- N1→N3 forward-reference design avoided writing the scaffold procedure twice.

## What bit us
- BOOT-6 (install confirmation) is spec-verified only — no shipped recipe has an install step, so
  the branch is untested in practice.
- Task estimation overcounted again (as in feature #2): N4/N5 needed no new files, already
  covered by N1.

## Changes for next time
- Flag forward-referenced tasks explicitly in tasks.md, not just discover it at build time.
- Add or synthetically test an install-bearing recipe before trusting BOOT-6 in production.

## Concept candidates (→ extraction)
- graceful-degradation-recipe-lookup — seen — match against a curated list, explicit fallback
  rather than guessing, for any "pick from known options" feature.
- forward-reference-task-planning — seen — writing a dependent task's logic early and letting a
  later task's artifact unblock it, rather than re-describing the same procedure twice.

## Open questions carried forward
- none — all four discovery questions resolved during design (adr-007/008).
