<!-- Tasks for checklist-review-gate (compass v1.1). id · status · intent · deps · satisfies. -->

# checklist-review-gate — tasks

- G1 · done · Checklist file format (`class`, `fix`, `ref`) → `checklists/README.md`.
  deps: — · satisfies: RVW-2, RVW-3, RVW-4
- G2 · done · Author the 6 checklists (≤7 items each).
  deps: G1 · satisfies: RVW-13, RVW-3
- G3 · done · Add the `review:<artifact>` gate type → `shared/command-runtime.md` + `paths/` (both path defs + schema annotated).
  deps: — · satisfies: RVW-1
- G4 · todo · Gate runtime: evaluate auto items, fix safe / flag unsafe, surface judgment items.
  deps: G1, G3 · satisfies: RVW-5, RVW-6, RVW-7, RVW-8, RVW-9
- G5 · todo · Amend + loop-back: log, re-run auto checks, reopen earlier artifact, block until clear.
  deps: G4 · satisfies: RVW-10, RVW-11, RVW-12
- G6 · todo · Wire gates into `/spec`, `/retro`, extractor.
  deps: G2, G5 · satisfies: RVW-1, RVW-13
- G7 · todo · Dogfood (auto-fix + judgment + loop-back) → retro.
  deps: G6 · satisfies: (dogfooding loop)

## Out of scope (v1.1)
- OUT-1 custom user checklists · OUT-2 per-item severity weighting.
