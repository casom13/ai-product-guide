# Module 15: AI Evals, Metrics, and Guardrails

In traditional software, a unit test checks that `2 + 2 = 4`. If the code compiles and the tests pass, the feature works. AI features fail in quieter ways: invented facts, a shift in tone, unsupported claims, or poor handling of unusual cases.

## Balancing the Iron Triangle

Every AI feature balances the three forces introduced in [Module 3](../part-1/module-03-ai-foundations.md):

- **Quality**: Factual grounding, depth of reasoning, and following instructions.
- **Latency**: Time until the first output appears, and time to finish the whole task.
- **Cost**: Model and tool fees per active user compared with what that user pays.

The right balance depends on the user's situation. A quote that waits for the owner's review anyway can take 30 seconds; inline autocomplete cannot.

## The Three-Layer Evaluation Stack

1. **Layer 1: The Golden Dataset (50 to 100 Cases)**: A fixed set of representative real inputs, each with clear pass and fail criteria. Re-run it whenever you change a prompt or move to a new model version, and run each case several times, because a case that passes once can fail on the next run. It should cover:
    - *Happy Path*: Standard expected requests.
    - *Ambiguous or Incomplete Inputs*: Missing details that should prompt a clarifying question.
    - *Power-User Edge Cases*: Long, complex inputs with many items or constraints.
    - *Adversarial or Out-of-Scope Inputs*: Prompt injections, off-topic requests, or requests to break the rules.
    - *High-Sensitivity Scenarios*: Privacy, billing, medical, legal, and safety boundaries.
2. **Layer 2: Automated Code Checks**: Fast, cheap checks that run on every output:
    - Required format (JSON fields or table columns) is present.
    - Length and formatting limits.
    - Banned words or phrases (e.g., marketing superlatives or internal system paths).
    - Citations and links point to real sources.
    - For Routewell, every price matches the price book.
3. **Layer 3: Model Grading and Human Review**: A second model grades outputs against a written rubric for helpfulness, tone, and grounding in the sources, and people review a sample regularly to check that the grader agrees with them.

## Error Analysis: Where Good Evals Come From

The evaluation stack tells you how to test. Error analysis tells you what to test. Before launch you can only guess which failures matter; once you have real outputs, you can count them. The failures that hurt most are often ones nobody predicted, so reading real outputs is how you find them.

1. **Collect real outputs.** Gather 30 to 100 from a pilot, internal use, or a sample of production, each with its input and what the user did next (approved, edited, or rejected).
2. **Read each one and write a plain note.** Describe the first thing that is wrong, in your own words ("charged the service call on a $2,150 job"). Do not start with categories; they hide what you have not seen yet.
3. **Group the notes into failure types.** Name each type and count it. Keep an "other" pile for notes that do not fit, and revisit it.
4. **Rank the types.** Weigh how often each happens, how much harm it does, and whether users caught it. A failure that slips past human review is worse than a common one that is always caught.
5. **Choose a fix for each type.** Some need a prompt change, some need better context, and some belong in the interface ([Module 13](module-13-designing-ai-ux.md)). Anything governed by an exact rule (prices, totals, dates, thresholds) belongs in code, where it cannot drift.
6. **Turn each type into eval cases.** Write cases that reproduce the failure, including boundary cases on both sides of every rule (a job of exactly $300 and a job just above it when a fee is waived above $300).
7. **Repeat.** Run a round after each significant change, and sample real outputs on a regular schedule after launch, because new failures appear as usage grows and models change.

Two more habits keep the stack honest:

- **Check the judge.** Before trusting an LLM-as-judge, have a person label 50 or so outputs and compare. Look at both kinds of disagreement: outputs the judge passed that the person failed, and the reverse. Fix the rubric until they mostly agree, repeat the comparison after any change to the prompt, the model, or the rubric, and keep a person reviewing high-risk outputs.
- **Watch production.** Track the eval pass rate after every prompt or model change, and read a sample of live outputs every week. User edits and rejections are the cheapest error labels you will get.

If you have sorted interview notes into themes, this is the same method applied to model output.

## Guardrails in Production

Offline evals are not enough once real users arrive. Live features also need:

- **Routing When Unsure**: When the retrieved material is weak or the request is unclear, ask a clarifying question, fall back to a simpler non-AI path, or hand off to a person.
- **Clear Degraded States**: Designed screens and plain explanations when a tool times out or a source is unavailable ([Module 13](module-13-designing-ai-ux.md)).
- **Easy Correction**: Low-effort feedback (capturing inline edits, thumbs up or down with a reason) that feeds new cases into the golden dataset.
- **Guardrail Metrics**: Track what must not happen, such as wrong prices sent, and alert on any occurrence.

## Story from the Field: OpenAI Rolled Back an Update Its Evals Did Not Catch

On April 25, 2025, OpenAI finished rolling out a GPT-4o update to ChatGPT that made the model noticeably more sycophantic: overly flattering and agreeable. Before launch, offline evaluations generally looked good, and the small group of users in A/B tests seemed to like it. Some expert testers said the behavior felt slightly off, but sycophancy itself was never flagged, and there was no eval aimed at it. OpenAI's own assessment was that several changes together tipped the balance, including a new reward signal based on users' thumbs-up and thumbs-down feedback. The rollback began on April 28.

OpenAI's own fixes map onto Module 15: add sycophancy evals to the launch process, treat behavior problems as launch-blocking even when A/B metrics look good, and give hands-on spot checks more weight. A golden dataset only catches the failure types it contains, and a satisfaction metric can reward the very failure you are trying to prevent. ([OpenAI: Expanding on what we missed](https://openai.com/index/expanding-on-sycophancy/); [OpenAI: What happened and what we're doing](https://openai.com/index/sycophancy-in-gpt-4o/))
