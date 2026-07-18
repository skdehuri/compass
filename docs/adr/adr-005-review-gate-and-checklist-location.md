<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences carries weight. -->

# ADR-005: Review gate as a gate type, checklists as static files

- Status: accepted
- Date: 2026-07-18

## Context

SDLC and extraction stages generate docs (requirements, ADRs, tasks, retro, concept, case-study) that a human must review. A bare approval gate invites rubber-stamping and gives no guidance on what to check.

## Decision

Add a **review gate** as a new gate type `review:<artifact>` in the existing gate abstraction (`shared/command-runtime.md` + `paths/*-path.yaml`), run **before** a stage's approval gate. Back each reviewable artifact with a **static checklist file** in `checklists/<artifact>.md`, mirroring `templates/`. Each item is tagged `auto` or `judgment`.

## Alternatives

- Checklist embedded in each template — rejected: couples the checklist to the output artifact; must be stripped on generation.
- Checklist generated dynamically per run — rejected: non-deterministic and hard to trust or version.

## Consequences

- Checklists are versioned, reviewable files; a new reviewable artifact type = a new checklist file, no code change.
- The review gate reuses existing blocking-gate behavior (STATE-8): it won't pass while auto items fail or judgment items are undecided (RVW-12).
- The `auto`/`judgment` tag drives runtime routing — auto items evaluated by the agent, judgment items surfaced to the human (RVW-5, RVW-8).
- Checklists reference existing conventions (CONV-4 budgets, CONV-1/2 naming) rather than restating them (RVW-3), so rules live in one place.
- Budget: ≤7 items per checklist keeps the gate from becoming ceremony.
