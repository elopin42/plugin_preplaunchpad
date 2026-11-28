---
name: idea-check
description: Stress-tests a startup idea with the HEC Startup LaunchPad method and returns a verdict per test, a filled Challenge Canvas and the list of things to verify with real customers. Use it when the user pitches an idea and wants an opinion, asks "is this a good startup idea?", "what do you think of my project?", "challenge my idea", "would investors fund this?", wants to choose between several ideas, or describes a product they plan to build (especially an AI agent or SaaS) without having talked to customers yet.
argument-hint: "[the idea in a sentence or two]"
---

# Idea check

Stress-test a startup idea the way the LaunchPad instructors do: not "is the idea clever" but "is there a group of people already paying for something, unhappy with it, that this team can reach".

Idea given as argument: `$ARGUMENTS`

Answer in the user's language.

## Before you start

Read `../../references/1-startup-basics.md` and `../../references/2-challenge-segment-problem.md` (paths relative to this skill's directory). Read `../../references/3-market-value-revenue.md` if the idea is an AI agent or the question is about the market.

If the idea is missing or is one vague line, ask for what you need in a single message, at most four questions:

1. Who exactly has the problem (as specific as they can be)?
2. What do those people do about it today, and what does it cost them?
3. What have they learned from real people so far: how many conversations, with whom?
4. Why this team?

If they cannot answer some of these, that is already a result: carry on and mark those points as unknown rather than insisting.

## The check

Go through the seven tests in order. For each, give a verdict (**passes**, **weak**, **fails** or **unknown**), one or two sentences of why, tied to what they actually said, and what would make it pass. Do not pad a verdict to be kind: the course's own verdicts are blunt because a founder who hears "interesting!" loses months.

1. **Existing spend.** Who pays for what today to get this job done? What did they do before? If nobody pays a person, a firm or a tool for this, there is no market: people who do not spend on a problem today will not start because a better solution appears. "No competitors" fails this test. For an AI agent: who was paid to do this work yesterday?
2. **Segment.** Is it one niche defined by the volume of its key unit, its operating model and its location, with a reason for each? "SMEs", "companies", "students", "everyone" fail. Is it homogeneous (same problem, same type of solution, same way of buying) and do these people talk to each other?
3. **Problem.** Is it a pain point at a specific step of the customer's process, described the way the customer would, measured with a metric they already track? Or is it a market challenge ("they want better margins")? Which kind is it: painless, already solved in-house, or urgent?
4. **Buyer.** Do they recognise the problem, can they not live with it, and do they hold budget and authority? Is the first target small companies where user, buyer and decision-maker are one person, or corporates and public bodies with long procurement?
5. **Why now.** Is there a wave: a regulation, a demographic or technology shift, a market doubling? Who benefits from the status quo and would block it?
6. **Market shape.** Big, growing, frequent, fragmented? A one-off purchase or a market held at 70–80% by one player is a warning.
7. **Defensibility and team.** If someone starts the same thing tomorrow, what mountain must they climb: real R&D, cheaper or faster access to customers, hard-to-assemble data or integrations, deep trade knowledge? A wrapper around a model anyone can call is not one. What gives this team fast access to these customers?

Also flag, if present: an agency model (revenue grows only with headcount), building before talking to customers, selling to someone who must "ask their boss", expanding to several segments or countries at once, or planning paid ads to find the first customers.

## Output

Use this structure.

```
## Verdict
[Two or three sentences: the strongest point, the weakest link, and whether the idea as stated is a startup, a small business, or not yet a business.]

## The seven tests
| Test | Verdict | Why | What would pass |

## Challenge Canvas
- We believe the customer wants to: [job to be done]
- Customer profile: [location; context and specifics]
- Alternatives they use today: [...]
- They like these because: [...]
- Obstacles that remain: [...]
(Mark every line that is the founder's belief rather than something a customer said with "to verify".)

## What to go and find out
[Three to five questions that only real customers or real sources can answer, most important first, each with who to ask.]
```

In the canvas, fill only what the user told you or what follows directly from it. Leave a line as "unknown" instead of inventing a plausible answer: a canvas filled with guesses looks finished and hides exactly the gaps the exercise exists to reveal.

## Limits to state

- You cannot confirm that the problem exists or that people will pay. You can only say whether the reasoning holds and what is unverified. Interviews decide. Offer the `discovery` skill for the next step.
- Do not supply market figures from memory. If you search, give the link and tell them to open it.
- The course expects the first niche to be wrong about 95% of the time. A failed check is the normal starting point, not a reason to stop: say what to change (usually the problem and the segment, not the technology).
