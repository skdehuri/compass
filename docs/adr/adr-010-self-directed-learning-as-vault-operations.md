<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences = the bulk. -->

# ADR-010: Self-directed study is vault operations, not a third path

- Status: accepted
- Date: 2026-08-15

## Context

The learning path (ADR-002) assumes compass drives: it frames, teaches, gates on explain-back, and writes the vault at consolidate. Studying from one's own sources inverts that — the captain chooses the material and the order, and notes should land as they are read.

## Decision

Model self-directed study as operations on the vault (capture, review, survey) rather than as a path with stages and a state file. The verb the captain types is the mode; nothing records which mode a subject is in.

## Alternatives

- A third path with its own stages — rejected: there is no progression to walk. Reading is not a sequence compass can hold state about, so the state file would stay empty.
- A flag on the learning path — rejected: ADR-002 rejected the same shape for the same reason, and it would force a per-subject mode choice the captain does not want to make.

## Consequences

- Guided and self-directed study interleave freely at zero cost, because switching is choosing a different command rather than changing state. Scenarios where the captain follows a compass-proposed map, wanders off it, or writes their own map are the same code path.
- Nothing in the vault records provenance of mode, so a note cannot be "off-map": writing a note is how a concept joins the map.
- The roadmap disappears as an artifact. A subject's map is tracker entries grouped by `group`, rendered on demand — which removes the duplication that arises when a roadmap list and a topic list both name the same concept.
- Progress cannot be a percentage, because the denominator grows as the captain discovers the subject. Extent is reported instead (STUDY-10).
- `/learn` loses its roadmap-creation responsibility and instead seeds tracker entries with no note — the same write `/capture` makes, minus the note.
- PATH-2's pluggability is not exercised here, and stays available for a genuine third path later.
