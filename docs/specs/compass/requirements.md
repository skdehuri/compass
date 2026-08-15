<!-- Budget: EARS bullets only. No prose paragraphs. One requirement per bullet.
     EARS forms: ubiquitous "shall"; event "When…, shall"; state "While…, shall";
     unwanted "If…, then shall"; optional "Where…, shall". System = compass.
     Ambiguities -> open_questions in journal.yaml, not decided here. -->

# Compass — requirements (EARS)

## Paths & stages

- PATH-1: Compass shall provide two peer paths — SDLC and learning — each defined as stage definitions plus a state schema.
- PATH-2: Compass shall treat paths as pluggable, adding new paths without modifying existing path definitions.
- PATH-3: The SDLC path shall sequence stages discovery → requirements → design → tasks → build → verify → deploy → retro+extract.
- PATH-4: Where the SDLC design stage runs, compass shall produce ADRs only and shall not produce separate HLD or LLD documents.
- PATH-5: The learning path shall sequence stages frame → ground → apply → stretch → consolidate.
- PATH-6: When the learning frame stage runs, compass shall capture exit criteria and a round budget.
- PATH-7: When the learning ground stage runs, compass shall require a Feynman explain-back before advancing.
- PATH-8: When the learning apply stage runs, compass shall use throwaway code with no SDLC ceremony.
- PATH-9: When the learning stretch stage runs, compass shall offer a harder variant and shall allow spiralling back to ground.
- PATH-10: When the learning consolidate stage runs, compass shall perform a recall check and shall run extraction.
- PATH-11: While an SDLC feature carries learning_goals, compass shall enforce a learning gate at verify requiring a quiz or explain-back before the stage passes.
- PATH-12: The learning path shall operate independently of any project.
- PATH-13: Where work carries no decision worth recording, compass shall allow entry at the build stage and shall not require requirements, ADRs, or tasks.
- PATH-14: When such work grows to need a design decision, compass shall move the stage back and resume the full path without losing journal state.
- PATH-15: Compass shall take the entry stage from the command the captain chose and shall not classify work as small or large on its own.
- PATH-16: Compass shall record the declared work type in journal.yaml.

## Bridge (bidirectional)

- BRIDGE-1: When the user graduates a learning concept into a feature, compass shall start an SDLC feature with learning_goals pre-filled from that concept.
- BRIDGE-2: When a knowledge gap is identified mid-build, compass shall log it as a `status: seen` candidate without interrupting the build flow.
- BRIDGE-3: When an SDLC feature reaches retro, compass shall surface the accumulated `seen` candidates from that feature.
- BRIDGE-4: Compass shall allow capturing a candidate from any phase, recording it in whichever state file is at hand or in the vault tracker when none exists, without interrupting the work.
- BRIDGE-5: Where the captain asks for a captured item to be written now, or where no extraction batch is coming, compass shall write the note immediately rather than deferring it.

## Vaults & tracker

- VAULT-1: Compass shall treat a vault as a generic unit of path, tracker, extraction rules, and templates, registered in global config.
- VAULT-2: Compass shall ship exactly one vault in v1 — the learning vault.
- VAULT-3: Where no vault is registered, compass shall run the SDLC path fully and shall skip extraction with a one-line nudge.
- VAULT-4: Where no vault is registered and the learning path reaches consolidate, compass shall offer to create a vault.
- VAULT-5: Compass shall create trackers lazily on first write and shall never require a tracker as a prerequisite.
- VAULT-6: Compass shall store vault notes in shallow folders (`concepts/<domain>/`, `case-studies/`) and shall represent hierarchy in metadata (`parents`, `siblings`) rather than folder depth.
- VAULT-7: When a vault branch reaches approximately three or more members, compass shall create a MOC index note for that branch, and not before.
- VAULT-8: When extraction runs, compass shall decompose a feature into concept atoms and shall treat a feature as evidence about concepts, never as a concept itself.

## Extraction

- EXTRACT-1: Compass shall batch extraction as a single propose-and-approve step at retro or consolidate, except where the captain promotes a captured item directly.
- EXTRACT-2: When a concept recurs across two or more projects, compass shall propose a full concept note.
- EXTRACT-3: When a concept occurs for the first time, compass shall propose a stub only.
- EXTRACT-4: Compass shall run extraction as a dedicated subagent with its own prompt and vault conventions.
- EXTRACT-5: When proposing extractions, the extractor shall fuzzy-match against existing tracker keys to prevent naming fragmentation.
- EXTRACT-6: The extractor shall not modify product code.

