# Question Batteries

Paste-ready prompts for querying Novokalam - its AI/search layer, a mentor directly, or
the raw material. Ordered by when you use them, not by importance.

**The principle:** vague questions return summaries. Structured questions return
structure. Every question below is engineered to force a mechanism, a preconditions list,
a number, or a piece of negative space out of the source.

**Before any battery:** name the queue item you are working. If you can't, close the tab.

---

## Battery A - Map the territory (run ONCE per mentor, then never again)

Purpose: decide whether this mentor is worth your extraction budget at all. 10 minutes.

1. What is [Mentor]'s single most specific, verifiable achievement - with numbers and dates?
2. What did [Mentor] have *before* that achievement: audience size, revenue, capital,
   employer, credentials, network, relevant skill? List each with a value or "unstated."
3. What does [Mentor] teach that is *downstream* of that achievement versus what they
   teach by extrapolation from it?
4. Which 3 claims does [Mentor] repeat most across the corpus?
5. Where does [Mentor] contradict themselves across different sessions or eras?
6. Which other mentors in this corpus disagree with [Mentor], and on exactly what point?

**Kill criterion:** if Q2 comes back mostly "unstated," treat every framework from this
mentor as unverified until the preconditions are recovered elsewhere.

---

## Battery B - Extract the mechanism (turn advice into a system)

Purpose: convert a named framework into a Framework Card.

1. State [Framework] as a causal chain: because A, therefore B, therefore C. Not as steps.
2. What must already be true for [Framework] to work? List preconditions as a checklist
   with the minimum threshold for each.
3. What are the exact inputs and the exact outputs, and over what timeframe?
4. What is the *first* step someone with none of the preconditions would take?
5. Which part of [Framework] is doing most of the work, and which parts are decoration?
6. Under what conditions does [Framework] actively fail or backfire?
7. What is the cheapest possible version of [Framework] - the 10% that captures most of
   the effect?
8. How would you know within 2 weeks that [Framework] is not working for you? Name the
   observable signal.
9. What does [Framework] cost - hours per week, money, and what would have to be dropped
   to run it?
10. Give the 2-3 verbatim lines from [Mentor] that best express the *mechanism* (not the
    motivation).

**Gate:** if Q2 and Q6 come back empty, this is a story. Do not create a card.

---

## Battery C - Reconstruct zero -> complete (the highest-value battery)

Purpose: rebuild the actual path, in order, with resources.

1. Build a dated timeline of how [Mentor] built [Outcome], from the earliest identifiable
   action to completion. One row per event: date, event, resources at that point,
   decision made, result.
2. What existed at t=0 - before the first action? Money, audience, skill, tools,
   relationships, employment, free hours per week.
3. How long did it actually take, start to finish, in months?
4. At each fork, what were the alternatives considered and why was one chosen?
5. What was built first, and why that rather than something else?
6. What did they abandon, cut, or kill along the way?
7. What almost ended the project, and what specifically saved it?
8. Which steps depended on a person, a platform moment, or an access point that a
   newcomer today could not obtain?
9. Where did the first 10 users / dollars / readers actually come from - mechanically,
   not thematically?
10. Which step, if removed, would have collapsed the whole thing?
11. What did they say they would do differently?
12. What is the gap between how they *tell* the story and what the timeline shows?

**Q12 is the one that pays.** Told stories compress years into a montage and delete the
boring compounding that did the work.

---

## Battery D - Adversarial / negative space

Purpose: find what the corpus systematically hides. Run this on every card before you
trust it.

1. Who else ran [Framework] and failed? What was different about them?
2. What is the base rate of success for this approach in this domain?
3. What would have to be true for [Framework] to be *wrong*?
4. What evidence in this corpus contradicts [Framework]?
5. Which mentor here would call [Framework] a mistake, and what would their argument be?
6. What is [Mentor] selling, and how does [Framework] route toward it?
7. Which parts of [Framework] are survivorship artifacts - true of the winners only
   because we only see winners?
8. What did [Mentor] do that they do *not* teach or mention?
9. What conditions in [Mentor]'s era (platform, algorithm, market, competition, cost of
   capital) no longer hold?
10. If [Framework] were repackaged common sense, what would that repackaging look like?
    Does it look like this?

---

## Battery E - Transfer to my constraints

Purpose: decide whether *you* can run it. Answer these yourself, with the corpus as input.

1. Which preconditions do I already meet? Which am I missing, and what would each cost to
   acquire in time and money?
2. What is my honest weekly hour budget for this, after existing commitments?
3. What would I have to stop, delay, or sacrifice to run this? Name it specifically.
4. What is the smallest test that could disconfirm this framework for my situation?
   Define: hypothesis, test, duration, max cost, success indicator, kill criterion.
5. Is this reversible? If it fails in 30 days, what have I lost?
6. What is my alternative use of the same time, and is its expected value higher?
7. What would I have to believe about myself for this to work, and is that belief evidenced
   by my past behavior or by how I want to see myself?

**Q7 catches emotional reasoning dressed as strategy.** Answer it in writing.

---

## Battery F - Cross-mentor synthesis (run monthly, not per session)

Purpose: build the conflict map - the corpus's highest-value output.

1. On [Topic], list every position taken in this corpus, who holds it, and their evidence.
2. Where do mentors agree? Treat consensus as a hypothesis, not a fact - what would
   falsify it?
3. Where do they conflict directly? For each conflict: what context makes each side right?
4. Which advice is stated universally but is actually stage-dependent (pre-revenue vs
   scaling vs mature)?
5. Which claims are supported by more than one independent mentor with *different*
   starting states? Those are the most transferable things in the corpus.

**Q5 is your shortlist.** A framework that worked for people with unlike starting
conditions is the closest thing to a causal signal available here.

---

## Prompt patterns that raise answer quality

- **Force structure:** "Answer as a table with columns: step, date, resources, decision,
  result. If a cell is unknown, write UNSTATED - do not infer."
- **Force honesty about gaps:** "Separate what the source states, what you are inferring,
  and what is missing entirely."
- **Force specificity:** "Replace every abstract noun with a concrete action, number,
  or named tool."
- **Force negative space:** "What did they NOT do that a reasonable person would expect?"
- **Force mechanism:** "Explain why this works to someone who thinks it doesn't."
- **Force the cheap version:** "What is the 10% of this that produces most of the result?"
- **Force citation:** "Cite the specific session, module, or timestamp for each claim."

## Anti-patterns - do not ask these

- "What's [Mentor]'s framework for growth?" -> returns a summary, teaches nothing.
- "Give me the top 10 lessons from [Mentor]." -> lists, no mechanism, no preconditions.
- "What are the best quotes about discipline?" -> pure collection behavior.
- "Summarize everything [Mentor] has said." -> the extract-everything instinct. Refuse it.
