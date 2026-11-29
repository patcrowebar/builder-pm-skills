# Example: a full run that ends in "Check first" (chat)

A builder runs a small app that helps youth sports coaches schedule practices. This shows the whole run: the first draft with three questions, the answers, and the final brief.

---

**Builder:** Should I build Slack alerts for schedule changes? Unpack this.

**Claude:**

Here's my first read from what you've said.

- **The real problem (my read):** parents and players find out about schedule changes too late and show up at the wrong time or place.
- **Who has it (my read):** probably parents of younger players, on the day of a changed practice. Not confirmed.
- **Evidence so far:** None yet. The idea is a solution, and I don't know what prompted it.
- **What has to be true:** people miss changes today; the miss is caused by how they're notified, not by coaches changing plans late; and the people who miss changes use Slack.

Three questions that would change my recommendation most:

1. What made you think of this: something you saw, someone asked for it, or a hunch?
2. Tell me about the last time someone missed a change. Who was it, and what happened?
3. How do coaches tell people about changes today?

**Builder:** Two coaches asked for Slack. I don't know of anyone actually missing a practice. Coaches text the parents today.

**Claude:**

# Problem brief: Slack alerts for schedule changes

2026-11-27 · Verdict: Check first

## The real problem (my read)
Coaches want a faster way to tell families about schedule changes than texting each parent.
Another way to see it: the pain may be the coach's busywork, not families missing changes.

## Who has it (my read)
Coaches who change practice times on short notice and have to text a dozen parents.

## Evidence
- Weak: two coaches asked for Slack alerts (feature requests, two people)
- None: no known case of a family missing a changed practice

## What has to be true (riskiest first)
1. Families use Slack (evidence: none; most parents text)
   Cheapest check: ask the two coaches how many of their parents are on Slack today.
2. Texting each parent is a real time cost for coaches (evidence: weak)
3. Families miss changes often enough to matter (evidence: none)

## Recommendation
Check first because the riskiest assumption has no evidence, and an integration is costly to build and maintain if families aren't on Slack.

## Next step
Ask the two coaches who requested it how they'd reach parents who aren't on Slack, and how long texting changes takes them each week. When the check is done, say "unpack this again" and tell me what you found, or say "build it anyway" if you want to go ahead now.

Check first. Two short conversations with those coaches will tell you whether this is about Slack at all.
