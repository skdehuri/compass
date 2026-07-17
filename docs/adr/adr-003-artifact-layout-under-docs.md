<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences = the bulk. -->

# ADR-003: All feature artifacts under docs/, none under repo .claude/

- Status: accepted
- Date: 2026-07-18

## Context

Compass writes per-feature state and artifacts (journal, requirements, tasks, retro, ADRs) into each host project. These could live under `.claude/` (tool-adjacent, hidden) or under `docs/` (human-facing, versioned like any documentation).

## Decision

Keep all feature artifacts under `docs/`: per-feature files at `docs/specs/<feature>/` (`journal.yaml`, `requirements.md`, `tasks.md`, `retro.md`); ADRs project-wide at `docs/adr/adr-NNN-slug.md`. The repo's `.claude/` holds no feature state.

## Alternatives

- State under `.claude/` — rejected: hides project documentation from humans and tooling, conflates plugin config with project artifacts.
- Split (state in `.claude/`, prose in `docs/`) — rejected: two homes for one feature's story; harder to review and to resume from.

## Consequences

- Artifacts are ordinary reviewable docs; `docs/` stays open for other categories (`guides/`, `api/`).
- ADRs are numbered globally per project and never renumbered (CONV-2), so `docs/adr/` is append-only.
- `/compass-init` creates `docs/specs/` and `docs/adr/` (INIT-1); resume reads `docs/specs/<feature>/journal.yaml`.
- Transient learning round state (`learning.yaml`) also lives under `docs/learning/<concept>/` when inside a project, mirroring this layout while staying out of the vault (STATE-3).
