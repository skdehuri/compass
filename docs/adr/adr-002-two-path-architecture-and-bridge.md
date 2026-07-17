<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences = the bulk. -->

# ADR-002: Two peer paths (SDLC + learning) with a bidirectional bridge

- Status: accepted
- Date: 2026-07-18

## Context

Compass serves two modes — shipping features and learning concepts — that share machinery (state files, extraction, vault) but have different stage shapes and ceremony. Folding learning into SDLC stages, or bolting learning on as a flag, would conflate throwaway practice with production work and make either mode awkward.

## Decision

Model SDLC and learning as two peer paths, each = stage definitions + state schema, pluggable behind a common interface. Connect them with a bidirectional bridge: learning→SDLC graduates a concept into a feature with pre-filled `learning_goals`; SDLC→learning logs a mid-build gap as a `status: seen` candidate, surfaced at retro, never interrupting the build.

## Alternatives

- Single SDLC pipeline with a "learning" flag — rejected: forces SDLC ceremony onto throwaway practice; no clean frame/ground/apply/stretch loop.
- Fully separate tools — rejected: duplicates state/extraction/vault; loses the bridge that makes learning feed real work.

## Consequences

- A path abstraction (stages + state schema) is a first-class internal contract; new paths plug in without touching existing ones (PATH-2).
- SDLC carries learning via `learning_goals` + a learning gate at verify (quiz/explain-back) — the gate blocks the stage (PATH-11).
- The bridge needs a shared candidate vocabulary (`status: seen`) understood by both build and retro.
- Learning path stays project-independent, so its state (`learning.yaml`) must not assume a feature or repo.
