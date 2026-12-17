# Handoff

**Start when you sit down. Close when you get up.**

A Claude Code skill that ends every work session with an honest, one-screen note on where things stand, and starts the next session by reading it back. Stop at any point and pick back up in under two minutes, with nothing lost.

## Why

Every AI session starts from zero. Today's session knows everything; tomorrow's knows nothing. Long sessions make it worse, because Claude compresses older parts of the conversation and details blur.

Hospitals solve this with a structured shift-change handoff. This skill is the same idea for AI builds.

## What it does

**`/handoff close`** (or "wrap up", "I'm done for today")
- Saves a snapshot of your files you can roll back to
- Writes HANDOFF.md: what changed, what's verified, what's broken, what's decided, what's next
- Ends with a ready-to-paste prompt for next time

**`/handoff start`** (or "where was I", "pick up where we left off")
- Reads the last handoff and confirms the plan before touching anything
- Catches it if you closed the app without wrapping up, and rebuilds what it can

It works for building software, drafting documents, and brainstorming. Thinking sessions get their own format: decided, leaning, open, and what you ruled out and why.

## What makes it different

- **Honest status.** Nothing is marked "working" unless someone actually saw it work.
- **Evidence, not memory.** It checks what actually changed in your files instead of trusting the AI's recall.
- **No technical setup.** If your project doesn't have save history (git), it offers to turn it on for you. You never need to learn git.
- **Safe by default.** It never sends anything to GitHub and never saves secret files like `.env`.

## Install (Claude Code desktop app)

Open Claude Code and paste this prompt:

```
Install the "handoff" skill for me as a personal skill so it works in all my projects. Create the folder ~/.claude/skills/handoff and copy everything from the skills/build/handoff folder of this repo into it, keeping the same structure (SKILL.md, templates, examples, evals, README.md). Then confirm it worked by telling me whether /handoff shows up as an available skill. Walk me through anything I need to do in plain English.
```

If you downloaded the files instead of cloning the repo, tell Claude where the downloaded `handoff` folder is.

## Try it in 60 seconds

1. Open any project in Claude Code and type `/handoff start`. Say yes to turning on save history.
2. Do a little work, or just brainstorm something.
3. Type `/handoff close` and read the HANDOFF.md it writes.
4. Start a fresh session and type `where was I`.

## Files

| File | What it is |
| --- | --- |
| `SKILL.md` | The instructions Claude follows |
| `templates/handoff.md` | The handoff note format |
| `examples/` | A good build handoff, a good thinking handoff, and a bad one with notes on why |
| `evals/evals.json` | Test cases for checking the skill behaves |

## What it creates in your project

- `HANDOFF.md`: the current handoff note
- `handoffs/`: older notes, dated, plus `settings.md` with your one-time choices
- One line in `CLAUDE.md` (only if you say yes) so Claude offers to pick up where you left off

Part of [Product Thinking Skills](../../../README.md). MIT license.
