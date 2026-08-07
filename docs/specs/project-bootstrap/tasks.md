<!-- Tasks for project-bootstrap (compass v1.1). id · status · intent · deps · satisfies.
     Status: todo | doing | done. Every BOOT requirement traced to >=1 task. -->

# project-bootstrap — tasks

## Command & handoff

- N1 · done · Author `commands/compass-new.md` (`/compass-new <name>`): guided Q&A (dir, language, package manager/framework, git), default-not-block on no preference. → `commands/compass-new.md`
  deps: — · satisfies: BOOT-3, BOOT-4
- N2 · done · Wire the handoff: `/brainstorm`'s ending detects no existing project and offers `/compass-new`; declining leaves today's behavior (proposed requirements, no files) untouched. → `commands/brainstorm.md` Handoff paragraph
  deps: N1 · satisfies: BOOT-1, BOOT-2

## Recipes & scaffolding

- N3 · done · Define the curated recipe list (adr-008) — a small fixed set of stacks, each a fixed file list (entry file, `.gitignore`, language-idiomatic minimum). Unsupported stack → fallback path (dir + git + `/compass-init` only). → `schemas/boilerplate-recipes.yaml` (node, python, rust; all `install: null`, no external tools). Verified: parses, all files fixed-text.
  deps: — · satisfies: BOOT-5, OUT-1
- N4 · done · Scaffolding procedure: create dir, `git init`, write the chosen recipe's files, ask once before any install step, then run `/compass-init` inside the new directory. → already written in `commands/compass-new.md` §2 (N1), forward-referencing N3; unblocked now that N3 exists — no separate file needed.
  deps: N1, N3 · satisfies: BOOT-5, BOOT-6
- N5 · done · Land the feature journal at `stage: requirements` on completion (reuses `/compass-init`'s scaffold + registration, adds the feature journal `/brainstorm` would have seeded). → already written in `commands/compass-new.md` §3 (N1).
  deps: N4 · satisfies: BOOT-7

## Verification

- N6 · done · Dogfood `/compass-new` on a throwaway idea — exercise both the automatic path (a supported recipe) and the manual decline — then retro. Also exercised the unsupported-stack fallback. retro.md flagged over-budget by review:retro; trimmed 36→28 lines, re-run clean.
  deps: N2, N5 · satisfies: (dogfooding loop)

## Out of scope (v1.1)

- OUT-1 arbitrary custom scaffolding templates · OUT-2 CI/CD, deployment, infra bootstrapping — no tasks (structurally prevented by N3's fallback).
