# A spiral, and where /stuck should step in

This is a condensed, typical spiral. The markers show what the skill should do.

---

**You:** Save route doesn't work. It says "Something went wrong."

**Claude:** I see the issue. The Save button isn't sending the route correctly. I've updated it. Try again.

**You:** Same error.

**Claude:** It might be a timing issue. I've added an automatic retry when saving fails.

**You:** Still the same, and now it takes longer.

**Claude:** Let me rewrite the save logic on the route page to be more robust.

**You:** Still broken. And now my route list won't load.

> **STOP: /stuck should step in here, before Claude replies.**
> The same symptom survived three changes meant to fix it, and a fix broke something else. Claude should offer:
> "We've tried three fixes and it's still broken, and the route list broke along the way. I'd like to stop and find the real cause before changing anything else. OK?"

**Claude (without the skill):** I see, the route list is now using the new code path. Let me fix that and also try another approach for saving...

> **What goes wrong without it:** a fourth and fifth fix get stacked on the first three. The original problem (a database rule) was never on the page at all, so no page fix could ever work. Each attempt makes the eventual cleanup harder.

---

## What /stuck does instead

1. **Stops.** No more page changes.
2. **Takes stock.** Three attempts, all on the page; the route list broke during attempt 3.
3. **Recommends a rollback** to "login works" (the failed fixes touched several files and broke the list). The current state is saved first.
4. **Diagnoses.** Three possible causes, including one off the page: the database. The cheapest test is reading the database error log: no code change needed.
5. **Writes STUCK.md** and recommends a fresh session, since the conversation is full of page-fix attempts.
6. **One fix.** The log confirms the database rule; one change fixes it; you test it.
7. **Records the lesson:** "Save failed because of a database rule, not the page."

See `good-stuck.md` and `solved-stuck.md` for the brief before and after.
