---
description: Initialize compass in this project — create docs scaffold, inject standing rules, register globally.
argument-hint: "(no args)"
---

# /compass-init

Set up compass for the current project (INIT-1). Apply `shared/command-runtime.md` for the model-hint tip (the preflight does not apply — this command *is* initialization). Steps:

1. **Confirm a project root.** Use the git repo root if present; otherwise the cwd. If not a git repo, tell the user and offer `git init` — do not require it.

2. **Read the project's existing rules first** (`shared/principles.md` §6). Compass is a guest —
   look before writing:
   - `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `README.md` — existing standing rules and workflow
   - linter/formatter/editor configs — the project's actual code style
   - where decisions and specs already live (`doc/decisions/`, `rfcs/`, `architecture/`, …)

   Report what was found in one line each. **Adopt the project's locations and naming rather than
   imposing compass's defaults** — if ADRs already live somewhere with their own numbering, use
   that. Compass's own conventions apply only to artifacts compass generates.

3. **Create the docs scaffold** (idempotent — skip what exists; skip entirely if step 2 found the
   project already has homes for these):
   - `docs/specs/` — per-feature artifacts (journal.yaml, requirements.md, tasks.md, retro.md)
   - `docs/adr/` — project-wide ADRs, numbered globally, `adr-NNN-slug.md`, never renumbered

4. **Register the project globally** (CONFIG-1). Ensure `~/.claude/compass/config.yaml` exists (create from `schemas/config.yaml` shape if first-ever run). Add this project under `projects:` with its name and absolute path.

5. **First-ever run only** (CONFIG-2): if no vault is registered yet, ask the user once for a vault path. If they give one, offer to run `/compass-vault-init <path>`. If they decline, proceed — a missing vault is fine (VAULT-3).

6. Report what was found, created, and skipped. Do not commit (two-repos rule — ask first).

**Compass never writes to `CLAUDE.md`** (INIT-2). It is the captain's file. Compass commands locate
feature state themselves by reading `docs/specs/*/journal.yaml`; no pointer is needed. The tradeoff
is deliberate: a session that never invokes a compass command won't know compass state exists.
