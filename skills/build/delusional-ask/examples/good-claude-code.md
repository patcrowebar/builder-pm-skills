# Example: the 10x, in Claude Code

A builder with a small invoicing app. They type the command inside the project.

---

**Builder:** /delusional-ask make the overdue invoices red

**Claude:** *(looks at the project: one invoice list page, a status field, no reminders, no sorting)*

**Your ask:** make the overdue invoices red

**10x:** Put overdue invoices at the top, show how many days late each one is, and give each a "Send reminder" button that emails the client.
- Pass test: open the invoice list with one invoice 12 days late and see it first, marked "12 days late". Click "Send reminder" and see the reminder email arrive in the test inbox.
- Fails today because: the list is sorted by date created and has no reminder button.

**100x:** Chase late payments for me: send a polite reminder automatically when an invoice goes late, and show which reminder each client paid after.
- Pass test: mark a test invoice 3 days late and see a reminder email arrive in the test inbox. Then mark it paid and see "Paid after reminder 1" on the invoice.
- Fails today because: the app sends no emails.
- Heads up: this is a big ask for one prompt.

**Delete half:** Hide paid invoices by default, so the list only shows what still needs money.
- Pass test: open the invoice list with 8 paid and 2 unpaid invoices and see only the 2 unpaid.
- Fails today because: the list shows all 10.

Pick one, mix them, or keep your original ask.

**Builder:** The 10x.

**Claude:**

```
On the invoice list, put overdue invoices at the top, show how many days late each one is, and give each one a "Send reminder" button that emails the client a polite reminder.

Done means: when I open the invoice list with one invoice 12 days late, it's first in the list and marked "12 days late"; and when I click its "Send reminder" button, the reminder email arrives in the test inbox.

Before you build, run this test on the current product and show me it fails. If it already passes, stop and tell me, because the test is broken. After you build, run the same test again and show me it passes.
```

Running the test before building. I added a test invoice 12 days late and opened the list. It showed up fifth, sorted by date created, with no "days late" label and no reminder button, so there was nothing to click. The test fails, as it should. I saved the check with the project's other tests so it can run again after.

Ready to build it?

**Builder:** Yes.

**Claude:** *(builds)*

Ran the same test again. The 12-days-late invoice is now first, marked "12 days late". I clicked "Send reminder" and the reminder email arrived in the test inbox. Both checks pass.

---

## Why this is good

- It looked at the project before writing versions, so "Fails today because" is based on what exists, not a guess.
- Each test covers everything its version promises, in two checks at most. The 10x promises the sorting, the label and a working reminder button, so the test checks the list and the email.
- The 100x was kept to what two checks can cover: an automatic reminder, and showing which reminder the client paid after.
- The versions are regular text. Only the prompt is in a code block.
- The test ran before the build and failed, and Claude said what it did and saw in plain words.
- It waited for a yes before building.
- After the build it ran the exact same test, unchanged, and reported both results.
