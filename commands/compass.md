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

## New project (CMD-18, BOOT-1..7, adr-007)

Creates the project; § Project setup wires compass into one that already exists. This branch runs
that section as its own final step. Normally reached from `/brainstorm`'s handoff rather than cold.

### 1 · Guided setup (BOOT-3, BOOT-4)

Ask in order, each with a recommended default so nothing blocks on an absent preference:

- **Directory name/location** — default: kebab-case of `<name>` (or the brainstormed idea), in cwd.
- **Primary language** — infer from the idea where reasonably obvious; otherwise ask.
- **Package manager / framework** — ask only where the language has a meaningful choice; skip for
  single-file scripts.
- **Run `git init`?** — default yes.

The captain may answer all, some, or accept every default outright.

### 2 · Scaffold (BOOT-5, BOOT-6, adr-008)

1. Create the directory. Never write into an existing non-empty directory without confirming.
2. `git init` if chosen.
3. Look the chosen language/framework up in `schemas/boilerplate-recipes.yaml` and write that
   recipe's fixed files. **Where no recipe matches**, say so plainly and fall back to directory plus
   git only — never invoke an external scaffolding tool (adr-008).
4. Where the recipe carries an install step, **ask once** before running it — one confirmation for
   the whole scaffold, not per package (adr-007).
5. Run § Project setup inside the new directory. It writes no `CLAUDE.md`; that file is the
   captain's to create (INIT-2).

### 3 · Land at requirements (BOOT-7)

Create `docs/specs/<feature>/journal.yaml` from `templates/journal.yaml` with `entry_path: sdlc`,
`stage: requirements`, carrying forward whatever requirements `/brainstorm` proposed. Report what
was created, then offer `/spec <feature>`.

Do not commit without asking (CONV-6).

## Survey (CMD-16, STUDY-10, STUDY-11)

Read-only. Never writes state, with the single exception of the subject MOC below.

### No percentages (STUDY-10)

Report **extent**, never completion. Concepts join the map as they are met, so the denominator
grows with exploration — a percentage against it falls as the captain learns more, which is honest
and useless. Say what exists and what is thin:

    concepts mapped · concepts carrying notes · spread across status

### Whole vault — `/compass`

1. **Subjects** — from tracker `domain` values, most recently touched first: concepts mapped,
   how many carry notes, status spread.
2. **Active features and stages** — for each `docs/specs/<feature>/journal.yaml`: feature,
   entry_path, stage, next_action.
3. **Stale concepts** — relative to the rest of the vault, not on a schedule (STUDY-14, OUT-1).
4. **Paused learning rounds** — see § Paused rounds.
5. **Open questions** — across all journals; `blocking: true` entries first and marked.

### One subject — `/compass <subject>`

Group tracker entries for that `domain` by their `group` field. That grouping **is** the subject
map; there is no roadmap artifact to read (adr-010). Show entries with no note as part of the map —
they are concepts met but not studied (STUDY-8), not omissions.

    python — 23 concepts mapped, 17 with notes

    language features   generator ✓ · iterator ✓ · decorator ✓
                        context-manager · descriptor
                        metaclass ○ · slots ○
    async               asyncio ○ · coroutine ○ · task ○
    fundamentals        comprehension ✓ · exception ✓ · scope

    ✓ comfortable   ○ on the map, no note yet
    stale     generator, comprehension — untouched longest
    also      4 snippets · 7 resources

An unknown subject is reported as unknown. Never create one here; subjects appear on first capture.

### Subject MOC (STUDY-11, VAULT-7)

Where a subject reaches roughly three or more concepts, and not before, write the same map as
`concepts/<domain>/README.md` from `templates/moc.md` — links plus one line each (CONV-4). This is
what makes the map browsable in Obsidian, where the graph view supplies the picture.

It is a vault write: apply `shared/vault-writes.md` (read, merge, write once; never restructure
what the captain edited).

### Paused rounds (CMD-19)

There is no parked flag and no `/park` command. A paused round is **derived**, the mirror of
resume being inherent from state (CMD-10):

> a `docs/learning/<concept>/learning.yaml` whose `step` is not `consolidate`, and whose
> `last_touched` is old relative to the other rounds in play.

Staleness here is relative, as everywhere else — no threshold, no schedule (OUT-1). Report the
concept, its `step`, and how long it has sat; `/learn <concept>` resumes it from that step.

Two limits, both worth saying rather than hiding:

- **A finished-feeling round still reads as paused** until it reaches `consolidate`. That is the
  cost of deriving rather than storing; running `/learn` and consolidating clears it.
- **Rounds outside a project are invisible here.** `learning.yaml` is only persisted under a
  project (STATE-3); a round run with no project has no state to find, and none to resume from
  either.
