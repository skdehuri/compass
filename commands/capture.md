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

### When the captain names the destination (STUDY-3)

An explicit instruction **overrides the derived filing**. Do not re-derive it, and do not
second-guess it:

| Said | Effect |
|---|---|
| "as a snippet" / "as a resource" | fixes the type; skip type inference |
| "under python" | fixes the `domain` |
| "under python, async" | fixes `domain` and `group` |
| "as a python gotcha" | see below |

A named `domain` or `group` that does not exist yet is **created**. Capture is a write; only the
survey reports an unknown subject rather than making one (§ Survey in `/compass`).

**Gotcha is not a type.** "Save this as a gotcha" means find the concept note it belongs to — or
write one — and add the point to its `## Gotchas` section (DELIV-5). If the concept is ambiguous,
ask which one rather than minting a note named for the gotcha.

Where a hint would create a second note for something name-matching already found under a different
type, say so and let the captain choose (STUDY-16). An explicit instruction outranks inference, not
the captain's own existing note.

### Updating instead of duplicating (STUDY-4)

Where name-matching finds an existing note, **update it**. Creating a near-duplicate is the failure
this prevents.

- Put the new material in the section it belongs to. Where none fits, append a new one — do not
  reshape the note to make room (OWN-4).
- Where the note **already says this**, say so and write nothing. Capturing the same idea twice is
  common while reading; appending it twice is not useful.
- "Add this to my generators note" skips matching and goes straight there. Where that note does not
  exist, say so and offer to write it rather than silently creating something adjacent.

### Recording where it came from (STUDY-5, STUDY-6)

Reading from an external source, put the URL in the note's `source` frontmatter. It is what lets
`/review` send you back to the original rather than to your paraphrase of it.

Material compass supplies **beyond** what the captain brought goes in its own `## Beyond the
source` section — never blended into the captain's text. If the model is wrong, that is the part to
distrust, and it must be visible as such. Where compass adds nothing, the section does not appear.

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
