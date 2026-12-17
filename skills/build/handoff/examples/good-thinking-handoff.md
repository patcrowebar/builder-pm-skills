# Handoff: Product Thinking Skills

2026-11-22 09:05 · Thinking session

## Goal
Design the Session Handoff skill before building it. Done: all five design decisions settled, spec written.

## Where the thinking stands
- Decided: One skill with two modes, Start and Close, behind one /handoff command.
- Decided: One current HANDOFF.md plus a dated archive in handoffs/.
- Decided: Automatic snapshots, approved once during setup. Never push to GitHub.
- Leaning: Testing it on two real projects for a few days before publishing.
- Open: Which skill to build second.
- Ruled out: Two separate skills for build and thinking sessions (overlapping triggers, double upkeep).
- Ruled out: Asking for approval at every snapshot (people click through without reading).
- Ruled out: Hooks in v1 (extra technical setup for non-technical builders).

## Decisions
- Claude Code only for v1 (that's where the files and save history live).
- Handoff note stays within one screen.

## Open questions
- Publish under a personal GitHub account or a Crowebar Labs organization?

## Worth remembering long-term
- Product Thinking Skills is open source under the MIT license, with no plan to monetize.
- Every skill must work for non-technical builders with no extra setup.

## Next step
Build the v1 skill files (SKILL.md, template, examples, evals, README) and test them in Claude Code.

## Resume prompt
```
We're continuing Product Thinking Skills. Read HANDOFF.md first. Then build the v1 files for the Session Handoff skill from the spec: SKILL.md, templates/handoff.md, examples, evals, and README. Walk me through how to test it in the Claude Code desktop app when you're done.
```
