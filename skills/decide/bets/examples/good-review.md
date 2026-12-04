# Example: a review that runs over the limit (Claude Code)

A builder runs `/bets review`. Their `BETS.md` lists four open bets and a steering limit of three. One bet is overdue, one has no rules, and one has blown its budget. This shows the ask, the review, a pushback, and the list update.

---

**Builder:** /bets review

**Claude:** I read your BETS.md: four open bets, and you can steer three. A quick update on each, please: what happened since the last check-in, and hours spent if you know. Short answers are fine.

1. Onboarding bot (check-in Dec 18)
2. Invoice reminders (check-in Dec 1, overdue)
3. Recipe scaler (no rules yet)
4. Podcast clipper (check-in Dec 12)

**Builder:** 1. IT approved it, two of the new hires already used it twice. 2. 20 hours in. One client kept reminders on, four turned them off the first week. 3. I just play with it on weekends. 4. About 60 hours. One podcaster signed up for the beta. It's almost done though.

**Claude:**

# Bet review: 2026-12-11

**4 open bets. You can steer 3.** Over by 1: this review needs to free up attention.

## The bets

### Onboarding bot: **Push**
What happened: IT approved the app. Two of the five new hires have used it twice, three days in.
My read: on track for 3 of 5.
Why: the worth-continuing signal is on track and it's within its 15 hours.
Next: check-in stays 2026-12-18.

### Invoice reminders (overdue): **Kill**
What happened: 20 hours spent against a 12-hour budget. Four of five clients turned reminders off in the first week.
My read: clients don't want automatic reminders from you, at least not these.
Why: the kill rule fired ("clients turn reminders off in the first week").
Next: Killed, 2026-12-11: four of five clients turned reminders off in week one.

### Recipe scaler: **Park**
What happened: weekend tinkering, no goal set.
My read: it's a hobby, which is fine, but it still takes a slot.
Why: you're over your limit and this bet matters least right now (rules set after the fact).
Next: come back if you have a quiet month and want a fun build.

### Podcast clipper: **Kill**
What happened: about 60 hours spent against a 30-hour budget. One podcaster signed up for the beta; the bar was five.
My read: "almost done" is about the build, not about whether podcasters want it.
Why: the budget is spent and the signal is at 1 of 5.
Next: Killed, 2026-12-11: one beta signup after 60 hours.

## Parked bets to reopen
- Team dashboard: its come-back trigger has been met (a client asked for it last week). Reopen as a new bet?

## Where your next hours go
Onboarding bot: it's the only bet showing the signal it was set up for, and the check-in is two weeks out.

Whether to act is your call.

**Builder:** I can't kill the clipper. I've put 60 hours into it and it's nearly finished.

**Claude:** The 60 hours are spent whatever you decide, so they can't be a reason to put in more. What would change my read is new evidence about podcasters, and there's one signup so far. If you want to keep going, let's make it a new round: a small budget, a new date and a bar you'd honestly accept.

**Builder:** Fine. 10 more hours, to Dec 20. If I can't get three more signups by then, it's dead.

**Claude:** Recorded as your decision. Here are the changes:

- Onboarding bot: no change.
- Invoice reminders: moves to Killed.
- Recipe scaler: moves to Parked.
- Podcast clipper: new round. Goes in: 10 hours through 2026-12-20. Worth continuing if: 3 more beta signups. Kill if: fewer than 3 by Dec 20. Your decision: kept going against the recommendation, one last round.
- Team dashboard: stays parked until you say reopen.

That leaves 2 open bets of the 3 you can steer. Update BETS.md with these changes?

**Builder:** Yes.

**Claude:** Updated. One kill, one park, one push and one last round for the clipper. Next check-in: Dec 18.

---

## Why this is a good run

- **Capacity first.** "Over by 1" is the first thing the builder reads.
- **Every verdict ties to the bet's own rules.** The kill on invoice reminders quotes the rule that fired.
- **Rules set late are labeled.** The recipe scaler had none, and the review says so.
- **Hours spent don't count, said once.** The pushback gets one plain answer, then the builder's call is recorded under "Your decision," with no second argument.
- **More time means a new round.** The clipper didn't get a quiet extension. It got a new budget, a new date and a new bar.
- **Nothing changed without a yes.** BETS.md was updated only after "Yes."
