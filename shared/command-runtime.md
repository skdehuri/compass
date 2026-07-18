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

## Review gates (RVW-1..13, adr-005/006)

Where a stage **produces a reviewable artifact**, run a `review:<artifact>` gate **before** that
stage's approval gate (RVW-1). Reviewable artifacts and their checklists (`checklists/<artifact>.md`):
requirements, adr, tasks, retro, concept, case-study (RVW-13).

Running a `review:<artifact>` gate:

1. **Auto items** — evaluate each, report pass/fail (RVW-5). On failure: if the item is `auto:fix`,
   amend the artifact and report the change; if `auto:flag`, flag it for the human (RVW-6/7). The
   fix boundary is adr-006: fix only when deterministic, meaning-preserving, and diff-visible —
   otherwise flag (content loss and any choice always flag).
2. **Judgment items** — present each to the human with a recommendation where compass has one;
   never auto-decide (RVW-8/9).
3. **Amend & loop-back** — any amendment (auto-fix or human decision) is logged to `decisions_log`
   and re-runs the affected auto checks (RVW-10). If a decision reopens an earlier artifact, record
   an `open_questions` entry and route back to that stage (RVW-11).
4. **Pass condition** — the gate does not pass while any auto item is failing or any judgment item
   is undecided (RVW-12). Only then does the stage's approval gate run.
