# CLAUDE.md — compass

Standing rules for working in this repo. Read this and the current source-of-truth before any work.

## Source of truth

In order of authority:
- **[requirements.md](docs/specs/compass/requirements.md)** — EARS requirements (what compass must do).
- **[ADRs](docs/adr/)** — the load-bearing decisions and their rationale.
- **[tasks.md](docs/specs/compass/tasks.md)** — the build breakdown and its status.

On resume, read `docs/specs/compass/journal.yaml` before any work.

## Operating principles

The captain (the human) decides; compass does the mechanical work. See
[shared/principles.md](shared/principles.md) — small steps over one large pass, one question at a
time, simplest thing that meets the requirement, explain tradeoffs when asked why, never resolve
an ambiguity silently. These apply to work in this repo as well as to the plugin's behaviour.

## Dogfooding loop

compass is feature #1 of its own pipeline. It steers its own construction.

- **On resume**, read `docs/specs/compass/journal.yaml` to recover stage, next action, decisions, and open questions.
- **Before ending a turn** in which you completed tasks or made decisions, update `journal.yaml`: advance `stage`/`next_action`, append to `decisions_log` (big → ADR ref, small → one line), append/resolve `open_questions`.
- Do not silently decide an ambiguity — record it in `open_questions` (`{q, raised_at, blocking, resolved}`); gates block only on `blocking: true`.

## Conventions (the plugin will enforce these; apply them here too)

- **Naming:** lowercase-kebab-case everywhere; singular preferred; no abbreviations as filenames (use frontmatter `aliases`). ADRs `adr-NNN-slug.md`, **never renumbered**.
- **Artifact layout:** all feature artifacts live under `docs/` — per-feature files at `docs/specs/<feature>/` (journal.yaml, requirements.md, tasks.md, retro.md); ADRs project-wide at `docs/adr/`. The repo's `.claude/` holds no feature state.
- **Doc budgets (hard):** requirements = EARS bullets only · ADR ≤ 1pg (Nygard: context/decision/alternatives 1–2 lines each, consequences) · tasks = one line each · journal decisions_log ≤ 20 words per entry (big → ADR ref) · retro ½pg bullets · concept ½pg · pattern ½pg · case study 1pg · MOC = links + 1 line each. Full table in [shared/conventions.md](shared/conventions.md).
- **De-contextualization:** all generated artifacts stand alone — no session references or discussion narrative; process state lives in journal.yaml (see `shared/conventions.md`).

## Versioning

- Bump `.claude-plugin/plugin.json` on each released change, semver: **breaking → major** (a command withdrawn or renamed, a state file whose old form no longer loads), **features → minor**, **fixes → patch**. No speculative bumps.
- Keep the `description` in `plugin.json` and `.claude-plugin/marketplace.json` identical, and update both when a release changes what compass is for — a stale description is the most visible thing a user reads.

## Two repos, two histories

- The plugin repo and any vault are separate repos with separate histories. **Never mix commits.** Always ask before committing to either.