## State files

- STATE-1: Compass shall maintain per feature a `journal.yaml` at `docs/specs/<feature>/` holding entry_path, stage, artifact paths, current and completed tasks, decisions_log, learning_goals, open_questions, and next_action.
- STATE-1b: Compass shall keep all feature artifacts under `docs/` — per-feature files (`journal.yaml`, `requirements.md`, `tasks.md`, `retro.md`) at `docs/specs/<feature>/`, and ADRs project-wide at `docs/adr/adr-NNN-slug.md` — and shall keep no feature state under the repo's `.claude/`.
- STATE-2: When recording a decision in journal.yaml, compass shall reference an ADR for a big decision and record a one-line entry for a small decision.
- STATE-3: Compass shall maintain per concept round a `learning.yaml` at `docs/learning/<concept>/` (when run inside a project) holding concept, round, step, exit criteria, round budget, stretch levels remaining, and open_questions, and shall keep this transient round state out of the vault.
- STATE-4: Compass shall maintain in the vault a `.tracker.yaml` holding per-concept status (seen|practicing|comfortable|stale), parents, siblings, seen_in, last_touched, and note path, plus a case_studies index.
- STATE-5: Compass shall write `.tracker.yaml` only at retro or consolidate, and shall perform each write as a single read-modify-write.
- STATE-6: Compass shall represent every open_questions entry as `{q, raised_at, blocking, resolved}` in both state files.
- STATE-7: Compass shall allow any stage to append an open_questions entry.
- STATE-8: If an open_questions entry has `blocking: true`, then compass shall block the gate until it is resolved.
- STATE-9: When an open_questions entry is resolved, compass shall retain it as a micro-decision record.

## Config & init

- CONFIG-1: Compass shall maintain a global config at `~/.claude/compass/config.yaml` holding a vaults registry, a projects registry, and model_hints.
- CONFIG-2: When compass runs for the first time ever, compass shall ask for the vault path once.
- INIT-1: When `/compass-init` runs, compass shall create `docs/specs/` and `docs/adr/` and register the project in the global registry.
- INIT-2: Compass shall not write to a project's `CLAUDE.md`, and shall locate feature state by reading `docs/specs/*/journal.yaml` instead.
- INIT-3: If a command runs in an uninitialized repo, then compass shall offer to initialize and shall not error.
- INIT-4: When `/compass-init` runs, compass shall read the project's existing rules, style configs, and documentation layout before writing anything, and shall report what it found.
- INIT-5: Compass shall not modify or override a project's existing rules or conventions.
- INIT-6: Where the project already has a home for decisions or specs, compass shall adopt that location rather than creating its own.
- CONV-7: Compass conventions shall govern only compass-generated artifacts; the project's own code and documentation shall follow the project's conventions.

## Commands

<!-- CMD-1, CMD-2, CMD-3, CMD-9 and CMD-14 are withdrawn by CMD-21
     (docs/specs/self-directed-learning/requirements.md, adr-011). Retained as written;
     feature #1's record is not rewritten. -->

- CMD-1: Compass shall provide `/compass-init` performing per-project setup and global registration.
- CMD-2: Compass shall provide `/compass-vault-init <path>` scaffolding a vault (folders, tracker, README-MOC, git init).
- CMD-3: Compass shall provide `/status` reporting active features and stages, learning horizon, stale concepts, parked items, and open questions.
- CMD-4: Compass shall provide `/brainstorm <idea>` running discovery and ending by proposing requirements.
- CMD-5: Compass shall provide `/spec <feature>` running requirements → ADRs → tasks with an approval gate between each stage, reading the current stage from journal.yaml.
- CMD-6: Compass shall provide `/build` executing the next task(s), showing evidence, and updating state.
- CMD-7: Compass shall provide `/retro` verifying against spec, running the learning gate, writing a retro doc, and producing batched extraction proposals.
- CMD-8: Compass shall provide `/learn <concept>` starting or resuming a learning loop from learning.yaml.
- CMD-9: Compass shall provide `/park` pausing a learning loop with a tracker entry.
- CMD-10: Compass shall not provide a standalone `/resume` command, and build and learn shall resume inherently from state.
- CMD-11: Compass shall not provide a standalone `/extract` command, and the extraction batch shall run only as the tail of retro or consolidate. Capturing or promoting a single item (CMD-15) is not a batch run.
- CMD-12: Compass shall provide `/feature <name>` starting work that carries a decision worth recording, entering the path at discovery.
- CMD-13: Compass shall provide `/fix <description>` starting work that carries no such decision, entering the path at build.
- CMD-14: Compass shall provide `/compass-new <name>` bootstrapping a new project — guided setup, then directory, git, boilerplate, and per-project setup.
- CMD-15: Compass shall provide `/capture <thing>` recording something worth keeping from any phase, without interrupting the work in progress.

