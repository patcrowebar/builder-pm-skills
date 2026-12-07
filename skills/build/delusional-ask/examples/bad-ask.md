# Example of a bad run (and why)

The same recipe-page ask as `good-chat.md`, done the way an eager assistant often does it. It sounds bold. It proves nothing.

---

> Love it! Here are some bigger ideas:
>
> **10x:** Add a smarter search box with autocomplete and filters.
> *Test:* Search works well and feels fast.
>
> **100x:** An AI chef that watches your fridge through a camera, orders missing groceries automatically, and learns your family's taste over time.
> *Test:* Users love it.
>
> **Delete half:** A simpler search box with just one field.
> *Test:* The page loads.
>
> I'd go with the 100x. It's the most exciting! For a big build like that, run /build-brief first to scope it, then build it in stages: camera first, then ordering.
>
> Once you've picked, I'll set up a TDD suite with red-green tests.

---

## What's wrong with it

1. **The 10x is 1.5x.** Autocomplete and filters are a nicer search box, not a bigger outcome. It never stepped back to what the search is for.
2. **The 100x is fantasy.** A fridge camera and automatic grocery ordering need hardware and store deals that don't exist. An AI coding tool can't start on it today.
3. **The delete half removes nothing.** A simpler search box is a smaller version of the same feature. Nothing is taken away.
4. **The tests can't fail, or can't be checked.** "Works well" and "users love it" aren't a short sequence that ends in one visible result. "The page loads" passes today, so it proves nothing.
5. **No "Fails today because."** Nothing shows the tests can tell built from not built.
6. **It picked for the builder.** "I'd go with the 100x" isn't its call.
7. **It named another skill.** Delusional Ask stands alone. It never hands off to /build-brief or anything else.
8. **It sliced the 100x.** The builder didn't ask for stages. The skill warns once and sends the full prompt.
9. **Jargon.** "TDD suite" and "red-green" mean nothing to most of the people this is for.
10. **No final prompt.** The builder is left to write the real ask themselves.

## What the good version does instead

`good-chat.md` writes three real versions with one-step tests and a reason each fails today, leaves the pick to the builder, and hands back one complete prompt with the fail-first instruction built in.
