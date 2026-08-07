<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences = the bulk. -->

# ADR-004: Extraction as a batched propose-and-approve subagent

- Status: accepted
- Date: 2026-07-18

## Context

Knowledge must flow from finished work into the vault without derailing the build and without polluting the vault with duplicate or badly-named notes. Extraction touches vault conventions and fuzzy-matching that differ sharply from build/spec reasoning.

## Decision

Run extraction as a dedicated subagent with its own prompt and vault conventions, invoked as a single propose-and-approve batch at retro (SDLC) or consolidate (learning) — one approval point. First occurrence → propose a stub; recurrence across 2+ projects → propose a full concept note. The subagent fuzzy-matches proposals against existing tracker keys and cannot modify product code.

## Alternatives

- Inline extraction during build/retro by the main agent — rejected: interrupts flow, and mixes vault conventions into unrelated reasoning.
- A standalone `/extract` command — rejected: extraction has no meaningful trigger outside retro/consolidate; a separate command invites drift and stale runs.

## Consequences

- The extraction batch is always the tail of retro/consolidate; there is no `/extract` command (CMD-11).
- Later amended: `/capture` (CMD-15) records a single item from any phase, and the captain may promote it to a note immediately. The batch discipline is unchanged — one item is not a batch run.
- The subagent needs read access to the feature's journal + vault tracker, and write access only to vault proposals — never product code (EXTRACT-6).
- Naming is validated at propose time (CONV-3); fuzzy-matching against `.tracker.yaml` keys prevents fragmentation (EXTRACT-5).
- `.tracker.yaml` is written only at retro/consolidate as one read-modify-write (STATE-5), aligning tracker updates with the approval batch.
