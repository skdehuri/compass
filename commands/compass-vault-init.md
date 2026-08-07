---
description: Scaffold a compass vault at the given path — folders, tracker, MOC, git init.
argument-hint: "<path>"
---

# /compass-vault-init <path>

Scaffold a vault at `$ARGUMENTS` (CMD-2, VAULT-1). A vault = path + tracker + extraction rules + templates. Apply `shared/command-runtime.md` for the model-hint tip (project preflight does not apply — this targets a vault path).

1. **Resolve the path.** If empty, ask for one. Expand `~`. If the dir exists and is non-empty, confirm before writing.

2. **Create the shallow folder layout** (VAULT-6 — hierarchy lives in metadata, not folder depth):
   - `concepts/` (domains become subfolders lazily, e.g. `concepts/<domain>/`)
   - `patterns/` (reusable techniques with code; same lazy `patterns/<domain>/` shape)
   - `case-studies/`

3. **Seed the tracker** from `schemas/tracker.yaml` as `.tracker.yaml` at the vault root — but only the empty shell (`concepts: {}`, `case_studies: {}`). Trackers fill lazily on first write (VAULT-5); never require entries up front.

4. **Create a root MOC** `README.md` from `templates/moc.md`, titled for the vault, linking nothing yet.

5. **`git init`** the vault if it isn't already a repo. The vault is a **separate history** from any project (CONV-6) — never mix commits; ask before committing.

6. **Register the vault** in `~/.claude/compass/config.yaml` under `vaults:` with name, absolute path, and `kind: learning` (v1 ships the learning vault only — VAULT-2).

7. Report the layout created. Do not commit without asking.
