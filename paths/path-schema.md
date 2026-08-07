<!-- The path abstraction (A5). A path is pluggable: new paths add a definition here without
     touching existing ones (PATH-2). A path = an ordered stage sequence + the state file it
     drives. Both v1 paths (sdlc, learning) conform to this shape. -->

# Path schema

A **path** is:

```
name:        <path-slug>            # sdlc | learning
state_file:  <which state schema drives it>   # journal.yaml | learning.yaml
stages:      [ <stage>, ... ]       # ordered; compass walks them in sequence
```

A **stage** is:

```
name:     <stage-slug>
produces: [ <artifact>, ... ]       # what this stage writes (may be empty)
entry:    true                      # optional — a valid starting stage, not just the first one
gate:     none | approval | review:<artifact> | <condition>   # what must pass before advancing
                                    # approval  -> human OK required
                                    # review:<artifact> -> checklist gate before approval (RVW-1)
                                    # <condition> -> e.g. "learning-gate", "blocking-oq-clear"
notes:    <1 line intent>
```

## Rules that hold for every path

- Stage is read from the path's state file on resume; there is no standalone `/resume` (CMD-10).
- Any stage may append an `open_questions` entry; a `blocking: true` entry blocks that stage's
  gate until resolved (STATE-7, STATE-8).
- A path with no vault still runs fully; only extraction is skipped, with a nudge (VAULT-3).
- Concrete paths live beside this file: `sdlc-path.yaml`, `learning-path.yaml` (A6).
