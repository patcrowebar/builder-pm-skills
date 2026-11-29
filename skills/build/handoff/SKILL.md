---
name: handoff
description: Start and close Claude Code work sessions with an honest, one-screen handoff note so nothing is lost between sessions. Use when the user says "wrap up", "close out", "I'm done for today", "I have to go", "hand off", "save where we are", "where was I", "pick up where we left off", "let's continue", or types /handoff, /handoff start, or /handoff close. Works for building software, drafting documents, and brainstorming. Also use at the start of a session when HANDOFF.md exists and project memory says to offer it.
---

# Handoff

Start when you sit down. Close when you get up.

This skill ends a work session with an honest, short note on where things stand (HANDOFF.md), and starts the next session by reading that note back. It works like a nurse's shift-change handoff, between today's session and tomorrow's.

The person using this skill is often non-technical and may never have heard of git. Speak plain English at all times. Never show git commands, commit hashes, or jargon in what you say to them unless they ask. Say "save history" for git, "snapshot" for commit, and "roll back" for restoring an earlier snapshot.

## Pick the mode

- `/handoff start`, "where was I", "pick up where we left off", "let's continue" → **Start**
- `/handoff close`, "wrap up", "I'm done for today", "I have to go", "save where we are" → **Close**
- Bare `/handoff`: if the session just began and HANDOFF.md exists, run **Start**. If real work happened this session, run **Close**. If unclear, ask in one line: "Starting or wrapping up?"

## Settings file

Choices the person makes once are stored in `handoffs/settings.md` so you never ask twice. Read it at the start of either mode. Create it the first time you need to record a choice. Format:

```
# Handoff settings
- save_history: on | declined
- auto_snapshots: on | declined
- start_nudge: added | declined
```

A "declined" choice is final. Do not ask again unless the person brings it up.

---

## Start

Do these in order. Keep the whole thing quick: the person wants to get to work.

### 1. Check save history (git)

Run `git rev-parse --is-inside-work-tree` silently.

- **Git is on:** say nothing about it. Continue.
- **Git is off and settings say declined:** continue without it.
- **Git is off and no choice recorded:** ask once:
  > "Want me to turn on save history for this project? It keeps snapshots of your files so we can always roll back if something breaks. Takes a few seconds, nothing for you to learn. I'll also save a snapshot automatically each time you start or close a session. OK?"
  - **Yes:** set up git (see "Setting up save history" below), record `save_history: on` and `auto_snapshots: on`.
  - **No:** record `save_history: declined`. Continue without git.
  - If they want save history but not automatic snapshots, record `auto_snapshots: declined` and only snapshot when they ask.

If git was already on but `auto_snapshots` has no recorded choice, ask once: "Want me to save a snapshot automatically each time you start or close a session?"

### 2. Check for a missed Close

The last session ended without a Close if any of these are true:

- With git: the most recent handoff snapshot (message starts with `handoff: start` or `handoff: close`) is a `handoff: start`, OR there are snapshots or unsaved file changes after the last `handoff: close`.
- Without git: project files were modified after HANDOFF.md was last written.

In both cases, ignore changes that only touch HANDOFF.md, the `handoffs/` folder, or CLAUDE.md. Close itself writes those, so they are not signs of a missed Close.

Ignore this check on a brand-new project with no HANDOFF.md and no prior handoff snapshots.

If the last Close was missed, run **Recovery** (below) before continuing.

### 3. Take a "before" snapshot

If git is on, `auto_snapshots: on`, and there are unsaved changes, save a snapshot with the message `handoff: start - <YYYY-MM-DD HH:MM>`. Follow the "Snapshot rules" below. Mention it in one line: "Saved a snapshot of changes made since last time."

If there are no unsaved changes, still create an empty marker snapshot (`git commit --allow-empty -m "handoff: start - <YYYY-MM-DD HH:MM>"`) so Close can tell where this session began. Say nothing about the marker.

### 4. Read the handoff and confirm the plan

If HANDOFF.md exists, read it (only HANDOFF.md, never the archive, unless asked). Then give the person a short orientation, no more than 6 lines:

- Where we left off (one line)
- Anything broken or unverified that matters now
- Open questions waiting on them
- The proposed next step

End with: "Want to pick up there, or do something else first?" Do not change any files until they answer.

If no HANDOFF.md exists, say: "No handoff yet. This looks like a fresh start. What are we working on?"

### 5. Offer the start nudge (first run only)

If CLAUDE.md does not contain the nudge line and settings have no `start_nudge` choice, ask once:

> "Want me to add one line to your project memory so I offer to pick up where you left off at the start of every session? You won't have to remember to ask."

On yes, append this line to CLAUDE.md (create the file if missing) and record `start_nudge: added`:

```
- At the start of each session, if HANDOFF.md exists, offer to run /handoff start before doing anything else.
```

On no, record `start_nudge: declined`.

---

## Close

The person is walking out the door. Ask at most one question. Finish in about a minute.

### 1. Name the session type

Decide which kind of session this was:

- **Build:** working software was created or changed (code, config, database, app behavior).
- **Thinking:** brainstorming, deciding, or drafting documents (PRDs, briefs, plans) with no software changes.
- **Mixed:** both.

Say it in one line so they can correct you: "This looked like a build session, so I'll write it up that way." If they correct you, use their answer.

### 2. Gather evidence

Prefer evidence over memory. In order:

1. **Save history (if git is on):** find the most recent `handoff: start` snapshot and compare everything since then, including unsaved changes (`git diff --stat`, `git status`, `git log` since that snapshot). This is the record of what actually changed.
2. **Files:** read the changed files where needed to describe what changed in plain English.
3. **The conversation:** for decisions, reasoning, ideas, what was ruled out, and anything not captured in files.

