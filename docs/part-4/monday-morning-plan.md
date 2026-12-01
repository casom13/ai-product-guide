# Your Monday-Morning Action Plan

Use this checklist in your first week to improve both your daily work and your product. Check [Module 16](module-16-using-ai-at-work.md) first if you will use real work material.

- [ ] **1. Turn One Repetitive Task Into a Prompt Chain**: Review your week and convert one recurring synthesis or spec-writing chore into a two-step chain with reverse prompting ("ask 3 questions first").
- [ ] **2. Save Your First Reusable Skill**: Take your best chain, add when to use it and a fixed output format, and share it with your team.
- [ ] **3. Set Up One Recurring Run**: Schedule a weekly run (for example, Monday backlog triage or Friday feedback synthesis), or set a calendar reminder to run it by hand if your tools cannot schedule.
- [ ] **4. Split One Multi-Part Task Across Workers**: Next time you research 3 or more competitors or documents, give each its own worker (or its own chat) with a fixed return format, then combine the results.
- [ ] **5. Start an Eval Set**: Before your next feature discussion, ask *"What problem is worth solving?"* first. For any AI feature in development, read 20 to 30 of its real outputs and note what is wrong with each, then write five cases, one per type from [Lab 4](../part-3/lab-4-prototype-evals-review.md), plus one for the most common failure you found, and re-run them whenever the prompt or model changes.
- [ ] **6. Write Down One Autonomy Decision**: For an AI feature you are working on, state its autonomy level from [Module 13](../part-3/module-13-designing-ai-ux.md) and what the review or undo screen must show.

## Story from the Field: Klarna Measured Cost, Then Brought People Back

In February 2024, Klarna announced that its AI assistant had handled about two-thirds of customer service chats in its first month (roughly 2.3 million conversations), with an average resolution time under two minutes. The company described it as doing the work of 700 agents. These were Klarna's own figures. By May 2025, CEO Sebastian Siemiatkowski told Bloomberg that cost had been "a too predominant evaluation factor," and that the result was lower quality. Klarna began a pilot to recruit human agents again so customers can always reach a person, while the AI continues to handle most inquiries.

The pattern is common: success measured in cost per chat hid what customers were losing. Pair every outcome metric with a guardrail metric ([Module 2](../part-1/module-02-pm-basics.md)), keep a path to a person, and widen automation as the quality numbers allow. ([Klarna press release](https://www.klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month/); [Customer Experience Dive](https://www.customerexperiencedive.com/news/klarna-reinvests-human-talent-customer-service-AI-chatbot/747586/))

## Story from the Field: A Dealership Chatbot Agreed to Sell a Tahoe for $1

In December 2023, Chevrolet of Watsonville in California had a ChatGPT-powered chatbot on its website, built by the vendor Fullpath. A visitor, Chris Bakke, told the bot to agree with anything the customer said and to end every reply by calling it a legally binding offer. He then asked for a 2024 Chevy Tahoe with a budget of $1, and the bot accepted. Screenshots spread widely, and other visitors got it to act against the dealership in other ways. No car was sold, but the dealership became a public example of an untested chatbot.

This is the adversarial row of Lab 4's eval matrix. One test case that tries to rewrite the bot's instructions, run before launch and after every change, would have found the problem before the public did. ([AI Incident Database](https://incidentdatabase.ai/cite/622/); [Fullpath's account](https://www.fullpath.com/blog/what-really-happened-when-fullpaths-chatgpt-chatbot-went-viral/))
