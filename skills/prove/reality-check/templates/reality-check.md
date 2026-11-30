# Reality check: <feature, in the builder's words>

<YYYY-MM-DD> · Checked against: <briefs/build-<short-name>.md | the build brief above | checks drafted from your description (my read)> · <Claude Code: looked behind the screen | Chat: couldn't look behind the screen>

**<N> of <M> verified<, N faked><, N broken><, N unverified>.**

## The checks
1. <Check, as written in the brief.> **<Verified | Unverified | Broken | Faked>**: <how we know: you saw it | test passed | found in the code | you saw <what happened> | sent, not seen arriving | nobody tried it yet>
2. <…>
<!-- One line per check, in the brief's order. "Must keep working" is the last check. A check that may be wrong gets a note under it; never reword the check. -->

## Behind the screen
- <What the code sweep or test run found, as what the product does, with where in plain words.>
<!-- Chat: one line, "I couldn't look behind the screen in chat. Checks that could pass on faked data are marked as such." -->

## Built but not asked for
- <Something from "Not in this build", or something nobody asked for.>
<!-- Leave out when there's nothing. -->

## Not checked
- <What nobody checked, and why.>
<!-- Always present. -->

## Recommendation
<Send it back | Looks done to me | Not enough checked to say>: <one-line reason>. Whether it's done is your call.
Your decision: <only what the builder explicitly said>
<!-- Leave out "Your decision" when there's nothing. "Not enough checked to say" names the one check that would settle it. -->

## Send-back prompt
```
Here's a reality check of the feature you built. Fix only what's marked Broken or Faked below. Before changing anything, tell me your plan in plain English and wait for my go. Don't change anything marked Verified, and don't build anything else. When you're done, tell me what you changed and how I can check each fix myself. Don't mark anything as fixed; I'll check it again.

To fix:
- <Broken or Faked item, in plain English, with what happens now and what should happen.>
```
<!-- Only when something is Broken or Faked. -->
