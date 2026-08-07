# compass

**A compass doesn't steer the ship. It shows you where north is — you decide where to go.**

A Claude Code plugin that steers personal-project work through SDLC stages, and runs a
parallel learning loop that extracts reusable concepts into an Obsidian-compatible vault.

You are the captain. compass handles the mechanical work — scaffolding, tracking state,
checking documents, remembering where you left off — so your attention stays on design,
judgment, and evaluation. Every generated document passes a checklist-backed review gate
before you're asked to approve it, so approval means something more than a rubber stamp.

## Who holds the wheel

There are two ways to work with an AI, and the line between them shifts quietly if nobody
is watching it:

- **Offloading** — you describe a problem, the AI produces a solution, you accept it without
  understanding it.
- **Augmenting** — the AI handles the tedious and mechanical parts while you keep design,
  judgment, and evaluation.

> Productivity going up while understanding stays flat isn't a win — it's technical debt on
> your own skills. Productivity going up because you're freed to think at a higher level is
> genuinely valuable.

Some skills atrophy if you stop exercising them: debugging from first principles, holding a
large codebase in your head, recognising when a working solution is architecturally bad,
estimating difficulty and spotting hidden complexity. Others get sharper with these tools:
systems thinking, reading code critically, knowing what good looks like.

compass is built to push toward the second column. Concretely, today:

- **Nothing advances without you.** Every stage ends at an approval gate.
- **The AI recommends, you decide.** Review checklists split mechanical items (auto-fixed or
  flagged) from judgment calls, which are always yours.
- **Ambiguity is recorded, not silently resolved.** Open questions go in the journal; the
  blocking ones hold the gate.
- **Tradeoffs are written down.** Every ADR names its rejected alternatives, so a decision can
  be interrogated later.
- **Explain-back gates** in the learning path — you advance by explaining it, not by reading it.

These are principles, not machinery — see [`shared/principles.md`](shared/principles.md). Every
command applies them; there's no mode to switch on and nothing to configure. A guardrail you
can't control is just the AI steering in a different hat, so compass keeps the wheel in your
hands by default rather than by setting.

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
- **Fits into an existing project**: reads your `CLAUDE.md`, linter configs, and wherever your
  decisions already live, and follows them. Compass conventions apply only to files compass
  generates — it never rewrites your rules, and never writes to your `CLAUDE.md`.
- **Remembers where you left off**: every feature keeps a `journal.yaml` with its stage,
  decisions, and open questions, updated before ending a turn. No `/resume` needed — run any
  compass command and it picks up from there.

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
| `/compass-init` | Set up compass in the current project (reads existing rules, docs scaffold, global registration) |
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
