---
description: Start a feature — walks the full path from discovery through retro, gated at each stage.
argument-hint: "<name>"
---

# /feature <name>

Entry point for work that carries **decisions worth recording** (CMD-12). Apply
`shared/command-runtime.md`.

Create `docs/specs/<name>/journal.yaml` from `templates/journal.yaml` with `work_type: feature`,
`entry_path: sdlc`, `stage: discovery`. Then walk the path, stopping at every gate:

1. **discovery** — `/brainstorm` explores the idea and ends proposing requirements.
2. **requirements → design → tasks** — `/spec <name>`, with a review gate and an approval gate at each.
3. **build** — `/build` executes tasks and shows evidence.
4. **retro** — `/retro` verifies against spec, runs the learning gate, batches extraction.

Nothing advances without the captain. If it turns out there is no decision to record after all,
say so — set `stage: build` and continue as `/fix` would; the journal carries forward.

If no project exists yet, `/brainstorm`'s handoff offers `/compass new <name>` first (BOOT-1).
