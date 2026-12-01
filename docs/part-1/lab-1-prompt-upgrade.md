# Hands-On Lab #1: The Prompt Upgrade & Reusable Skill Chain

**Time**: 25 minutes | **Objective**: Turn a vague discovery prompt into a reusable two-step prompt chain that produces a scored opportunity table and a press release, and save it as a team skill.

Work from the Routewell interview notes in [Case Study: Routewell](../case-study/routewell.md#lab-1-materials), or substitute your own product and notes. Use your own notes only if you have permission to put that data into an approved tool ([Module 16](../part-4/module-16-using-ai-at-work.md)).

## Step 1: System & Role Framing (5 Minutes)

First run the starting prompt from the case study with the three interview notes, and save the output as your "Before." Then write the standing instructions for a product discovery assistant (in a plain chat, paste them as your first message) with three required elements:

- **Role & Domain**: Senior Product Discovery Analyst for your industry (for Routewell, field-service software).
- **Tone & Constraints**: Analytical, evidence-based, no invented facts or figures.
- **Reverse Prompting Rule**: Must ask 3 clarifying questions about target segment, business goal, and technical constraints before writing its synthesis.

## Step 2: Context, Scoring & Structured Output (12 Minutes)

Paste the three Routewell interview notes (or your own) into the chat, then answer the AI's clarifying questions. For Routewell, use the prepared answers in [Case Study: Routewell](../case-study/routewell.md#answers-to-the-clarifying-questions). Include the opportunity score rubric from [Module 2](module-02-pm-basics.md#prioritizing-the-opportunity-score) in your prompt and require this table:

| Pain Point | Evidence | Existing Workaround | Severity (1–5) | Frequency (1–5) | Value (1–3) | Score and Rating |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *[Extracted pain point]* | *[Interview and exact quote]* | *[How users cope today]* | *[1–5 or ?]* | *[1–5 or ?]* | *[1–3 or ?]* | *[S × F × V or a range, High / Medium / Low, one-sentence rationale]* |

Also require a short list of items that are not AI opportunities and why. Check each row against the interview notes, then check the AI's scores yourself. Changing a score you disagree with, and writing down why, is the most valuable part of this step.

## Step 3: Chain to Action (8 Minutes)

Feed the finished table into a second prompt that drafts a Working Backwards press release (see [Module 2](module-02-pm-basics.md#documents-pms-write)) containing:

1. **Headline & Sub-headline**: Naming the target customer and the main outcome.
2. **Customer Problem**: Grounded in the highest-scored pain point from Step 2. If two scores tie, pick one and say why.
3. **Solution**: How the product solves the problem, including any limits customers asked for.
4. **Illustrative Customer Quote**: The relief the target buyer would feel. Label it as illustrative; it is a writing device, not evidence.

## Deliverable

Compare the output of the one-line starting prompt ("Before") with your two-step chained output ("After"), and save the two-step sequence as your first reusable team skill. If you used the Routewell notes, compare your table with [Check Your Lab 1 Output](../case-study/routewell.md#check-your-lab-1-output), and when ready, review the [Lab 1 Worked Example](../worked-examples/lab-1-example.md).
