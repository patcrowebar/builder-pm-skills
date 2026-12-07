# Delusional Ask formats

The two formats Delusional Ask produces. Also built into SKILL.md.

## The versions

Regular text, never a code block. Bold labels, with the test lines as bullets under each version:

**Your ask:** <the ask, in the builder's words>

**10x:** <one or two sentences>
- Pass test: <a few quick steps>, and see <one exact visible result>.
- Fails today because: <one line>

**100x:** <one or two sentences>
- Pass test: <a few quick steps>, and see <one exact visible result>.
- Fails today because: <one line>
- Heads up: this is a big ask for one prompt.

**Delete half:** <one or two sentences, naming what's removed>
- Pass test: <a few quick steps>, and see <one exact visible result>.
- Fails today because: <one line>

Pick one, mix them, or keep your original ask.

<!-- Always all three versions, in this order. One test per version, covering everything that version promises in two checks at most. -->

## The final prompt

```
<The ask, in plain words, as the builder would say it to their AI tool.>

Done means: <the pass test: one or two checks, each a few quick steps ending in one exact visible result, together covering everything this prompt asks for>.

Before you build, run this test on the current product and show me it fails. If it already passes, stop and tell me, because the test is broken. After you build, run the same test again and show me it passes.
```

<!-- The final prompt is the only code block. "Done means" covers every main thing the prompt asks for, in two checks at most. If the pick includes the 100x's scope, one line above the prompt: "Heads up: this is a big ask for one prompt." -->
