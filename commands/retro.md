---
description: Verify a feature against spec, run the learning gate, write a retro, batch extraction.
argument-hint: "(no args)"
---

# /retro

Retro stage of the SDLC path (CMD-7). First apply `shared/command-runtime.md` (preflight + model-hint tip — retro/extract hint the **strong** tier).

1. **Verify against spec.** Check the built feature against `requirements.md` + the ADRs. Report what's met, what's not.

2. **Run the learning gate** (PATH-11). If the feature's `journal.yaml` carries `learning_goals`, require a quiz or explain-back on those concepts before the stage passes. Treat it as a gate (`shared/command-runtime.md`) — it blocks retro until satisfied.

3. **Write the retro doc** to `docs/specs/<feature>/retro.md` from `templates/retro.md` (≤½pg, bullets). Run its review gate (`shared/review-gate.md`, `checklists/retro.md`) before the approval below.

4. **Surface `seen` candidates** accumulated during build (BRIDGE-2/3, see `shared/bridge.md`) alongside any concepts this feature evidences — as a prompt to consider `/learn <concept>` later.

5. **Batch extraction** (EXTRACT-1) — the single propose-and-approve point. Invoke the **extractor subagent** (`agents/extractor.md`) to propose vault notes: stub on first occurrence, full note on recurrence across 2+ projects. Approve as one batch; the extractor writes only to the vault, never product code.
   - If **no vault** is registered, skip extraction with a one-line nudge (VAULT-3).
   - The extractor writes `.tracker.yaml` once, read-modify-write, at this point (STATE-5).
   - The extractor self-checks its notes but cannot run the independent gate. Send its batch through the `reviewer` subagent (`checklists/concept.md` / `checklists/case-study.md`) before presenting for approval.

6. Update `journal.yaml` (stage, decisions, resolved questions). Ask before committing either repo (`shared/conventions.md`).
