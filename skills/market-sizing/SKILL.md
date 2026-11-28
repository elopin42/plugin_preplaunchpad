---
name: market-sizing
description: Sizes a startup's market bottom-up with the HEC Startup LaunchPad method — a short TAM mention, then a target market of homogeneous customers reachable in 18–24 months — and produces the calculation, the list of assumptions to verify and the 40-second script. Use it when the user asks about TAM, SAM, SOM, market size, "how big is my market", "how do I size this", a market slide, how many customers they can reach, or wants to check that a pricing and revenue plan is realistic.
argument-hint: "[who you sell to and what job you help them do]"
---

# Market sizing

Build the market figure the way the LaunchPad course teaches it: 10 seconds on the total market, then the number that matters, a small homogeneous target reachable in 18–24 months, calculated bottom-up from what those customers spend today.

Project given as argument: `$ARGUMENTS`

Answer in the user's language.

## Before you start

Read `../../references/3-market-value-revenue.md` (path relative to this skill's directory): the sections on what makes a market attractive, the vocabulary, the Revolut example and market slides.

You need the segment before you can size anything. If the user has no segment with attributes (volume of the key unit, operating model, location), say that sizing "SMEs" or "everyone" gives a meaningless number, and help them narrow first (see `../../references/2-challenge-segment-problem.md`, "How to segment").

## Method

1. **Write the sentence.** "We help [profile and attributes] to [job to be done] without [frustration]." Everything else derives from it.
2. **TAM, in one line.** The whole category, from a published study. It is "fantasy", a metric for VCs: mention it and move on. Never "we will take 2% of it".
3. **Start from a countable population.** Number of companies, people or sites of that type in the starting location.
4. **Filter by the attributes.** Volume of the key unit, operating model (often the tool they use), location.
5. **Filter by behaviour.** Keep only those who already pay for a solution to this job. The others are not customers yet.
6. **Multiply by current spend.** What one customer pays per year today for existing solutions. You estimate what you can take from existing competitors, not the gain you could create for them.
7. **Sanity checks.**
   - Order of magnitude for the first three years: between about €10M and €100M. A €1M market is too small; a figure in billions means you have not filtered.
   - Is the number of customers reachable by this team in 18–24 months, given how they will be acquired (direct personal outreach at first)?
   - Does price × reachable customers support the costs? If everyone is half your price, you need a very good reason.
   - Compare what can be compared: the reference is what these customers spend on this type of solution, not the revenue of their whole industry.
8. **Check the shape.** Big, growing, frequent, fragmented. Note the growth rate of the niche (above 10% a year is fast) and whether one player holds most of it.

## Figures and sources

This is where a sizing goes wrong, so be strict.

- Never produce a number from memory as if it were data. For each input, either retrieve it with a search tool and give the link, or mark it as an assumption.
- Tell the user to open every source before using it: LLM-supplied sources are often invented or out of date, and a jury that finds one bad number discounts the rest.
- Suggest where real numbers live: national statistics offices and business registers for counts; investor presentations and annual reports of listed leaders for spend, pricing and segment split; competitor pricing pages (and the Wayback Machine for how they changed); Crunchbase, Dealroom, PitchBook, CB Insights for who raised; university library databases for paid studies.
- The best source for "current spend" is interviews: "what do you use today and what does it cost?"
- Precision is not the goal. A defensible order of magnitude with visible assumptions is.

## Output

```
## The sentence
We help ... to ... without ...

## Calculation
| Step | Figure | Source or assumption | Confidence |
(one row per step, from population to target market in customers and in euros per year)

## Result
Target market for the next 18–24 months: [N customers] × [spend] = [amount per year]
TAM (one line): [...]

## Assumptions to verify
[Each unverified input, most sensitive first, with where to check it.]

## Script (about 40 seconds)
[10 seconds on the global market and its growth, 30 on the target: who, how many, what they spend today, why they are reachable and homogeneous.]

## For the appendix
[The calculation as one line, ready to show when asked "how did you get this number?"]
```

Write the script as a draft built only from the user's own inputs, with gaps left visible as [to verify]. They should rewrite it in their own words: the course is clear that an LLM-written pitch is recognisable.

Advise against three TAM/SAM/SOM bubbles on the slide: the course calls it old-fashioned and a sign the founders did not understand what the jury needs. What to show: the global market and its growth, who is targeted, why they are reachable in the time frame, and why they are homogeneous. If the market cannot be sized, show sourced market dynamics instead, including the regulatory angle.
