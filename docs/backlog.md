<!-- compass backlog — candidate work and known gaps. Not a spec; items graduate to
     docs/specs/<feature>/ via /brainstorm when picked up. -->

# compass — backlog

## Candidate features

- **Conditional diagram at the design stage.** Emit a Mermaid diagram
  (`docs/specs/<feature>/diagram.md`, text-in-markdown per OUT-4) alongside ADRs — but **only
  when a trigger fires**, not per-feature (mirrors VAULT-7's "at ~3+ members, not before"):
  2+ actors/lanes, or branching + loop-backs, or a state machine of ≥4 states. Otherwise ADRs
  alone are the design, with no mandatory-HLD creep. Budget: one diagram, ≤~15 nodes. Gets its
  own review checklist (`checklists/diagram.md`) when built.

- **Optional understanding-check controls (maybe later, not a commitment).** The captain-in-charge
  principle already lives in `shared/principles.md` and needs no machinery. *If* extra control is
  ever wanted, candidates are: predict-before-accept prompts on large or unfamiliar changes,
  `by-hand` tasks compass won't implement, and a drift count in `/compass` — all tunable and
  non-blocking. Only worth building if the principle alone proves insufficient in practice.

## Known gaps

- **Install confirmation is untested.** `/compass new`'s ask-before-install path is spec-verified
  only — none of the three shipped recipes (node/python/rust) carry an install step, so it has
  never actually run. Add or synthetically test an install-bearing recipe before trusting it.

- **Template budget comments.** Undecided whether generated artifacts should retain the
  `<!-- BUDGET… -->` comment from their template or strip it. Compass's own artifacts keep it.

- **Build granularity.** `/build` says "next task(s)" — plural, which lets several tasks land in
  one pass and collapses per-task evidence. Consider encouraging one at a time.
