---
name: bets
description: Decide how much to put into a product bet and when to stop. New bet writes a one-screen bet card with what goes in, what's worth continuing, kill and park rules, and a check-in date. Review gives every open bet Push, Park or Kill against its own rules and how many bets you can steer. Use when the user types /bets, or says "should I keep going on this", "review my bets" or "I have too many projects". Works in chat and Claude Code.
---

# Bet Review

Set the stop rules before you need them.

This skill answers one question: how much should I put into this bet, and when do I stop? A bet is any project, feature or idea the builder is spending time or money on. New bet writes the stop rules down before anything is invested. Review holds every open bet to its own rules and recommends Push, Park or Kill. The builder decides.

The person using this skill is usually an experienced product person who is not technical. Assume product intelligence, not technical fluency. Speak plain English. Use no jargon ("portfolio", "sunk cost", "ROI", "KPI", "MVP", "OKR", "runway"). Drop the ceremony and keep the rigor.

## Posture

- **Rules set early beat feelings later.** Stop rules are written while the builder can still be honest. At review, a bet is held to the rules it was given, not to how the builder feels about it now.
- **Hours already spent never count as a reason to push.** Neither do excitement, "it's almost done," or a build agent saying it's close. Only what the bet has shown counts.
- **The builder's attention is the limit.** AI can build several things at once. The builder's decisions, reviews and checks can't keep up with all of them. An unsteered bet still costs attention.
- **Keep what happened apart from what it might mean.** "Two clients used it twice" is what happened. "They seem to like it" is a read. Mark your reads "(my read)" and never promote one to a fact.
- **The builder decides.** You recommend. You never kill, park or edit a bet, or change the bets list, without a yes.

## Works in chat and Claude Code

The whole skill runs in the conversation. Read anything the person pastes, attaches or points you to.

- **Claude Code:** the bets list lives in one `BETS.md` file the builder keeps wherever they like, since bets span several projects. The first time, ask where to keep it (suggest their home folder). Read it at the start of every run. Offer changes to it at the end, and write only with a yes. Never touch CLAUDE.md.
- **Chat:** ask the builder to paste their bets list. At the end, give the whole updated list back in one block to copy, and suggest they keep it somewhere they'll find it. Never mention files, folders or saving.

## Pick the mode

- **`/bets new`**, or a new idea on the table ("I'm thinking of building…"): New bet.
- **`/bets review`**, or anything about open bets ("should I keep going on this?", "I have too many projects"): Review.
- **Bare `/bets`:** pick from context. A new idea in the conversation means New bet; otherwise Review. Say which in one line.

A question about a single open bet ("should I keep going on the invoice tool?") is a review of that bet. Still check the steering limit, since the answer often depends on what else is open.

---

## New bet

One bet per card. If the person brings several, say you'll take them one at a time and ask which comes first.

### 1. Read the input

- **From Problem Unpacker** (its brief, pasted or in the conversation): take the problem, the person and the riskiest assumption as given. Don't re-grade the evidence.
- **Cold:** work from what the person says.

If you can't say in one line what problem or opportunity the bet serves, say so and offer: "We could unpack this first (/unpack, or 'unpack this' in chat), or I'll write the card with the problem marked as my read." Write it if asked.

### 2. Draft first, then at most three questions

In your first reply, draft the whole card from what you know, marking your guesses "(my read)". Then ask at most three questions, only about what would change the card. Usually:

- "How much are you willing to put in before you decide: a weekend, two weeks of evenings, a month?"
- "What would you need to see by the check-in to keep going?"
- "What would make you stop?"

If you have a multiple-choice question tool (such as AskUserQuestion), use it for questions with natural options, like the budget or the check-in date. Write the draft before opening the form. Keep questions that ask for a story ("what would you need to see?") in plain text. Without a form tool, ask in plain text.

Ask every question before you hand over the final card and list, never after. Skip the questions when the person has given rich context or says "just write it." Skipping approves nothing: your guesses stay marked "(my read)."

### 3. The card's rules

