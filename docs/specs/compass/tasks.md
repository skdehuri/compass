<!-- Tasks for compass v1. Each task: id, one-line intent, deps, satisfies (req IDs), status.
     Status: todo | doing | done. Ordered by build-order (COMPASS-PLAN §Build order steps 4-7).
     Traceability: every requirement should appear under at least one task's "satisfies". -->

# Compass v1 — tasks

## Phase A — scaffold: structure, schemas, templates (build-order step 4)

- A1 · done · Author 8 templates under `templates/`, each with its budget as a top comment.
  deps: — · satisfies: DELIV-1, DELIV-2, CONV-4
- A2 · done · Define `journal.yaml` skeleton (all fields per STATE-1) + `learning.yaml` skeleton (STATE-3).
  deps: A1 · satisfies: STATE-1, STATE-1b, STATE-3, STATE-6
- A3 · done · Define `.tracker.yaml` schema (per-concept status/parents/siblings/seen_in/last_touched/note-path + case_studies index) at `schemas/tracker.yaml`.
  deps: — · satisfies: STATE-4, STATE-5
- A4 · done · Define global `~/.claude/compass/config.yaml` schema (vaults registry, projects registry, model_hints tiers) at `schemas/config.yaml`.
  deps: — · satisfies: CONFIG-1, HINT-1
- A5 · done · Define path abstraction (stage definitions + state schema) as the pluggable interface both paths implement — `paths/path-schema.md`.
  deps: A2 · satisfies: PATH-1, PATH-2
- A6 · done · Encode SDLC + learning stage sequences as path definitions — `paths/sdlc-path.yaml`, `paths/learning-path.yaml`.
  deps: A5 · satisfies: PATH-3, PATH-4, PATH-5

## Phase B — plumbing commands: init, vault-init, status (build-order step 5a)

- B1 · done · `/compass-init`: create `docs/specs/` + `docs/adr/`, inject CLAUDE.md standing rules, register project globally. → `commands/compass-init.md`
  deps: A2, A4 · satisfies: CMD-1, INIT-1, INIT-2, CONFIG-2
- B2 · done · Uninitialized-repo handling: any command offers init, never errors. → preflight in `shared/command-runtime.md`
  deps: B1 · satisfies: INIT-3
- B3 · done · `/compass-vault-init <path>`: scaffold vault (folders, tracker, README-MOC, git init); lazy tracker. → `commands/compass-vault-init.md`
  deps: A3, A1 · satisfies: CMD-2, VAULT-1, VAULT-2, VAULT-5, VAULT-6
- B4 · done · `/status`: active features+stages, learning horizon, stale concepts, parked items, open questions. → `commands/status.md`
  deps: A2, A3 · satisfies: CMD-3
- B5 · done · Model-hint tips: one-line suggestion on tier mismatch, once/session, never auto-switch. → `shared/command-runtime.md`
  deps: A4 · satisfies: HINT-2, HINT-3, HINT-4, HINT-5

## Phase C — SDLC path commands (build-order step 5b)

- C1 · done · `/brainstorm <idea>`: discovery, ends proposing requirements. → `commands/brainstorm.md`
  deps: A6 · satisfies: CMD-4
- C2 · done · `/spec <feature>`: requirements → ADRs → tasks, approval gate between each, stage read from journal.yaml. → `commands/spec.md`
  deps: A6, C1 · satisfies: CMD-5, STATE-2, CONV-2
- C3 · done · `/build`: execute next task(s), show evidence, update state; resumes inherently from journal.yaml. → `commands/build.md`
  deps: A6 · satisfies: CMD-6, CMD-10
- C4 · done · Open-questions gating: any stage appends; `blocking: true` blocks the gate; resolved kept as micro-decision. → Gates section in `shared/command-runtime.md`
  deps: A2 · satisfies: STATE-7, STATE-8, STATE-9
- C5 · done · `/retro`: verify vs spec + learning gate, write retro doc, produce batched extraction proposals. → `commands/retro.md` (extraction wired to `agents/extractor.md`, E1 now landed)
  deps: A6, E1 · satisfies: CMD-7, PATH-11

## Phase D — learning path commands (build-order step 5c)

- D1 · done · `/learn <concept>`: start/resume learning loop from learning.yaml; project-independent. → `commands/learn.md`
  deps: A6 · satisfies: CMD-8, CMD-10, PATH-12, PATH-6
- D2 · done · Learning stages behavior: ground Feynman gate, apply throwaway/no-ceremony, stretch harder-variant + spiral-back, consolidate recall + extract. → Stages section in `commands/learn.md`
  deps: D1 · satisfies: PATH-7, PATH-8, PATH-9, PATH-10
- D3 · done · `/park`: pause learning loop with a tracker entry. → `commands/park.md`
  deps: D1, A3 · satisfies: CMD-9
- D4 · done · No-vault degradation: SDLC skips extract with nudge; learning offers vault creation at consolidate. → `commands/retro.md` (VAULT-3) + `commands/learn.md` consolidate (VAULT-4)
  deps: B3 · satisfies: VAULT-3, VAULT-4

## Phase E — bridge + extractor (build-order steps 5d, 6)

- E1 · done · Extractor subagent: dedicated prompt + vault conventions, batched propose-and-approve, stub vs full note, fuzzy-match tracker keys, validate naming at propose, cannot touch product code. → `agents/extractor.md`
  deps: A1, A3 · satisfies: EXTRACT-1..EXTRACT-6, VAULT-7, VAULT-8, CONV-3, CONV-5
- E2 · done · Bridge learning→SDLC: graduate concept into feature with pre-filled learning_goals. → `shared/bridge.md` + wired into `commands/learn.md` consolidate
  deps: C2, D1 · satisfies: BRIDGE-1
- E3 · done · Bridge SDLC→learning: mid-build gap logged as `status: seen` candidate, surfaced at retro, non-interrupting. → `shared/bridge.md` + wired into `commands/build.md`, `commands/retro.md`
  deps: C3, C5 · satisfies: BRIDGE-2, BRIDGE-3
- E4 · done · Enforce conventions globally: kebab-case/singular/aliases, tracker read-modify-write, two-repos ask-before-commit. → `shared/conventions.md`
  deps: A1 · satisfies: CONV-1, CONV-6, STATE-5

## Phase F — dogfood (build-order step 7)

- F1 · done · Bump plugin.json 0.1.0 → 1.0.0 once all 9 commands + extractor are dogfood-verified.
  deps: all above · satisfies: (versioning rule, CLAUDE.md) · all 9 commands + extractor verified in scratch dogfood (SDLC + learning + brainstorm).
- F2 · doing · Dogfood on a real project — now: compass itself, building feature #2 checklist-review-gate (v1.1). Retro → v1.1 backlog.
  deps: F1 · satisfies: (dogfooding loop)

## Out of scope (v1) — no tasks

- OUT-1..OUT-5 (spaced-repetition, extra vaults, extra paths, non-md/yaml UI, tracker concurrency) — deliberately unbuilt.
