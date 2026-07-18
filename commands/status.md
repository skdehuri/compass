---
description: Report active features/stages, learning horizon, stale concepts, parked items, open questions.
argument-hint: "(no args)"
---

# /status

Read-only snapshot (CMD-3). First apply `shared/command-runtime.md` (preflight + model-hint tip).

Gather and report, concisely:

1. **Active features + stages** — for each `docs/specs/<feature>/journal.yaml`: feature, entry_path, stage, next_action.
2. **Learning horizon** — from the vault `.tracker.yaml`: concepts by status (seen / practicing / comfortable), most recently touched first.
3. **Stale concepts** — tracker entries whose `last_touched` is old relative to the rest (staleness is relative; no fixed scheduler in v1 — OUT-1).
4. **Parked items** — learning loops paused via `/park` (tracker entries flagged parked).
5. **Open questions** — across all journals, list unresolved ones; mark `blocking: true` ones prominently.

Format as short sections. Read only — never write state from `/status`. Any model tier is fine here (HINT-5).
