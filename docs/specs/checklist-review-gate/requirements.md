<!-- PROPOSED (discovery draft, /brainstorm output). EARS bullets only.
     Formalize + approve at /spec requirements gate. System = compass. -->

# checklist-review-gate — requirements (EARS) — PROPOSED

## Review gate

- RVW-1: Where a stage produces a reviewable artifact, compass shall run a review gate on that artifact before the stage's approval gate.
- RVW-2: Compass shall back each reviewable artifact type with a checklist shipped alongside its template.
- RVW-3: Compass shall keep each checklist within budget (≤7 items) and shall reference existing conventions rather than restating their rules.
- RVW-4: Compass shall classify each checklist item as either `auto` (machine-verifiable) or `judgment` (human-decided).

## Auto items

- RVW-5: When a review gate runs, compass shall evaluate every `auto` item and report a pass/fail per item.
- RVW-6: When an `auto` item fails and its fix is safe, compass shall amend the artifact and report the fix.
- RVW-7: If an `auto` item fails and its fix is not safe, then compass shall flag the item for the human rather than auto-fixing it.

## Judgment items

- RVW-8: When a review gate runs, compass shall present every `judgment` item to the human for a decision and shall not auto-decide it.
- RVW-9: Where compass has an opinion on a judgment item, compass shall offer a recommendation while leaving the decision to the human.

## Amend & loop-back

- RVW-10: When a human decision amends an artifact, compass shall log the amendment to `decisions_log` and re-run the affected `auto` checks.
- RVW-11: If a review reopens an earlier artifact, then compass shall record an `open_questions` entry and route back to that stage.
- RVW-12: Compass shall not pass a review gate while any `auto` item remains failing or any `judgment` item remains undecided.

## Checklist coverage

- RVW-13: Compass shall provide review checklists for the requirements, adr, tasks, and retro artifacts (SDLC), and the concept and case-study artifacts (extraction).

## Out of scope (v1.1)

- OUT-1: Compass shall not support user-defined custom checklists in this version.
- OUT-2: Compass shall not weight checklist items by severity in this version.
