# Example of two bad briefs (and why)

The same request as `good-cold-start.md`, briefed two common wrong ways: too thin and too heavy. Both feel reasonable, and both hand the product decisions to the agent.

The request: "An AI tool that turns my project notes into weekly client update emails and sends them every Friday."

---

## Bad brief 1: too thin

> Build an AI tool that takes my project notes and writes weekly client update emails, then sends them automatically every Friday. Make it clean and professional. Use best practices.

### What's wrong with it

1. **Everything is left to the agent.** Where the notes come from, which email account sends, what "professional" means, and who sees what. Every gap gets filled with the agent's guess.
2. **No "done."** There's nothing the builder can check, so "done" is whenever the agent says so.
3. **No fence.** Nothing says what's out, so the agent may add a dashboard, client sign-ins and a template editor "while it's at it."
4. **The riskiest part ships first.** It sends real emails to real clients from day one, before anyone knows whether the drafts are any good. A sent email can't be rolled back.
5. **It's three builds in one.** Writing, sending and scheduling, all in one go. That's where agents drift.

---

## Bad brief 2: too heavy

> **Product Requirements Document v1.0: ClientPulse AI**
>
> **Executive summary:** ClientPulse AI is an AI-powered client communication platform that streamlines stakeholder engagement for professional services firms.
>
> **Personas:** Solo consultants, agency account managers, enterprise PMOs.
>
> **User stories:**
> - As a consultant, I want automated updates so that I save time.
> - As a client, I want consistent communication so that I feel informed.
> - As an admin, I want role-based access so that data is secure.
>
> **Functional requirements:** FR-1 Google Docs, Notion and Slack integration. FR-2 LLM-powered summarization with tone customization. FR-3 Scheduled sending via SendGrid. FR-4 Analytics dashboard with open rates. FR-5 Multi-tenant architecture.
>
> **Non-functional requirements:** 99.9% uptime, SOC 2 readiness, sub-200ms latency.
>
> **Success metrics:** 80% reduction in time spent, NPS > 50, 1,000 users in Q1.
>
> **Acceptance criteria:** Given a user with notes, when Friday arrives, then emails are sent to all clients.
>
> **Timeline:** Phase 1 (4 weeks), Phase 2 (6 weeks), Phase 3 (8 weeks).

### What's wrong with it

1. **It turned a solo builder's chore into a company.** Personas, multi-tenant setup and 1,000 users are nowhere in the request. The agent will try to build all of it.
2. **Made-up numbers.** "80% reduction," "NPS > 50" and "99.9% uptime" weren't stated by anyone. They look like decisions, but they're invented.
3. **It doesn't say who decided what.** The builder never chose SendGrid, Notion or Slack. Assumptions are dressed up as requirements.
4. **Technical choices taken from the agent, product choices left out.** It names an email service and an architecture, but never says what a good update looks like or what must not appear in one.
5. **Nothing the builder can check by hand.** "Given/when/then" is jargon, and its one test is the riskiest step: sending to every client.
6. **No fence.** For all its length, it never says what's not being built.
7. **Too long to steer.** No one re-reads three pages before approving a plan, so it doesn't work as a contract.

---

## What the good version does instead

`good-cold-start.md` is one screen long. It cuts the request to a first slice that tests the real unknown (are the drafts good enough?), leaves sending out because it can't be undone, gives Done checks the builder can do with real notes, lists sample inputs for the AI part, and labels every decision as yours, assumed, or the agent's.
