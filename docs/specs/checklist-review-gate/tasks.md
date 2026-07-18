<!-- Tasks for checklist-review-gate (compass v1.1). id · status · intent · deps · satisfies.
     Status: todo | doing | done. Every RVW requirement traced to >=1 task. -->

# checklist-review-gate — tasks

## Format & content

- G1 · todo · Define the checklist file format — per-item schema: `text`, `class: auto|judgment`, `fix: auto|flag` (auto only), optional `ref:` to a convention. Document in `checklists/README.md`.
  deps: — · satisfies: RVW-2, RVW-3, RVW-4
- G2 · todo · Author the 6 checklists (`checklists/requirements.md`, `adr.md`, `tasks.md`, `retro.md`, `concept.md`, `case-study.md`), ≤7 items each, referencing conventions not restating them.
  deps: G1 · satisfies: RVW-13, RVW-3

## Gate mechanism

- G3 · todo · Add the `review:<artifact>` gate type to `shared/command-runtime.md` and the gate slots in `paths/*-path.yaml`; runs before the stage's approval gate.
  deps: — · satisfies: RVW-1
- G4 · todo · Review-gate runtime: evaluate every `auto` item, report pass/fail per item.
  deps: G1, G3 · satisfies: RVW-5
- G5 · todo · Auto-fix vs flag per the adr-006 boundary (deterministic + meaning-preserving + diff-visible → fix; else flag; content-loss and choices always flag).
  deps: G4 · satisfies: RVW-6, RVW-7
- G6 · todo · Judgment items: present each to the human with a recommendation where compass has one; never auto-decide. (Resolves OQ: whole-set ack vs per-item — decide here.)
  deps: G4 · satisfies: RVW-8, RVW-9
- G7 · todo · Amend + loop-back: log amendments to `decisions_log`, re-run affected auto checks; reopening an earlier artifact records an `open_questions` entry and routes back; gate blocks until no auto failing and no judgment undecided.
  deps: G5, G6 · satisfies: RVW-10, RVW-11, RVW-12

## Wiring & verification

- G8 · todo · Wire review gates into the commands: `/spec` (requirements, adr, tasks), `/retro` (retro), and the extractor (concept, case-study) — each before its approval/propose step.
  deps: G2, G7 · satisfies: RVW-1, RVW-13
- G9 · todo · Dogfood the review gate on a throwaway artifact (auto-fix path + judgment path + a loop-back); retro.
  deps: G8 · satisfies: (dogfooding loop)

## Out of scope (v1.1)

- OUT-1 custom user checklists · OUT-2 per-item severity weighting — no tasks.
