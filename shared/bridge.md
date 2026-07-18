<!-- The bidirectional bridge between the learning and SDLC paths (E2/E3).
     Referenced by learn.md, build.md, retro.md. Satisfies BRIDGE-1..3. -->

# Bridge — learning ⇄ SDLC

The two paths feed each other. Neither direction interrupts flow.

## learning → SDLC: graduate a concept (BRIDGE-1)

When the user graduates a learning concept into a real feature (typically offered at `/learn`
consolidate, or invoked directly), **start an SDLC feature with `learning_goals` pre-filled** from
that concept:

- Create `docs/specs/<feature>/journal.yaml` from `templates/journal.yaml` with `entry_path: sdlc`,
  `stage: discovery`, and `learning_goals` seeded with `{concept: <concept-slug>, why: <1 line>}`.
- Those pre-filled goals mean the feature's `/retro` will enforce the learning gate on that concept
  (PATH-11). The bridge is what makes learning actually land in shipped work.

## SDLC → learning: log a gap (BRIDGE-2, BRIDGE-3)

When a knowledge gap surfaces mid-build, **do not stop to learn it**:

- Append it as a `status: seen` candidate in the feature's `journal.yaml` (a lightweight entry —
  concept slug + one line). Building continues uninterrupted (BRIDGE-2).
- At `/retro`, these accumulated `seen` candidates are **surfaced** (BRIDGE-3) — for the extractor
  batch, and as a prompt to consider `/learn <concept>` later. The user decides; nothing is forced.
