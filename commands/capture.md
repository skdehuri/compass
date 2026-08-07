---
description: Capture something worth keeping — from any phase, without breaking flow. Queues it for the next extraction batch.
argument-hint: "<what to keep>"
---

# /capture <what to keep>

Grab an insight, a technique, or a gap the moment it surfaces — during brainstorming, spec, build,
learning, or a plain discussion (CMD-15). Apply `shared/command-runtime.md`.

**Default: capture a candidate, not a note.** One line, no interruption, no vault write. The real
note gets written at the next extraction batch, when the full picture is there (EXTRACT-1).

## Where the candidate goes

Whichever state file is at hand — do not create one for this:

1. A feature in flight → `open_questions`-style entry in its `docs/specs/<feature>/journal.yaml`
2. A learning round → its `docs/learning/<concept>/learning.yaml`
3. Neither → a `status: seen` entry straight in the vault `.tracker.yaml`, note `null`

Record what it is and one line of why it's worth keeping. Note the kind — concept, pattern, or gap
— so the extractor knows what to propose later.

## Promote it now

If the captain asks for the note itself — or **when no batch is coming**, as in a standalone
discussion with no feature — write it immediately instead. Use `templates/concept.md` or
`templates/pattern.md`, run it through the `reviewer` subagent, and update `.tracker.yaml`.

Say which happened in one line: queued, or written.

## No vault

Offer `/compass-vault-init <path>`. If declined, keep the candidate in the local state file and
say extraction is skipped (VAULT-3). Never block on a missing vault.
