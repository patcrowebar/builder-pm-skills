# Example: a cold check from a pasted build report (chat)

A builder made a weekly streak chart in Lovable. There's no build brief, just the report Lovable gave them. In chat, Reality Check can't see the code, so it drafts checks, gets a yes, and relies on hand checks that expose fakes.

---

**Builder:** Reality check this. Lovable says: "✅ Added a weekly streak chart to the dashboard. It shows completed habits for the last 7 days and updates in real time. Fully tested."

**Claude:**

There's no build brief, so I've drafted the checks from the report (my read). I can't look behind the screen in chat, so a couple of these are designed to catch anything faked. "Fully tested" is a claim until you see it.

1. **The chart shows.** Open the dashboard. You should see a chart of the last 7 days for your habits.
2. **It updates.** Tick off a habit for today. Today's bar should go up straight away.
3. **It's saved.** Close the app completely and reopen it. Today's tick should still be on the chart.
4. **Fails sensibly.** Add a brand-new habit called "Reality Test." Its chart should show an empty week or a "no data yet" message, not someone else's numbers.
5. **Still working.** Tick and untick a habit the way you normally do. It should work as before.

Use these checks, or change any?

**Builder:** Use them. 1 yes. 2 yes, went up. 3 I closed it and reopened and today was back to zero. 4 says "No data yet." Didn't try 5.

**Claude:**

# Reality check: weekly streak chart

2026-11-29 · Checked against: checks drafted from your description (my read) · Chat: couldn't look behind the screen

**3 of 5 verified, 1 faked, 1 unverified.**

## The checks
1. Open the dashboard and see a chart of the last 7 days. **Verified**: you saw it
2. Tick off a habit for today and today's bar goes up straight away. **Verified**: you saw it
   Note: check 3 shows the tick isn't kept, so this only proves the screen updates.
3. Close and reopen the app, and today's tick is still on the chart. **Faked**: you saw today go back to zero, so saving isn't wired up
4. A new habit shows an empty week or "no data yet." **Verified**: you saw "No data yet"
5. Ticking and unticking habits still works as before. **Unverified**: nobody tried it yet

## Behind the screen
- I couldn't look behind the screen in chat. Checks that could pass on faked data are marked as such.

## Not checked
- Ticking and unticking habits as before (check 5).
- Whether "Fully tested" refers to real automated tests. Nothing in the report shows what was tested.
- Older days: whether ticks from yesterday and before show correctly.

## Recommendation
Send it back: today's progress is lost when you close the app, so the chart can't show a real week. Whether it's done is your call.

## Send-back prompt
```
Here's a reality check of the feature you built. Fix only what's marked Broken or Faked below. Before changing anything, tell me your plan in plain English and wait for my go. Don't change anything marked Verified, and don't build anything else. When you're done, tell me what you changed and how I can check each fix myself. Don't mark anything as fixed; I'll check it again.

To fix:
- After ticking a habit, closing and reopening the app shows today back at zero. Ticks should be saved, and the weekly streak chart should show them after a restart.
```

Next: paste the send-back prompt into Lovable, then come back and say "reality check this again."
