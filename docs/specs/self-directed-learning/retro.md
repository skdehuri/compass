<!-- BUDGET: ≤ ½ page, bullets. Written at retro/consolidate. Feeds the next version's backlog
     and the extraction batch. No blame, no narrative. -->

# Self-directed learning — retro

- Date: 2026-08-15 · Stage verified against: requirements.md + adr-009, adr-010, adr-011

## What held up

- Modelling self-directed study as vault operations rather than a third path (adr-010) removed work instead of adding it: the verb typed *is* the mode, so no mode flag exists to switch.
- Deleting the roadmap artifact once the tracker could carry `group` collapsed two structures into one and dissolved a whole class of drift.
- Requirement IDs on every artifact made verification mechanical: 33 of 36 traced to an implementing file by grep alone.
- Amendment-by-new-ID (CMD-21, STATE-10/11, EXTRACT-7) let a second feature change a shipped spec without rewriting it.

## What bit us

- Two withdrawn-command references drifted during Phase A alone, because `shared/` docs restate schema content in prose. E2 fixed the symptom, not the duplication.
- `CMD-19` named a `last_touched` field on `learning.yaml` that the template never carried; the gap surfaced only at build.
- Coverage in `tasks.md` was verified, but not that `deps` still resolved after C1 was split; a dangling dep would have passed unnoticed.
- Negative and structural requirements (`CMD-21`, `STATE-10`, `DELIV-4`) are invisible to ID-mention checks and need their own assertions.
- Asserting `confidence` was absent by substring passed on parsed YAML and failed on raw text, where the word survives in a comment saying it is absent. Absence needs a key check.
- Nothing built here has been executed; verification is structural only.

## Changes for next time

- Add a dangling-dep assertion to the tasks review gate, alongside the existing both-ways traceability check.
- Check negative requirements by asserting absence (file missing, key missing), never by searching for their ID.
- When a requirement names a field, verify the field exists in its schema at the requirements gate, not at build.
- Decide whether `shared/` prose should reference schema values rather than restate them.

## Concept candidates (→ extraction)

- co-edited-artifact — seen — a file with a second writer cannot be updated from remembered state; read-merge-write becomes mandatory.
- derived-state-over-stored-flag — seen — pausing, like resuming, can be inferred from position plus recency instead of recorded.
- growing-denominator — seen — a percentage against a set that grows with discovery falls as the set grows; report extent instead.
- negative-requirement-verification — seen — requirements asserting absence need structural checks, not textual ones.

## Open questions carried forward

- Is the `any` model tier right for `/review`? — non-blocking — it generates quiz questions and runs the deferred review gate; one line in `schemas/config.yaml` to change.
- Does withdrawing `/status` cost the SDLC side a cheap snapshot? — non-blocking — settle once `/compass` has run against several features in flight.
- Should E2 have collapsed prose duplications of schema content? — non-blocking — see "what bit us"; candidate for the backlog.
