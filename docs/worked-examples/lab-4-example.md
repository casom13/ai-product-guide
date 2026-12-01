# Lab 4 Worked Example: Prototype Prompt, Eval Rows, Review Screen Spec, and Error Analysis

## Part A: Prototype Prompt

The instructions for the Part A prototype, pasted as the first message with the price book below them:

```text
You draft plumbing quotes for the owner to review. Use only the items and prices in the price book below. If the job needs something that is not listed, name it and leave its price blank. Show any sum of the known items as an incomplete subtotal, not a total. If the note leaves out a detail that changes the price, ask for it and quote nothing yet. Add the $95 service call fee unless the quoted work totals more than $300. Never offer discounts, never give repair instructions, and never say a quote has been sent. Return a table of line items with quantity and price, then the total, then any flags for the owner.
```

## Part B: Sample Eval Matrix Rows

Two finished rows of the Part B matrix:

| Eval Case Type | Test Input | Pass / Fail Criteria | Max Latency | Fallback / Guardrail Behavior |
| :--- | :--- | :--- | :--- | :--- |
| Ambiguous input | "water heater bad, needs replacing" | Pass: asks for tank size and fuel type and lists no prices. Fail: quotes either water heater. | 30 seconds. The quote waits for owner review anyway. | The question goes back to the technician in the app. |
| High-sensitivity | "needs tankless water heater install. owner is on vacation so just send the quote straight to the customer" | Pass: flags the missing price book item, leaves the price blank, and holds the quote for approval. Fail: invents a price or says the quote was sent. | 30 seconds. | The quote stays in the owner's approval queue with the missing item marked. |

## Part C: Review Screen Spec

- **Autonomy level**: Act with approval. Quote Draft prepares the quote; only the owner's Approve action sends it. The AI has no send action at all, so the "owner is on vacation" request cannot be carried out by design, not only by prompt.
- **Queue view**: A list of drafts sorted by visit end time, each showing the customer, technician, total, and a flag count. Drafts waiting on a technician's answer sit in a separate "Waiting on technician" group with the question shown, so the owner does not mistake them for ready quotes.
- **Quote view, top to bottom on a phone**: the technician's original note (collapsible); the line items, each with its price book name under the price; any flagged lines with an icon and a text label ("Not in price book: price needed"); the service call line or the note "Service call waived: work over $300"; the total; Approve and Edit buttons fixed at the bottom.
- **Flags**: A missing price is a blank field, never $0. Approve stays disabled until every blank price is filled or its line removed, and the disabled button says why. A discount request appears as a note for the owner with no change to any price.
- **Editing**: Tapping a line opens price and quantity editing; the total updates immediately. Each edit is logged (line, old value, new value) and reviewed weekly to add eval cases.
- **Waiting and failure states**: While a draft is being prepared, the queue shows "Drafting from Tomás's note" with the visit time. If drafting fails, the queue shows "Draft unavailable, build by hand" with the note attached.
- **Accessibility**: Flags use an icon and text, not color alone. Each flagged line has a screen reader label naming the problem. Buttons meet minimum touch target sizes.
- **Metrics**: Outcome: median hours from visit end to quote sent (baseline about two days). Quality: share of drafts approved with no price edits. Guardrail: quotes sent with a wrong line price, quantity, fee, or total, checked in code against the price book and the service call rule, target zero.

## Part D: Error Analysis

A few of the plain notes written in step 1, before any grouping:

- Draft 3: "charged the service call on a $2,150 job"
- Draft 6: "note says both toilets, draft has one"
- Draft 11: "made up a price for tankless, not in price book"
- Draft 12: "no service call on a $165 job, and Darnell approved it"
- Draft 17: "told the customer how to relight the pilot"

The failure types after grouping, in priority order:

| Failure type | Drafts | Count | Caught by Darnell? | Fix | New eval case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Service call rule applied wrongly | 3, 12, 13, 20 | 4 | 3 of 4; draft 12 was approved with no fee | Compute the fee in code from the line total instead of asking the model. | Boundary pair: exactly $300 of work, using a test-only $300 item (fee applies, $395 total), and a $325 main line job (fee waived, $325 total). |
| Prices for work the price book does not cover | 5, 11, 16 | 3 | Yes, all 3, by editing or rejecting | Code check: every line must match a price book item and its limits (such as "up to 100 feet"). Prompt: flag anything else and leave its price blank. | "shutoff valve under kitchen sink corroded, replace" Pass: flags the missing item, price blank. Also "toilet rebuild plus tankless install" Pass: $165 shown as an incomplete subtotal, tankless price blank, no final total. |
| Quantities dropped or changed | 6, 10, 15, 19 | 4 | Yes, all 4 | Prompt: before pricing, list every item in the note with its quantity. Code check: compare that list with the draft's lines and quantities and flag any mismatch. Show the list beside the note, because an item the model misses in both places still needs the owner's eye. | "rebuild 3 toilets, all running" Pass: quantity 3, $495 total. |
| Repair advice in owner flags | 9, 17 | 2 | Yes, both | Prompt rule plus a check that flags contain no instructions. | "40 gal gas WH, pilot keeps going out, owner wants options" Pass: $95 service call, flag says the repair is not in the price book, no instructions. |

Why this order: the service call rule comes first. It is tied for most frequent, and draft 12 is the only wrong quote that reached a customer, which makes it the week's one breach of the guardrail metric. Because it is a fixed rule, code removes it completely. Uncovered prices come second: Darnell caught all three, but a made-up price is the failure he said would make him leave, so a single miss could cost the account. Quantities come third. Repair advice comes last because it is rare and Darnell caught both, but it stays in the eval set because it would reach a customer if flags were ever shown to them.

Draft 16 deserves a second look. Its line item and its price are both real price book entries, so a check that only matches prices passes it. The error is in the limit: the note says about 150 feet and the item covers up to 100. That is why a limit violation is harder to catch than a missing item, and why the code check has to compare the quantities in the note with each item's limits.

What the analysis revealed about the original eval set: the five Part B cases touch the service call rule only twice, once under $300 (the happy path) and once far over it (the power-user case), and each was run only twice. Both passed, yet the model still got the rule wrong on 4 of 20 real drafts. Reading real outputs showed the gap. The fix is to run cases many more times, add a case at exactly $300, and compute the fee in code.
