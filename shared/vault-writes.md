<!-- Shared rule for every write into a vault. Command and agent files reference this instead
     of repeating it. Satisfies B1 (OWN-1, OWN-2, OWN-4). Rationale: adr-009. -->

# Vault writes — shared behavior

## Compass is not the only writer (OWN-1)

Vault files are **co-edited**. The captain edits notes in Obsidian, by hand, and between compass
sessions. Compass's own last write is not evidence of what a file contains now (adr-009).

This governs every file under a registered vault — concept, pattern, snippet, resource, and
case-study notes, MOCs, and `.tracker.yaml`. It does **not** govern project artifacts under
`docs/`, which compass does own.

## Read, merge, write (OWN-2)

Every vault write is three steps, in order:

1. **Read** the file as it is on disk now — not from memory, not from earlier in the session.
2. **Merge** the change into that content.
3. **Write** once.

The read is not an optimization to skip when compass "already knows" the file. Content read early
in a session may be stale by the time it is written: a command that read `.tracker.yaml` at its
start reads it again before updating it.

For `.tracker.yaml` this is the single read-modify-write STATE-11 already requires. The rule here
extends it to notes.

## Leave alone what you did not just write (OWN-4)

When updating a note, **add to it; do not restructure it.**

- Preserve the captain's wording, headings, and section order, even where a template would prefer otherwise.
- Never normalize a note into template shape as a side effect of an unrelated update.
- Do not renumber, re-sort, or reflow content that was already there.

**Template budgets (CONV-4) apply at authoring time, not as ongoing enforcement.** A note the
captain has grown past its budget is not a defect to silently trim — surface it at review
(STUDY-17) if it matters at all.

## Recovery

The vault is its own git repo (CONV-6). Where two writers disagree, that history is the recovery
path — which is why compass asks before committing to a vault rather than committing as it writes.

## Name before you write (STUDY-16)

Before creating any vault note or tracker entry, match the proposed name against what the tracker
already holds. Fragmentation happens at write time, not at review time — `generator`,
`generators`, and `python-generator` become three notes in a single reading session otherwise.

Normalize first (CONV-1): lowercase, kebab-case, singular. Then compare against:

- existing tracker keys in `concepts`, `patterns`, `snippets`, and `resources`;
- the `aliases` frontmatter of existing notes;
- keys in the same `domain`, which are far likelier to be the same idea than a cross-domain hit.

On a match, **update the existing entry**; do not mint a new key. Where two candidates match about
equally well, say so and let the captain pick — a wrong merge is harder to undo than a duplicate.

This applies to every vault write. The extractor inherits it rather than owning it (EXTRACT-5).

## Merge conservatively before considering a halt (OWN-3)

Most divergence is **not** lossy. Resolve these in place, without stopping, and say what happened
in the command's report:

- **A section was renamed or removed** — append the change as a new section at the end rather than
  hunting for where it used to go.
- **The note moved or was renamed** — re-find it by its frontmatter `name`, use it, and repoint the
  tracker's `note` path.
- **A tracker entry was hand-edited** — the captain's value stands. Compass updates only what its
  own change requires (typically `last_touched`) and leaves the rest.

Stopping on any of these would push vault maintenance back onto the captain, which is the work
compass exists to absorb.

## When a merge is not safe (OWN-3)

Halt only where compass cannot establish **what the note is**, or would write something **false**:

- frontmatter no longer parses, so the note's identity cannot be established;
- the note already states something the change contradicts.

On either, compass **abandons that file's write entirely** — never a partial write, never a
best-guess reconciliation (OUT-8) — and presents:

1. the file path,
2. what compass intended to write,
3. what it found instead,
4. the options it can see.

The captain chooses. Compass does not pick one and report it afterwards.

## Scope of the stop

The stop is **per file, not per command.** A command writing several notes completes every write
that merges cleanly, collects the conflicts, and presents them together at the end — one note in
conflict does not discard the session's other work.

The command reports what was written, what was merged conservatively, and what was held back, and
finishes with the vault in a state the captain can act on. Nothing is left half-written.
