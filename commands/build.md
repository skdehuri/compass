---
description: Execute the next task(s) from the feature's task list, show evidence, update state.
argument-hint: "(no args)"
---

# /build

Execute the build stage (CMD-6). First apply `shared/command-runtime.md` (preflight + model-hint tip — routine build hints the **mid** tier; risky-flagged tasks hint **strong**).

## Entry

`/build` executes work already in flight. If nothing is, the captain declares the work type by
choosing the entry command — compass never classifies it silently:

- **`/feature <name>`** — carries a decision worth recording; walks the full path.
- **`/fix <description>`** — carries none; seeds a journal at `stage: build` and lands here.

A `/fix` that turns out to need a decision moves to `stage: design` and picks up `/spec`.

## Resuming

There is no `/resume` — build resumes inherently from state (CMD-10):

1. **Read `docs/specs/<feature>/journal.yaml`** and its `tasks.md`. Work through every task whose `deps` are all `done` and whose gate isn't blocked (apply `shared/command-runtime.md` gate rules) — by default to the end of the phase, not one task per turn.
2. **Do the work.** Match the surrounding code's conventions.
3. **Show evidence** — what changed and how it was verified (test output, a driven flow, a diff). Don't claim done without it.
4. **Log gaps as candidates, don't chase them** — a knowledge gap found mid-build is appended as a `status: seen` candidate for retro (BRIDGE-2, see `shared/bridge.md`); it never interrupts the build.
5. **Update state** — mark the task done in `tasks.md`, update `journal.yaml` (`tasks.completed`, `next_action`, `decisions_log`, `open_questions`) before ending the turn.
6. **Stop before committing, not after.** Run to the end of the phase, then present the whole
   change for review in one pass and ask. Committing per task and stopping each time turns a phase
   into a dozen interruptions; the captain wants to steer, not to hold the wheel continuously.
   Stop early only where a task needs a decision that changes what gets built.
