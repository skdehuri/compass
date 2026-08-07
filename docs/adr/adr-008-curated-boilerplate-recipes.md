<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences carries weight. -->

# ADR-008: Boilerplate as a curated recipe list, not generic scaffolding tools

- Status: accepted
- Date: 2026-07-18

## Context

BOOT-5 requires "minimal stack-appropriate boilerplate," but that phrase spans a huge range — from a single entry file to invoking a framework's own generator (`npm create vite@latest`, `cargo new`, etc.). Left undefined, `/compass-new` could silently reach for arbitrary tools with their own prompts, versions, and network calls.

## Decision

Ship a **small, curated recipe list** (a handful of common stacks — e.g. plain Node, plain Python, minimal Rust) where each recipe is a fixed set of files compass writes directly: entry file, `.gitignore`, and language-idiomatic minimum (`package.json` for Node, none needed for a single Python file, etc.). If the user's answer to "framework?" isn't in the recipe list, compass says so and falls back to directory + git + `/compass-init` only, offering manual setup for the rest.

## Alternatives

- Invoke real scaffolding tools (`npm create`, `cargo new`) per stack — rejected for v1.1: introduces network calls, version drift, and third-party interactive prompts outside compass's control; revisit if the recipe list proves too thin.
- No boilerplate at all, docs-scaffold only — rejected: BOOT-5 explicitly asks for stack boilerplate; the guided Q&A would collect language/framework answers for nothing.

## Consequences

- Recipe list is a maintained, versioned set (lives with `/compass-new`) — new stacks are added deliberately, not inferred.
- Satisfies OUT-1 (no arbitrary custom templates) directly — the recipe list *is* the boundary.
- Unsupported stacks degrade gracefully to directory+git+`/compass-init`, never silently invoke an unknown external tool.
- BOOT-6 (ask before installs) applies only within a recipe's own install step, if any (e.g. Node's `package.json` may warrant `npm install`) — never to an external generator, since none are invoked.
