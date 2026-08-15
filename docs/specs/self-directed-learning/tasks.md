<!-- Tasks for self-directed-learning. Each task: id, one-line intent, deps, satisfies (req IDs), status.
     Status: todo | doing | done. Ordered by build phase.
     Traceability: every requirement appears under at least one task's "satisfies".
     OUT-6..OUT-10 are exclusions and carry no task by design. -->

# Self-directed learning — tasks

## Phase A — schema and templates

- A1 · done · Extend `.tracker.yaml`: add `group` to concept entries, add `sessions` and `reviews` indexes; keep the status vocabulary and add no confidence field. → `schemas/tracker.yaml`
  deps: — · satisfies: STATE-10, STATE-11, STUDY-7, STUDY-8
- A2 · done · Author snippet and resource note templates with budgets, plus a review checklist for each. → `templates/`, `checklists/`
  deps: — · satisfies: DELIV-4, DELIV-6
- A3 · done · Record in the concept checklist that a gotcha is a section, never a separate note. → `checklists/concept.md`
  deps: A2 · satisfies: DELIV-5
- A4 · done · Move the any-tier model hint from `status` to `compass` and `review`. → `schemas/config.yaml`
  deps: — · satisfies: HINT-6

## Phase B — vault co-ownership

- B1 · done · Define the read-merge-write rule for every vault write, including the ban on restructuring content compass did not just author. → `shared/vault-writes.md`
  deps: A1 · satisfies: OWN-1, OWN-2, OWN-4
- B2 · done · Define the halt-and-present path for an unmergeable vault file, and how each command reports it. → `shared/vault-writes.md`
  deps: B1 · satisfies: OWN-3
- B3 · done · Lift fuzzy-matching against tracker keys out of the extractor so it runs on every vault write. → `shared/vault-writes.md`, `agents/extractor.md`
  deps: B1 · satisfies: STUDY-16

## Phase C — the front door

- C1a · done · `/compass` routing: read arguments and environment, take exactly one branch; first-run config and project registration. → `commands/compass.md`
  deps: A4, B1 · satisfies: CMD-16
- C1b · done · `/compass vault <path>`: scaffold a vault, and the offer-a-vault path from any command that would write to one. → `commands/compass.md`
  deps: C1a, A1 · satisfies: CMD-18, VAULT-9
- C1c · done · `/compass new <name>`: bootstrap a project — guided setup, scaffold, then registration. → `commands/compass.md`
  deps: C1a · satisfies: CMD-18
- C2 · done · `/compass` survey mode: whole-vault report and `<subject>` scoped report, extent never percentage, subject map rendered on demand and as a MOC. → `commands/compass.md`
  deps: C1a, A1 · satisfies: CMD-16, STUDY-10, STUDY-11
- C3 · done · Derive parked-loop reporting from `learning.yaml` step plus last-touched date. → `commands/compass.md`
  deps: C2 · satisfies: CMD-19

## Phase D — capture and review

- D1 · done · `/capture` writes the note immediately outside a feature or round, and runs no review gate. → `commands/capture.md`
  deps: B1, B3 · satisfies: STUDY-1, STUDY-2, STUDY-17, EXTRACT-7
- D2 · todo · Honour an explicit destination or note type instead of re-deriving the filing. → `commands/capture.md`
  deps: D1 · satisfies: STUDY-3
- D3 · todo · Update an existing note rather than creating a duplicate when captured material matches one. → `commands/capture.md`
  deps: D1, B3 · satisfies: STUDY-4
- D4 · todo · Record the external source on the note and mark compass-supplied material distinctly from the captain's. → `commands/capture.md`, `templates/concept.md`
  deps: D1, A2 · satisfies: STUDY-5, STUDY-6
- D5 · todo · `/review [subject]`: surface stale and unpracticed concepts, test recall from vault material only, update status and last-touched, run the deferred review gate over recent notes. → `commands/review.md`
  deps: A1, C2 · satisfies: CMD-17, STUDY-12, STUDY-13, STUDY-14, STUDY-17
- D6 · todo · Record reported study time and topics as a tracker session entry. → `commands/review.md`
  deps: A1, D5 · satisfies: STUDY-15

## Phase E — withdrawals and cleanup

- E1 · todo · Delete `/compass-init`, `/compass-new`, `/compass-vault-init`, `/status`, `/park`; bump `plugin.json` to 2.0.0. → `commands/`, `.claude-plugin/plugin.json`
  deps: C1a, C1b, C1c, C2, C3 · satisfies: CMD-21
- E2 · todo · Rewrite every reference to a withdrawn command in `shared/command-runtime.md`, `commands/capture.md`, `commands/learn.md`, `schemas/tracker.yaml`, `docs/backlog.md`, and the README command table. → repo-wide
  deps: E1 · satisfies: CMD-21
- E3 · todo · Document the naming rule — one namespaced front door, every other command a bare verb. → `shared/conventions.md`
  deps: E1 · satisfies: CMD-20
- E4 · todo · `/learn` seeds tracker entries carrying no note instead of creating a roadmap artifact. → `commands/learn.md`
  deps: A1 · satisfies: STUDY-9
- E5 · todo · State in the extractor prompt that it runs only at retro and consolidate, and that capture never invokes it. → `agents/extractor.md`
  deps: B3, D1 · satisfies: STUDY-18
