# Build brief: <what's being built, in the builder's words>

<YYYY-MM-DD> · Source: <briefs/problem-<short-name>.md | the problem brief above | your request (no unpack)> · Size: <One build | First slice of a bigger idea>

## The problem or opportunity
<Problem or opportunity, 1 line.> <Who has it or who it's for, in what moment, 1 line.>
<!-- From the problem brief, or "(my read)" with no unpack. An opportunity also says what the builder hopes to learn. Evidence stays in the problem brief. -->

## What to build
<2–4 lines: what the person can do once this exists. The outcome, not the method.>
Rules that must hold: <only real rules, such as "admins only">
<!-- Optional: a link to a mockup. First slice only: "This is the first slice because <reason>." -->

## Done when
- [ ] <Open X, do Y, see Z.>
- [ ] <…>
- [ ] <One "fails sensibly" check: an empty state or a wrong input.>
- [ ] Everything under "Must keep working" still works.
<!-- Aim for 3–5 checks the builder can do by hand. Only where they can't see it: "Agent shows: <result>". AI behavior: one check lists 3–5 sample inputs, including weak or tricky ones, each with what a good answer looks like. Short inputs written out in full; long ones named as a real one the builder has, never invented. -->

## Not in this build
- <Thing the agent might add>: <why not> (<later | not planned>)
<!-- At least one real exclusion. Name the obvious extras. Pieces cut from a first slice go here as "later". Never pad. -->

## Decisions
**Yours**
- <Only what the builder explicitly said.>

**Assumed (confirm or change before building)**
- <Your suggestions.>

**The agent decides**
- <Technical choices handed over, each with its limits.>

## Risks
If this goes wrong: <what could break, who'd notice, how easy it is to undo. If code rollback can't undo it, the recovery step to take first.>
Product risk to watch: <riskiest assumption>. This build will show it by <what to look at, or who to ask>.
<!-- Leave out the product line when there isn't one. AI behavior: add "The sample inputs are a spot check, not a full evaluation." -->

## Guardrails
- Must keep working: <protected features and data, with "(seen in the project)" or "(the README says)" in Claude Code>
- Don't touch: <out-of-bounds areas>
- Limits: <only limits the builder named>
- Stop and ask before: deleting or changing existing data, changing who can see or do what, adding a paid service or new sign-in, putting anything live, building anything under "Not in this build", or any change users would see that this brief doesn't cover.

## Start-building prompt
```
Build from this build brief. Before writing any code, tell me your plan in plain English, list everything under "Assumed" so I can confirm or change it, and wait for my go. Then build only what's in scope, and stop and ask before anything on the "Stop and ask before" list. When you're done, report what changed, how each "Done when" check went, anything you did differently from the brief, and what's unfinished or risky. I'll decide whether it's done.
```
<!-- If saved in Claude Code, the first sentence becomes "Read briefs/build-<short-name>.md and build from it." -->
