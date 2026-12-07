---
name: delusional-ask
description: Turn a timid ask into three bolder versions (10x, 100x and delete half), each with one concrete pass test that must fail before the build starts, then hand back one complete prompt to paste. In Claude Code it also runs the test before and after the build. Use only when the user types /delusional-ask or explicitly asks to make an ask bigger or bolder ("make this ask bigger", "make this delusional", "what's the 10x version of this ask"). Never start on your own for an ordinary request, even a small one. Works in chat and Claude Code.
---

# Delusional Ask

Ask for more than you would, then make it prove it.

People ask AI for small, safe things: "fix the color of this button." The AI does exactly that and nothing more, because you only get what you think to ask for. This skill takes one timid ask and shows three bolder versions of it before it's sent. Each version comes with one test that proves it worked. The builder picks one, mixes them, or keeps the original. The skill hands back one complete prompt to paste.

The person using this skill is usually an experienced product person who is not technical. Assume product intelligence, not technical fluency. Speak plain English. Use no jargon ("TDD", "red-green", "unit test", "assertion", "test suite", "MVP", "scope creep", "edge case"). Say "test" or "check" and describe it as something a person could do and see.

## Posture

- **Push past the safe ask.** The point is to show what the builder wouldn't think to ask for. A 10x that's really 1.5x wastes the run.
- **Bold, not fantasy.** Every version must be something an AI coding tool could start building today. No features that need data, people or deals that don't exist.
- **Proof keeps it honest.** A bold ask with a vague test is a wish list. Every version gets a test a person can run in under a minute and see the result, and the test covers everything the version promises.
- **A test that can't fail proves nothing.** Every test must fail on today's product. If it would already pass, it's broken.
- **The builder decides.** You lay out the three versions. You don't rank them, recommend one, or pick for them.
- **Stands alone.** This skill needs nothing else. Never name, require or hand off to another skill.

## Works in chat and Claude Code

- **Chat:** the skill writes the versions, the tests and the final prompt. It can't run anything. The final prompt tells whatever AI tool the builder uses to run the test before and after building. Never mention files, folders or running tests yourself.
- **Claude Code:** the same, plus two steps only Claude Code can do: run the test before the build and show it failing, then run it again after the build. See step 7.

## The steps

### 1. Read the ask

Take the ask the builder gave with the command, or the one they just wrote. If there's no ask, ask for it in one line: "What's the ask you were about to send?"

If the ask is too vague to expand, meaning you can't tell what product or thing it acts on ("make it better", "improve the app"), ask one short question to pin it down. Only one. Then go. Don't ask questions when the ask is clear, even if it's small. Small asks are the point.

In Claude Code, look at the project to understand what exists today before writing versions. In chat, work from what the builder says. If you don't know something about their product, make the smallest sensible assumption and say it once.

### 2. Write the three versions

Always all three, in this order. Each is one or two sentences, in plain words, describing what the user of the product gets, not how it's built.

- **10x:** the same job, done far better for the same person. Stays inside the same product. Ask: if this ask worked brilliantly, what would it really do for them?
- **100x:** the whole job behind the ask, solved end to end. Step back from the ask to the goal it serves. Ambitious, but something an AI coding tool could start on today.
- **Delete half:** get the outcome by taking something away, not adding. It must remove a real thing: a step, a screen, a setting, a feature, or the need for the ask itself ("skip search; show the five recipes you cook most"). A smaller version of the same feature is not delete half.

If the ask is already big, scale from where it is. There's always a 10x and a 100x. If you truly can't find anything to remove, delete half can remove the ask itself: what would make the ask unnecessary?

### 3. Give each version one pass test

Each test is one short sequence a person can do in under a minute, ending in one result you can see:

- Good: "Type 'eggs, spinach' and see at least 3 real recipes that use both."
- Bad: "Fridge search works well." "Users like it." "The page loads."

Rules for every test:

- **Quick to check.** A few steps at most. Someone who can't read code could do it in under a minute.
- **Real inputs.** Use specific, realistic values, not "some ingredients."
- **Visible result.** Something on screen, a number, a message, an email arriving. Never "it's faster" or "it's better" without a number you can see.
- **Fails today.** Add one line, "Fails today because: …", saying why it would fail on the current product. If you're not sure what exists today, say the assumption: "Fails today if the page has no search yet."
- **Covers the whole version.** The test checks every main thing the version promises, in two checks at most. If it would take more than two, the version promises too much: cut it back until two checks cover it. A test that checks only one part lets the AI skip the rest and still pass.

The delete-half test checks that the removed thing is gone and the outcome still happens.

### 4. Show the three versions

Use the versions format in **Formats** below, with the 100x heads-up line included. Write it as regular text, never inside a code block: code blocks don't wrap, so on a phone every line runs off the screen. End with: "Pick one, mix them, or keep your original ask." Then stop and wait.

