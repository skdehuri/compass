---
description: Start or resume a learning loop for a concept — frame → ground → apply → stretch → consolidate.
argument-hint: "<concept>"
---

# /learn <concept>

Run the learning path for `$ARGUMENTS` (CMD-8). First apply `shared/command-runtime.md` (model-hint tip — ground/stretch hint the **strong** tier). **Project-independent** (PATH-12): this runs with or without a host project; do not require `/compass`.

## Resume or start

- **Resume** if `docs/learning/<concept>/learning.yaml` exists (or the vault tracker knows this concept as parked) — read it and continue from its `step`. There is no `/resume` (CMD-10).
- **Start** otherwise: create `learning.yaml` from `templates/learning.yaml` with `round: 1`, `step: frame`. (When run with no host project, keep this transient round state out of any vault — STATE-3.)

## Stages (see `paths/learning-path.yaml`)

0. **Seed the map** (STUDY-9) — where the subject is new or thin, propose concepts worth knowing and
   write them to `.tracker.yaml` as entries carrying `domain` and `group` with `note: null`. They are
   concepts met, not studied (STUDY-8). There is **no roadmap artifact**: that grouping *is* the map
   (adr-010). Skip where the map already covers the ground.
1. **frame** — set exit criteria + a round budget (PATH-6). Approval gate. Write both into `learning.yaml`.
2. **ground** — theory. Advance only after a **Feynman explain-back** in the user's own words (PATH-7); treat it as a gate.
3. **apply** — throwaway code, **zero SDLC ceremony** (PATH-8): no requirements/ADRs/tasks. Just build to feel it.
4. **stretch** — offer a harder variant. The user may **spiral back to ground** (PATH-9); if so, increment `round` and reset `step: ground`, decrementing `stretch_levels_remaining`.
5. **consolidate** — a **recall check**, then run **extraction** (PATH-10). See no-vault handling below.

## No vault at consolidate (VAULT-4)

If consolidate is reached and no vault is registered, **offer to create one** (`/compass vault <path>`). If the user declines, skip extraction with a one-line nudge and finish the loop.

At consolidate, also **offer to graduate** the concept into an SDLC feature — see the learning→SDLC bridge in `shared/bridge.md` (BRIDGE-1).

To pause mid-loop, simply stop — a round is paused by being left, and `/compass` derives it from
`step` and `last_touched` (CMD-19). Update `learning.yaml` before ending any turn; ask before committing (`shared/conventions.md`).
