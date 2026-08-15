---
description: Run discovery on an idea and end by proposing requirements.
argument-hint: "<idea>"
---

# /brainstorm <idea>

Discovery stage of the SDLC path (CMD-4). First apply `shared/command-runtime.md` (preflight + model-hint tip — brainstorm hints the **strong** tier).

Explore `$ARGUMENTS` with the user:

1. **Frame the problem** — what's being solved, for whom, and why now. Surface constraints and non-goals.
2. **Diverge** — sketch a few approaches; name trade-offs in a line each. Don't converge prematurely.
3. **Capture unknowns** — anything ambiguous goes to `open_questions` (`{q, raised_at: discovery, blocking, resolved}`), not a silent decision.
4. **Converge** — recommend one direction with a one-line rationale.
5. **End by proposing requirements** — a first EARS-form cut (see `templates/requirements.md`).

**Handoff (BOOT-1, adr-007):** check whether an existing project directory is present (git repo root, or an existing `docs/specs/`). If **yes**, offer `/spec <feature>` to formalize the requirements — today's behavior, unchanged. If **no**, also offer `/compass new <name>` to bootstrap a fresh project (guided setup → scaffold → lands at `stage: requirements`, ready for `/spec`). Declining either leaves this step's output as-is and creates no files (BOOT-2).

If this becomes a feature, create `docs/specs/<feature>/journal.yaml` from `templates/journal.yaml` with `entry_path: sdlc`, `stage: discovery`, and the open questions captured above. Do not commit without asking.
