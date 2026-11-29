# Example of a bad handoff (and why)

This is the kind of session summary most people get when they ask an AI to "summarize what we did." It feels complete, but it fails the next session.

---

> ## Session Summary
>
> Great session today! We made a lot of progress on the app. 🎉
>
> **What we accomplished:**
> - Implemented authentication using Supabase Auth with email/password
> - Created `AuthProvider.tsx`, `useAuth.ts`, `LoginForm.tsx`, `SignOutButton.tsx`
> - Updated `routes.tsx` and `App.tsx`
> - Added save route functionality to `RouteCard.tsx`
> - Fixed several bugs
>
> **Status:** Authentication is working and save route functionality has been added. ✅
>
> **Next steps:**
> - Continue testing
> - Polish the UI
> - Consider adding Google sign-in
>
> Let me know when you're ready to continue!

---

## What's wrong with it

1. **It claims things work that nobody checked.** "Authentication is working" with a checkmark. Sign-out was never clicked, and "Save route" is actually broken. The next session will build on top of a broken feature.
2. **It lists files, not outcomes.** A non-technical builder can't tell what `useAuth.ts` means for the product. "You can sign in, but saving fails" is what they need.
3. **It hides the failure.** "Fixed several bugs" covers up three failed attempts at the same fix. The next session will repeat them.
4. **There's no rollback point.** If tomorrow goes badly, there's no named snapshot to return to.
5. **"Consider adding Google sign-in" reverses a decision.** The person decided email only. The summary turns a decision into an open suggestion.
6. **The next steps are vague.** "Continue testing" and "polish the UI" give the next session nothing to start on.
7. **There's no resume prompt.** The person has to re-explain everything.
8. **It's padded.** Celebrations and sign-offs take space that should go to what's broken.

Compare with `good-build-handoff.md`, which describes the same session.
