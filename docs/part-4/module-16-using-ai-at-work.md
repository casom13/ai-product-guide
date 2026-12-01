# Module 16: Using AI Inside Your Company

Most people learn these methods in personal tools and then hit three questions at work: what am I allowed to paste, what can my approved tools do, and how do I get my team to take an AI idea seriously?

## Check Before You Paste

Before using real work material in any AI tool, find out:

- **Which tools are approved**, and whether your company has an enterprise agreement that keeps your data out of model training.
- **How your company classifies data.** A common split is public, internal, confidential, and regulated (such as health, payment, or personal data). Many companies allow internal material in approved tools and forbid confidential or regulated data entirely.
- **Whether customer material needs extra care.** Interview transcripts and support tickets often contain names, emails, and account details. Remove or replace them before pasting, and keep the original mapping out of the chat. Removing names is not always enough: a job title, a location, or an account size can still identify someone.

When in doubt, ask your security or IT team which data can go into which tool. The question is routine, and asking it signals that you will handle the work responsibly.

## When Your Tools Lack a Feature

| If your approved tool cannot... | Do this instead |
| :--- | :--- |
| Save reusable skills | Keep your prompt chains in a shared doc, or in the tool's saved project or custom instructions if it has them. |
| Run on a schedule | Set a calendar reminder and run the saved prompt by hand. Prove the value first; automation can come later. |
| Run several agents at once | Use one chat per worker, as in [Lab 2](../part-2/lab-2-multi-agent-workflow.md), and paste the results into a final chat. |
| Connect to your data | If company policy allows, export the relevant data (with sensitive fields removed) and attach it, or ask whether an approved connector exists. |

## Working With Engineering

Engineers will build and maintain what you propose, so bring them in early. Questions worth asking before you pitch:

- Which model providers and accounts do we already have, and who pays for usage?
- Where is our product data allowed to go, and does sending it to a model provider need a security or legal review?
- Who will own the prompts and the eval set after launch?
- What would the smallest version that tests the idea with real users take to build?

## Pitching an AI Idea: A One-Page Structure

1. **Problem**: Who has it, how often, and the evidence (quotes, counts, lost revenue).
2. **Why Now**: What changed, such as competitor moves, a new model capability, or rising churn.
3. **Proposed Feature**: What it does and its autonomy level ([Module 13](../part-3/module-13-designing-ai-ux.md)).
4. **How We Will Know It Works**: The outcome metric, the guardrail metric, and the starting eval set.
5. **Cost**: Estimated model cost per customer against revenue, with your assumptions written out.
6. **Risks and Limits**: What could go wrong, and the guardrails for each.
7. **Smallest Test**: The cheapest way to learn whether this is worth building, such as a Wizard-of-Oz pilot with five customers.

Give ranges and assumptions rather than single confident numbers, and cite your sources. Leaders who have seen AI demos fail trust a careful estimate more than a bold one.
