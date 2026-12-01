# Module 8: From Single Agents to Multi-Agent Systems

Single prompts and short chains handle predictable work. When a task needs material from several sources, steps that can run at the same time, and checking before anything is acted on, you move from prompting to managing agents. Start with the simplest setup that does the job, and add agents only when a single prompt or a single agent falls short.

As introduced in Layer 3 of [Module 3](../part-1/module-03-ai-foundations.md), an **agent** is a model that works toward a goal over several steps. It plans (breaks the goal into steps), reasons (decides what to do next), keeps memory (holds state across steps), and uses tools (searches the web, queries databases, reads files, or calls APIs).

## Why Single Agents Break at Scale

When one agent is given too many tools, too many large documents, or too many separate research targets, four problems appear:

1. **Overloaded Context**: Reading five 30-page PDFs or 50 email threads in one agent's context window lowers accuracy, raises the cost of every later step, and makes the model forget early constraints.
2. **Tool Confusion**: An agent given 40 or more tools across email, calendar, analytics, code, and CRM often picks the wrong tool or invents tool inputs.
3. **Slow Sequential Work**: One agent researching 5 competitors one by one takes about five times as long as 5 agents working at the same time.
4. **Role Drift**: Asking one agent to be a creative copywriter, a strict security auditor, and a SQL analyst in one session produces muddled compromises.

## When to Split the Work Across Agents

Move from one agent to several when the work has one of these patterns:

- **Many Similar Targets**: The same research or evaluation steps across several independent targets (e.g., 4 competitors, 10 customer accounts, or specs for 5 markets).
- **Many Sources**: Gathering and comparing evidence from separate systems (e.g., customer feedback in email and Slack against roadmap docs and usage data).
- **Many Time Periods**: Comparing figures across periods (e.g., Q1 to Q4 churn reasons).
- **Large Documents**: Long reports or codebases whose full text would crowd out everything else in the coordinating agent's context.

## Story from the Field: Anthropic Split Its Research Agent into a Team

In 2025 Anthropic described how it built the Research feature in Claude: a lead agent plans the work, starts subagents that search in parallel, and combines their findings. On Anthropic's internal research eval, this setup (Claude Opus 4 leading Claude Sonnet 4 subagents) outperformed a single Claude Opus 4 agent by 90.2%. Asked to find the board members of every company in the S&P 500 information technology sector, the multi-agent version split the job and found the answers; the single agent, searching one step at a time, failed.

It was not free or automatic. The multi-agent system used about 15 times the tokens of a normal chat. Early versions started far too many subagents for simple questions, and vague briefs such as "research the semiconductor shortage" led subagents to repeat each other's work. Most fixes were better briefs: a clear objective, an output format, and boundaries, as [Module 10](module-10-agent-management.md) describes. ([Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system))
