# Example: decision mode, with an override

A condensed run. The product, the competitor (Acme) and the numbers are hypothetical. It shows the skill challenging a lean nothing could change, labeling evidence, offering a fair rival, recommending against the person's lean, and then accepting an override without arguing.

---

**Person:** /teardown Should I add an AI project-status summary to my project tool? Acme just shipped one and it's getting a lot of buzz on X.

**Skill:** Decision mode. Logged so far:

- Reported · competitive: Acme shipped an AI status summary, and there's buzz on X. Buzz shows attention, not whether Acme's users keep using it.
- Customer evidence: none yet. Right now the case rests only on what a competitor did.

To fill in the frame: the task and who reads the status, your lean and what would change it, who Acme is built for versus your users, any customer evidence, and a second workflow you'd check.

Suggestion, offered once: "Should I add AI summaries?" assumes a summary is the answer. A sharper question might be "Is getting ready for a client check-in a real pain for my users, and is AI the right fix?" Your call.

**Person:** Lean: build it. Nothing would change my mind, everyone's adding AI. My users are solo freelance designers; they're the only reader and their task data is messy. Acme is for agencies where PMs write status for account leads. No customer evidence. I think most just skim their task list before a call.

**Skill:** Two pushbacks, once each. "Nothing would change my mind" means there's no decision yet. Name one thing that would make you hold off, or I'll log the lean as fixed. And the audience gap is wide: Acme's summary hands status to a second reader, while yours would be read by the person who already knows the work. "Most just skim" is Inferred until you've seen someone do it.

**Person:** Not reframing, sticking with my lean. Observed: Acme built it to boost retention. On their sample project it took 2 clicks and was accurate.

**Skill:** Logged. I won't bring the lean up again.

- Observed · competitive: 2 clicks to a summary on Acme's sample project; you judged it accurate.
- Inferred: "built to boost retention." You couldn't see that from inside the product. Background: other common reasons to ship this include a sales demo moment or justifying a plan price. It doesn't bear on your users' need, so I'm leaving it unresolved.

The read that could change your call: "it's accurate." That rests on a demo project, which is built to look good. Check: run it on a messy real project.

**Person:** It missed two overdue tasks and called the project "on track."

**Skill:** Check result: weakens "it works on data like your users'." A false "on track" right before a client call is exactly the error a solo freelancer can't afford, because nobody else will catch it.

Rival: the problem may be Acme's build, not AI summaries in general. Suggestion: paste the same task list into an AI assistant and ask for a status summary. If it catches the overdue tasks, the problem is Acme's implementation. Unresolved for now.

**Recommendation.** Defer the build and test first. This disagrees with your lean, because all the evidence is competitive, the audience is different, and the one real-data run failed in the worst way for your users.

- Test (can start within 48 hours): write a "where are we?" summary by hand for 5 freelancers before their next client check-in, listing overdue and undated tasks. Ask whether they used it and whether anything was wrong.
- Rule: if at least 3 of 5 use it and none catches a wrong status by Dec 23, build it with gap-flagging included. Otherwise keep the current approach.

Background, in case you build regardless: summaries that list what's missing and link each claim to its source tasks are usually trusted more than one headline status.

Accept, change or reject each part?

**Person:** Reject that. I'm building it anyway. It's live with about 40 paying users.

**Skill:** Your call is logged: build it. I won't argue for the test again.

Offered once: want a success measure and read date for the build? Suggestion: if fewer than 10 of your 40 users generate a summary at least twice within 30 days of launch, revisit. If any user reports a wrong status, revisit right away. Give me your launch date and I'll pin the day.

**Person:** Accept both. Launch is Jan 12.

**Skill:** (writes the doc using `templates/decision-teardown.md`: the call marked as overriding the recommendation, the read date Feb 11, the evidence against kept, and the Claude check and the edit/trace check listed as open unknowns)

1. Call: build the AI status summary. You rejected the recommendation to test first; the doc keeps the evidence against it.
2. Main unknown: whether your users find getting ready for client check-ins painful at all.
3. Next step: launch Jan 12, read the numbers Feb 11.

---

## What makes it good

- It flags right away that the case is all competitive evidence, before any testing.
- It pushes on the fixed lean once, then logs it and never raises it again.
- It relabels "built to boost retention" as inferred, gives a Background rival, and decides it doesn't matter to the call.
- It picks the one read that could change the call, and offers a rival that cuts against its own argument (Acme's build, not AI in general).
- The recommendation breaks from the lean and says why. The test starts within 48 hours, and the rule has a threshold and a date.
- After the override it doesn't argue, offers one read date, and keeps the evidence against the call.
