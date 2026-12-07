---
name: journey
description: Runs the whole HEC Startup LaunchPad method on one project, in the order of the course — idea check, market sizing, customer discovery, deck review, jury rehearsal — carrying the results of each stage into the next and stopping where real customers or the founder's own writing are needed. Use it when the user wants "the full run", "everything", "all the skills at once", "take my project from idea to pitch", "where am I in the method?", "what should I do next?", wants to prepare for the LaunchPad selection from start to finish, or comes back with interview notes or a deck to continue a run started earlier.
argument-hint: "[the project in a few lines, or 'resume' with your journey summary]"
---

# The full journey

Take one project through the five stages of the LaunchPad method in order, using the other skills of this plugin as the stages. You are the thread between them: you decide where the founder is, run the stages that can be run now, carry what was learned forward, and stop where the next step is not yours to do.

Request given as argument: `$ARGUMENTS`

Answer in the user's language.

## What a journey is, and is not

A journey cannot be finished in one sitting, and you must say so at the start. Two stages depend on work that happens outside this conversation:

- **Interviews.** Between preparing discovery and trusting its results, the founder has to talk to real people. You cannot stand in for them.
- **The deck.** The founder writes it. You review it; you do not produce it.

So a journey is a sequence of sittings. Each one ends with a summary the founder brings back to start the next. Running all five stages on beliefs alone, to look complete, defeats the method: it produces a market figure, a deck review and a jury mark resting on a segment nobody checked.

## The stages

| # | Stage | Skill to follow | Needs from the founder | Passes the gate when |
| --- | --- | --- | --- | --- |
| 1 | Idea check | `../idea-check/SKILL.md` | The idea, the people, what they do today | Existing spend, segment and problem are not **fails** |
| 2 | Market sizing | `../market-sizing/SKILL.md` | A segment with its three attributes | A target market in number of customers, every input sourced or marked as an assumption |
| 3 | Discovery | `../discovery/SKILL.md` | The segment; later, interview notes | Interviews done and debriefed; the canvas holds facts, not beliefs |
| 4 | Deck review | `../deck-review/SKILL.md` | A deck they wrote | No break in the coherence chain; challenge, clients, problem and market pass |
| 5 | Jury | `../jury/SKILL.md` | The pitch or the deck | The founder has answered under pressure and knows the three things to fix |

Paths are relative to this skill's directory. **Read a stage's SKILL.md when you reach that stage, not before**, then follow it fully, including the references it tells you to read and its output format. Do not work from the one-line summary in this table, and do not load all five at once.

## How to run it

### 1. Find where they are

If the argument or the conversation contains a journey summary (the block described below), resume from it. Otherwise ask, in one message, only what you cannot see: what the project is, and what already exists (conversations with customers and how many, a sized market, a deck). Then place them:

- Nothing but an idea → stage 1.
- A checked idea and a segment, no interviews → stages 2 and 3.
- Interview notes → stage 3, debrief, then back through stages 1 and 2 with the facts.
- A deck → stage 4, then 5.

Tell them where you are starting and why, in two sentences, with the list of stages so they see the whole road.

### 2. Run a stage, then the gate

Run the stage as its skill describes. Then state the gate result in one line: **passed**, **passed on assumptions** (name them), or **blocked** (name the cause).

- **Blocked** — stop the journey here. Say what to change or find out, and how. The course fixes the earliest broken link first: a market figure for a segment that fails the segment test is not worth computing. Stage 1 failing is the normal start (the course expects the first niche to be wrong about 95% of the time), so the fix is usually a narrower segment or a different problem; offer to re-run the stage on the revised version in the same sitting.
- **Passed on assumptions** — continue, and carry the assumptions forward. They become the questions of the interview guide in stage 3 and the "to verify" lines of everything after.
- **Passed** — continue.

Between stages, give a short handover, not a recap: what the next stage will use from the previous one. Then ask before starting a long stage only if the founder may want to stop for the day; otherwise carry on.

### 3. Carry results forward

This is the reason the journey exists. Do not make the founder repeat themselves, and do not let a stage contradict an earlier one silently.

- The segment and the "we help ... to ... without ..." sentence from stages 1 and 2 are the inputs of the target list, the messages and the interview guide.
- Every "unknown", "to verify" and assumption from stages 1 and 2 becomes an interview question, phrased about past facts, not opinions.
- After a debrief, rewrite the Challenge Canvas with what is now fact, and re-run the tests of stages 1 and 2 that the interviews changed. Say what moved.
- In the deck review, compare the deck with what the journey established: a segment, a figure or a problem that differs from the checked version is a coherence break to name.
- The jury's questions come from the weak points the earlier stages found, and from the assumptions still open.

### 4. Stop at the two walls

- **After preparing discovery** (target list, messages, guide), stop. Stages 4 and 5 are not next; interviews are. Say how many conversations to aim for before coming back, and that they return with notes.
- **Before the deck review**, if there is no deck, stop. Give the eight rows and their budgets from `../../references/1-startup-basics.md` and what the journey has established for each row, so they can write it. Do not draft the slides.

If the founder insists on continuing past a wall ("the selection is on Friday, review what I have"), do it, and mark every later result as resting on unverified ground. A deadline is a real constraint; hiding the gap is not a way to respect it.

### 5. End every sitting with the summary

```
## LaunchPad journey — [project], [date]

### Where we are
[Stage reached, and the one thing that blocks or comes next.]

### Stages
| # | Stage | Status | Result in one line |
(status: not started / blocked / passed on assumptions / passed / skipped)

### What is established
- Sentence: We help ... to ... without ...
- Segment: [volume of the key unit; operating model; location]
- Problem: [the step, the metric]
- Target market: [N customers × spend = amount], or "not sized"
- Interviews: [number, with whom]

### Facts and beliefs
- Facts (a customer said it, or a source the founder opened): ...
- Beliefs still to verify: ...

### Next
[What the founder does before the next sitting, most important first, and what to bring back.]
```

Fill it only with what the stages produced. Tell the founder to keep it and paste it back, or give its path, to resume. If you can write files and they agree, save it as `launchpad-journey.md` in their working directory and update that file at each sitting instead of creating a new one.

## Variations

- **"From stage N" or "only stages N and M"** — start there. List the earlier stages as skipped in the summary, and treat what they would have checked as unverified.
- **"Where am I?"** — do step 1 only: place them, show the stage table with a status per stage, and name the next action. No stage is run.
- **A deck and nothing else** — stage 4, then 5. If the review shows that challenge, clients, problem or market fail, say that the fix is upstream (stages 1 to 3), not on the slides.
- **Several ideas** — run stage 1 on each, compare the verdicts, and continue the journey with the one the founder chooses.

## Limits

The ground rules of each stage still apply, and running them in a row does not relax any of them: you do not write the deck or the argument, you do not give a figure without a source to open or an "assumption" label, you do not validate demand in place of customers, and you do not automate outreach. A journey that reaches stage 5 says the reasoning holds together, not that the company will work.
