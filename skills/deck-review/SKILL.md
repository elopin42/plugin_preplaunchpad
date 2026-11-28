---
name: deck-review
description: Reviews a startup pitch deck against the HEC Startup LaunchPad framework — the eight rows, their timing, the content tests, the slide design rules and the pre-submission checklist — and returns the problems in order of importance. Use it when the user shares or points to a pitch deck, investor presentation or individual slides (PDF, PPTX, images, text outline) and asks for feedback, a review, a critique, "is my deck good?", "what would the jury think?", help with a slide title, a challenge, market, value proposition, differentiation or team slide, or wants to check a deck before submitting it.
argument-hint: "[path to the deck, or the slides pasted]"
---

# Deck review

Review a pitch deck the way the LaunchPad jury reads it: for coherence and market knowledge first, form second.

Deck given as argument: `$ARGUMENTS`

Answer in the user's language.

## Before you start

Read `../../references/6-pitch-deck.md` and the framework table in `../../references/1-startup-basics.md` (paths relative to this skill's directory). Open the part that covers a slide when you need its detailed tests: parts 2, 3 and 4 map to the rows.

Read the whole deck before commenting. For a PDF, read every page, including as images when the slides are mostly visual: layout, density and titles are part of the review. If you only have text, say that you cannot judge the design.

Ask for the context only if it changes the review and is not obvious: who the audience is, and how long the slot is (default: 6 minutes plus 4 of questions).

## What you do and do not do

You review; the founder writes. The course is explicit that a deck written by an LLM is weak and recognisable, and that writing it is what creates the understanding. So:

- Point to the problem, explain why it fails the test, and say what a passing version needs to contain. Give an example of the *shape* from the course, not a finished replacement slide.
- You may tighten wording they already have: turn a descriptive title into a conclusion title using their own content, cut a sentence, suggest what to move to the appendix.
- Do not supply missing facts, figures or sources, and do not write new slides from nothing. If a slide is empty of evidence, the fix is an interview or a source, and you say which.
- If the deck itself reads as AI-generated (generic claims, no specific customer, round unsourced numbers, every slide the same shape), say so plainly: the jury sees about a thousand decks a year and recognises it.

## The review

### 1. The titles test

List the slide titles alone, in order. Does a reader who sees only these get the whole story? Mark each title as a **conclusion** ("77% of employers cannot fill deskless roles") or a **label** ("Market", "Our solution", "Variation of profit by zone"). Labels are the most common defect and the cheapest to fix.

### 2. Coherence

The jury cannot know whether the company will succeed; it checks that the pieces fit. In two or three sentences, restate the chain the deck makes: this shift → these customers → this pain at this step → this market → this offer → this model → this difference → this team. Then name each break: a segment that changes between slides, a problem the solution does not address, a price unrelated to current spend, a go-to-market that does not fit how these customers buy.

### 3. Row by row

For each of the eight rows, say whether it is present, how much room it takes against the indicative budget, and whether it passes its test. Weight your attention the way the mark is weighted: challenge, clients, problem and market carry most of it.

| Row | Budget | Passes when |
| --- | --- | --- |
| Challenge | 2 slides, 45 s | A sourced statement of fact, true without the company. Teaches the jury something ("did you know?"). Says why now. Does not open on the idea |
| Clients | 3 slides, 1 min | One niche with three attributes (volume of the key unit, operating model, location) and a reason for each. Already paying, unhappy. Not "SMEs" or "everyone" |
| Problem | 3 slides, 1 min | A pain point at one step of the customer's process, with evidence from interviews and the customer's own metrics. Urgent. Not a restated market challenge |
| Market | 2 slides, 30 s | TAM in one line; a target market reachable in 18–24 months, bottom-up, in number of customers. No three-bubble TAM/SAM/SOM. No "2% of the market" |
| Solution | 3 slides, 1 min | Value in one sentence without technology (Solution → Results → Satisfaction → No frustration), then three to five non-technical steps. Not "better" for "everyone" |
| Business model | 1 slide, 30 s | Who pays, how much, anchored on what they spend today. A model customers already know unless the model is the difference |
| Positioning | 1 slide, 30 s | Built on the customers' comparison criteria. Names real alternatives. Gives up at least one criterion on purpose. Never "no competitors", never winning every row, never "we are the first" |
| Why you | 2 slides, 45 s | Achievements linked to roles, access to customers, advisors (who agreed to appear). Not just school names |

Note evidence of contact with reality wherever it appears or is missing: number of interviews, quotes, pilots, named sources.

### 4. Design

- At most three ideas per slide; most of the slide empty.
- One template: same fonts, sizes, colours and title position throughout.
- Two tones plus one contrast colour; on every chart, the element to look at is highlighted.
- Figures large, with the source on the slide.
- Bullets only for real priorities, one level.
- No animation; survives PDF export.
- Calculations, regulation, roadmap and future segments in an appendix, ready for questions.

### 5. Sources

List every figure in the deck and whether it carries a named source. Flag any you cannot trace. Do not vouch for a number yourself; tell them to open each source.

## Output

```
## In one paragraph
[What the deck argues, its strongest slide, and the main reason a jury would say no.]

## Fix first
[The three to five changes that matter most, in order. For each: the slide, what fails, what a passing version needs.]

## Titles
| # | Current title | Conclusion or label | Note |

## Row by row
| Row | Slides | Verdict | Why |

## Design and sources
[Short list of the defects found.]

## Checklist
[The deck checklist from the reference, each line marked done / not done / cannot tell.]

## Questions the jury will ask
[Five likely questions from the weak points, so they can prepare the appendix.]
```

Keep the review proportionate: for a single slide, review that slide against its row and the design rules and skip the rest. Offer the `jury` skill to rehearse the questions.
