# Handoff: Haulween route planner

2026-11-20 21:40 · Build session

## Goal
Add sign-in so families can save routes. Partly done: sign-in works, saving doesn't yet.

## Status
- Verified: Sign in with email works. You signed in and saw your name in the top corner.
- Unverified: Sign-out button. Built, but nobody has clicked it yet.
- Broken: "Save route" shows "Something went wrong." The app can't write to the saved-routes table yet.

## Rollback point
Snapshot "login works, save broken" from 2026-11-20 21:38. Say "roll back to the last handoff" to return here.

## Decisions
- Email sign-in only for now, no Google sign-in (fewer setup steps for launch).

## Open questions
- Should a saved route be private, or shareable by link?

## Watch-outs
- Tried fixing "Save route" three times by changing the page. The problem is the database's access rules, not the page. Don't try page fixes again.

## Worth remembering long-term
- Sign-in uses Supabase email login. No Google sign-in until after launch.

## Next step
Fix the database access rules so signed-in users can save their own routes.

## Resume prompt
```
We're continuing the Haulween route planner. Read HANDOFF.md first. Then fix "Save route": signed-in users get "Something went wrong" because the saved-routes table's access rules block them. Explain the fix in plain English before changing anything, then test it by saving a route.
```
