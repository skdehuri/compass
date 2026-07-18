<!-- Review checklist for requirements.md. ≤7 items. Format: checklists/README.md. -->

# requirements — review checklist

## auto
- [auto:flag] Every bullet is in an EARS form (ubiquitous / event / state / unwanted / optional) — ref: templates/requirements.md
- [auto:flag] No prose paragraphs; one requirement per bullet — ref: templates/requirements.md
- [auto:flag] Every requirement has a stable ID prefix (e.g. `RVW-1`) — ref: templates/requirements.md
- [auto:flag] An "out of scope" section is present — ref: templates/requirements.md

## judgment
- [judgment] Are these the right requirements — anything missing or an unstated assumption?
- [judgment] Does any bullet leak implementation detail that belongs in design, not requirements?
- [judgment] Are the out-of-scope items genuinely deferred, not silently forgotten?
