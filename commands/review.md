---
description: Revise what you've learned — what's gone stale, what you can still explain, what needs another pass.
argument-hint: "[subject]"
---

# /review [subject]

Test and refresh what is already in the vault (CMD-17). Apply `shared/command-runtime.md`, and
`shared/vault-writes.md` for every write. Scoped to one `domain` where a subject is given, the
whole vault otherwise.

## What it surfaces (STUDY-14)

- **Stale** — notes untouched longest, measured **relative to the rest of the vault**. There is no
  threshold and no schedule (OUT-1); "stale" means old compared to its neighbours, not overdue.
- **Thin** — concepts sitting at `seen` or `practicing` that have not moved in a while.

Map entries with no note are **not** review candidates. There is nothing to recall from a concept
that was only ever named (STUDY-8); those belong to `/learn` or `/capture`, not here.

## Recall comes from the vault (STUDY-12)

Questions are built from the notes themselves — their Gist, Mental model, and Gotchas sections.
Never quiz on material the vault does not contain: a question the captain's own notes cannot answer
tests the model, not the captain, and its answer is unverifiable against anything they wrote.

Where a note carries a `source`, offer it. Sending the captain back to the original beats sending
them back to their paraphrase of it.

## Recording the outcome (STUDY-13)

One read-modify-write on `.tracker.yaml` (STATE-11), appending to `reviews:` and updating the
concepts touched:

| Result | Effect on `status` |
|---|---|
| `good` | may rise one step |
| `shaky` | holds |
| `forgotten` | falls one step, never below `seen` |

`last_touched` is stamped on every concept reviewed, which is what keeps staleness honest — a
concept reviewed today stops surfacing tomorrow.

Never raise a status the captain lowered by hand; theirs stands (`shared/vault-writes.md`).

## Study sessions (STUDY-15)

Where the captain reports time and topics — "45 minutes on generators and iterators" — append a
`sessions:` entry carrying date, minutes, the concepts covered, and a one-line summary, and stamp
`last_touched` on those concepts. This is a report of what happened, not a timer compass runs.

## The deferred review gate (STUDY-17)

Capture writes without a review gate so it does not interrupt reading. The gate runs **here**,
over notes written since the last review: evaluate each note's checklist
(`checklists/<type>.md`), fix safe `auto` items and flag unsafe ones per adr-006, and present
`judgment` items with a recommendation — the captain decides (REVIEW-6).

This is the only quality pass those notes get, so it is not optional; it is merely moved off the
hot path.

## No vault

Nothing to review. Offer `/compass vault <path>` (VAULT-9) and stop.
