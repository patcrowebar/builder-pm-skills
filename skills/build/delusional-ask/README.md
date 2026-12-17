# Delusional Ask

**Ask for more than you would, then make it prove it.**

A Claude skill that catches a timid ask before you send it to your AI tool. It shows you three bolder versions (10x, 100x and delete half), each with one test that proves it worked and fails on today's product. You pick one, mix them, or keep your original. It hands back one complete prompt to paste.

Works in Claude chat and in Claude Code.

Inspired by [Lauren Tan's (@poteto) post](https://x.com/poteto/status/2126754224843473374) arguing that your prompts should feel a little delusional. The same post inspired /be-delusional, an open-source skill by Dan McAteer and Attention Heads that rewrites one modest prompt into one bold prompt, verified with tests, benchmarks or proofs. Delusional Ask takes the idea in a different direction for builder PMs: three versions to choose from, always including a delete half, each with a test a person can do and see.

## Why

You only get what you think to ask for.

- **Small asks get small results.** "Fix the color of this button" gets a new color and nothing more. The AI won't tell you what you could have asked for.
- **Nobody asks to remove things.** The best version of a feature is often less: one step gone, one screen gone. PMs rarely ask for that, and the AI never offers.
- **Bold asks without proof are wish lists.** "Plan my whole week of dinners" is exciting until the AI says it's done and you can't tell whether it is.

## What it does

1. **Three versions, every time.**
   - **10x:** the same job, done far better for the same person.
   - **100x:** the whole job behind the ask, solved end to end.
   - **Delete half:** the same outcome by taking something away.
2. **One pass test per version.** A short sequence you can do in under a minute, ending in one result you can see: "type 'eggs, spinach' and see at least 3 real recipes." It checks everything the version promises, in two checks at most, so the AI can't skip a part and still pass.
3. **Proof the test is real.** Each test says why it fails today. A test that passes before anything is built is broken.
4. **You pick.** One version, a mix, or your original. It doesn't recommend.
5. **One prompt back.** Complete and ready to paste, with the test and the fail-first instruction built in.

### The fail-first test

It's the pass test, run once **before** the build, when it should fail. Then it's run again after the build, when it should pass. One test, run twice.

If a test passes before anything is built, it's saying yes to everything. "The page loads" passes today, passes after the build, and would pass even if nothing was built. Watching it fail first proves it can tell built from not built. It's like testing a metal detector over empty sand before you trust it.

## How it runs

- **Claude chat:** type `/delusional-ask` and your ask, or ask "what's the 10x version of this ask?" You get the versions and tests, then a prompt to paste into whatever AI tool you build with. That tool runs the test.
- **Claude Code:** the same, plus two steps. Before building, it runs the test and shows you it failing, then waits for your go-ahead. After building, it runs the same test again and tells you whether it passed.

It only runs when you ask. It never jumps in on an ordinary request.

## Install in Claude chat (claude.ai or the desktop app)

1. Go to **Settings > Capabilities** and turn on **Code execution and file creation** (in newer layouts it's called **Create and edit files**). Skills need this on.
2. Download the `delusional-ask` folder from this repo (`skills/build/delusional-ask`).
3. Zip the folder itself, not the files inside it. On a Mac: right-click the `delusional-ask` folder and choose **Compress**. On Windows: right-click, then **Send to > Compressed (zipped) folder**.
4. Go to **Customize > Skills**, click **+**, then **+ Create skill**, then **Upload a skill**, and choose the zip file.
5. Turn the skill on with the toggle next to it.

On a Team or Enterprise plan, an owner may need to turn on skills for your organization first. If the upload fails, check that you zipped the folder (not its contents) and that the folder is still named `delusional-ask`.

## Install in Claude Code

Open Claude Code and paste this prompt:

```
Install the "delusional-ask" skill for me as a personal skill so it works in all my projects. Create the folder ~/.claude/skills/delusional-ask and copy everything from the skills/build/delusional-ask folder of this repo into it, keeping the same structure (SKILL.md, templates, examples, evals, README.md). Then confirm it worked by telling me whether /delusional-ask shows up as an available skill. Walk me through anything I need to do in plain English.
```

If you downloaded the files instead of cloning the repo, tell Claude where the downloaded `delusional-ask` folder is.

## Try it in 60 seconds

1. Think of the next small thing you were about to ask your AI tool for.
2. Type `/delusional-ask` followed by that ask.
3. Read the delete half first. It's the one you'd never have asked for.
4. Pick one, and paste the prompt.

## Files

| File | What it is |
| --- | --- |
| `SKILL.md` | The instructions Claude follows |
| `templates/delusional-ask.md` | The versions format and the final prompt format (also built into SKILL.md) |
| `examples/` | A mix of two versions in chat, a Claude Code run that shows the test failing before the build and passing after, and a bad run with fantasy versions and tests that can't fail, with notes on why |
| `evals/evals.json` | 10 test cases plus a short checklist every run must pass |

Part of [Product Thinking Skills](../../../README.md). MIT license.
