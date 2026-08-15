---
description: The front door — set up what's missing, or report where things stand.
argument-hint: "[subject | new <name> | vault <path>]"
---

# /compass [subject | new <name> | vault <path>]

The only namespaced command; every other command is a bare verb (CMD-20). Apply
`shared/command-runtime.md` for the model-hint tip. The uninitialized-repo preflight does **not**
apply here — this command *is* initialization.

## Routing (CMD-16)

Read `$ARGUMENTS` and the environment, then take **exactly one** branch:

| `$ARGUMENTS` | Condition | Branch |
|---|---|---|
| `new <name>` | — | § New project |
| `vault <path>` | — | § Vault |
| `<subject>` | — | § Survey, scoped to that subject |
| *(empty)* | no `~/.claude/compass/config.yaml` | § First run |
| *(empty)* | config exists, cwd project not registered | § Project setup |
| *(empty)* | otherwise | § Survey |

`new` and `vault` are reserved words and cannot be subject names. Anything else in first position
is a subject, matched against tracker `domain` values — an unknown subject is reported as unknown,
never silently created.

## First run (CONFIG-1, CONFIG-2)

Create `~/.claude/compass/config.yaml` from the `schemas/config.yaml` shape. Then ask **one**
question (`shared/principles.md` — one question at a time): where the vault should live, defaulting
to `~/vault`.

- Answered → run § Vault with that path.
- Declined → proceed with no vault. A missing vault is never an error (VAULT-3), and any command
  that later wants to write one offers again (VAULT-9).

Do **not** ask what the captain is learning. Subject folders appear on the first capture, and a
roadmap is not an artifact to seed up front (adr-010).

## Project setup (INIT-1, INIT-4, INIT-5, INIT-6)

Use the git repo root if present, otherwise the cwd; if not a git repo, offer `git init` without
requiring it.

1. **Survey before writing** (`shared/principles.md` §6). Send the `scout` subagent
   (`agents/scout.md`) to report the project's standing rules, code style, naming in practice,
   where documentation already lives, and its test/build commands. Show what it found.
   **Adopt the project's locations and naming over compass's defaults** (INIT-6). Surface conflicts;
   never resolve them silently (INIT-5).
2. **Create the docs scaffold**, idempotent — skip what exists, and skip entirely where step 1 found
   the project already has homes for these: `docs/specs/`, `docs/adr/`.
3. **Register** the project under `projects:` in the global config with its name and absolute path.
4. Report what was found, created, and skipped. Do not commit (CONV-6 — ask first).

## Vault (CMD-18, VAULT-1, VAULT-5, VAULT-6)

Scaffold a vault at the given path. If no path was given, ask for one, defaulting to `~/vault`.
Expand `~`. If the directory exists and is non-empty, confirm before writing.

1. **Shallow folders** — hierarchy lives in metadata, not folder depth (VAULT-6). Domains become
   subfolders lazily, on first write:
   `concepts/`, `patterns/`, `snippets/`, `resources/`, `case-studies/`
2. **Seed `.tracker.yaml`** at the vault root from `schemas/tracker.yaml` — the empty shell only
   (`concepts: {}`, `patterns: {}`, `case_studies: {}`, `sessions: []`, `reviews: []`). Trackers
   fill lazily on first write; never require entries up front (VAULT-5).
3. **Root MOC** — `README.md` from `templates/moc.md`, titled for the vault, linking nothing yet.
4. **`git init`** if not already a repo. The vault is a **separate history** from any project
   (CONV-6) — never mix commits; ask before committing.
5. **Register** it under `vaults:` in the global config with name, absolute path, and
   `kind: learning` (VAULT-2).
6. Report the layout created. Do not commit without asking.

### Offering a vault (VAULT-9)

Where no vault is registered and a command is about to write one, that command offers
`/compass vault <path>` and continues either way. Declining is not an error: the SDLC path runs
fully and extraction is skipped with a one-line nudge (VAULT-3); a learning round finishes and says
extraction was skipped. Never block on a missing vault.

## New project

<!-- C1c — `/compass new <name>`: guided setup, scaffold, then § Project setup. -->

## Survey

<!-- C2 — whole-vault and subject-scoped reports; extent never percentage (STUDY-10, STUDY-11). -->
