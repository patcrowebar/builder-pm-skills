# Stuck: Save route fails

2026-11-20 21:15 · Status: Open

## Symptom
Signed-in users click "Save route" and see a red banner.
Error message: "Something went wrong. Please try again."
How to make it happen: sign in, plan any route, click Save route.

## Last worked
Save never worked; sign-in did. Snapshot: "login works" from 2026-11-20 19:50.

## What's been tried
1. Changed how the Save button sends the route → same error
2. Added a retry when saving fails → same error, now slower
3. Rewrote the save code on the route page → same error, and the route list stopped loading

## What changed since it last worked
- The Save button and the route page were changed three times (attempts above)
- The route list now loads from a different place, as a side effect of attempt 3

## Possible causes (guesses until tested)
1. The database blocks signed-in users from adding rows to saved routes → Test: read the database's error log for the last failed save → not yet tested
2. The app isn't passing who's signed in when it saves → Test: check the failed save request in the browser's network panel for a sign-in token → not yet tested
3. The saved-routes table is missing a column the app expects → Test: compare the table's columns with what the app sends → not yet tested

## Don't retry
- Changing how the button sends the route
- Adding retries
- Rewriting the route page's save code

## Fresh-session prompt
```
We're debugging the Haulween route planner. Read STUCK.md first. Don't change any code yet. Start by reading the database's error log for the most recent failed "Save route" attempt and tell me in plain English what it says. Then update the possible causes in STUCK.md. Only after a cause is confirmed, propose one fix, explain it, make that one change, and have me test it.
```
