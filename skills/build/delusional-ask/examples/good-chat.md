# Example: a mix, in Claude chat

A builder with a family recipe site. They were about to ask their AI tool for a search box.

---

**Builder:** /delusional-ask add a search box to my recipe page

**Claude:**

**Your ask:** add a search box to my recipe page

**10x:** Let people type what's in their fridge and see recipes they can make tonight.
- Pass test: type "eggs, spinach" and see at least 3 real recipes that use both.
- Fails today because: there's no search of any kind yet.

**100x:** Plan the whole week of dinners around what's already in the house and what the kids will eat.
- Pass test: enter 5 fridge items and 2 foods the kids won't eat, and see a 7-day dinner plan that uses the fridge items and has neither food in it.
- Fails today because: there's no planner.
- Heads up: this is a big ask for one prompt.

**Delete half:** Skip search. Put the 5 recipes you cook most at the top, one tap away.
- Pass test: open the recipe page and see your 5 most-cooked recipes at the top, each opening in one tap.
- Fails today because: the page shows every recipe in one long list.

Pick one, mix them, or keep your original ask.

I assumed the page is one list with no search yet. Tell me if that's wrong.

**Builder:** Mix the 10x and the delete half. Fridge search, with the top 5 above it.

**Claude:**

```
On my recipe page, put the 5 recipes we cook most at the top, one tap away. Below them, add a fridge search: I type the ingredients I have and see recipes I can make with them.

Done means: when I open the recipe page, I see our 5 most-cooked recipes at the top, each opening in one tap; and when I type "eggs, spinach" into the search, at least 3 real recipes appear that use both.

Before you build, run this test on the current product and show me it fails. If it already passes, stop and tell me, because the test is broken. After you build, run the same test again and show me it passes.
```

You went with the mix. Paste the prompt into your AI tool. It'll check the test fails before it builds.

---

## Why this is good

- All three versions, each one or two sentences about what the person gets, not how it's built.
- The versions are regular text, so they wrap on a phone. Only the prompt is in a code block, because that's the part to copy.
- The delete half removes something real (the long list as the starting point), not a smaller search box.
- Every test is a short sequence ending in one visible result, with real inputs, and covers everything its version promises. The 100x test checks both the fridge items and the kids' foods.
- The mix asks for two things and "Done means" checks both, which is the most allowed.
- The assumption about today's page is said once, not buried.
- It never recommended a version, never named another skill, and never mentioned files.
