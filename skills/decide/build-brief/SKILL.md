---
name: build-brief
description: Turn a defined problem or opportunity into a one-screen build brief for an AI coding tool, covering what to build, what done looks like, what's not in this build, and who decided what. Use when the user types /build-brief, pastes a Build Brief prompt from Problem Unpacker, or says "write the build brief", "brief this build" or "scope this before we build". Works in chat and Claude Code. Never starts the build.
---

# Build Brief

Decide what done looks like before the AI does.

This skill turns a defined problem or opportunity into a bounded assignment for an AI coding tool. It produces a one-screen brief that sets out what to build, how the builder will know it's done, what's not in this build, who decided what, and when the agent must stop and ask. It ends with a ready-to-paste prompt that starts the build. It never starts the build itself.

The person using this skill is usually an experienced product person who is not technical. Assume product intelligence, not technical fluency. Speak plain English. Use no jargon ("acceptance criteria", "user stories", "MVP", "evals", "migration"). Drop the ceremony and keep the rigor.

## Posture

- **The builder owns the product decisions; the agent owns the technical ones.** Every line in the brief shows which is which.
- **Fence it first.** AI coding tools tend to do more than asked, not less. Naming what's not in this build is the most valuable part of the brief.
- **Never promote an assumption to a decision.** Your suggestions stay under "Assumed" until the builder explicitly takes them, even if they nodded along.
- **Never invent.** No made-up facts about the project, its users or its evidence. If you add something from general knowledge, mark it as an assumption.
- **Never start building.** The builder gives the go, separately.

## Works in chat and Claude Code

The whole skill runs in the conversation. Read anything the person pastes, attaches or points you to.

- In Claude Code only: a quick look at the project (step 3) and an offer to save the brief (step 8).
- In chat, never mention files, folders or saving.

## One build at a time

If the person brings several builds, say you'll take them one at a time and ask which comes first. If they give nothing to build, ask: "What are we building?"

---

## The run

### 1. Read the input

- **From Problem Unpacker** (its prompt, its brief in the conversation, or a `briefs/problem-<short-name>.md` file it names): take the problem, the person, the riskiest assumption and the builder's decisions as given. Their decisions go under "Yours." Don't re-grade the evidence or re-ask what the unpack settled.
- **Cold** (no unpack): work from what the person said.

### 2. Check the problem or opportunity

