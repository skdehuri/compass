<!-- Review checklist for tasks.md. ≤7 items. Format: checklists/README.md. -->

# tasks — review checklist

## auto
- [auto:fix]  Every task carries id, status, deps, and satisfies fields (add a missing field skeleton) — ref: templates/journal.yaml
- [auto:flag] Every `satisfies` ID exists in requirements.md — ref: requirements.md
- [auto:flag] Every requirement ID is covered by ≥1 task (full traceability) — ref: requirements.md
- [auto:flag] Stands alone — no session references or discussion narrative — ref: shared/conventions.md

## judgment
- [judgment] Are the `deps` realistic and correctly ordered for build?
- [judgment] Is any task too large to show evidence for in one `/build`?
- [judgment] Do the phases group coherently, or is something misfiled?
