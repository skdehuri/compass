---
description: Small work — a fix or tweak with no decision to record. Goes straight to build.
argument-hint: "<description>"
---

# /fix <description>

Entry point for work that carries **no decision worth recording** (CMD-13) — a bug fix, a tweak, a
mechanical refactor. Apply `shared/command-runtime.md`.

**No requirements, no ADRs, no tasks.** `$ARGUMENTS` is the requirement.

1. Create `docs/specs/<slug>/journal.yaml` from `templates/journal.yaml` with `work_type: fix`,
   `entry_path: sdlc`, `stage: build`, and no requirements or tasks artifacts.
2. Do the work, following `/build` steps 2–6 — evidence shown, state updated, ask before committing.

**If a decision surfaces mid-work** — a real fork between alternatives — stop and say so, set
`stage: design`, and run `/spec <slug>`. The journal carries forward; nothing is lost. This is the
expected correction, not a failure.

Size is not the test. A large mechanical refactor belongs here; a five-line change picking between
two approaches belongs in `/feature`.
