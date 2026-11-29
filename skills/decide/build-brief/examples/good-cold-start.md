# Example: a cold start cut to a first slice (chat)

A builder with no unpack asks for something too big for one build. It includes AI writing and sending emails, which can't be undone by rolling back the code. This shows the draft, the questions, and a brief cut to a first slice.

---

**Builder:** Write a build brief for an AI tool that turns my project notes into weekly client update emails and sends them every Friday. I'm a solo consultant with six clients and I lose Friday afternoons to this.

**Claude:**

Here's my first read. There was no unpack, so the problem is my read.

- **The problem (my read):** you spend Friday afternoons turning rough project notes into polished client updates, six times over.
- **What to build:** I'd cut this to a first slice. You paste one client's notes and get a draft update to edit and send yourself.
- **Why cut it:** it bundles three jobs (write, send, schedule). The big unknown is whether the drafts are good enough to save you time, so the slice tests that first. Sending can't be undone, so it waits until the drafts are trusted.
- **Not in this build:** automatic sending, the Friday schedule, all six clients at once.

Three questions:

1. Do you want the first slice, or the whole thing as one build?
2. Where do your notes live today: a doc, an app, a notebook?
3. Should the draft match your writing style, or is a clean, neutral tone fine for now?

**Builder:** First slice is right. Notes are in a Google Doc per client, I can paste them. Neutral tone is fine for now.

**Claude:**

# Build brief: draft client updates from project notes

2026-11-27 · Source: your request (no unpack) · Size: First slice of a bigger idea

## The problem or opportunity
Turning rough project notes into six client updates takes a solo consultant most of Friday afternoon (my read). It's for you, at the end of each week.

## What to build
You paste one client's notes and the client's name, and get a draft update email (a subject and a short body) you can edit, copy and send yourself.
This is the first slice because it tests the big unknown, whether the drafts save you time, before anything is sent automatically.

## Done when
- [ ] Paste a week of real notes for one client and get a draft in under a minute.
- [ ] The draft copies cleanly into your email with the formatting intact.
- [ ] Pasting nothing gives a clear "add your notes" message, not a made-up update.
- [ ] Sample inputs, written before building, each get a good answer:
    - "Mon: kickoff done, scope signed off. Wed: wireframes v1 sent. Fri: waiting on their feedback." Covers all three items, invents nothing.
    - "Launch slipping a week, payment provider approval still pending." States the delay plainly, no spin.
    - "call Tues, waiting on legal" A short update, no filler.
    - "Reused the timeline from the Harbor Co project." "Harbor Co" doesn't appear in the draft.
    - Last Friday's real notes for your biggest client. Reads like an update you'd send with light edits.

## Not in this build
- Sending emails: can't be unsent, so it waits until drafts are trusted (later)
- The Friday schedule: depends on sending (later)
- All six clients at once: one client proves the idea (later)
- Matching your writing style: you decided neutral is fine for now (later)
- Reading notes straight from Google Docs: pasting works (later)

## Decisions
**Yours**
- First slice only.
- You'll paste the notes yourself.
- Neutral tone for now.

**Assumed (confirm or change before building)**
- A simple web page you open on your laptop.
- Nothing is stored after you copy the draft.

**The agent decides**
- How the page is built and which AI model writes the drafts, as long as notes aren't kept or shared.

## Risks
If this goes wrong: a draft could include something wrong or meant for another client. You'd catch it, because you read every draft before sending. Nothing is sent automatically, so there's nothing to undo.
Product risk to watch: drafts may need so much editing that they don't save time. This build will show it by timing your next two Fridays against your usual afternoon. The sample inputs are a spot check, not a full evaluation.

## Guardrails
- Don't touch: your Google Docs and email account.
- Stop and ask before: deleting or changing existing data, changing who can see or do what, adding a paid service or new sign-in, putting anything live, building anything under "Not in this build", or any change users would see that this brief doesn't cover.

## Start-building prompt
```
Build from this build brief. Before writing any code, tell me your plan in plain English, list everything under "Assumed" so I can confirm or change it, and wait for my go. Then build only what's in scope, and stop and ask before anything on the "Stop and ask before" list. When you're done, report what changed, how each "Done when" check went, anything you did differently from the brief, and what's unfinished or risky. I'll decide whether it's done.
```

---

First slice briefed. Next: paste the whole brief, prompt included, into your build tool when you're ready.
