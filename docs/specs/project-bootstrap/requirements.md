<!-- EARS bullets only. System = compass. PROPOSED (discovery draft, /brainstorm output).
     Formalize + approve at /spec requirements gate. -->

# project-bootstrap — requirements (EARS) — PROPOSED

## Handoff from brainstorm

- BOOT-1: When `/brainstorm` proposes requirements and no existing project directory is found, compass shall offer to bootstrap a new project automatically or let the user set it up manually.
- BOOT-2: Where the user declines automatic bootstrap, compass shall stop at the proposed requirements (current behavior) and shall create no files.

## Guided setup

- BOOT-3: Where the user chooses automatic bootstrap, compass shall ask guided follow-up questions covering: project directory name/location, primary language, package manager or framework, and whether to run `git init`.
- BOOT-4: If the user has no preference for a question, then compass shall recommend a sensible default with a one-line rationale rather than blocking.

## Scaffolding

- BOOT-5: When automatic bootstrap is chosen, compass shall create the project directory, run `git init`, write minimal stack-appropriate boilerplate, and run `/compass-init` inside it.
- BOOT-6: Compass shall ask before running any command that installs dependencies.
- BOOT-7: When bootstrap completes, compass shall have created `docs/specs/<feature>/journal.yaml` at `stage: requirements`, ready for `/spec`.

## Out of scope (v1.1)

- OUT-1: Compass shall not support arbitrary custom scaffolding templates in this version — a curated minimal set per stack only.
- OUT-2: Compass shall not manage CI/CD, deployment configuration, or infrastructure bootstrapping.
