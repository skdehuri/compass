<!-- compass backlog — candidate features and deferred findings beyond the current work.
     Not a spec; items graduate to docs/specs/<feature>/ via /brainstorm when picked up. -->

# compass — backlog

## Candidate features

- **Feature #3 — conditional diagram at the design stage.** Emit a Mermaid diagram
  (`docs/specs/<feature>/diagram.md`, text-in-markdown per OUT-4) alongside ADRs — but **only
  when a trigger fires**, not per-feature (mirrors VAULT-7's "at ~3+ members, not before"):
  2+ actors/lanes, or branching + loop-backs, or a state machine of ≥4 states. Otherwise ADRs
  alone are the design (no mandatory-HLD creep). Budget: one diagram, ≤~15 nodes. Gets its own
  review checklist (`checklists/diagram.md`) when built. Evidence for the trigger rule: wc-lite
  would gain nothing from a diagram; checklist-review-gate's flow (2 actors, 2 loop-backs)
  genuinely needed one.

- **Feature #4 — project-bootstrap (in discovery).** After `/brainstorm`, when no existing
  project directory is found, offer automatic bootstrap (guided Q&A on language/framework/git,
  then scaffold dir + git init + minimal boilerplate + `/compass-init`) or manual (today's
  behavior). See `docs/specs/project-bootstrap/`.

- **Optional understanding-check controls (maybe later, not a commitment).** The captain-in-charge
  principle already lives in `shared/principles.md` and needs no machinery. *If* extra control is
  ever wanted, candidates are: predict-before-accept prompts on large or unfamiliar changes,
  `by-hand` tasks compass won't implement, and a drift count in `/status` — all tunable and
  non-blocking. Only worth building if the principle alone proves insufficient in practice.

## Deferred findings (from feature #4 dogfood)

- **BOOT-6 gap** — the install-confirmation path is spec-verified only; none of the three
  shipped recipes (node/python/rust) carry an install step, so it's never actually exercised.
  Add or synthetically test an install-bearing recipe before trusting it in production.

## Deferred findings (from v1 dogfood)

- **F-2** — should generated artifacts retain the template budget HTML comment, or strip it?
  (compass's own artifacts kept it; wc-lite dropped it.)
- **F-3** — should `/build` encourage one-task-at-a-time so per-task evidence stays granular?
  (plural "next task(s)" let the dogfood build 4 tasks at once.)
