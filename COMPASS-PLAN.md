# Compass — plan

<!-- Source of truth for the compass plugin. Claude Code: read this fully before any work.
     Dogfooding rule: compass is feature #1 of its own pipeline. -->

## What

A Claude Code plugin for personal projects that steers work through SDLC stages AND runs a
separate learning loop, extracting reusable concepts into a personal learning vault
(Obsidian-compatible markdown + git).

Owner: Swaraj. v1 = personal use; later = Claude marketplace (no hardcoded paths, clean
first-run experience).

## Core concepts

- **Two peer paths** (pluggable; each = stage definitions + state schema):
  - **SDLC path**: discovery → requirements → design (ADRs only — no separate HLD/LLD) →
    tasks → build → verify → deploy → retro+extract. Learning injected via
    `learning_goals` in state + a learning gate at verify (quiz/explain-back).
  - **Learning path**: frame (exit criteria + round budget) → ground (theory, Feynman
    explain-back) → apply (throwaway code, zero SDLC ceremony) → stretch (harder variant,
    may spiral to ground) → consolidate (recall check + extract). Project-independent.
- **Bridge, bidirectional**: learning→SDLC ("graduate" concept into a real feature,
  pre-filled learning_goals); SDLC→learning (mid-build gap logged as `status: seen`
  candidate, surfaced at retro — never interrupts flow).
- **Vaults are generic + optional**: vault = path + tracker + extraction rules + templates,
  registered in global config. v1 ships one (learning). No vault = SDLC fully works,
  extract skipped with one-line nudge; learning path offers vault creation at consolidate.
  Trackers created lazily on first write, never as prerequisites.
- **Vault is a graph, not a tree**: shallow folders (`concepts/<domain>/`, `case-studies/`),
  hierarchy in metadata (`parents`, `siblings` in tracker) + MOC index notes (created when
  a branch has ~3+ members, not before). Features decompose into concept atoms at extract;
  a feature is evidence about concepts, never a concept itself.
- **Extraction = propose-and-approve, batched at retro/consolidate** (one approval point,
  ~30s). Concept recurs across 2+ projects → propose full note; first occurrence → stub
  only. Extractor runs as a dedicated subagent (own prompt, vault conventions, fuzzy-match
  against existing tracker keys to prevent naming fragmentation; cannot touch product code).

## State files

- `journal.yaml` (per feature, in project repo `docs/specs/<feature>/`): entry_path,
  stage, artifacts paths, current/completed tasks, decisions_log (big → ADR ref, small →
  one line), learning_goals, open_questions, next_action.
- `learning.yaml` (per concept round): concept, round, step, exit criteria, round budget,
  stretch levels remaining, open_questions.
- `.tracker.yaml` (in vault): per-concept {status: seen|practicing|comfortable|stale,
  parents, siblings, seen_in, last_touched, note path} + case_studies index. Powers
  horizon, staleness, recurs-rule, /status. Writes only at retro/consolidate,
  read-modify-write in one step.
- `open_questions` schema (both state files): {q, raised_at, blocking, resolved}. Any stage
  appends; gates block only on `blocking: true`; resolutions kept as micro-decision records.

## Config

- Global `~/.claude/compass/config.yaml`: vaults registry, projects registry, model_hints.
  Vault path asked once on first-ever run.
- Per-repo: `/compass-init` creates `docs/specs/` + `docs/adr/`, injects CLAUDE.md standing rules
  (read journal.yaml on resume; update state after tasks/decisions before ending turn),
  registers project globally. Commands in uninitialized repos offer init, never error.
- `model_hints` (tier-based, not model names; suggest via one-line tip on mismatch, once
  per session, never auto-switch): strongest → brainstorm/requirements/design/retro/
  extract/ground/stretch + risky-flagged tasks; mid → routine build/apply; any → status.

## Commands (9)

| Command | Does |
|---|---|
| `/compass-init` | per-project setup + global registration |
| `/compass-vault-init <path>` | scaffold vault (folders, tracker, README-MOC, git init) |
| `/status` | active features+stages, learning horizon, stale, parked, open questions |
| `/brainstorm <idea>` | discovery; ends proposing requirements |
| `/spec <feature>` | requirements → ADRs → tasks; approval gate between each; stage from journal.yaml |
| `/build` | next task(s), evidence shown, state updated |
| `/retro` | verify vs spec + learning gate, retro doc, batched extraction proposals |
| `/learn <concept>` | start or resume learning loop from learning.yaml |
| `/park` | pause learning loop with tracker entry |

No standalone /resume (build+learn resume inherently) or /extract (tail of retro/consolidate).

## Conventions (plugin-enforced)

- Naming: lowercase-kebab-case everywhere; singular preferred; no abbreviations as
  filenames (frontmatter `aliases` instead); ADRs `adr-NNN-slug.md`, never renumbered.
  Extractor validates at propose time.
- Conciseness — hard budgets in templates, agent fills slots not freewrites:
  concept ½pg · case study 1pg · ADR 1pg (Nygard: context/decision/alternatives 1-2 lines
  each/consequences) · requirements = EARS bullets only · retro ½pg bullets · MOC = links
  + 1 line each.
- De-contextualization: vault notes stand alone; no session references; concept notes link
  to case studies for context, never restate it.
- Two repos, two histories: never mix commits; ask before committing to either.

## Deliverables — templates/ (8)

concept.md · case-study.md · moc.md · adr.md · requirements.md · retro.md ·
journal.yaml skeleton · learning.yaml skeleton. Each carries its budget as a top comment.

## Explicitly deferred (do not build in v1)

Spaced-repetition/revisit scheduling · additional vaults (designs, assets) · additional
paths · any UI beyond markdown/yaml · tracker concurrency engineering (rule suffices).

## Build order

1. `requirements.md` for compass itself (EARS, own budget) — human review gate
2. ADRs: adr-001 vaults-as-config; adr-002 two-path architecture + bridge; others as needed
3. Tasks breakdown — gate
4. Scaffold plugin structure + templates + schemas
5. Commands: init/vault-init/status → SDLC path → learning path → bridge
6. Extractor subagent
7. Dogfood on trading-screener; retro feeds v1.1

## Open questions

- q: marketplace name collision check for "compass"
  raised_at: discovery · blocking: false · resolved: null
- q: exact CLAUDE.md standing-rules wording injected by /compass-init
  raised_at: planning · blocking: false · resolved: null
