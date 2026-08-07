# compass

A Claude Code plugin that steers personal-project work through SDLC stages, and runs a
parallel learning loop that extracts reusable concepts into an Obsidian-compatible vault.

Every generated document — requirements, ADRs, tasks, retros, vault notes — passes a
checklist-backed review gate before you're asked to approve it, so approval means something
more than a rubber stamp.

## What it does

- **Steers features through SDLC**: discovery → requirements → design (ADRs only) → tasks →
  build → verify → deploy → retro, with a human approval gate between each stage.
- **Runs a separate learning loop**: frame → ground (Feynman explain-back) → apply (throwaway
  code) → stretch (harder variant, may spiral back) → consolidate (recall check + extraction),
  independent of any project.
- **Bridges the two**: a learning concept can graduate into a real feature; a knowledge gap
  found mid-build gets logged and surfaced at retro, without interrupting the build.
- **Reviews every doc it generates**: each artifact is checked against a short checklist —
  mechanical items get auto-fixed or flagged, judgment calls go to you — before the approval
  gate runs.
- **Bootstraps brand-new projects**: `/brainstorm` an idea with no project yet, and compass can
  scaffold a directory, git, minimal stack boilerplate, and itself in one guided flow.
- **Extracts what you learn** into a personal vault (concepts + case studies), batched into a
  single propose-and-approve step at retro or consolidate — never mid-flow.
- **Remembers where you left off**: every feature keeps a `journal.yaml` with its stage,
  decisions, and open questions — read on resume, updated before ending a turn. No `/resume`
  needed; `/build` and `/learn` pick up inherently.

## Install

```bash
/plugin marketplace add /path/to/compass
/plugin install compass@compass-marketplace
```

Then, in any project:

```bash
/compass-init
```

## How it flows

```mermaid
flowchart TD
    idea([idea]) --> brainstorm["/brainstorm"]
    brainstorm -->|existing project| spec
    brainstorm -->|no project yet| new["/compass-new"]
    new --> spec

    subgraph sdlc [SDLC path — each stage: review gate, then approval]
        spec["/spec"] --> reqs[requirements] --> adrs[ADRs] --> tasks[tasks]
        tasks --> build["/build (loop)"] --> retro["/retro"]
    end

    subgraph learning [Learning path]
        learn["/learn"] --> ground[ground: Feynman gate] --> apply[apply: throwaway code]
        apply --> stretch[stretch]
        stretch -.spiral back.-> ground
        stretch --> consolidate[consolidate: recall check]
    end

    retro --> extract[extractor: vault]
    consolidate --> extract
    learn -.pause.-> park["/park"]
    extract --> vault[(learning vault)]
```

Before each SDLC document is approved, compass runs it through a checklist review gate — safe
issues get auto-fixed, everything else is flagged for you to decide.

## Commands

| Command | Does |
|---|---|
| `/compass-init` | Set up compass in the current project (docs scaffold, standing rules, global registration) |
| `/compass-new <name>` | Bootstrap a brand-new project — guided setup, then scaffold directory, git, boilerplate, and compass |
| `/compass-vault-init <path>` | Scaffold a learning vault (folders, tracker, MOC, git init) |
| `/status` | Active features + stages, learning horizon, stale concepts, parked items, open questions |
| `/brainstorm <idea>` | Discovery on an idea, ends proposing requirements |
| `/spec <feature>` | Requirements → ADRs → tasks, with a review + approval gate between each |
| `/build` | Execute the next task(s), show evidence, update state |
| `/retro` | Verify vs spec, run the learning gate, write a retro, batch extraction |
| `/learn <concept>` | Start or resume a learning loop for a concept |
| `/park <concept>` | Pause a learning loop, recorded in the vault tracker |

## Learn more

- [`docs/specs/compass/requirements.md`](docs/specs/compass/requirements.md) — the full EARS
  requirements
- [`docs/adr/`](docs/adr/) — every load-bearing design decision, with alternatives and
  consequences
- [`docs/backlog.md`](docs/backlog.md) — candidate features and deferred findings
- [`CLAUDE.md`](CLAUDE.md) — standing rules for working in this repo
