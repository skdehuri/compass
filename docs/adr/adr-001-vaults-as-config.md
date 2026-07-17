<!-- Budget: ≤1pg. Nygard form. Context/Decision/Alternatives = 1–2 lines each; Consequences = the bulk. -->

# ADR-001: Vaults as generic, optional, config-registered units

- Status: accepted
- Date: 2026-07-18

## Context

Compass extracts reusable knowledge into a vault, but the SDLC path must work with no vault present, and later paths may want non-learning vaults (designs, assets). A vault hardcoded into the pipeline couples every command to one storage layout and blocks the "SDLC works standalone" requirement.

## Decision

Treat a vault as a generic unit = path + tracker + extraction rules + templates, registered in the global `~/.claude/compass/config.yaml` vaults registry. v1 ships exactly one (learning). Trackers are created lazily on first write, never as a prerequisite.

## Alternatives

- Vault baked into the plugin as a fixed learning store — rejected: couples pipeline to one layout, breaks optionality and future vault types.
- Per-project vaults — rejected: knowledge is meant to accrue across projects; a global registry is the natural home.

## Consequences

- No vault registered → SDLC path runs fully; extraction is skipped with a one-line nudge (VAULT-3). Learning path offers vault creation at consolidate (VAULT-4).
- Commands must degrade gracefully on a missing vault rather than error.
- Adding a vault type later = a new registry entry + templates + extraction rules; no pipeline change.
- Global config becomes a hard dependency for cross-project features (horizon, recurs-rule); its schema (CONFIG-1) must be stable early.
