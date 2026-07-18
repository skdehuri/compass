<!-- Plugin-enforced conventions every command and the extractor apply (E4).
     Referenced across commands + agents/extractor.md. Satisfies CONV-1, CONV-6, STATE-5
     (naming/ADR conventions CONV-2..5 are enforced where they apply: spec.md, extractor). -->

# Conventions (plugin-enforced)

## Naming (CONV-1)

- **lowercase-kebab-case everywhere**; **singular** preferred.
- **No abbreviations or acronyms in filenames** — spell-outs and acronyms live in frontmatter
  `aliases` instead (e.g. file `dependency-injection.md`, `aliases: [DI]`).
- ADRs: `adr-NNN-slug.md`, numbered **globally** across the project, **never renumbered** (CONV-2).

## Two repos, two histories (CONV-6)

The plugin/project repo and any vault are **separate repos with separate histories**.
**Never mix commits.** Always **ask before committing** to either.

## Tracker writes (STATE-5)

`.tracker.yaml` is written **only at retro/consolidate**, and each write is a single
**read-modify-write** — read the whole tracker, modify in memory, write it back once. No partial
or concurrent edits (v1 does not engineer concurrency beyond this rule — OUT-5).