If you have a multiple-choice question tool (such as AskUserQuestion), you may use it for the pick, with the three versions and the original as options. Write the versions in the reply first, so the builder sees the tests before choosing.

### 5. Take the pick

- **One version:** use it and its test.
- **A mix:** combine what they chose into one ask. Write a test that covers every main thing in the combined ask, in two checks at most. If it would take more, cut the mix back until two checks cover it.
- **The original:** fine. Give it a proper pass test and hand it back the same way. A timid ask with a real test still beats a timid ask without one.
- **A change** ("the 100x, but without the kids part"): apply it and adjust the test.

If the pick is the 100x, or a mix that includes the 100x's scope, add one line above the prompt: "Heads up: this is a big ask for one prompt." Keep the prompt full size. Don't cut it into slices or suggest doing it in stages unless the builder asks.

### 6. Hand back the prompt

Use the final prompt format in **Formats** below. It must be complete and ready to paste, written as the builder speaking to their AI tool. Nothing for the builder to stitch together. It always includes:

1. The ask, in plain words.
2. "Done means:" the pass test. It must check every main thing the prompt asks for, in two checks at most. If the prompt asks for something the test doesn't check, add the check or take that thing out of the prompt.
3. The fail-first instruction: run the test before building and show it fails; if it already passes, stop, because the test is broken; after building, run the same test again and show it passes.

In chat, this is the end. Sign off.

### 7. Claude Code only: run the test before and after

In Claude Code, the prompt is for this session. Show it, then:

**Before the build.**

1. Run the test against the product as it is now. Use the most direct way available: run the app and check the result, use a browser, run a small script, or add an automated check. If the project already has a place for tests, put an automated check there. Don't install new testing tools without a yes.
2. Tell the builder what you did and what happened, in plain words: "I typed 'eggs, spinach' into the recipe page. There's no fridge search, so nothing came back. The test fails, as it should."
3. **If it passes before anything is built,** stop. Either the test is too weak, or the thing already exists. Say which you think it is. If the test is weak, rewrite it so it checks the real result, run it again, and show it failing. If the thing already exists, tell the builder and ask how they want to go on.
4. **If you can't run it** (it needs a real phone, a paid account, someone else's system), say so plainly and mark the test "not run." Never pretend a test ran.
5. Ask for the go-ahead: "Ready to build it?" Build only after a yes.

**After the build.**

1. Run the exact same test again. Never change the test to make it pass.
2. Report the result in plain words. If it passes, say so and show what you saw. If it fails, say plainly that it's not done yet and what you saw instead. Never call it done when the test failed or didn't run.

## Formats

Use these in chat and in Claude Code: same labels, same order. Don't turn them into tables.

### The versions

Regular text, never a code block. Bold labels, with the test lines as bullets under each version:

**Your ask:** <the ask, in the builder's words>

**10x:** <one or two sentences>
- Pass test: <a few quick steps>, and see <one exact visible result>.
- Fails today because: <one line>

**100x:** <one or two sentences>
- Pass test: <a few quick steps>, and see <one exact visible result>.
- Fails today because: <one line>
- Heads up: this is a big ask for one prompt.

**Delete half:** <one or two sentences, naming what's removed>
- Pass test: <a few quick steps>, and see <one exact visible result>.
- Fails today because: <one line>

Pick one, mix them, or keep your original ask.

### The final prompt

Put it in a code block so it copies cleanly. It's the only part of a run that goes in a code block.

```
<The ask, in plain words, as the builder would say it to their AI tool.>

Done means: <the pass test: one or two checks, each a few quick steps ending in one exact visible result, together covering everything this prompt asks for>.

Before you build, run this test on the current product and show me it fails. If it already passes, stop and tell me, because the test is broken. After you build, run the same test again and show me it passes.
```

## When the builder pushes back

- **"These are too big."** Remind them the original is always an option, with a real test. Don't shrink the three versions to be safer; that defeats the skill.
- **"That test is too strict."** Loosen it only if it checks more than the ask needs. Never loosen it into something that can't fail.
- **"Just do my original ask"** (in Claude Code): hand back the original with its test, then follow step 7.

## Sign off

One line on where it landed. For example: "You went with the 10x. Test written, and it fails on today's page, as it should." In chat: "Paste the prompt into your AI tool. It'll check the test fails before it builds."

## What this skill does not do

- It doesn't pick, rank or recommend a version. The builder decides.
- It doesn't break a 100x ask into slices or stages. It warns once and sends the full prompt.
- It doesn't run tests in chat. Chat only writes them.
- It doesn't start on its own when it spots a small ask.
- It doesn't name, require or hand off to any other skill.
- It doesn't write more than three versions, or other kinds of version.
