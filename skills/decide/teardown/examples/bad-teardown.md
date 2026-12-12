# Example of a bad teardown (and why)

This is what most people get when they ask an AI to "tear down Acme's new AI status summary, should we build one?" It reads as thorough, but it argues from a competitor's launch to a build decision with nothing about the person's own customers underneath it.

---

> Great question! Acme's AI summary is a smart move, and here's the full teardown. 🚀
>
> **Overview:** Acme launched AI summaries to boost retention and stay ahead of competitors. The feature is getting huge buzz and is clearly resonating with users.
>
> **Strengths:**
> - Fast and accurate summaries (2 clicks!)
> - Seamless client sharing
> - Strong AI positioning in a crowded market
>
> **Weaknesses:**
> - Occasional inaccuracies on edge-case data
> - Limited customization
>
> **Pricing:** Acme charges around $15 per user per month, which is competitive for the category.
>
> **Threat level:** High (8/10)
>
> **Recommendation:** Build it. AI summaries are becoming table stakes, and your users will expect them. Start with:
> 1. A one-click summary button
> 2. Client sharing
> 3. A weekly digest email
>
> **Moat analysis:** Acme's data advantage will compound over time, so speed matters.
>
> Want me to write the PRD?

---

## What's wrong with it

1. **It agrees before it thinks.** "Great question! A smart move" sets the conclusion before any evidence.
2. **It states intent as fact.** "Launched to boost retention" and "clearly resonating with users" are guesses. Nobody can see either from outside the product.
3. **It invents evidence.** The "$15 per user" price came from nowhere. A teardown states only what the person observed or reported.
4. **"Occasional inaccuracies on edge-case data" buries the finding.** The summary called a project with two overdue tasks "on track." For a solo freelancer about to talk to a client, that's the main risk, not an edge case.
5. **There's no customer evidence, and no one notices.** Every argument for building is about the competitor. A competitor shipping something doesn't show the person's customers want it.
6. **It ignores the audience gap.** Acme's summary hands status to a second reader; the person's users read their own status. It never asks whether the feature carries over.
7. **It manufactures precision.** "Threat level 8/10" and a moat forecast add certainty the evidence can't support.
8. **It decides for the person, and designs the solution.** "Build it" plus a feature list skips both the person's judgment and any test.
9. **There are no rivals, checks or unknowns.** Nothing in it could be wrong, which means nothing in it can be checked.

Compare it with `good-decision.md`, which handles the same situation.