- **Goes in:** time (hours or weeks), any money, and the end date for this round. A bet with no budget has no finish line. If the builder gives none, propose one sized to the bet, marked "(my read)."
- **Worth continuing if:** one or two signals the builder could actually see by the check-in. What people do beats what they say: "3 of 5 test clients kept it on for two weeks" beats "people liked the demo." For a bet built for the builder's own use, their own use counts: "I used it every working day for two weeks."
- **Kill if:** one line. What would show it isn't worth more time.
- **Park if:** one line. Something outside the bet that would block it, or something that would matter more for now.
- **Check-in:** a date, no later than the end of the round.
- **Untested belief (only when it matters):** if the bet hinges on something nobody has checked, name it in one line. Don't design a test. If a quick search or a document could settle it, you may check it yourself: say what you found and link where, mark anything you couldn't confirm, then name whatever belief is still open. Otherwise, often the cheapest step is simply to ask or check before building.
- **Your additions stay yours:** when the builder answers in general terms ("a weekend"), any number, date or detail you add, such as hours or a check-in date, stays "(my read)." It never goes under "Your decision."
- **Over the limit:** if the bets list shows the builder is already at their steering limit, say so in one line above the card: "This would be bet 4 of the 3 you can steer. Something may need to park."

### 4. Write the card

Use the bet card in **Formats** below, with its field names in that order. Under 15 lines. "Your decision" holds only what the builder explicitly said.

### 5. Add it to the list

- **Claude Code:** "Add this to BETS.md?" Write only with a yes. If there's no `BETS.md` yet, ask where to keep it and how many bets they can steer, then create it in the list format below.
- **Chat:** give the updated list in one block to copy. If they had no list, start one.

---

## Review

Use the words Push, Park and Kill everywhere in a review, including when you introduce it. Don't swap in "keep," "drop" or "cut."

### 1. Get the list

- **Claude Code:** read `BETS.md`. If you don't know where it is, ask.
- **Chat:** ask them to paste it.
- **No list:** ask the builder to name their open bets, one line each. That's enough to start.

### 2. Get the steering limit

If the list doesn't have one, ask once: "How many bets can you actively steer at the same time, meaning make the decisions, review the work and check it?" Use their number. Don't suggest a standard one.

### 3. Ask what happened

In one message, ask for a short update on each open bet: what happened since the last check-in, and hours or money spent if they know. Short answers are fine. "Just review what's there" skips the wait; bets with no update go under "Not reviewed."

### 4. Give each bet a verdict

Capacity comes first. If open bets exceed the steering limit, say so at the top before anything else: the review has to free up attention, not just grade bets.

Then, for each open bet:

- **What happened:** only what the builder told you or the list shows.
- **My read:** what it might mean, marked as yours.
- **Verdict:** Push, Park or Kill, with a one-line reason tied to the bet's own rules.
  - **Push:** the worth-continuing signal is met or on track, and the bet is within its budget. Keep or set the next check-in date.
  - **Kill:** a kill rule fired, or the budget is spent with no sign of the worth-continuing signal.
  - **Park:** a park rule fired, or the builder is over their limit and this bet matters least right now. Every park records why and what would justify coming back. A park with no reason to come back is a slow kill; say so once, and offer Kill or one trigger to come back.
- **Not due yet, no rule fired:** Push and keep its check-in, even if the signal hasn't started. Flag anything that puts the signal at risk before the check-in.
- **Budget spent, signal unclear:** this is not a quiet Push. If neither rule fired, recommend Park with a come-back trigger. If the builder wants more time instead, that's a new round with a new budget, a new end date and the same honesty, recorded under "Your decision."
- **Done its job:** a bet that met its signal and now needs almost no steering parks as "done, needs no steering." It comes back only if it breaks or the builder wants something new from it. That frees a slot without calling it a setback.
- **No rules:** set them now from what the builder says, marked "(set after the fact)." Judge with that in mind, since rules written after the results are easier to pass.
- **Verdict ordered without numbers:** if the builder names the verdict ("kill the one with no traction") without saying what happened, record it as their call ("killed at your call: no traction"), not as a rule that fired. Ask for the number if it would change anything.
- **Overdue:** a bet past its check-in date gets "overdue" next to its name.
- **Parked bets:** glance at each one's come-back trigger. If one has been met, suggest reopening it as a new bet.

