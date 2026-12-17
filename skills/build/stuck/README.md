# Stuck

**Pull over before you're lost.**

A Claude Code skill that breaks the debugging spiral. It stops the AI from changing code, gets back to the last version that worked, finds the real cause, and then fixes one thing at a time.

## Why

You know the loop. Something breaks. You say "fix it." Still broken. "Fix it" again. Now something else is broken too. Twenty minutes and a pile of credits later, it's worse than when you started.

Three things make it a trap:
- Each fix piles on the last, so the original problem gets buried.
- The AI gets stuck on its first theory and keeps patching the same wrong spot.
- If you can't read code, you can't tell when to stop.

When you're lost while driving, the fix isn't more random turns. You pull over, go back to the last road you recognized, and check the map. That's this skill.

## What it does

1. **Stops.** No more code changes until there's a diagnosis.
2. **Takes stock.** The exact symptom, what's been tried, and what's changed since it last worked.
3. **Gets back to safe ground.** Offers to roll back to the last version that worked (undoable).
4. **Diagnoses before fixing.** Two or three possible causes and the cheapest way to tell them apart, often something you check rather than more code changes.
5. **Writes STUCK.md.** A one-screen brief with a ready-to-paste prompt for a fresh session. A clean start often finds the problem fast.
6. **Fixes one thing at a time.** Each failed fix is undone before the next.
7. **Records the lesson,** so the same mistake isn't repeated.

## When it runs

- Type `/stuck`, or say "we're going in circles."
- Claude offers it on its own when the same bug survives three fixes. After the first run, it can add one line to your project memory (CLAUDE.md) to make that even more reliable.

## Install (Claude Code desktop app)

Open Claude Code and paste this prompt:

```
Install the "stuck" skill for me as a personal skill so it works in all my projects. Create the folder ~/.claude/skills/stuck and copy everything from the skills/build/stuck folder of this repo into it, keeping the same structure (SKILL.md, templates, examples, evals, README.md). Then confirm it worked by telling me whether /stuck shows up as an available skill. Walk me through anything I need to do in plain English.
```

If you downloaded the files instead of cloning the repo, tell Claude where the downloaded `stuck` folder is.

## Works best with Handoff

[Handoff](../handoff/) saves snapshots at the start and end of every session, which gives Stuck a clean "last worked" point to roll back to. Stuck works without it (and without git), but with no rollback.

## Files

| File | What it is |
| --- | --- |
| `SKILL.md` | The instructions Claude follows |
| `templates/stuck.md` | The diagnostic brief format |
| `examples/` | An open brief, the same brief solved, and a spiral showing where the skill steps in |
| `evals/evals.json` | Test cases for checking the skill behaves |

Part of [Product Thinking Skills](../../../README.md). MIT license.
