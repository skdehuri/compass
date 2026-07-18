<!-- Shared runtime behavior every compass command applies. Command files reference this
     instead of repeating it. Satisfies B2 (INIT-3) and B5 (HINT-2..5). -->

# Command runtime — shared behavior

## Preflight: uninitialized repo (INIT-3)

Before any project-scoped command does its work, check for `docs/specs/` at the project root.
If absent, compass is not initialized here: offer to run `/compass-init`, and stop. **Never error**
on an uninitialized repo. (Exceptions: `/compass-init` itself, and `/compass-vault-init` which
targets a vault path, not the project.)

## Model-hint tips (HINT-1..5)

Hints are **capability tiers, not model names** (HINT-1): `strong | mid | any`.

- **strong** — brainstorm, requirements, design, retro, extract, ground, stretch, and any
  task flagged risky (HINT-3).
- **mid** — routine build and apply tasks (HINT-4).
- **any** — status (HINT-5).

When the active model's tier does not match the current stage's hinted tier, surface a **one-line
tip** suggesting the stronger tier — **at most once per session**, and **never auto-switch** the
model (HINT-2). The tip is advisory; proceed regardless of whether the user switches.

Tier definitions live in `schemas/config.yaml` under `model_hints`.

## Gates & open questions (STATE-6..9)

Every `open_questions` entry is `{q, raised_at, blocking, resolved}` (STATE-6). Any stage may
append one (STATE-7) — when something is ambiguous, record it here rather than deciding silently.

At any **approval gate** (see `paths/*-path.yaml`), before advancing:

- **Block on unresolved blockers.** If any open question for this feature has `blocking: true`
  and `resolved: null`, the gate does not pass — surface it and stop until it's resolved (STATE-8).
- Non-blocking open questions (`blocking: false`) do **not** hold the gate; carry them forward.
- **Keep resolutions.** When an open question is resolved, set `resolved` to the resolution text
  and retain the entry as a micro-decision record — never delete it (STATE-9).
