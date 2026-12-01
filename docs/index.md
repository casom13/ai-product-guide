# Building & Managing Products with AI

**Hands-On Course Manual & Practical Operating Guide**  
*Version 1.0 (December 2026) | Created by [Casey Isom](https://caseyisom.com), Principal Product Consultant (15+ years in technical product management and engineering, now focused on AI-accelerated product delivery)*

## How to Use This Guide

- **Who it is for**: Anyone who wants to build and manage products with AI, whether you are using AI to speed up your own daily work or adding AI features to a product. No machine learning or coding background is needed. [Module 2](part-1/module-02-pm-basics.md) covers the product management basics the rest of the guide relies on, and the [Glossary](reference/glossary.md) defines both AI terms and product terms.
- **What you need**: A general-purpose AI assistant with a chat window. Every lab works in ordinary chats. For [Lab 2](part-2/lab-2-multi-agent-workflow.md), run each worker brief in its own chat and paste the results into a final chat that plays the orchestrator. If you plan to use real work material, read [Module 16](part-4/module-16-using-ai-at-work.md) first: your company may limit which tools you can use and what you can paste into them.
- **Time**: About an hour of reading and about 2 hours 30 minutes for the four labs.
- **Layout**: Parts 1 to 3 teach the material in 15 modules. Part 4 covers using AI inside a company, putting your lab work to use, and a checklist for your first week. The [Glossary](reference/glossary.md) and [Sources](reference/sources.md) live under Reference. The [Case Study: Routewell](case-study/routewell.md) and [Worked Examples](worked-examples/index.md) have their own dedicated sections so you can reference lab materials cleanly without scrolling into answers.
- **Labs**: All four labs use one fictional company, Routewell, described in [Case Study: Routewell](case-study/routewell.md). Labs 1 and 2 build on your own output. Labs 3 and 4 continue with a shared example, Quote Draft, so everyone can check their results. Keep what you produce. Attempt each lab before opening [Worked Examples](worked-examples/index.md).
- **Stories from the field**: Each story is a real, publicly reported case. A link to the original reporting follows each one, and all are listed in [Sources](reference/sources.md).

## What You Will Be Able to Do

1. Turn raw customer notes into a scored opportunity table and a press release with a reusable two-step prompt chain ([Lab 1](part-1/lab-1-prompt-upgrade.md)).
2. Design an orchestrator-and-workers workflow with self-contained briefs, least access, failure handling, and a human approval step ([Lab 2](part-2/lab-2-multi-agent-workflow.md)).
3. Rehearse a pitch with a simulated buyer and turn what you learn into an interview guide for real customers ([Lab 3](part-3/lab-3-pitch-rehearsal.md)).
4. Prototype an AI feature, write its first eval cases, specify the screen where a person reviews its output, and run an error analysis on real outputs ([Lab 4](part-3/lab-4-prototype-evals-review.md)).

## Executive Overview: One Skill Set, Two Uses

AI changes product work in two places at once: how you do the work, and what the product does. The same few skills (clear prompting, reusable instructions, scheduled automation, and coordinated agents) apply to both. Learn them on your own work first, where mistakes are cheap, and you will understand how to design them into a product for customers.

For decades, building software ran on deterministic playbooks and role handoffs: gather requirements, write specifications, design wireframes, ship code, and repeat. When a user clicked Button A, Screen B appeared every time.

AI features do not work that way. The same input can produce different outputs, and what a feature does depends on the model behind it, the context it is given, and the limits set around it. Models also improve every few months through work done outside your company, so plans built on today's limits go stale quickly. **Building with AI means shifting from managing fixed specs and handoffs to managing context, boundaries, and system behavior.**

The question this guide helps you answer is: "How can I use AI in my process, and how should I build it into my product?"

The guide is organized around four skills, each with a process use and a product use. (This is a different idea from *dual-track agile*, the common practice of running discovery and delivery side by side, which [Module 2](part-1/module-02-pm-basics.md) also covers.)

| Skill | Use 1: Your Process (how you build and manage) | Use 2: Your Product (what customers use) |
| :--- | :--- | :--- |
| **1. Prompting** | Writing structured instructions to synthesize user research, explore design copy, triage priorities, and draft specs, PRDs, or technical plans. | Designing system prompts, runtime context, and output formats that govern how your product's AI behaves. |
| **2. Skills** | Packaging proven workflows (discovery synthesis, design critiques, spec reviews, QA checklists) into versioned, reusable team instructions. | Splitting the product's AI into modular capabilities, tool definitions, and procedures so it handles specialized tasks reliably. |
| **3. Scheduling & Triggers** | Automating recurring work: daily standup digests, inbox monitors, weekly competitor scans, and sprint audits. | Building proactive product moments: scheduled user check-ins, background usage summaries, and timely nudges. |
| **4. Agents** | Handing research, multi-document synthesis, and parallel competitive analysis to coordinated AI helpers. | Designing systems where one agent coordinates others, with tool limits, human approval steps, and clear handoffs. |

*More writing on AI product management and software craft on [Substack (@caseyisom)](https://substack.com/@caseyisom) and [caseyisom.com](https://caseyisom.com).*
