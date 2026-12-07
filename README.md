# LaunchPad

A Claude plugin that coaches a founder with the method taught in the HEC Startup LaunchPad prep course: three days, six sessions, from an idea to a pitch investors take seriously.

It does not write your deck. The course is clear on that point: about 80% of the decks a jury receives are now AI-generated, and they are weak and recognisable. The plugin does what the instructors do instead: it asks what your claims rest on, applies the course's tests, says plainly what fails, and sends you to find out from real customers and real sources.

## Skills

| Skill | What it does |
| --- | --- |
| `/launchpad:coach` | The general coach. Triggers on its own when you talk about your startup: segment, problem, competitors, market, pricing, differentiation, funding, team |
| `/launchpad:idea-check` | Stress-tests an idea on seven tests and returns a verdict, a Challenge Canvas and the things to verify |
| `/launchpad:market-sizing` | Sizes the target market bottom-up, lists the assumptions to verify and drafts the 40-second script |
| `/launchpad:discovery` | Target list, outreach messages, the forwardable blurb, the six-step interview guide, and a debrief of your interview notes |
| `/launchpad:deck-review` | Reviews a deck: titles test, coherence, the eight rows, design, sources, checklist, and the questions it will trigger |
| `/launchpad:jury` | Rehearsal in front of a simulated investor jury: 6-minute pitch, questions one at a time, then marks and comments |
| `/launchpad:journey` | The five skills above in the order of the course, on one project. Each stage uses the results of the previous one. It stops where you have to go and interview customers or write your deck, and gives you a summary to resume from |

Examples:

```
/launchpad:idea-check an AI agent that prepares succession files for notaries
/launchpad:market-sizing scheduling software for champagne houses that offer visits
/launchpad:discovery interview restaurant owners with 2 to 5 sites who use a paper schedule
/launchpad:deck-review ~/Documents/deck.pdf
/launchpad:jury ~/Documents/deck.pdf fr
/launchpad:journey a copilot for the dispatchers of private ambulance companies
/launchpad:journey resume launchpad-journey.md
```

## What it will not do

These limits come from the course.

- Write your deck or your argument from nothing. It reviews and tightens what you bring.
- Give you market figures from memory. Every number comes with a source to open, or is marked as an assumption.
- Tell you that your problem exists or that people will pay. Only interviews can.
- Automate outreach. Messages are drafted for you to personalise and send by hand.

## The course inside

The `references/` folder holds the course notes, one file per session:

1. Startup basics: the pitch framework, what a startup is, what investors expect, why startups fail
2. Challenge, customer segment and problem
3. Market opportunity, value proposition and revenue model
4. Funding, differentiation and the team slide
5. Customer discovery and networking
6. The pitch deck: examples, slide design, format, checklist

The notes were compiled from the session summaries, transcripts and slides of the November 2026 prep session given by Rémi Rivas and Mathias Abramovicz. Figures are as quoted by the speakers and were not independently checked.

## Installation

You need [Claude Code](https://claude.com/claude-code). In a session, run:

```
/plugin marketplace add elopin42/plugin_preplaunchpad
/plugin install launchpad@plugin-preplaunchpad
```

To update an installed copy to the latest version:

```
/plugin marketplace update plugin-preplaunchpad
/plugin update launchpad@plugin-preplaunchpad
/reload-plugins
```

To try it from a local copy without installing:

```
claude --plugin-dir /path/to/plugin_preplaunchpad
```

## License

MIT for the plugin. The method and the course content belong to their authors.
