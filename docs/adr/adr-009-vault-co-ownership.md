<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences = the bulk. -->

# ADR-009: The vault is co-owned, not compass-owned

- Status: accepted
- Date: 2026-08-15

## Context

Until now every vault write originated in compass, at retro or consolidate, so compass could treat its own last write as the current state of a file. Self-directed study breaks that: the captain edits notes in Obsidian, by hand, and between compass sessions.

## Decision

Treat every vault file as co-edited. Compass re-reads before writing, merges into current content, stops on unmergeable divergence rather than resolving it, and never restructures content it did not write in the same operation.

## Alternatives

- Compass owns the vault, external edits are overwritten — rejected: silently destroys the captain's work, and Obsidian is the stated reading and editing surface.
- Lock files or a write journal — rejected: OUT-5 already caps concurrency work at read-modify-write; a single human with one editor does not need locking.

## Consequences

- Every vault write becomes read-merge-write, not write. The read is not an optimization that can be skipped when compass "knows" the content.
- Compass cannot cache tracker or note state across turns and trust it. State read early in a session may be stale by the time it is written.
- Conflicts surface to the captain instead of being auto-resolved, which means a command can now halt on a vault file rather than completing — commands must handle that path.
- Notes stay human-editable in shape: compass may not normalize headings, reorder sections, or rewrite prose it did not just author, even where a template would prefer otherwise. Template budgets (CONV-4) apply at authoring time, not as ongoing enforcement.
- The same rule governs the tracker, so STATE-5's read-modify-write requirement is now a floor rather than the whole story.
- Git in the vault becomes meaningful as recovery rather than decoration, since two writers can now disagree.
