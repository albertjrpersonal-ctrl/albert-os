# Novokalam Extraction System

A decision-driven method for pulling frameworks, systems, and zero-to-complete paths
out of the Novokalam mentor corpus (and any similar resource) into albert-os.

## The rule that makes this work

> Nothing gets extracted unless it attaches to a live decision or an active project.

The corpus is a **lookup table you query against real problems**, not a library to mirror.
Completeness is not the goal. Selection is.

## Why not "extract everything"

- A complete archive is a second library you will not read.
- Extraction volume feels like progress and costs the exact hours that building costs.
- Every mentor in the corpus succeeded. You cannot see who ran the same framework and
  failed, so causality is unproven by construction.
- "Zero to X" almost never means zero. It means zero revenue with an existing audience,
  network, skill, or runway. Copy the steps without the preconditions and you reproduce
  the effort, not the result.

## Record types

Only three. See `schema.md`.

| Type | Answers | Count target |
|---|---|---|
| Mentor Profile | Who, starting state, narrow credibility | 1 per mentor you actually use |
| Framework Card | The mechanism, its preconditions, its failure modes | 5-10 total, ever |
| Case Trace | The decision-by-decision zero -> complete path | 1-3 per Framework Card |

Quotes are **fields inside a Framework Card**, never standalone records. A quote with no
mechanism attached is entertainment.

## The loop

1. **Queue** - keep `decision-queue.md` current: what are you actually deciding or building?
2. **Query** - run the batteries in `questions.md` against the corpus, aimed at one queue item.
3. **Score** - apply `scoring.md`. Below threshold, it does not enter the system. Most won't.
4. **Card** - fill `templates/framework-card.md`. If you can't fill Preconditions and
   Failure Modes, you don't understand it yet - go back to the corpus.
5. **Trace** - reconstruct the zero -> complete path in `templates/case-trace.md`.
6. **Test** - design the smallest experiment that could disconfirm it. Run it.
7. **Log** - `templates/session-log.md`, one per session, capped at 45 minutes.

## Stop rules (these are the point)

- **Time cap:** extraction time <= 20% of build time in any given week. Track it.
- **Session cap:** 45 minutes. Timer. When it rings, you write the card or you drop it.
- **WIP cap:** max 3 open Framework Cards without a running test. Hit 3, stop extracting.
- **Orphan rule:** any card not attached to a decision-queue item within 7 days gets deleted.
  Not archived. Deleted. It is still in the corpus if you need it.
- **Quote rule:** a quote may only be saved onto an existing card. No quote files.

## Week 1 pilot (do this, not the whole system)

Pick **one** mentor and **one** outcome you personally want to reproduce.
Produce exactly: 1 Mentor Profile, 1 Framework Card, 1 Case Trace, 1 designed test.
Budget: 3 sessions x 45 min.

Success criterion: at the end you can run a concrete test this week that you could not
have designed before. If you cannot, the corpus is weaker than assumed for your goal -
that is a real finding, and it is cheap. Stop and reassess rather than scaling the system.

## Landing in albert-os

- **Obsidian** - one note per record, tags `#novokalam/mentor`, `#novokalam/framework`,
  `#novokalam/trace`. Link cards to traces and to project notes. Conflicts between mentors
  get their own note - they are the highest-signal artifact in the corpus.
- **Notion** - one database per record type, related. Framework Cards get the scoring
  fields as properties so you can sort by transferability and filter to threshold.

## Scope note

Personal structured notes for your own use: fine. Wholesale copying or republishing the
corpus: not. Build notes, not a mirror.
