<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences carries weight. -->

# ADR-007: `/compass-new` as a distinct command, offered from `/brainstorm`

- Status: superseded in part by ADR-011 — the command is now `/compass new`; the decision to keep project bootstrap distinct from project setup stands
- Date: 2026-07-18

## Context

`/brainstorm` ends by proposing requirements when no project directory exists yet. Someone must then create the directory, `git init`, add stack boilerplate, and run `/compass-init` — all real side effects (filesystem writes, possibly installs) distinct from `/brainstorm`'s exploratory, read-only conversation.

## Decision

Add **`/compass-new <name>`** as its own command. `/brainstorm` offers it at the handoff point (BOOT-1) instead of executing it inline. It runs the guided Q&A (BOOT-3/4), then scaffolds: directory → `git init` → minimal boilerplate → `/compass-init`, landing the feature's journal at `stage: requirements` (BOOT-7). Declining leaves `/brainstorm`'s existing behavior untouched (BOOT-2).

## Alternatives

- Fold scaffolding into `/brainstorm`'s ending — rejected: mixes exploratory discovery with execution; a discovery command shouldn't write to disk.
- Fold into `/compass-init` (trigger on empty dir) — rejected: `/compass-init` wires compass's own docs/config into an *existing* repo; stack boilerplate is a heavier, separate concern.

## Consequences

- Compass's command count grows from 9 to 10; `/compass-new` reuses `/compass-init` as its final step rather than duplicating its logic (idempotent scaffold, global registration).
- Later amended: neither command writes `CLAUDE.md` — see INIT-2. The "Claude setup" question resolves as *nothing* beyond the docs scaffold; that file stays the captain's.
- Any dependency-install step asks once, covering the whole automatic path — not per-package (BOOT-6; resolves the install-confirmation open question).
- `shared/command-runtime.md`'s preflight (INIT-3) does not apply to `/compass-new` — absence of a project is its trigger, not an error condition.
