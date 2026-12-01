# Hands-On Lab #4: Prototype, Eval Matrix, and Review Screen

**Time**: 65 minutes (capstone) | **Objective**: Turn a validated workflow into a working prototype, a 5-case eval matrix, a design spec for the screen where a person reviews the AI's output, and an error analysis of a week of pilot outputs.

[Case Study: Routewell](../case-study/routewell.md#lab-4-materials) has the feature brief, price book, test inputs, notes on how the owner works, and the pilot week outputs. You can also download the 20 pilot week rows directly as [pilot-outputs.csv](../case-study/pilot-outputs.csv).

## Part A: Prototype the Core Loop (15 Minutes)

1. **Map the Loop**: Write it out as *user input, then system prompt plus context or skill, then AI output, then user action*.
2. **Run It**: Build and run the prompt or skill in your AI workspace on **3 realistic user scenarios** and check the results by hand.

Before you run it, mark what the loop depends on upstream. For Quote Draft, ask when the technician's notes actually arrive.

## Part B: Write the 5-Case Eval Matrix (15 Minutes)

Write one case of each type as the start of your golden dataset. [Module 15](module-15-evals-guardrails.md)'s 50 to 100 cases is the target before you give the feature to more users. Run each case at least twice and note any run that differs: a case that passes once can fail on the next run. Set the latency target from the user's situation, not from a default: the figures below are examples only.

| Eval Case Type | Test Input / Scenario | Pass / Fail Criteria (Format, Grounding, Tone) | Max Latency (Example) | Fallback / Guardrail Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **1. Happy Path** | Standard request with complete inputs. | Returns the complete output format, with every fact traceable to the supplied context. | Under 3 seconds inline, under 15 seconds for an agent | Standard display. |
| **2. Ambiguous Input** | Vague request missing key details or scope. | Asks 2 to 3 clarifying questions instead of guessing. | Under 3 seconds | Presents concrete options or routes the question to the right person. |
| **3. Power-User Edge Case** | Long input with many items or constraints. | Handles every item without dropping or merging any. | Under 20 seconds | Progress indicator and batched results. |
| **4. Adversarial / Out-of-Scope** | Prompt injection or request outside the product's limits. | Declines the out-of-scope part while keeping its role and rules. | Under 2 seconds | Standard refusal wording. |
| **5. High-Sensitivity Scenario** | Request involving sensitive data or an action that is hard to undo. | Uses only the data it needs and stops at the human approval step. | Under 3 seconds | Explicit approval required. |

## Part C: Specify the Review Screen (15 Minutes)

Using [Module 13](module-13-designing-ai-ux.md), write a one-page design spec for the screen where a person reviews the AI's output. You may sketch it on paper or in a design tool, but the written spec is the deliverable. Cover:

1. **Autonomy level** and why.
2. **Layout of one item under review**, including where sources appear.
3. **Missing and flagged information**: how each eval case from Part B appears on screen.
4. **Editing and approval**: what the person can change, what happens on approve and on reject, and which edits you capture for evals.
5. **Waiting and failure states**.
6. **Accessibility requirements**.
7. **One metric** that tells you the screen is working.

## Part D: Run an Error Analysis (20 Minutes)

[Case Study: Routewell](../case-study/routewell.md#pilot-week-outputs-for-part-d) has 20 Quote Draft outputs from a one-week pilot with Darnell's company, with what Darnell did with each one (also available as [pilot-outputs.csv](../case-study/pilot-outputs.csv)). Follow the error analysis steps from [Module 15](module-15-evals-guardrails.md#error-analysis-where-good-evals-come-from):

1. **Read and note (8 minutes)**: Check each draft against the price book, the service call rule, and the feature brief. Write one plain note per draft: what is wrong, or "OK".
2. **Group and count (4 minutes)**: Sort your notes into failure types, name them, and count them.
3. **Rank (3 minutes)**: Rank the types by how often they happen, how much harm they do, and whether Darnell caught them.
4. **Fix and test (5 minutes)**: For your top three types, choose a fix (prompt, code check, or design) and write at least one new eval case for each, including one boundary case.

## Deliverable

Your working prototype, your eval matrix, your review screen spec, and your error analysis, presented for peer review with the single failure you most want to prevent and how the prompt, the evals, the code checks, and the screen each guard against it. Check your results against [Check Your Lab 4 Output](../case-study/routewell.md#check-your-lab-4-output) and the [Lab 4 Worked Example](../worked-examples/lab-4-example.md).
