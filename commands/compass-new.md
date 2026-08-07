---
description: Bootstrap a brand-new project — guided setup, then scaffold directory, git, boilerplate, and compass.
argument-hint: "<name>"
---

# /compass-new <name>

Bootstrap a new project from scratch (BOOT-1..7, adr-007). Distinct from `/compass-init`: this
command **creates** the project; `/compass-init` wires compass into one that already exists —
`/compass-new` calls it as its own final step. The uninitialized-repo preflight in
`shared/command-runtime.md` does not apply here — absence of a project is the trigger, not an error.

## 1 · Guided setup (BOOT-3, BOOT-4)

Ask, in order, with a recommended default for each so nothing blocks if the user has no preference:

- **Directory name/location** — default: kebab-case of `$ARGUMENTS` (or the brainstormed idea), in cwd.
- **Primary language** — infer from the idea if reasonably obvious; otherwise ask.
- **Package manager / framework** — only ask if the language has a meaningful choice; skip for
  single-file scripts.
- **Run `git init`?** — default yes.

The user may answer all, some, or accept every default outright.

## 2 · Scaffold (BOOT-5, BOOT-6, adr-008)

1. Create the directory. Never write into an existing non-empty directory without confirming first.
2. `git init` if chosen.
3. Look up the chosen language/framework in the **curated recipe list** (`schemas/boilerplate-recipes.yaml`). If found, write that recipe's fixed files (entry file, `.gitignore`, language-idiomatic minimum). **If not found**, say so plainly and fall back to directory + git only — never invoke an external scaffolding tool (adr-008).
4. If the recipe has an install step (e.g. `npm install`), **ask once** before running it — one confirmation for the whole scaffold, not per package (adr-007).
5. Run `/compass-init` inside the new directory (docs scaffold + global registration). It writes no `CLAUDE.md` — that file is the captain's to create if they want one (INIT-2).

## 3 · Land at requirements (BOOT-7)

Create `docs/specs/<feature>/journal.yaml` from `templates/journal.yaml` with `entry_path: sdlc`,
`stage: requirements`, carrying forward the requirements `/brainstorm` already proposed (this
command is normally reached from `/brainstorm`'s handoff, not invoked cold). Report what was
created, then offer `/spec <feature>`.

Do not commit without asking (two-repos rule, `shared/conventions.md`).
