# Schema

Three record types. Resist adding a fourth.

---

## 1. Mentor Profile

One per mentor you actively use. Not one per mentor that exists.

| Field | Why it exists |
|---|---|
| Name / handle | - |
| Domain | The narrow area, not "business" |
| **Starting state** | Audience, capital, network, skill, credentials, timing at their step zero. The single most important field. |
| Credible on | Be narrow. A great operator is not a great teacher of operating. |
| Not credible on | Where they extrapolate past their evidence |
| Outcome claimed | The specific result, with numbers and dates if given |
| Verifiable? | Which parts are checkable outside their own telling |
| Frameworks linked | Links to Framework Cards |
| Conflicts with | Other mentors who contradict them, and on what |

**Trap:** a mentor's authority is domain-bound and usually narrower than the platform
implies. Fill "Not credible on" honestly or the profile is marketing.

---

## 2. Framework Card

The core record. Target 5-10 total across the entire corpus. If you have 30, you have a
library, not a system.

| Field | Why it exists |
|---|---|
| Name | Theirs, plus your plain-language version |
| Source | Mentor + where in the corpus |
| **Problem it solves** | If you can't state it in one sentence, it is not a framework |
| **Mechanism** | *Why* it works - causal chain, not steps. Steps without mechanism don't transfer. |
| Steps | The actual sequence |
| **Preconditions** | What must already be true. Resources, audience, skill, timing, capital. |
| Inputs / Outputs | What goes in, what comes out, in what timeframe |
| **Failure modes** | Where and how it breaks. If the source names none, that's a red flag - write it. |
| **Disconfirming evidence** | Who ran it and failed, or where it demonstrably doesn't apply |
| Cost | Time, money, energy, and what you'd stop doing to run it |
| Transferability | Score from `scoring.md` |
| Priority | Score from `scoring.md` |
| Attached to | Which decision-queue item. **Empty = delete in 7 days.** |
| Quotes | Verbatim lines that sharpen the mechanism. Attributed. Max 3. |
| Status | untested / testing / validated / rejected |

**Gate:** Preconditions and Failure Modes must be filled before the card counts as done.
An unfillable Preconditions field means you extracted a story, not a system.

---

## 3. Case Trace

The zero -> complete path. This is the artifact most people skip and it is the one that
actually transfers.

| Field | Why it exists |
|---|---|
| Outcome | The finished thing, concretely |
| Start date -> end date | Elapsed time. Almost always longer than the telling implies. |
| **State at t=0** | What existed before step one. Money, audience, skill, tools, relationships. |
| Timeline | Ordered events with dates. See below. |
| Decision points | Each fork, the options considered, what was chosen, why |
| **What was cut** | Abandoned features, channels, ideas. Negative space is signal. |
| Near-death moments | What almost ended it, what saved it |
| Resources consumed | Hours/week, money, people |
| **Luck / timing** | The parts that were not repeatable. Be honest here. |
| Unrepeatable dependencies | Relationships, platform moments, one-time access |
| What they'd do differently | In their own words if stated |

### Timeline row format

`YYYY-MM | event | resources at this point | decision made | result`

**Gate:** if the trace has no near-death moment and nothing was cut, you have the
retrospectively-tidied version. Go back and ask the negative-space questions in
`questions.md` Battery D.
