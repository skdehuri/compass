---
description: Initialize compass in this project — create docs scaffold, inject standing rules, register globally.
argument-hint: "(no args)"
---

# /compass-init

Set up compass for the current project (INIT-1). Apply `shared/command-runtime.md` for the model-hint tip (the preflight does not apply — this command *is* initialization). Steps:

1. **Confirm a project root.** Use the git repo root if present; otherwise the cwd. If not a git repo, tell the user and offer `git init` — do not require it.

2. **Create the docs scaffold** (idempotent — skip what exists):
   - `docs/specs/` — per-feature artifacts (journal.yaml, requirements.md, tasks.md, retro.md)
   - `docs/adr/` — project-wide ADRs, numbered globally, `adr-NNN-slug.md`, never renumbered

3. **Inject standing rules into `CLAUDE.md`** (INIT-2). Append the block below under a `## compass` heading if not already present. Do not duplicate.

   ```md
   ## compass — standing rules
   - On resume, read `docs/specs/<feature>/journal.yaml` to recover stage, next_action, decisions, and open questions.
   - Before ending a turn in which you completed tasks or made decisions, update journal.yaml: advance stage/next_action, append to decisions_log (big → ADR ref, small → one line), append/resolve open_questions.
   - Do not silently decide an ambiguity — record it in open_questions `{q, raised_at, blocking, resolved}`; gates block only on `blocking: true`.
   - Naming: lowercase-kebab-case, singular preferred, no abbreviations as filenames (use frontmatter `aliases`).
   ```

4. **Register the project globally** (CONFIG-1). Ensure `~/.claude/compass/config.yaml` exists (create from `schemas/config.yaml` shape if first-ever run). Add this project under `projects:` with its name and absolute path.

5. **First-ever run only** (CONFIG-2): if no vault is registered yet, ask the user once for a vault path. If they give one, offer to run `/compass-vault-init <path>`. If they decline, proceed — a missing vault is fine (VAULT-3).

6. Report what was created/skipped. Do not commit (two-repos rule — ask first).
