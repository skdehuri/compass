<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences = the bulk. -->

# ADR-011: One namespaced front door; five commands withdrawn

- Status: accepted
- Date: 2026-08-15

## Context

v1 shipped thirteen commands, four of which (`/compass-init`, `/compass-new`, `/compass-vault-init`, `/status`) are variations on "set up or survey my compass world" and carry three confusingly similar names. Adding self-directed study threatened to make it fifteen.

## Decision

Collapse those four into `/compass [subject]`, with `new` and `vault` as argument forms. Withdraw `/park`. Add `/review`. Namespace only the front door and name every other command as a bare verb.

## Alternatives

- Add `/compass` and keep the four as aliases — rejected: the naming confusion is the problem, and aliases preserve it indefinitely for a single-user plugin.
- Keep `/park` — rejected: CMD-10 already argues resume is inherent from state; pausing is its mirror, and a stale `learning.yaml` step is a parked loop.

## Consequences

- The surface shrinks from thirteen to ten while gaining the whole knowledge-vault feature set.
- This is a breaking change. `/compass-init`, `/compass-new`, `/compass-vault-init`, `/status`, and `/park` stop existing, so the plugin goes to 2.0.0 rather than 1.2.0.
- Internal references must be rewritten: `command-runtime.md`, `capture.md`, `learn.md`, `compass-init.md`, `park.md`, `schemas/tracker.yaml`, `docs/backlog.md`, and the README command table all name the withdrawn commands.
- `/compass` becomes context-sensitive — it must decide from the environment whether to set up, bootstrap, scaffold, survey, or scope to a subject. That is more branching in one command than any current command carries, and it is the main risk this decision takes on.
- Parked-loop reporting becomes derived rather than stored, so it can be wrong in a way an explicit flag could not: a loop the captain considers finished still reads as parked until it reaches consolidate.
- `/brainstorm`, `/fix`, `/feature`, `/spec`, `/build`, and `/retro` are untouched; the SDLC side keeps its explicit stage verbs.
