# Reality Check

**Show me, don't tell me.**

A Claude skill that checks whether one feature the AI says is done really works. It separates what's verified from what's unverified, broken or faked. The agent looks behind the screen; you check the screen. It ends with an honest one-screen check and a ready-to-paste prompt that sends any problems back to your build tool. It never fixes anything, and whether it's done stays your call.

Works in Claude chat and in Claude Code.

## Why

AI coding tools often report success while leaving placeholder features or fake data behind. Clicking through by hand doesn't catch it.

- **Fakes look real on screen.** Sample data looks exactly like real data. A Save button that saves nothing looks fine until you refresh.
- **The builder marks its own homework.** "Done, all checks pass" comes from the agent that did the build.
- **You can't open the code.** An engineer would look behind the screen. If you're not technical, "it looks like it works" turns into "it works."

When a contractor says the kitchen is finished, you don't just look at it. You run the tap, open the drawers and flip the switches. This skill is that walk-through.

## What it does

1. **Sets the bar.** Your build brief's "Done when" checks, exactly as written. With no brief, it drafts a few checks for you to confirm.
2. **Looks behind the screen (Claude Code).** A read-only look for sample data, buttons with nothing behind them, stand-ins for real services and tests that don't cover anything. It runs your existing tests only when that's safe.
3. **Hands you the checks.** "Do this, you should see that," with tests built in that expose fakes: refresh it, change something, send it to yourself.
4. **Grades every check honestly.** Verified (someone saw it work), Unverified (nobody has yet), Broken, or Faked, each with how we know.
5. **Lists what wasn't checked.** Always.
6. **Flags extras.** Anything built that your brief said was not in this build.
7. **Recommends, and hands back.** "Send it back," "looks done to me," or "not enough checked to say," plus a ready-to-paste prompt for your build tool.

Build Brief defines what we intend to build. Reality Check establishes whether we built it. Ship Gate (coming soon) decides whether we're ready to release it. Reality Check is safe to use on its own.

## How it runs

- **Claude chat:** say "reality check this" and paste what your build tool reported, or your build brief. It can't see your code in chat, so it says so and leans on checks you do by hand. Works for anything you build with: Lovable, Cursor, Replit, Claude Code.
- **Claude Code:** the same, or type `/reality-check`. It also looks behind the screen, read-only, and offers to save the check as `briefs/check-<short-name>.md`, next to your build brief. It only saves if you say yes, and it never changes your code. Best run in a fresh session, so the session that built the feature isn't checking itself.

## Install in Claude chat (claude.ai or the desktop app)

1. Go to **Settings > Capabilities** and turn on **Code execution and file creation** (in newer layouts it's called **Create and edit files**). Skills need this on.
2. Download the `reality-check` folder from this repo (`skills/prove/reality-check`).
3. Zip the folder itself, not the files inside it. On a Mac: right-click the `reality-check` folder and choose **Compress**. On Windows: right-click, then **Send to > Compressed (zipped) folder**.
4. Go to **Customize > Skills**, click **+**, then **+ Create skill**, then **Upload a skill**, and choose the zip file.
5. Turn the skill on with the toggle next to it.

On a Team or Enterprise plan, an owner may need to turn on skills for your organization first. If the upload fails, check that you zipped the folder (not its contents) and that the folder is still named `reality-check`.

## Install in Claude Code

Open Claude Code and paste this prompt:

```
Install the "reality-check" skill (Reality Check) for me as a personal skill so it works in all my projects. Create the folder ~/.claude/skills/reality-check and copy everything from the skills/prove/reality-check folder of this repo into it, keeping the same structure (SKILL.md, templates, examples, evals, README.md). Then confirm it worked by telling me whether /reality-check shows up as an available skill. Walk me through anything I need to do in plain English.
```

If you downloaded the files instead of cloning the repo, tell Claude where the downloaded `reality-check` folder is.

## Try it in 60 seconds

1. Pick a feature your AI tool recently said was done.
2. Say: "Reality check <the feature>," and paste what the tool reported.
3. Do the checks it gives you, and tell it what you saw.
4. Read "Not checked." That's what you still don't know.

## Works best with Build Brief

[Build Brief](../../decide/build-brief/) writes the "Done when" checks before the build starts, so Reality Check has a fixed bar to check against. Its start-building prompt asks the agent to report how each check went, which Reality Check then checks for real.

## Files

| File | What it is |
| --- | --- |
| `SKILL.md` | The instructions Claude follows |
| `templates/reality-check.md` | The check format |
| `examples/` | A check from a saved build brief in Claude Code that catches faked data, a cold check in chat from a pasted build report, and a bad "all checks passed" rubber stamp with notes on why |
| `evals/evals.json` | 12 test cases plus a short checklist every run must pass |

Part of [Product Thinking Skills](../../../README.md). MIT license.
