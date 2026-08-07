<!-- Operational procedure for running a review:<artifact> gate (G4/G5).
     Summary + gate placement: shared/command-runtime.md §Review gates. Fix boundary: adr-006. -->

# Review gate — runtime procedure

Run when a stage completes a reviewable artifact, before its approval gate.

**Delegate to the `reviewer` subagent** (`agents/reviewer.md`) rather than running these steps in
the context that wrote the artifact (REVIEW-9). The writer knows what it meant and reads intent
into gaps a fresh reader would catch. The steps below are what the reviewer performs; the caller
presents its report and runs the approval gate.

## 1 · Evaluate auto items (RVW-5..7)

Load `checklists/<artifact>.md`. For each `auto` item, in order, evaluate against the artifact and
record pass/fail with one line of evidence. On failure:

- **`auto:fix`** → amend the artifact now and show the change (before → after, one line each).
- **`auto:flag`** → add to the flag list; do not touch the artifact.

Report as a compact table: `item · pass|fixed|flagged · evidence`.

## 2 · Present judgment items (RVW-8/9)

List every `judgment` item, numbered, each with compass's recommendation where it has one
(one line, marked "rec:"). Then ask once:

- The human may **ack the whole set** ("all fine") when contesting nothing, or
- **decide contested items individually** — any answer that changes the artifact is an amendment.

Present flagged auto failures (from step 1) alongside, since both need the same human attention.

## 3 · Amend & loop-back (RVW-10/11)

For every amendment — auto-fix from step 1 or human decision from step 2:

- Append one line to `decisions_log` in the feature's journal (what changed and why).
- **Re-run the auto items** touched by the change; report any new failures the same way.
- If a decision invalidates an **earlier artifact** (e.g. tasks review exposes a missing
  requirement), append an `open_questions` entry naming it, set the journal `stage` back to that
  artifact's stage, and stop — the earlier stage re-runs its own review + approval on re-entry.

## 4 · Pass condition (RVW-12)

The gate passes only when **no auto item is failing and no judgment item is undecided**.
State the result in one line (`review:<artifact> — N auto pass, M fixed, K decided — PASS`),
then proceed to the stage's approval gate. On loop-back, the gate does not pass here.
