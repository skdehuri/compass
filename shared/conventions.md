<!-- Plugin-enforced conventions every command and the extractor apply (E4).
     Referenced across commands + agents/extractor.md. Satisfies CONV-1, CONV-6, STATE-5
     (naming/ADR conventions CONV-2..5 are enforced where they apply: spec.md, extractor). -->

# Conventions (plugin-enforced)

**Scope: these govern compass's own generated artifacts only** — journal, requirements, ADRs,
tasks, retro, and vault notes. The project's code and documentation follow the project's own
conventions, which always win (`shared/principles.md` §6). Compass never rewrites existing
project files to match these.

## Naming (CONV-1)

- **lowercase-kebab-case everywhere**; **singular** preferred.
- **No abbreviations or acronyms in filenames** — spell-outs and acronyms live in frontmatter
  `aliases` instead (e.g. file `dependency-injection.md`, `aliases: [DI]`).
- ADRs: `adr-NNN-slug.md`, numbered **globally** across the project, **never renumbered** (CONV-2).

## Artifacts stand alone (CONV-5, extended to all docs)

De-contextualization applies to **every generated artifact**, not only vault notes: no session
references ("as discussed", "per this conversation", "the user asked"), no narrative of how the
doc came to be, no context addressed to an audience of one. Discussion context belongs in
`journal.yaml` (`decisions_log` / `open_questions`) — never in the artifact. Test: the doc reads
the same to someone who wasn't in the room. Detection is mechanical, but removal is content loss —
so review checklists carry this as `auto:flag`, never `auto:fix` (adr-006).

## Command naming (CMD-20)

**One namespaced command, everything else a bare verb.** `/compass` is the front door — setup,
survey, and the `new` and `vault` subcommands live behind it. Every other command is named for what
it does: `/learn`, `/capture`, `/review`, `/feature`, `/fix`, `/spec`, `/build`, `/retro`,
`/brainstorm`.

New commands take a bare verb or an argument to `/compass`; they do not take a `compass-` prefix.
Three near-identical prefixed names is what this rule exists to prevent (adr-011).

## Doc budgets (CONV-4)

Hard limits, not targets. Fill the slots; do not freewrite.

| Artifact | Budget |
|---|---|
| requirements | EARS bullets only, no prose |
| ADR | ≤1 page — context/decision/alternatives 1–2 lines each |
| tasks | one line per task, plus its deps and satisfies |
| journal `decisions_log` | ≤20 words per entry; big decisions point at an ADR |
| retro | ½ page, bullets |
| concept | ½ page · pattern ½ page · case study 1 page · MOC links + 1 line each |
| snippet | ¼ page · resource ¼ page |

If an entry needs a paragraph, it belongs in an ADR, not in the state file. A document nobody
finishes reading has failed regardless of how complete it is.

## Two repos, two histories (CONV-6)

The plugin/project repo and any vault are **separate repos with separate histories**.
**Never mix commits.** Always **ask before committing** to either.

## Tracker writes (STATE-11)

`.tracker.yaml` is written at **retro, consolidate, immediate capture, and review**, and each
write is a single **read-modify-write** — read the whole tracker, modify in memory, write it
back once. No partial
or concurrent edits (v1 does not engineer concurrency beyond this rule — OUT-5).
