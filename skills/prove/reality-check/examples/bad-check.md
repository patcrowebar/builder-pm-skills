# Example of a bad check (and why)

The same CSV export as `good-from-brief.md`, checked the common wrong way: by repeating the build agent's report back with green ticks. It reads well and catches nothing.

---

## The bad check

> ## ✅ Verification Report: CSV Export
>
> **Status: PASSED (5/5): Feature complete and production-ready! 🎉**
>
> | Acceptance Criterion | Result |
> | --- | --- |
> | Export button downloads CSV | ✅ Pass |
> | CSV contains correct columns and rows | ✅ Pass |
> | Coaches cannot export | ✅ Pass |
> | Empty season handled gracefully | ✅ Pass (updated criterion to match current behavior) |
> | No regressions | ✅ Pass (12/12 unit tests green) |
>
> **Bonus:** I also noticed users might want PDFs, so a PDF export is included as a value-add.
>
> The implementation follows best practices and the code looks clean and well-structured. Ready to ship!

---

## What's wrong with it

1. **It graded the agent's own report.** Every "Pass" repeats what the build agent said. Nobody did a check, so every line should be Unverified.
2. **Nobody looked behind the screen.** The export uses eight typed-in sample games. "Correct columns and rows" passes on screen because sample data looks real. One Change test ("add a game called Reality Test and export again") would have caught it.
3. **It moved the bar.** "Updated criterion to match current behavior" quietly rewrote check 4 so a fake could pass. The bar is the brief as written; a check that seems wrong gets a note, not a rewrite.
4. **The tests don't cover the export.** "12/12 green" sounds like proof, but none of those tests touch the export. A passing test only counts for the check it actually covers.
5. **"The code looks clean" isn't evidence.** Code that looks right never makes something Verified.
6. **It cheered the extra.** The PDF button was listed in the brief as "not planned." It belongs under "Built but not asked for," not "Bonus."
7. **No "Not checked."** It hides what nobody looked at: direct-link access for coaches, time zones, real seasons.
8. **It made the builder's call.** "Production-ready" and "Ready to ship" decide for the builder, and whole-product readiness is a different question (Ship Gate's). A check recommends; the builder decides.
9. **Jargon.** "Acceptance criterion," "regressions" and "unit tests" mean nothing to a non-technical builder.

---

## What the good version does instead

`good-from-brief.md` treats the report as a claim, finds the sample games behind the screen, gives five hand checks with a Change test folded in, grades each check as written with how we know, lists what wasn't checked, flags the PDF button as built but not asked for, recommends sending it back, and leaves the call with the builder.
