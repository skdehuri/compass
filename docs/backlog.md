<!-- compass backlog — candidate features and deferred findings beyond the current work.
     Not a spec; items graduate to docs/specs/<feature>/ via /brainstorm when picked up. -->

# compass — backlog

## Candidate features

- **Feature #3 — diagram generation at the design stage.** Emit a Mermaid flowchart/activity
  diagram (agent|human swimlanes) alongside ADRs, as text-in-markdown so it honors the
  markdown/yaml-only rule (OUT-4). Would make review gates easier to read. Format: a
  `diagram.md` per feature, or a mermaid block in the spec.

## Deferred findings (from v1 dogfood)

- **F-2** — should generated artifacts retain the template budget HTML comment, or strip it?
  (compass's own artifacts kept it; wc-lite dropped it.)
- **F-3** — should `/build` encourage one-task-at-a-time so per-task evidence stays granular?
  (plural "next task(s)" let the dogfood build 4 tasks at once.)
