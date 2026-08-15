<!-- Budget: EARS bullets only. No prose paragraphs. One requirement per bullet.
     EARS forms: ubiquitous "shall"; event "When…, shall"; state "While…, shall";
     unwanted "If…, then shall"; optional "Where…, shall". System = compass.
     Ambiguities -> open_questions in journal.yaml, not decided here. -->

# Self-directed learning — requirements (EARS)

## Self-directed study

- STUDY-1: Compass shall allow learning material to be captured, filed, and tracked without running the learning path.
- STUDY-2: When the captain captures learning material outside a feature or a learning round, compass shall write the note immediately rather than queueing it for a batch.
- STUDY-3: Where the captain names a destination or a note type, compass shall file accordingly and shall not re-derive the filing.
- STUDY-4: When captured material belongs to a note that already exists, compass shall update that note and shall not create a duplicate.
- STUDY-5: When material comes from an external source, compass shall record that source on the note it produces.
- STUDY-6: Compass shall distinguish, within a note, material derived from the captain's source from material compass supplied itself.

## Subject map

- STUDY-7: Compass shall represent a subject's concept map as tracker entries carrying a `group` field, and shall not maintain a separate roadmap artifact.
- STUDY-8: Compass shall allow a tracker entry to exist with no note, representing a concept on the map that has not been studied.
- STUDY-9: When the learning path proposes concepts for a subject, compass shall write them as tracker entries with no note.
- STUDY-10: Compass shall report subject progress as extent — concepts mapped, concepts carrying notes, and status spread — and shall not report a completion percentage.
- STUDY-11: Compass shall render a subject map both on demand and as a MOC note in the vault.

## Review

- STUDY-12: When review runs, compass shall test recall using only material already present in the vault.
- STUDY-13: When a review completes, compass shall update the concept's status and last-touched date.
- STUDY-14: Compass shall surface staleness relative to the rest of the vault and shall not schedule revisits.
- STUDY-15: Where the captain reports study time and topics, compass shall record them as a session entry on the tracker.

## Naming and gates

- STUDY-16: Compass shall fuzzy-match a proposed note name against existing tracker keys on every vault write, and not only on extraction proposals. (generalizes EXTRACT-5)
- STUDY-17: Compass shall not run the review gate during capture, and shall run it over recently-written notes at review instead.
- STUDY-18: Compass shall continue to run extraction as a batched subagent at retro and consolidate, and self-directed capture shall not invoke the extractor.

## Vault co-ownership

- OWN-1: Compass shall treat vault files as co-edited by the captain and by external tools, and shall not assume it is the only writer.
- OWN-2: Before writing a vault file, compass shall re-read that file and shall merge into its current content rather than overwriting from memory.
- OWN-3: If a vault file has diverged such that compass cannot merge without losing content, then compass shall stop and present the conflict rather than resolving it.
- OWN-4: Compass shall not reformat, renumber, or restructure vault content it did not write in the same operation.

## Commands

- CMD-16: Compass shall provide `/compass [subject]` performing setup where compass is not yet configured, reporting state where it is, and scoping that report to a subject where one is given.
- CMD-17: Compass shall provide `/review [subject]` surfacing stale and unpracticed concepts, testing recall, and recording the outcome.
- CMD-18: Compass shall provide `/compass new <name>` and `/compass vault <path>` as the project-bootstrap and vault-scaffold forms of the front door.
- CMD-19: Compass shall not provide `/park`, and a paused learning round shall be derived from `learning.yaml` step together with its last-touched date.
- CMD-20: Compass shall namespace only its front-door command and shall name every other command as a bare verb.

## Note types

- DELIV-4: Compass shall ship snippet and resource note templates in addition to concept, pattern, and case study.
- DELIV-5: Compass shall record a gotcha as a section within a concept note and shall not create a separate gotcha note type.

## Amendments to existing requirements

- CMD-21: Compass shall not provide `/compass-init`, `/compass-vault-init`, `/status`, `/park`, or `/compass-new`. (withdraws CMD-1, CMD-2, CMD-3, CMD-9, CMD-14)
- STATE-10: Compass shall carry a `group` field on each tracker concept entry, and shall not add a confidence field alongside the existing status vocabulary. (extends STATE-4)
- STATE-11: Compass shall permit tracker writes on immediate capture and on review as well as at retro and consolidate, each as a single read-modify-write. (relaxes STATE-5)
- EXTRACT-7: Where capture occurs outside a feature or a learning round, compass shall write the note immediately, and shall batch extraction only at retro and consolidate. (clarifies EXTRACT-1, per BRIDGE-5)
- VAULT-9: Where no vault is registered, compass shall offer to create one from any command that would otherwise write to the vault. (widens VAULT-4)
- DELIV-6: Compass shall ship eleven templates. (supersedes DELIV-1)
- HINT-6: Compass shall hint the any tier for `compass` and `review`. (supersedes HINT-5)

## Explicitly out of scope

- OUT-6: Compass shall not alter the learning path's frame or ground gates in this feature.
- OUT-7: Compass shall not import or restructure a vault created outside compass in this feature.
- OUT-8: Compass shall not auto-resolve a vault merge conflict, per OWN-3.
- OUT-9: Compass shall not introduce a confidence scale separate from the tracker status vocabulary.
- OUT-10: Compass shall not schedule revisits, per OUT-1.
