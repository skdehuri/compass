---
description: Keep something worth keeping — written now while you're studying, queued while you're building.
argument-hint: "<what to keep>"
---

# /capture <what to keep>

Grab an insight, a technique, or a gap the moment it surfaces — while brainstorming, building,
learning, or reading on your own (CMD-15). Apply `shared/command-runtime.md`, and
`shared/vault-writes.md` for every write that lands in the vault.

## What happens depends on what is in flight

| In flight | Behaviour |
|---|---|
| A feature — `docs/specs/<feature>/journal.yaml` | queue a candidate for that feature's retro batch |
| A learning round — `docs/learning/<concept>/learning.yaml` | queue a candidate on that round |
| Neither | **write the note now** (STUDY-1, STUDY-2, EXTRACT-7) |

Batching exists so extraction can see a finished feature whole and decompose it into concept atoms
(EXTRACT-1, adr-004). Reading a doc page has no batch coming — the whole picture *is* the paragraph
just read, and deferring it only risks losing it.

## Writing now

1. **Match the name first** — `shared/vault-writes.md` § Name before you write (STUDY-16). A
   near-match means updating that note, not minting a second key.
2. **Choose the type** — concept, pattern, snippet, or resource. Where it is genuinely a gotcha,
   it belongs as a section inside a concept note, not as its own (DELIV-5).
3. **Write it** from the matching template, into `<type>/<domain>/`. Folders appear lazily
   (VAULT-6).
4. **Update `.tracker.yaml`** — one read-modify-write (STATE-11), carrying `domain` and `group` so
   the entry takes its place on the subject map (STUDY-7).
5. **Report in one line** — what was written, and where.

### No review gate here (STUDY-17)

Capture does **not** run `review:<artifact>`. REVIEW-1 binds a stage that produces an artifact
before that stage's approval gate; capture is neither a stage nor gated. The checklist still runs —
later, over recently-written notes, at `/review`.

The gate exists so compass does not review its own writing (REVIEW-9). Here the content is largely
the captain's own words, and a subagent spawn per note is the slowest part of a flow whose whole
point is not interrupting the reading.

## Queueing a candidate

One line, no vault write, no interruption. Record what it is, one line of why it is worth keeping,
and its kind — concept, pattern, or gap — so the extractor knows what to propose later (EXTRACT-1).
It goes on whichever state file is already at hand; never create one for this.

Where the captain asks for the note itself rather than a candidate, write it now instead, following
§ Writing now (BRIDGE-5).

## No vault

Offer `/compass vault <path>` (VAULT-9). Declining is not an error: keep the candidate in the local
state file, say extraction is skipped, and carry on (VAULT-3).
