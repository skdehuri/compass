---
description: Pause the current learning loop and record it in the vault tracker.
argument-hint: "<concept>"
---

# /park <concept>

Pause an in-progress learning loop (CMD-9). First apply `shared/command-runtime.md`.

1. **Locate the loop.** Read `docs/learning/<concept>/learning.yaml`. If none is in progress, say so and stop.

2. **Leave the round state intact.** Do not delete or reset `learning.yaml` — `/learn <concept>` resumes from it inherently (CMD-10).

3. **Write a tracker entry** into the vault `.tracker.yaml` (read-modify-write, per STATE-5) for this concept:
   - `status: seen` (or keep a higher status if already earned — parking never downgrades comfort),
   - stamp `last_touched` to today (drives staleness in `/status`),
   - ensure it carries `parents`/`siblings`/`seen_in` as known so far.
   Mark it **parked** so `/status` lists it under parked items (CMD-3).
   - If **no vault** is registered, there's nowhere to record the park — offer `/compass-vault-init <path>`; if declined, note that the loop is paused locally only (the `learning.yaml` remains) and finish.

4. Parking does **not** schedule a revisit (OUT-1) and does **not** run extraction (that's consolidate/retro only). It records state and makes the loop visible; nothing flows into the vault as a finished note.

5. Confirm what was parked and where. Ask before committing the vault.
