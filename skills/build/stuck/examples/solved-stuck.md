# Stuck: Save route fails

2026-11-20 21:15 · Status: Solved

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
4. Rolled back to "login works" → route list fixed; Save error remains (as expected)

## Possible causes (guesses until tested)
1. The database blocks signed-in users from adding rows to saved routes → Test: read the database error log → **confirmed** (log says "new row violates row-level security policy")
2. The app isn't passing who's signed in → Test: network panel → ruled out (token is present)
3. Missing column → not needed after #1 was confirmed

## Don't retry
- Changing how the button sends the route
- Adding retries
- Rewriting the route page's save code

## Solved
Real cause: the database had no rule allowing signed-in users to save their own routes.
What fixed it: added one database access rule letting users add and read only their own saved routes. You tested it: saving works.
