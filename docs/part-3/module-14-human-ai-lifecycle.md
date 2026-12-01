# Module 14: How Human and AI Work Divides, and the Product Life Cycle

AI moves human effort away from repetitive work and toward judgment. How much time it saves depends heavily on the task.

## What the Evidence Says About Productivity

Controlled studies show large gains on some tasks and losses on others:

- In a study of 453 professionals doing writing tasks, those given ChatGPT finished about 40% faster, and their work was rated 18% higher in quality (Noy and Zhang, 2023).
- In a study of 758 Boston Consulting Group consultants, those using AI on tasks within the AI's abilities completed 12.2% more tasks, 25.1% faster, with more than 40% higher quality. On a task chosen to be just outside those abilities, consultants using AI were 19 percentage points less likely to reach a correct answer (Dell'Acqua et al., 2023).
- In a 2025 study of 16 experienced open-source developers working in their own large codebases, allowing AI tools made tasks take 19% longer, although the developers believed AI had made them about 20% faster (Becker et al., 2025).

The lesson for a product team: gains are real for tasks the model handles well and can reverse for tasks that only look similar, and people are poor judges of their own speed. Measure the time and quality of your own workflows before and after, rather than quoting a general figure. Full citations are in [Sources](../reference/sources.md).

## Who Does What

- **People lead**: Problem framing, creative direction, ethical judgment, product taste, prioritization, and stakeholder alignment.
- **AI helps with**: Finding patterns across transcripts, first drafts of specs and code, brainstorming edge cases, and automated checks.

## Designing Feedback Loops

Traditional software follows a fixed path: *user click, fixed rule, same screen*. AI products work as loops. The model does not learn from your users on its own, so the loop improves only when your team feeds what it sees back into context, prompts, and evals:

1. **User Action**: The user logs data, asks a question, or completes a step.
2. **AI Insight**: The system uses its context to explain a pattern or produce a draft.
3. **Recommendation**: The AI proposes a next step or draft action.
4. **User Feedback**: The user accepts, edits, or rejects it.
5. **Updated Context & Evals**: Your team uses that feedback to update stored context, prompts, and the eval set. The underlying model stays the same until you choose to upgrade it.

## Human Review Gates

Place required human reviews at three points where trust is at stake:

1. **Architecture Review**: System boundaries, data privacy, and access limits.
2. **Experience Review**: The autonomy level, how sources and AI actions are shown, and how users correct mistakes ([Module 13](module-13-designing-ai-ux.md)).
3. **Accuracy Review**: Eval pass rates and failure behavior before more users get the feature.

## Where Time Moves in the Life Cycle

Traditional software development is slowed less by typing speed than by handoffs and slow learning. AI shortens some phases more than others. Engineering does not disappear: production code, integration, security review, and evals still take real time.

| Phase | What AI Speeds Up | What Still Takes Time |
| :--- | :--- | :--- |
| **Discovery & Validation** | Synthesizing interviews and support data, drafting interview guides, rehearsing pitches, building fake-door tests. | Recruiting and talking to real customers, and waiting for real demand signals. |
| **Design & Prototyping** | Working prototypes with real AI output in days instead of static mockups, so reviews react to actual behavior. | Design decisions about autonomy, review screens, and failure states, and testing them with users. |
| **Engineering & QA** | Drafting code, tests, and documentation. Running eval sets automatically on every change. | Integrating with existing systems, data access, security and privacy review, and building the eval set (often 50 to 100 cases). |
| **Launch & Learning** | Summarizing usage data and feedback, and updating prompts without a full release. | Gaining enough real usage to trust the numbers, and deciding what to change. |

In practice, the biggest change is that a team can test a working version of an idea with users weeks earlier than before, which means fewer months spent building the wrong thing.
