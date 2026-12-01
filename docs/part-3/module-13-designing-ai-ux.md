# Module 13: Designing the Experience Around AI Output

An AI feature is only as trustworthy as the experience around it. The model will sometimes be wrong, slow, or unsure, and the interface decides whether users catch that, recover from it, and keep trusting the product. These are interaction decisions with business consequences, so everyone shaping the product should weigh in on them.

## Choose the Level of Autonomy First

Before designing screens, decide how much the AI does on its own. Each level needs a different interface.

| Level | What the AI Does | What the Interface Must Provide | Routewell Example |
| :--- | :--- | :--- | :--- |
| **1. Inform** | Summarizes or explains; the person decides everything. | Clear sources, easy dismissal. | A summary of a customer's past jobs for the technician. |
| **2. Suggest** | Proposes an action; the person applies it. | A preview of the change, one-step accept, and no change unless the person accepts. | Rescheduling suggestions for the dispatcher. Marisol said: "suggest it, fine." |
| **3. Act with Approval** | Prepares the full action; it waits for a person to approve. | A review screen, editing in place, approve and reject, and a visible queue. | Quote Draft: every quote waits for the owner. |
| **4. Act and Report** | Acts on its own and reports afterward. | A clear log, easy undo, and limits on what it may change. | DispatchOwl's automatic schedule changes, which reviews say moved confirmed appointments without asking. |

Start one level lower than you think you need. Users grant more autonomy after the product earns it; taking autonomy back after a public mistake is much harder.

## Patterns for Output That Is Sometimes Wrong

- **Show where each piece came from.** Tie each line, fact, or recommendation to its source (a price book item, a document, a record). People check what they can trace.
- **Leave gaps visible.** When information is missing, show an empty, clearly flagged field rather than a guess. A blank price marked "not in price book" is safer than a plausible number.
- **Make editing the expected path.** Design the review screen for quick correction, not only approval. Each edit is also data: capture what users change and add those cases to your eval set ([Module 15](module-15-evals-guardrails.md)).
- **Ask instead of guessing.** When input is ambiguous, the feature should ask a specific question, routed to the person who can answer it.
- **Show uncertainty only when it helps a decision.** A raw confidence percentage rarely means anything to users. A plain flag ("check this line: the note did not say the tank size") does.
- **Design the waiting.** For tasks longer than a few seconds, show progress, show partial results when they are useful, and let people leave and come back.
- **Design the failure states.** Plan what users see when a tool times out, a source is unavailable, or the AI declines a request, and make each state tell them what to do next.
- **Set expectations at first use.** Tell users what the feature does, what it will never do, and how to correct it. Offering a trial on the user's own past work builds trust faster than a demo.
- **Keep it accessible.** Do not signal flags or confidence with color alone, announce streamed or updated content to screen readers, and keep approval controls reachable by keyboard.

## Design Is Also Where Guardrails Live

Many product guardrails are interface decisions: an approval button that cannot be skipped, a send action that does not exist for the AI, a required field that blocks approval until a missing price is filled. Write these into the design spec as requirements, and test them in [Lab 4](lab-4-prototype-evals-review.md) alongside the model's behavior. The screen is not the control, though. The application must enforce the same rules on its own: who may approve, which prices and totals are valid, and what may be sent, whatever the model or the interface asks for. The chat labs show the intended behavior; they do not implement these controls.
