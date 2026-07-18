<!-- Review checklists (feature: checklist-review-gate, v1.1). One file per reviewable artifact,
     mirroring templates/. Run by the review:<artifact> gate before a stage's approval gate. -->

# Review checklists — format

Each artifact type has a checklist here (`checklists/<artifact>.md`), **≤7 items** (RVW-3).
Items are grouped under `## auto` and `## judgment`. One item per line:

```
- [auto:fix]  <text> — ref: <convention>
- [auto:flag] <text> — ref: <convention>
- [judgment]  <text>
```

## Item classes (RVW-4)

- **`auto`** — machine-verifiable. The review gate evaluates it and reports pass/fail (RVW-5).
  Carries a fix policy per **adr-006** (fix only if deterministic + meaning-preserving + diff-visible):
  - **`auto:fix`** — on failure the agent amends the artifact and reports the change (RVW-6).
  - **`auto:flag`** — on failure the agent flags it for the human; never auto-fixes (RVW-7).
    Used whenever a fix would lose content or make a choice (over-budget, naming collisions, rewording).
- **`judgment`** — needs a human decision; the agent surfaces it and may recommend, but never
  auto-decides (RVW-8, RVW-9).

## `ref:`

Points at the convention or template the item enforces (e.g. `CONV-4`, `templates/adr.md`), so the
rule lives in one place and the checklist doesn't restate it (RVW-3).

## Gate outcome (RVW-12)

The `review:<artifact>` gate does not pass while any `auto` item is failing or any `judgment` item
is undecided. Amendments (auto-fix or human decision) are logged to `decisions_log` and re-run the
affected auto checks (RVW-10).

## Maintenance

Checklists are versioned files shipped with the plugin, maintained alongside the templates they
mirror. When a template or a convention changes, its checklist is updated in the same change.
