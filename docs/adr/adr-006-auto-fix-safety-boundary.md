<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences carries weight. -->

# ADR-006: The auto-fix safety boundary

- Status: accepted
- Date: 2026-07-18

## Context

RVW-6/RVW-7 split `auto` checklist items into those the agent may fix silently and those it must only flag. Without a crisp rule, the agent could silently change a doc's meaning under the guise of a "fix" — the exact failure a review gate exists to prevent.

## Decision

A fix is **auto-applicable only if it is deterministic, meaning-preserving, and visible in the artifact diff.** Everything else **flags** for the human. In particular, **content loss always flags** (e.g. trimming an over-budget doc — the human chooses what to cut), and **any choice among alternatives always flags** (e.g. resolving a naming collision).

## Alternatives

- Auto-fix everything, let the human review the diff — rejected: meaning drift slips past a tired reviewer; defeats the gate.
- Flag everything, never auto-fix — rejected: buries the human in mechanical nits (punctuation, casing) that carry no judgment.

## Consequences

- Each `auto` checklist item declares a fix policy: `fix: auto` or `fix: flag`.
- Auto examples: normalize frontmatter casing to kebab-case, fix EARS punctuation, add a missing frontmatter key skeleton.
- Flag examples: over-budget length (content loss), naming collisions (a choice), rewriting a requirement's wording (meaning change).
- After any amend — auto-fix or human decision — the affected auto checks re-run (RVW-10), so a fix can't leave the artifact in a new failing state unnoticed.
- The boundary is conservative by design: when unsure whether a fix preserves meaning, treat it as `flag`.
