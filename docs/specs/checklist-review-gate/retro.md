# checklist-review-gate — retro

- Date: 2026-07-18 · Stage verified against: requirements.md (RVW-1..13) + adr-005/006

## What held up
- The auto/judgment split carried the whole design; every checklist item classified cleanly.
- adr-006's fix boundary proved decisive in practice: stale-narrative removal and a numbering
  collision both correctly flagged instead of auto-fixing.
- Budget discipline self-applied: adding the stands-alone item forced a merge in the
  requirements checklist rather than an eighth item.

## What bit us
- The gate found real contamination in this feature's own requirements comment (stale process
  state) — generated artifacts drift even under discipline; the check earns its place.
- Task granularity was overestimated at spec time (9 tasks → 7; runtime tasks were one effort).

## Changes for next time
- Author checklists alongside the template, not after the feature that needs them.
- Treat "runtime procedure" as one task in future breakdowns, not one per requirement group.

## Concept candidates (→ extraction)
- review-gate-pattern — seen — checklist-backed gate with auto/judgment split and loop-back.
- auto-fix-safety-boundary — seen — deterministic + meaning-preserving + diff-visible, else flag.
- de-contextualization — seen — artifacts stand alone; process state lives in the journal.

## Open questions carried forward
- none — all four discovery questions resolved during build.