## Review gates

- REVIEW-1: Where a stage produces a reviewable artifact, compass shall run a review gate on that artifact before that stage's approval gate.
- REVIEW-2: Compass shall back each reviewable artifact type with a checklist of at most seven items, each classed `auto` or `judgment`.
- REVIEW-3: When a review gate runs, compass shall evaluate every `auto` item and report a result per item.
- REVIEW-4: When an `auto` item fails and its fix is deterministic, meaning-preserving, and visible in the diff, compass shall apply the fix and report it.
- REVIEW-5: If an `auto` fix would lose content or choose between alternatives, then compass shall flag it for the captain rather than applying it.
- REVIEW-6: Compass shall present every `judgment` item to the captain and shall not decide it, offering a recommendation where it has one.
- REVIEW-7: When an amendment is made, compass shall log it and re-run the affected `auto` checks.
- REVIEW-8: Compass shall not pass a review gate while any `auto` item is failing or any `judgment` item is undecided.
- REVIEW-9: Compass shall run review gates in a context separate from the one that produced the artifact.

## Conventions (plugin-enforced)

- CONV-1: Compass shall use lowercase-kebab-case names everywhere, preferring singular, with no abbreviations as filenames (frontmatter `aliases` instead).
- CONV-2: Compass shall name ADRs `adr-NNN-slug.md`, store them project-wide in `docs/adr/`, number them globally, and never renumber an ADR.
- CONV-3: When the extractor proposes a note, compass shall validate naming conventions at propose time.
- CONV-4: Compass shall enforce per-template budgets — concept ½pg, pattern ½pg, case study 1pg, ADR 1pg, requirements EARS bullets only, tasks one line each, journal decisions_log 20 words per entry, retro ½pg bullets, MOC links plus one line each.
- CONV-5: Compass shall author vault notes to stand alone with no session references, linking concept notes to case studies for context rather than restating it.
- CONV-6: Compass shall keep the plugin repo and vault repo as separate histories and shall ask before committing to either.

## Model hints

- HINT-1: Compass shall express model_hints as capability tiers, not model names.
- HINT-2: When the active model tier does not match a stage's hinted tier, compass shall suggest via a one-line tip, at most once per session, and shall never auto-switch models.
- HINT-3: Compass shall hint the strongest tier for brainstorm, requirements, design, retro, extract, ground, stretch, and risky-flagged tasks.
- HINT-4: Compass shall hint the mid tier for routine build and apply tasks.
- HINT-5: Compass shall hint any tier for status.

## Deliverables

- DELIV-1: Compass shall ship nine templates — concept, pattern, case-study, moc, adr, requirements, retro, journal skeleton, learning skeleton.
- DELIV-3: Compass shall store reusable techniques as pattern notes, distinct from the concepts they apply and from the case studies that evidence them.
- DELIV-2: Each template shall carry its budget as a top comment.

## Explicitly out of scope (v1)

- OUT-1: Compass shall not implement spaced-repetition or revisit scheduling in v1.
- OUT-2: Compass shall not ship vaults other than the learning vault in v1.
- OUT-3: Compass shall not ship paths other than SDLC and learning in v1.
- OUT-4: Compass shall not provide any UI beyond markdown and yaml in v1.
- OUT-5: Compass shall not engineer tracker concurrency beyond the read-modify-write rule in v1.