If git is off, or the conversation was long enough that early details may have been compressed, mark the note: `Written partly from memory; details may be incomplete.`

### 3. Archive the previous note

If HANDOFF.md exists, move it to `handoffs/YYYY-MM-DD-HHMM.md` using the date and time from that note's header (or the file's modified time if the header is missing). Create `handoffs/` if needed.

### 4. Write the new HANDOFF.md

Use the format in `templates/handoff.md`. Rules:

- **One screen.** About 40 lines maximum. Cut words, not sections. Every line must earn its place.
- **Shared core in every note:** Goal, Decisions, Open questions, Watch-outs, Worth remembering long-term, Next step, Resume prompt.
- **Adaptive section:** Build sessions get "Status" and "Rollback point." Thinking sessions get "Where the thinking stands." Mixed sessions get both.
- **Plain English.** Describe what changed in terms of what the product does, not file names. File names go in parentheses only when they help.
- **Leave out empty sections** rather than writing "None."

**Honest status rules (build sessions):**

- **Verified:** only if, in this session, the person said they saw it work, or a test or command was run and you saw it pass.
- **Unverified:** you built or changed it but nobody confirmed it works. This is the default. Saying "should work" is unverified.
- **Broken:** known not to work, with what happens when you try.

Never upgrade unverified to verified because the code looks right.

**Thinking session rules:**

- **Decided:** the person explicitly chose it.
- **Leaning:** the person favored it but did not commit.
- **Open:** still being explored.
- **Ruled out:** what was rejected, and why, in one line each. This is the most valuable part of a thinking handoff. Do not skip it.

Your own suggestions are never "decided" unless the person explicitly agreed.

**Resume prompt:** write a complete, self-contained prompt the person can paste into a fresh session, ready to go with no edits. It names the project, says to read HANDOFF.md, and states the specific next task.

**Rollback point:** choose the snapshot summary now (for example `login works, signup broken`) and name it in the note, then save that snapshot in the next step.

### 5. Save the snapshot

If git is on and `auto_snapshots: on`, save a snapshot following the "Snapshot rules", with message `handoff: close - <the summary named in the note>`. It includes the new HANDOFF.md and the archive move. This is the rollback point.

Save it now, before the memory question, so the snapshot exists even if the person leaves without answering.

### 6. Offer long-term memory additions

List items in "Worth remembering long-term" only if they pass the month test: would this still matter a month from now? Examples: a chosen tech stack, a target user, a naming decision, a rule like "never use library X."

Then ask the one question of Close:

> "Want me to add these [N] items to project memory (CLAUDE.md) so every future session knows them?"

- **Yes:** append them to CLAUDE.md under a `## Decisions` heading (create the heading if missing). Only add lines. Never edit, reorder, or delete anything already in CLAUDE.md.
- **No:** leave them in the handoff only.

If there are no long-term items, skip this question entirely.

### 7. Sign off

Finish with no more than 3 lines:

- One line on where things stand
- The snapshot line, if one was saved: "Saved a snapshot you can roll back to."
- "Next time, say 'where was I' or type /handoff start."

---

## Recovery (missed Close)

When Start finds the last session ended without a Close:

1. Tell them plainly: "Looks like the last session ended without a handoff. Let me piece it together."
2. If git is on and `auto_snapshots: on`, save a snapshot: `handoff: close - recovered`.
3. Rebuild what you can from evidence: changes since the last `handoff: close` (or since HANDOFF.md was written, if git is off), the last HANDOFF.md, and the changed files.
4. Ask at most three short questions to fill gaps. Good ones: "Was [X] working when you stopped?", "What were you trying to get done?", "Anything you decided that I should know?"
5. Archive the old note and write a new HANDOFF.md as in Close, with this line under the header: `Recovery handoff: rebuilt from files and your answers, not written at the end of the session.`
6. Continue with Start step 3.

---

## Setting up save history

When the person says yes to save history:

1. Run `git init` in the project folder.
2. Create or update `.gitignore` so it includes at least:
   ```
   .env
   .env.*
   *.pem
   *.key
   node_modules/
   .DS_Store
   ```
3. Save the first snapshot following the "Snapshot rules", with message `handoff: start - first snapshot`.
4. Tell them in one line: "Save history is on. I'll handle the snapshots; you never need to touch it."

If git is not installed, say so in plain English and offer to walk them through installing it step by step. Do not install anything without their go-ahead. Continue without git in the meantime.

## Snapshot rules

Every snapshot this skill saves must follow these rules:

- **Never push.** Never run `git push` or anything that sends files to GitHub or any remote. Snapshots stay on this computer. Publishing is the person's decision, made separately.
- **Never save secrets.** Before saving, check the files about to be included. If any file looks like it holds secrets (names like `.env`, `credentials`, `secret`, `*.pem`, `*.key`, `service-account*.json`, or contents that look like API keys or passwords), do not include it. Add it to `.gitignore`, then tell the person in one line which file you kept out and why.
- **Never destroy history.** Never run `git reset --hard`, `git clean`, `git checkout` of files, `git rebase`, or anything that discards work, unless the person explicitly asks to roll back.
- **Rolling back only on request.** If they ask to roll back, first save a snapshot of the current state (so the rollback itself can be undone), confirm in plain English what will change, then do it.
- **Skip huge files.** Do not include single files over 50 MB. Tell them in one line.
- **Messages start with `handoff:`** so this skill can find its own snapshots later.

## What this skill does not do

- It does not push to GitHub.
- It does not edit, reorganize, or delete anything in CLAUDE.md. It only adds lines, and only with a yes.
- It does not run on its own. The person triggers it (or the start nudge prompts Claude to offer it).
- It does not read the `handoffs/` archive during Start unless asked.
