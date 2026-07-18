---
description: Run requirements → ADRs → tasks with an approval gate between each stage.
argument-hint: "<feature>"
---

# /spec <feature>

Drive the spec stages of the SDLC path for `$ARGUMENTS` (CMD-5). First apply `shared/command-runtime.md` (preflight + model-hint tip — requirements/design hint the **strong** tier).

**Read the current stage from `docs/specs/<feature>/journal.yaml`** and resume there — never assume the start. If **no journal exists** (spec run without a prior `/brainstorm`), create one from `templates/journal.yaml` with `entry_path: sdlc`, `stage: requirements`, and empty artifact/task fields. If the journal is at **`discovery`** (handed off from `/brainstorm`), advance it to `requirements` and begin there — `/spec` owns requirements onward; `/brainstorm` owns discovery. The stages, in order, each ending at an **approval gate** (the user must OK before advancing):

1. **requirements** → write `docs/specs/<feature>/requirements.md` from `templates/requirements.md` (EARS bullets only). Review gate (`shared/review-gate.md`, `checklists/requirements.md`), then approval gate.
2. **design** → write one ADR per load-bearing decision to `docs/adr/adr-NNN-slug.md` from `templates/adr.md` (Nygard, ≤1pg). Number globally; never renumber (CONV-2). Review gate (`checklists/adr.md`, per ADR), then approval gate.
3. **tasks** → write `docs/specs/<feature>/tasks.md` decomposing into traceable, dependency-ordered tasks. Review gate (`checklists/tasks.md`), then approval gate.

At each gate, before advancing:
- Update journal.yaml: `stage`, `next_action`, append `decisions_log` (big → `see adr-NNN`; small → one line — STATE-2), append/resolve `open_questions`.
- Apply the gate rules in `shared/command-runtime.md` (blocking open questions hold the gate — STATE-8).
- Ask before committing (two-repos rule).

Do not run ahead of the user's approval between stages.
