# Teardown

**Drop the ceremony, keep the rigor.**

A Claude skill that coaches you through tearing down someone else's product. You use the product and bring back what you saw. It challenges your reads, keeps what you observed apart from what you're guessing, suggests sharper checks, and recommends a call. You decide.

Works in Claude chat and in Claude Code.

## Why

Most teardowns go wrong in the same three ways:

- **Guesses become facts.** "They gate exports to force upgrades" gets written down as an observation. Nobody can see a team's intent from outside the product.
- **A competitor becomes the evidence.** "Acme shipped it and it's getting buzz" turns into "we should build it." A competitor shipping something doesn't show that your customers want it.
- **The demo wins.** The product works beautifully on its sample project, and nobody tries it on messy real data.

This skill is the person across the table who asks "how do you know?", "what else could explain that?" and "does that carry over to your users?" before you commit.

## Two modes

- **Decision mode:** you're weighing a change to your own product. "Should I gate PDF exports like Acme does?" It ends with a recommended call, the smallest test that can start within 48 hours, and a decision rule with a read date.
- **Landscape mode:** you're scouting a competitor or market with no decision yet. "What is Acme's new summary really for?" It ends with a verdict that answers your one question, with confidence lowered for anything you skipped.

It picks the mode from what you're trying to do, and asks one question when that's unclear.

## What it does

1. **Labels every piece of evidence** as observed, reported or inferred. In decision mode it also marks each one as about the competitor or about your customers.
2. **Asks for a rival explanation** for any read that could change your call, plus a check that would tell the two apart.
3. **Uses general product knowledge for reasoning, never as evidence.** That knowledge is labeled Background.
4. **Suggests and recommends, and you decide.** When you override a recommendation, it doesn't argue. It offers once to set a read date for the path you chose, and it keeps the evidence against your call in the write-up.
5. **Writes it up** with three closing blocks: evidence against the call, open unknowns, and your reasoning if you overrode it.

It never browses or clicks through the product for you.

## How it runs

Type `/teardown` and say what you're looking at. It only starts on `/teardown`.

- **Claude chat:** the write-up goes in a doc if docs are available, otherwise in the conversation.
- **Claude Code:** the write-up goes in the conversation, and at the end it offers to save it as `teardowns/<product>-<date>.md`. It saves only if you say yes.

## Install in Claude chat (claude.ai or the desktop app)

1. Go to **Settings > Capabilities** and turn on **Code execution and file creation** (in newer layouts it's called **Create and edit files**). Skills need this on.
2. Download the `teardown` folder from this repo (`skills/decide/teardown`).
3. Zip the folder itself, not the files inside it. On a Mac: right-click the `teardown` folder and choose **Compress**. On Windows: right-click, then **Send to > Compressed (zipped) folder**.
4. Go to **Customize > Skills**, click **+**, then **+ Create skill**, then **Upload a skill**, and choose the zip file.
5. Turn the skill on with the toggle next to it.

On a Team or Enterprise plan, an owner may need to turn on skills for your organization first. If the upload fails, check that you zipped the folder (not its contents) and that the folder is still named `teardown`.

## Install in Claude Code

Open Claude Code and paste this prompt:

```
Install the "teardown" skill for me as a personal skill so it works in all my projects. Create the folder ~/.claude/skills/teardown and copy everything from the skills/decide/teardown folder of this repo into it, keeping the same structure (SKILL.md, references, templates, examples, evals, README.md). Then confirm it worked by telling me whether /teardown shows up as an available skill. Walk me through anything I need to do in plain English.
```

If you downloaded the files instead of cloning the repo, tell Claude where the downloaded `teardown` folder is.

## Try it in 10 minutes

1. Pick a competitor feature you've been tempted to copy.
2. Type: "/teardown Should I add <feature> like <competitor> did?"
3. Answer its questions, then go use their product and report back what you saw.
4. Ask for its recommendation, and accept, change or reject it.

## Teardown or Problem Unpacker?

Both are Decide skills, and both push for customer evidence.

- **Saw it in a competitor?** Start with Teardown.
- **Your own idea?** Start with [Problem Unpacker](../unpack/).

When a teardown ends in "test first," [Bet Review](../bets/) can set the stop rules and [Build Brief](../build-brief/) can scope the build.

## Files

| File | What it is |
| --- | --- |
| `SKILL.md` | Routing, the coaching rules and the output rules |
| `references/decision.md` | Decision mode: frame, observe and challenge, lenses, decide |
| `references/landscape.md` | Landscape mode: header, seven sections, verdict |
| `templates/` | The write-up format for each mode |
| `examples/` | A decision run with an override, a landscape write-up with skipped sections, and a bad teardown with notes on why |
| `evals/evals.json` | 20 test cases (10 judgment, 10 compliance) plus a checklist every run must pass |

Part of [Product Thinking Skills](../../../README.md). MIT license.
