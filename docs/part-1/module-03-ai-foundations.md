# Module 3: AI Foundations Every Builder Needs to Know

Most product builders will never need to train a foundation model. The models you build on arrive already trained by their providers, and they get more capable with each release. What a model does in your workflow or product depends on what you give it: instructions, context, tools, and limits on what it may do. Those are product and system design decisions, and they are yours to shape.

## What Current Models Can Do

The large language models behind most AI features share a set of abilities. Details vary by provider and change with each release, so treat this list as a starting point and confirm it against the model you plan to use.

- Read and summarize long material, including documents of several hundred pages, spreadsheets, and codebases.
- Interpret images, screenshots, charts, and scanned pages along with text.
- Write and revise prose, code, and queries, and explain existing code.
- Return output in a fixed structure, such as a table or JSON, that other software can consume.
- Call tools you connect, such as search, a database, or your product's API, and use the results.
- Carry out multi-step tasks over many minutes or hours when given tools and a clear goal.

## Where They Fall Short

- They state wrong facts with the same confidence as right ones, especially about things they were not given.
- Their knowledge stops at a training cutoff. Anything newer has to come from search or from context you supply.
- They remember nothing between sessions unless your product stores it and passes it back.
- The same prompt can give different answers on different runs.
- Text they read can contain instructions that redirect them, which matters whenever they process content from outside your company.
- On long tasks they can lose track of an early constraint.
- Exact arithmetic over many numbers is unreliable unless the model runs code.

## How to Check for Yourself

Benchmarks and launch announcements tell you little about your own use case. A capability check takes an afternoon:

1. Collect five to ten real examples of the task from your own product, including a couple of hard ones. These become the first cases of your golden dataset in [Module 15](../part-3/module-15-evals-guardrails.md).
2. Run them through the model you plan to use, with a plain prompt and the context a real user would have.
3. Grade the results by hand against what a competent employee would have produced.
4. Repeat when the provider releases a new model. A task that failed six months ago may now work, and a prompt tuned for the old model may behave differently.

## The Three Capability Layers of AI

| Capability Layer | Core Mechanism | Process Use Cases | Product Use Cases |
| :--- | :--- | :--- | :--- |
| **Layer 1: Machine Learning (ML)** | Detects patterns in structured historical data to predict outcomes or classify records. This is the one layer that needs a model trained on your own data, usually by a data team. | Forecasting sprint velocity, scoring feature request volume, clustering survey scores. | Churn prediction, demand forecasting, fraud detection, recommendation ranking. |
| **Layer 2: Generative AI (LLMs & Diffusion)** | Generates new text, code, audio, or images from patterns learned across very large datasets. | Drafting specs and PRDs, summarizing user interviews, exploring UI copy and wireframes, and generating code or SQL queries. | Conversational assistants, automated content and code generation, personalized summaries. |
| **Layer 3: Agentic Systems (Agents)** | Combines planning, reasoning, memory, and tool use to complete multi-step goals with limited supervision. | Competitive research, gathering context across workspaces, backlog grooming. | End-to-end workflow automation that researches, drafts, updates records, and files tickets across tools. |

## These Are Product and Design Trade-Offs

When building with AI, **hallucination, bias, latency, and explainability** are product and experience trade-offs, not only engineering bugs. Anyone shaping the product must decide:

- When does a feature require strict factual grounding (zero tolerance for invented facts) versus creative variety?
- What is the user's latency tolerance (for example, sub-second inline autocomplete versus a 30-second background report)?
- How much explanation ("why the AI recommended this") does the user need to trust and act on the output?

These decisions sit inside a three-way trade-off that this guide calls the **Iron Triangle of AI**: **quality** (accuracy, reasoning depth, following instructions), **latency** (how long the user waits), and **cost** (what each use costs in model and tool fees). Improving one usually costs you another. A larger model is often more accurate but slower and more expensive. [Module 10](../part-2/module-10-agent-management.md) and [Module 15](../part-3/module-15-evals-guardrails.md) return to this trade-off.

## Story from the Field: Air Canada's Chatbot Invented a Refund Policy

In November 2022, the day his grandmother died, Jake Moffatt asked the chatbot on Air Canada's website about bereavement fares. It told him he could buy full-price tickets and apply for the bereavement discount within 90 days. He bought two flights. The airline's real policy did not allow refunds for travel already taken, so Air Canada refused. At British Columbia's Civil Resolution Tribunal, the airline argued the chatbot was a separate legal entity responsible for its own actions. In February 2024 the tribunal rejected that, ruled the airline responsible for everything on its website, chatbot included, and ordered it to pay $812.02 CAD in damages, interest, and tribunal fees.

The lesson for builders: when a question falls outside the material a model was given, it fills the gap, and your company owns the answer. A boundary ("describe only the policies in the policy document; otherwise route to a person") and a handful of edge-case test questions are the cheap defenses. ([Moffatt v. Air Canada, 2024 BCCRT 149](https://www.canlii.org/en/bc/bccrt/doc/2024/2024bccrt149/2024bccrt149.html); [CBS News](https://www.cbsnews.com/news/aircanada-chatbot-discount-customer/))
