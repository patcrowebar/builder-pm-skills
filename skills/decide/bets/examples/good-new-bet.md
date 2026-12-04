# Example: a new bet, from idea to card (chat)

A product manager wants to build a side tool at work. This shows the whole run: the first draft with three questions, the answers, the card, and the updated bets list.

---

**Builder:** /bets new. I want to build a Slack bot that answers new hires' questions from our onboarding docs. Our onboarding buddy program is stretched thin.

**Claude:**

Here's a first draft of the bet card. My guesses are marked.

> **Onboarding bot**
> Bet: a Slack bot that answers new hires' questions from the onboarding docs
> Problem: onboarding buddies are stretched thin, so new hires wait for answers (my read: the wait is the pain, not the docs themselves)
> Goes in: 15 hours, $0, through 2026-12-31 (my read)
> Worth continuing if: most new hires in the next group ask it something in their first week and say it answered (my read)
> Kill if: new hires ignore it in their first week (my read)
> Park if: IT won't approve a Slack app (my read)
> Check-in: 2026-12-18 (my read)
> Untested belief: IT will approve a custom Slack app. Nobody has asked yet.

The untested belief could stop this before anything else does. One message to IT is cheaper than building, and may settle it.

Three questions:

1. How much are you willing to put in before you decide?
2. How many new hires start before the check-in, and what would you need to see from them?
3. Is anything else on your plate that this would push aside?

**Builder:** 15 hours is right, evenings only. Five people start on Dec 8. If three of them use it more than once, I'll keep going. I'm already working on two other things, and I can really only steer three.

**Claude:**

# Onboarding bot

Bet: a Slack bot that answers new hires' questions from the onboarding docs
Problem: onboarding buddies are stretched thin, so new hires wait for answers (my read)
Goes in: 15 evening hours, $0, through 2026-12-31
Worth continuing if: 3 of the 5 people starting Dec 8 use it more than once in their first week
Kill if: fewer than 2 of the 5 use it at all in their first week (my read)
Park if: IT won't approve a Slack app before Dec 8 (my read)
Check-in: 2026-12-18
Untested belief: IT will approve a custom Slack app. Ask before building.
Your decision: 15 evening hours; 3 of 5 using it more than once is the bar.

This makes 3 open bets, the most you said you can steer. The next new idea means something parks first.

Here's your bets list to copy. Keep it somewhere you'll find it, and paste it in next time you run a review. You mentioned two other bets; I've left them out because I don't know their rules yet. Bring them to your first review and we'll add them.

```
# Bets

I can steer: 3 bets

## Open

### Onboarding bot
Bet: a Slack bot that answers new hires' questions from the onboarding docs
Problem: onboarding buddies are stretched thin, so new hires wait for answers (my read)
Goes in: 15 evening hours, $0, through 2026-12-31
Worth continuing if: 3 of the 5 people starting Dec 8 use it more than once in their first week
Kill if: fewer than 2 of the 5 use it at all in their first week (my read)
Park if: IT won't approve a Slack app before Dec 8 (my read)
Check-in: 2026-12-18
Untested belief: IT will approve a custom Slack app. Ask before building.
Your decision: 15 evening hours; 3 of 5 using it more than once is the bar.

## Parked

## Killed
```

Card written. Next: ask IT about the Slack app this week, then check in on Dec 18.

---

## Why this is a good run

- **Draft first, then three questions.** The builder had something to react to before answering anything.
- **The builder's words set the rules.** "Three of them use it more than once" became the bar, and it went under "Your decision." Claude's guesses kept "(my read)" until replaced.
- **It names the untested belief and stops there.** It points out that one message to IT is cheaper than building, and doesn't design an experiment.
- **It checks the limit.** Three open bets out of three is said out loud before the next idea arrives.
- **Chat stays chat.** The list comes back whole, as a block to copy, with no mention of files. It doesn't invent cards for the two bets it hasn't seen.