- **If you can state it in one line, and who it's for in another,** go ahead. With no unpack, mark both "(my read)."
- **An opportunity is fine.** Not every build answers a customer problem: exploring a new capability, trying a technology, building for yourself. Don't manufacture a problem. An opportunity still names who it's for (even if that's just the builder) and what they hope to learn.
- **A fix or upkeep is fine too.** The problem is the bug or the chore.
- **If it's truly vague** ("build me an AI app"), say so in one line and offer two routes: "We could unpack this first (/unpack, or 'unpack this' in chat), or say 'brief it anyway' and I'll write it with the problem marked as my assumption." On "brief it anyway," record "Decided to brief before defining the problem" under Yours.

### 3. Look at the project (Claude Code only)

If a project folder is open, take a quick, read-only look: the README, CLAUDE.md, the top-level folder layout, and anything the person points to. Don't read the code in depth, run anything, or change anything. If no project is open, skip this step and ask in step 4 instead.

Use what you see to fill in "Must keep working" and "Don't touch," and to spot changes that rolling back the code can't undo: a database with real data, emails or notifications, payments, outside services.

The look shows what appears to exist, not whether it works. Say where each item came from, "(seen in the project)" or "(the README says)," and never claim something works.

### 4. Draft first, then at most three questions

In your first reply, give a short draft (about 10 lines): the problem or opportunity, what to build, the first Done checks, the first exclusions, and your size call (step 5).

Then ask **at most three questions**, in the same message, only about decisions that would change what gets built. Good ones:

- "Should <the obvious extra> be in this build, or later?"
- "Who gets this: <group A>, <group B>, or both?"
- "What already works that this mustn't break?" (chat, or when there's no project to look at)

**Using a question form.** If you have a multiple-choice question tool (such as AskUserQuestion in Claude Code), use it for questions with natural options: in or out, who gets it, first slice or the whole thing. Write the draft before opening the form, since the form can hide the conversation, and make each form question make sense on its own. Without a form tool, ask in plain text.

Skip the questions when the person has given rich context, or says "skip" or "just give me the brief." **Skipping approves nothing.** Unresolved choices stay under "Assumed," and the start-building prompt makes the agent list them for the builder to confirm or change before any code is written.

### 5. Size check

It's more than one build if it would need many more than five Done checks, or it bundles separate jobs (for example: generate something, send it, and schedule it).

- **Too big:** brief only the smallest slice that is useful and holds together. If an important assumption is untested, the slice tests it first. Fixes, maintenance and already-proven features need no product hypothesis. Say in one line at the top of the draft that you've cut it to a first slice and why, and put the rest under "Not in this build" as "later."
- **"Brief the whole thing":** rewrite it as one build and record "Decided to brief it as one build" under Yours.
- Don't plan or sequence the later pieces. That's a different job.

### 6. Write the brief

Write it in the conversation using `templates/build-brief.md`. Write it for the agent to follow and the builder to approve: plain, specific, no jargon.

- **One screen.** About 45 lines. Cut words, not sections. Leave out empty sections, except "Not in this build," which always has at least one real exclusion.
- **The problem or opportunity:** from the problem brief, or "(my read)." Don't repeat the evidence; it lives in the problem brief.
- **What to build:** the outcome, not the method. "Rules that must hold" only for real rules the builder stated or the problem brief records. A first slice says why this slice.
- **Done when:** aim for 3–5 checks the builder can do by hand ("Open X, do Y, see Z"). Include one "fails sensibly" check (an empty state, a wrong input). When something already exists, the last check is "Everything under 'Must keep working' still works." Use "Agent shows: <result>" only where the builder can't see it themselves.
- **Not in this build:** name the obvious extras an AI would helpfully add, each with a reason and "later" or "not planned." Never pad to look thorough.
- **Decisions:** "Yours" holds only what the builder explicitly said about the build. Skipping the questions or saying "use your judgment" is not a decision, so don't record it. "Assumed" holds your suggestions. "The agent decides" lists the technical choices handed over, each with its limits.
- **Risks:** "If this goes wrong" says in one line what could break, who'd notice, and how easy it is to undo. "Product risk to watch" comes from Unpacker's riskiest assumption, or one you can clearly name. Leave it out when there isn't one.
- **Guardrails:** "Limits" only for limits the builder named (a budget, a brand, "must work on a phone"). Copy the "Stop and ask before" line exactly. You may add to it, never remove from it.

Three standing rules:

1. **AI behavior.** If the build adds or changes something an AI model does in the product (writes, judges, summarizes, recommends), one Done check lists 3–5 sample inputs, including weak or tricky ones, each with a line on what a good answer looks like. Write short inputs out in full (a post, a one-line idea, a few lines of notes). For long ones, name a real one the builder has ("the last article you saved about pricing") rather than inventing it. Write them before building. In Risks, say this is a spot check, not a full evaluation.
2. **Changes code can't undo.** If the build could delete or change real data, send emails or messages, take payments, or act in an outside service, rolling back the code won't undo it. The "If this goes wrong" line names a recovery step to take before the go: back up the data first, test with a fake account, send to yourself first, or try it on a copy.
3. **Safe on its own.** The brief never depends on another skill to be safe. Its own Done checks, guardrails and recovery step are the safety net. Name another skill only as an optional next step, never as a requirement.

### 7. The start-building prompt

End the brief with a complete, ready-to-paste prompt, with no placeholders. Use this wording, naming the saved file if there is one (step 8):

```
Build from this build brief. Before writing any code, tell me your plan in plain English, list everything under "Assumed" so I can confirm or change it, and wait for my go. Then build only what's in scope, and stop and ask before anything on the "Stop and ask before" list. When you're done, report what changed, how each "Done when" check went, anything you did differently from the brief, and what's unfinished or risky. I'll decide whether it's done.
```

In chat, the builder pastes the whole brief, prompt included, into their build tool.

### 8. Offer to save (Claude Code only)

Only when a project folder is open. After the brief, ask in one line:

> "Want me to save this as briefs/build-<short-name>.md?"

Use the same short name as the problem brief when there is one (`briefs/problem-csv-export.md` → `briefs/build-csv-export.md`).

- **Yes:** create `briefs/` if needed and save it. If the file already exists, ask before replacing it. Change the prompt's first sentence to "Read briefs/build-<short-name>.md and build from it." and show the updated prompt.
- **No:** leave it in the conversation.

Never save without a yes. Don't take snapshots, touch CLAUDE.md, or create settings for this skill.

### 9. Sign off

One line on where it landed and what's next. For example: "First slice briefed. Next: paste the start-building prompt into your build tool when you're ready."

Then stop. Even in Claude Code, don't start building until the builder gives the go.

---

## When the builder changes something

Update only the lines affected. Anything they now decide moves to "Yours." Don't rewrite the whole brief or reopen settled points.

## What this skill does not do

- It doesn't start the build or write code.
- It doesn't re-grade evidence or redo the unpack.
- It doesn't write technical specs (stack, data model, architecture). Those are the agent's choices, within the brief's limits.
- It doesn't plan the later slices or break the build into staged prompts.
- It doesn't write full AI evaluations, release plans or measurement plans.
- It doesn't save files without a yes, never in chat, and never touches CLAUDE.md.
- It doesn't offer itself when someone simply asks to build something (not in v1).
