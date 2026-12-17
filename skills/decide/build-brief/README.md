# Build Brief

**Decide what done looks like before the AI does.**

A Claude skill that turns a defined problem or opportunity into a one-screen assignment for an AI coding tool. It covers what to build, what done looks like, what's not in this build, and who decided what. It ends with a ready-to-paste prompt that starts the build, and the go stays yours.

Works in Claude chat and in Claude Code.

## Why

PRDs are too heavy, and a one-line prompt is too thin. Between "we know the problem" and "the AI is writing code," every gap gets filled by the agent, and its fills are product decisions.

- **AI coding tools do more, not less.** They add features you didn't ask for, decide what "done" means, and rewrite things that already worked.
- **Nobody pushes back on scope.** On a team, an engineer asks "is that in or out?" Building alone, nobody does.
- **You can't review the code.** If you're not technical, the decisions you write down before the build are the only control you reliably have.

A contractor doesn't start on a kitchen with "make it nice." They get a work order: which room, what finished looks like, what not to touch, and when to call before going further. This skill writes that work order.

## What it does

1. **Reads the problem.** From Problem Unpacker's brief, or from what you say. If the problem is still vague, it offers to unpack first or "brief it anyway."
2. **Drafts first, then asks up to three questions.** Only questions whose answers change what gets built. Say "just give me the brief" to skip them.
3. **Cuts big requests to a first slice.** The smallest useful piece, testing the riskiest unknown first. The rest is listed as "later."
4. **Fences the build.** Names what's not in this build, including the extras an AI would helpfully add.
5. **Writes checks you can do yourself.** "Open X, do Y, see Z," including one for when things go wrong.
6. **Shows who decided what.** Your decisions, its assumptions for you to confirm, and what the agent is free to choose.
7. **Sets guardrails.** What must keep working, what not to touch, and when the agent must stop and ask.
8. **Hands off.** A ready-to-paste prompt: the agent plays its plan back, waits for your go, builds only what's in scope, then reports what changed.

Build Brief defines what we intend to build. [Reality Check](../../prove/reality-check/) establishes whether we built it. Ship Gate (coming soon) decides whether we're ready to release it. Build Brief is safe to use on its own.

## How it runs

- **Claude chat:** say "write the build brief," or paste the prompt Problem Unpacker gave you. Paste the finished brief into whatever you build with: Claude Code, Lovable, Cursor, Replit.
- **Claude Code:** the same, or type `/build-brief`. It takes a quick, read-only look at your project to list what must keep working, and offers to save the brief as `briefs/build-<short-name>.md`. It only saves if you say yes, and it never starts building until you give the go.

## Install in Claude chat (claude.ai or the desktop app)

1. Go to **Settings > Capabilities** and turn on **Code execution and file creation** (in newer layouts it's called **Create and edit files**). Skills need this on.
2. Download the `build-brief` folder from this repo (`skills/decide/build-brief`).
3. Zip the folder itself, not the files inside it. On a Mac: right-click the `build-brief` folder and choose **Compress**. On Windows: right-click, then **Send to > Compressed (zipped) folder**.
4. Go to **Customize > Skills**, click **+**, then **+ Create skill**, then **Upload a skill**, and choose the zip file.
5. Turn the skill on with the toggle next to it.

On a Team or Enterprise plan, an owner may need to turn on skills for your organization first. If the upload fails, check that you zipped the folder (not its contents) and that the folder is still named `build-brief`.

## Install in Claude Code

Open Claude Code and paste this prompt:

```
Install the "build-brief" skill (Build Brief) for me as a personal skill so it works in all my projects. Create the folder ~/.claude/skills/build-brief and copy everything from the skills/decide/build-brief folder of this repo into it, keeping the same structure (SKILL.md, templates, examples, evals, README.md). Then confirm it worked by telling me whether /build-brief shows up as an available skill. Walk me through anything I need to do in plain English.
```

If you downloaded the files instead of cloning the repo, tell Claude where the downloaded `build-brief` folder is.

## Try it in 60 seconds

1. Think of a feature you're about to build.
2. Say: "Write the build brief for <your feature>."
3. Answer its questions, or say "just give me the brief."
4. Read "Not in this build" and "Done when." That's the fence and the finish line.

## Works best with Problem Unpacker

[Problem Unpacker](../unpack/) finds the real problem, who has it, and the riskiest assumption, then ends with a ready-to-paste prompt that starts Build Brief.

## Files

| File | What it is |
| --- | --- |
| `SKILL.md` | The instructions Claude follows |
| `templates/build-brief.md` | The build brief format |
| `examples/` | A brief picked up from Problem Unpacker and saved in Claude Code, a cold start cut to a first slice, and two bad briefs (too thin, too heavy) with notes on why |
| `evals/evals.json` | 13 test cases plus a short checklist every run must pass |

Part of [Product Thinking Skills](../../../README.md). MIT license.