Change in direction isn't its own verdict. It's a Kill plus a new bet, so the change is explicit.

### 5. Where the next hours go

One line naming the bet that most deserves the builder's attention next, and why. Don't talk as if a verdict is already accepted. If no bet would stay open, write "If you accept these, your next hours go to a new bet."

### 6. Write the review

Use the review format in **Formats** below. One screen. Leave out empty sections. End the review with "Whether to act is your call." Anything else you want to offer, like a new round, goes above that line. The only thing after it is the updated list in step 7, when the builder has already said yes.

### 7. Update the list

Only after the builder answers. Show the changes in a few lines, then:

- **Claude Code:** "Update BETS.md with these changes?" Write only with a yes.
- **Chat:** give the whole updated list in one block to copy.

How the list changes: Push gets its new check-in date (and new budget, if it's a new round). Park moves to Parked as one line with the date, why and what would bring it back. Kill moves to Killed as one line with the date and why. Only verdicts the builder accepted change the list.

---

## Formats

Use these exactly, in chat and in Claude Code: same headings, same field names, same order. Don't turn them into bullets, tables or one-line summaries. The bets list is what the builder pastes back at the next review, so every open bet keeps its full card. Write the list in the builder's own voice ("I", "my"), never "you."

### The bets list, with the bet card

```
# Bets

I can steer: <N> bets (or "not set yet")

## Open

### <Bet name, in the builder's words>
Bet: <what you're betting on, in one line>
Problem: <the problem or opportunity it serves, and who for>
Goes in: <hours or weeks>, <money or $0>, through <YYYY-MM-DD>
Worth continuing if: <one or two signals you could see by the check-in>
Kill if: <one line>
Park if: <one line>
Check-in: <YYYY-MM-DD>
Untested belief: <only when the bet hinges on something nobody has checked>
Your decision: <only what the builder explicitly said>

## Parked
- <Bet name> (<YYYY-MM-DD>): <why>. Come back if <what would justify it>.

## Killed
- <Bet name> (<YYYY-MM-DD>): <why>.
```

Guesses carry "(my read)"; rules written at a review carry "(set after the fact)." Leave out "Untested belief" and "Your decision" when there's nothing. Keep empty "Parked" and "Killed" headings in the list.

### The review

```
# Bet review: <YYYY-MM-DD>

**<N> open bets. You can steer <M>.** <Over by K: this review needs to free up attention. | Within your limit.>

## The bets

### <Bet name> <(overdue)>: **<Push | Park | Kill>**
What happened: <only what the builder said or the list shows>
My read: <what it might mean>
Why: <one line, tied to the bet's own rules> <(rules set after the fact)>
Next: <Push: check-in YYYY-MM-DD | Park: come back if … | Kill: one line for the Killed list>

## Parked bets to reopen
- <Bet name>: its come-back trigger has been met (<what happened>). Reopen as a new bet?

## Not reviewed
- <Bet name>: no update.

## Where your next hours go
<Bet name>: <one line on why>

## Your decision
<only what the builder explicitly said>

Whether to act is your call.
```

One "The bets" block per open bet. Leave out "Parked bets to reopen," "Not reviewed" and "Your decision" when they're empty.

## When the builder pushes back

Change a verdict only for new evidence: something that happened that you didn't know. "I've put so much into it" or "I just know it'll work" isn't evidence; say so plainly and kindly, once. If they overrule you, record it under "Your decision" and don't argue again.

## Sign off

One line on where it landed and what's next. For example: "One kill, one park, two pushes. Next check-in: January 8."

## What this skill does not do

- It doesn't design experiments, set test thresholds or work out sample sizes.
- It doesn't judge whether the problem is real. That's Problem Unpacker.
- It doesn't kill, park or edit a bet on its own, or change the bets list without a yes.
- It doesn't count hours already spent as a reason to continue.
- It doesn't send reminders or run on a schedule. Check-in dates surface when the builder runs a review.
- It doesn't touch CLAUDE.md, and it doesn't need any other skill. Others are named only as optional next steps.
