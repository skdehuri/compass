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
- **Extracts what you learn** into a personal vault — concepts (the idea), patterns (the technique
  plus its code), and case studies (evidence it was used) — batched into a single
  propose-and-approve step at retro or consolidate, never mid-flow.
- **Fits into an existing project**: reads your `CLAUDE.md`, linter configs, and wherever your
  decisions already live, and follows them. Compass conventions apply only to files compass
  generates — it never rewrites your rules, and never writes to your `CLAUDE.md`.
- **Remembers where you left off**: every feature keeps a `journal.yaml` with its stage,
  decisions, and open questions, updated before ending a turn. No `/resume` needed — run any
  compass command and it picks up from there.

## Install

```bash
/plugin marketplace add skdehuri/compass
```
```bash
/plugin install compass@compass-marketplace
```

Then, in any project:

```bash
/compass
```

Working on compass itself? Point the marketplace at your clone instead, so it tracks your edits:

```bash
/plugin marketplace add /path/to/your/compass
```

### Updating

Compass has no update command of its own — Claude Code manages plugins, and a self-updating
command would live inside the stale copy it was trying to replace. Use `/plugin` to refresh it.

Editing the repo doesn't change what's loaded: Claude Code runs an installed snapshot, so new
commands and agents won't appear until you refresh. If a command you expect is missing, that's
almost always why.

## How it flows

```mermaid
flowchart TD
    feature["/feature — has a decision"] --> spec
    fix["/fix — has none"] --> build
    idea([idea, no project yet]) --> brainstorm["/brainstorm"] --> new["/compass new"] --> spec

    subgraph sdlc [SDLC path — each stage: review gate, then approval]
        spec["/spec"] --> stages[requirements → ADRs → tasks]
        stages --> build["/build (loop)"] --> retro["/retro"]
    end

    fix -.decision surfaces.-> spec

    subgraph learning [Learning path]
        learn["/learn"] --> ground[ground: Feynman gate] --> apply[apply: throwaway code]
        apply --> stretch[stretch]
        stretch -.spiral back.-> ground
        stretch --> consolidate[consolidate: recall check]
    end

    retro --> extract[extractor]
    consolidate --> extract
    extract --> vault[(vault: concepts · patterns · case studies)]

    capture["/capture — from any phase"] -.in flight.-> extract
    capture -.otherwise.-> vault
    review["/review"] --> vault
```

Before each SDLC document is approved, compass runs it through a checklist review gate — safe
issues get auto-fixed, everything else is flagged for you to decide. The gate runs in a *separate*
context from the one that wrote the document, because the writer knows what it meant and reads
intent into gaps a stranger would catch.

## Charting your course

You set the heading by picking the command — compass never guesses at it. The test is
**"is there a decision worth recording?"**, not how big the change looks.

| The work | Set course with | Where it takes you |
|---|---|---|
| A real choice to make — new capability, a design fork | `/feature <name>` | The full passage: discovery → requirements → ADRs → tasks → build → retro, gated at every step |
| A bug fix, a tweak, a mechanical refactor | `/fix <description>` | Straight to build. No requirements, no ADRs, no tasks — your description is the requirement |
| Learning a concept rather than shipping it | `/learn <concept>` | frame → ground → apply → stretch → consolidate, independent of any project |
| Studying from your own sources | `/capture <thing>` | Writes the note straight into the vault. No stages, no gates — you steer |
| An idea with no project yet | `/brainstorm <idea>` | Discovery, then an offer to scaffold the project with `/compass new` |

Size isn't the test. A 300-line mechanical refactor belongs in `/fix`; a five-line change picking
between two auth models belongs in `/feature`.

**Course correction is expected.** A `/fix` that turns out to need a decision moves to
`stage: design` and picks up the full path — the journal carries forward, nothing is lost. Changing
heading mid-voyage is seamanship, not failure.

Once you're underway, `/build` continues the work and `/compass` shows where everything stands.

**Spotted something worth keeping, mid-anything?** `/capture <thing>` works in any phase — a
technique you noticed while reading code, an insight during brainstorming, a gap you don't want to
chase right now. With a feature or a learning round in flight it logs one line and gets out of the way, and the real
note is written at the next extraction batch. With neither in flight — reading docs on your own —
it writes the note immediately, because there is no batch coming.

## Commands

| Command | Does |
|---|---|
| `/compass [subject]` | The front door — sets up what's missing, or reports where things stand. `/compass <subject>` zooms into one subject's map |
| `/compass new <name>` | Bootstrap a brand-new project — guided setup, then scaffold directory, git, boilerplate, and compass |
| `/compass vault <path>` | Scaffold a learning vault (folders, tracker, MOC, git init) |
| `/feature <name>` | Start work that carries a decision — walks the full path from discovery to retro |
| `/fix <description>` | Start work that carries none — straight to build, no spec stages |
| `/brainstorm <idea>` | Discovery on an idea, ends proposing requirements |
| `/spec <feature>` | Requirements → ADRs → tasks, with a review + approval gate between each |
| `/build` | Execute the next task(s), show evidence, update state |
| `/retro` | Verify vs spec, run the learning gate, write a retro, batch extraction |
| `/learn <concept>` | Start or resume a learning loop for a concept |
| `/capture <thing>` | Keep something worth keeping — written now while studying, queued while building |
| `/review [subject]` | What's gone stale, what you can still explain, what needs another pass |

## Crew

Three subagents do work that benefits from running in its own context. You never invoke them
directly — commands dispatch them at the right moment.

| Agent | What it does | Why it's separate |
|---|---|---|
| **reviewer** | Runs a review gate on a generated document — evaluates its checklist, applies safe auto-fixes, flags the rest | The context that wrote a document is the worst one to judge it. Fresh eyes see only what's on the page |
| **scout** | Surveys an existing project before `/compass` writes anything — its rules, code style, naming in practice, where docs live | A focused read-only sweep, and its findings decide what compass adopts instead of its own defaults |
| **extractor** | Decomposes finished work into concept, pattern, and case-study notes for the vault | Different conventions from building, and a hard boundary: it writes only to the vault, never to product code |

Each is scoped to the tools it actually needs — scout is read-only, reviewer can edit only the
document under review, and only the extractor can create vault notes.

## Learn more

- [`docs/specs/compass/requirements.md`](docs/specs/compass/requirements.md) — the full EARS
  requirements
- [`docs/adr/`](docs/adr/) — every load-bearing design decision, with alternatives and
  consequences
- [`docs/backlog.md`](docs/backlog.md) — candidate features and deferred findings
- [`CLAUDE.md`](CLAUDE.md) — standing rules for working in this repo

## License

MIT — see [`LICENSE`](LICENSE).
