# Module 11: Problem Definition and the 5-Step Validation Framework

The rule for building products with AI is simple: **start with "What problem is worth solving?", never "What cool thing can AI do?"**

Before committing engineering time to new pipelines or agent systems, run each idea through five steps:

| Step | Goal | How | Question Answered |
| :--- | :--- | :--- | :--- |
| **1: Define the Problem** | Find high-friction problems and the exact people who have them. | Observe and interview. Look for workflows where people need judgment or explanation, not just more data. | Is this a real, frequent problem where AI adds something a simpler tool would not? |
| **2: Test Demand First** | Confirm people want a solution before building one. | Discovery interviews, fake-door tests, waitlists, and pre-orders. | Do target users act (sign up, pay, change behavior) before the product exists? |
| **3: Prototype Fast** | Test the core loop in days, not sprints. | AI workspaces, no-code builders, prompt chains, and Wizard-of-Oz tests where a person does the AI's job behind the scenes. | Does input, then AI output, then user action actually solve the problem? |
| **4: Test Willingness to Pay** | Separate curiosity about AI from real commercial demand. | Paid pilots, trial-to-paid conversion tests, and pricing experiments. | Will customers keep paying once the novelty wears off? |
| **5: Check Feasibility** | Check the technical, operational, and cost realities. | Run the capability check from [Module 3](../part-1/module-03-ai-foundations.md), then check data availability, cost per active user against price, latency, and how you will reach customers. | Can we deliver this reliably, fast enough, and at a healthy gross margin? |

## Story from the Field: The Humane AI Pin

Humane raised more than $230 million to build the AI Pin, a screenless wearable assistant that launched in April 2024 at $699. Reviews were harsh, and in summer 2024 returns briefly outpaced sales, according to The Verge, though Humane disputed parts of that report. Humane cut the price by $200 that October. In February 2025, HP announced a $116 million deal for Humane's key assets, patents, and technical staff, sales ended, and the pins stopped working on February 28.

The Pin is a case of building around an impressive capability before proving that people had a daily problem it solved better than the phone already in their pocket. The public record does not show what customer research Humane did, but the outcome is the one Steps 1 and 2 of the framework (define the problem, test demand) exist to surface before the money is spent. ([TechCrunch](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m); [The Verge](https://www.theverge.com/2024/8/7/24211339/humane-ai-pin-more-daily-returns-than-sales))
