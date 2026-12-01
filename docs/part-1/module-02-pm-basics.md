# Module 2: Product Management Basics You Will Use in This Guide

If you have worked as a product manager, skim this module. If product decisions are new to you, read it closely: the labs ask you to make them, and this module gives you the vocabulary and methods.

## What a Product Manager Is Responsible For

A product manager is responsible for whether a product or feature should exist at all, who it is for, and whether it is working once it ships. In practice, a PM owns five decisions:

1. **Which problem to solve**, backed by evidence that it is real and frequent.
2. **For whom**, meaning which customers and which users. In business software these are often different people: Routewell's owner pays, and its dispatcher and technicians use it.
3. **Why now**, meaning what makes this problem worth solving ahead of the others.
4. **What success looks like**, stated as a measurable result before anything is built.
5. **What not to build**, which is most of the job. Every yes delays something else.

## Discovery and Delivery

Product teams run two kinds of work. **Discovery** decides what to build: interviews, prototypes, and experiments that test whether an idea is worth building. **Delivery** builds and ships it. Many teams run both at once and call this *dual-track agile*. AI speeds up both tracks, and Parts 1 to 3 show where.

## Business Terms, With Routewell Examples

| Term | What it means | Routewell example |
| :--- | :--- | :--- |
| **Per-seat pricing** | The customer pays a fixed price for each user. | $45 per technician per month. |
| **Revenue per customer** | What one customer pays in a period. | An average customer with 15 technicians pays $675 a month. |
| **Churn** | The share of customers who cancel in a period. | Churn is rising among mid-size customers. |
| **Unit economics** | The cost of serving one customer or one transaction compared with what it earns. | AI model cost per customer compared with seat revenue ([Lab 2](../part-2/lab-2-multi-agent-workflow.md)). |
| **Gross margin** | Revenue minus the direct cost of delivering the product, as a share of revenue. AI features add a direct cost per use. | If AI costs $41 a month for a customer paying $675, that feature cost takes about 6% of revenue. |
| **Willingness to pay** | Whether, and how much, a customer would pay for something. Stated interest is weaker evidence than a payment. | Darnell says he would pay more for same-day quotes. |

## Prioritizing: The Opportunity Score

Teams compare problems with a simple score so the decision is visible and arguable. This guide uses three factors:

- **Severity (1–5)**: How much does the problem cost the person when it happens? 5 means lost revenue, lost customers, or someone quitting.
- **Frequency (1–5)**: How often does it happen? 5 means every day or on most jobs.
- **Value (1–3)**: How much is solving it worth to the business? 3 means a clear link to revenue or churn, or a stated willingness to pay. 1 means a nice improvement with no business signal.

**Opportunity Score = Severity × Frequency × Value**, with a maximum of 75. Read 45 and above as High, 20 to 44 as Medium, and below 20 as Low. The score starts a discussion. Write one sentence of rationale next to each score so others can disagree with a specific number instead of the whole ranking.

If the evidence does not support a factor, write "?" instead of guessing and show the score as a range. Severity 5 and frequency 5 with an unknown value gives 25 to 75, which could be Medium or High. A missing signal is not the same as a low one.

Before scoring, ask one more question: **does this need AI at all?** A broken integration or an unreliable notification is ordinary product work, even when a customer mentions it in the same breath as an AI wish.

## Measuring Success

- **Outcome metrics** measure a change in customer behavior or business results, such as hours from visit to quote sent, or churn among mid-size customers.
- **Output metrics** measure what the team shipped, such as "Quote Draft launched." Outputs are not success.
- **Guardrail metrics** measure what must not get worse, such as the number of quotes sent with a wrong price (target: zero).

Every AI feature needs at least one of each.

## Documents PMs Write

- **PRD (Product Requirements Document)**: Describes the problem, users, requirements, success metrics, and open questions for a feature.
- **Working Backwards press release (PR/FAQ)**: A one-page announcement written as if the feature has already launched, followed by likely customer and internal questions. The practice comes from Amazon. Writing the announcement first forces you to state the customer, the problem, and the outcome in plain words before building anything. [Lab 1](lab-1-prompt-upgrade.md) asks you to draft one.
- **One-pager**: A short pitch for an idea, used to get a decision. [Module 16](../part-4/module-16-using-ai-at-work.md) gives a structure for AI ideas.
