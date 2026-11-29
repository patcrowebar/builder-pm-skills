# Example: a check from a saved build brief (Claude Code, saved)

The builder briefed a CSV export with Build Brief (see Build Brief's `good-from-unpack.md`), gave the go, and the agent reported: "Done. All five checks pass." In a fresh session, they run Reality Check. This shows the whole run: reading the brief, the look behind the screen, the hand checks, the builder's answers, the check, and the save.

---

**Builder:** /reality-check the CSV export. The brief is briefs/build-csv-export.md. The agent said all five checks pass.

**Claude:**

I read the brief and looked behind the screen at the export, read-only. Nothing changed. The agent's "all five pass" is a claim until we see it, so here's what I found and what I'd like you to try.

**Behind the screen**
- The export doesn't read the season's schedule. It uses a fixed list of eight sample games typed into the export code. On screen, that looks exactly like real data.
- An Export as PDF button was added. The brief listed other file formats as "not planned."
- The project has automated tests. I ran them: 12 passed, but none of them cover the export. They don't touch real data.

**Your checks** (use a test season if you have one):

1. **Download.** As an admin, open the schedule and click Export. You should get a .csv file. Tell me what you see.
2. **The file.** Open it in Excel. You should see one row per game: date, time, field, home team, away team. Then add a game called "Reality Test," export again, and look for it in the file. Is it there?
3. **Coaches.** Sign in as a coach. You should see no Export button.
4. **Empty season.** Export a season with no games yet. You should get a file with just the headers.
5. **Still working.** Open the schedule page and edit a game the way you normally do. It should work as before.

Tell me what you saw for each, short answers are fine. Or say "just give me the result."

**Builder:** 1 yes, downloaded. 2 five columns, eight games, but Reality Test isn't in it. 3 no button. 4 it had the same eight games, not empty. 5 fine.

**Claude:**

# Reality check: CSV export of practice schedules

2026-11-29 · Checked against: briefs/build-csv-export.md · Claude Code: looked behind the screen

**3 of 5 verified, 2 faked.**

## The checks
1. As an admin, click Export and a .csv file downloads. **Verified**: you saw it
2. The file opens in Excel with one row per game: date, time, field, home team, away team. **Faked**: the columns are right, but the rows are eight sample games. Your "Reality Test" game wasn't in the file.
3. Signed in as a coach, there is no Export button. **Verified**: you saw it
4. A season with no games yet downloads a file with just the headers. **Faked**: you got the same eight sample games
5. Everything under "Must keep working" still works. **Verified**: you saw the schedule page and editing work

## Behind the screen
- The export uses a fixed list of eight sample games instead of the season's schedule (the export code). That's why checks 2 and 4 fail the same way.
- The 12 automated tests passed, but none cover the export.

## Built but not asked for
- An Export as PDF button. The brief put other file formats under "not planned."

## Not checked
- Whether a coach could still download the file through a direct link. The button is hidden, but I didn't test a direct link.
- Times for games in other time zones. No check covers it.

## Recommendation
Send it back: the export never reads the real schedule, so the main job isn't done yet. Whether it's done is your call.

## Send-back prompt
```
Here's a reality check of the feature you built. Fix only what's marked Broken or Faked below. Before changing anything, tell me your plan in plain English and wait for my go. Don't change anything marked Verified, and don't build anything else. When you're done, tell me what you changed and how I can check each fix myself. Don't mark anything as fixed; I'll check it again.

To fix:
- The CSV export uses a fixed list of eight sample games. It should export the actual games in the season being viewed.
- Exporting a season with no games gives the eight sample games. It should give a file with just the headers.
- Remove the Export as PDF button. Other formats are not in this build (see briefs/build-csv-export.md).
```

---

**Claude:** Want me to save this as briefs/check-csv-export.md?

**Builder:** yes

**Claude:** Saved to briefs/check-csv-export.md, next to the build brief. Two checks faked. Next: paste the send-back prompt into your build session, then run /reality-check again.
