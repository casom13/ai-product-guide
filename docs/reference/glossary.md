# Glossary

## AI Terms

- **Agent**: A model that works toward a goal over several steps, choosing and calling tools along the way.
- **Autonomy level**: How much an AI feature does without a person: inform, suggest, act with approval, or act and report ([Module 13](../part-3/module-13-designing-ai-ux.md)).
- **Context window**: The amount of text a model can take in at once, covering its instructions, the material you supply, and the conversation so far.
- **Eval**: A repeatable test of an AI feature's output against stated pass and fail criteria.
- **Error analysis**: Reading real outputs, noting what is wrong with each, and grouping the problems into counted failure types that guide fixes and new eval cases ([Module 15](../part-3/module-15-evals-guardrails.md)).
- **Few-shot examples**: Sample inputs and ideal outputs placed in a prompt to show the model what you want.
- **Golden dataset**: A fixed set of real inputs with expected results, re-run whenever the prompt or model changes.
- **Guardrail**: A rule or check that limits what an AI feature may do or say in production.
- **Hallucination**: A confident statement from a model that is false or unsupported by its sources.
- **Human-in-the-loop (HITL)**: A step where a person must approve an action before the system carries it out.
- **Iron Triangle of AI**: The trade-off between quality, latency, and cost; improving one usually costs another.
- **LLM (large language model)**: A model trained on large amounts of text that generates language, code, and structured output.
- **LLM-as-a-judge**: Using a second model to grade the first model's output against a rubric.
- **Orchestrator**: The agent that splits a task, assigns the pieces to other agents, and combines their results.
- **Prompt chaining**: Feeding the output of one prompt into the next so each step does one job.
- **Prompt injection**: Text inside a document, web page, or message that tries to give the model new instructions.
- **RAG (retrieval-augmented generation)**: Looking up relevant documents and placing them in the prompt so the model answers from them.
- **Reverse prompting**: Telling the model to ask you clarifying questions before it produces anything.
- **Skill**: A saved, reusable set of instructions for one kind of task, with a description of when to use it.
- **Subagent (worker)**: An agent given one piece of a larger task by an orchestrator.
- **System prompt**: Standing instructions that set a model's role, rules, and output format for every request.
- **Token**: The unit models read and are billed in, roughly three-quarters of an English word.
- **Training cutoff**: The date after which a model knows nothing unless it is given search or new context.

## Product Terms

- **Backlog**: The ordered list of work a team may do next.
- **Churn**: The share of customers who cancel in a given period.
- **CSPO (Certified Scrum Product Owner)**: A certification in the product owner role within the Scrum method.
- **Discovery and delivery**: Deciding what to build (discovery) and building it (delivery). Running both at once is called dual-track agile.
- **Fake-door test**: A page or button for a feature that does not exist yet, used to measure how many people try to use it.
- **Gross margin**: Revenue minus the direct cost of delivering the product, as a share of revenue.
- **Guardrail metric**: A measure of something that must not get worse, such as wrong prices sent.
- **MVP (minimum viable product)**: The smallest version of a product that can test whether customers want it.
- **Opportunity score**: Severity × Frequency × Value, used in this guide to compare problems ([Module 2](../part-1/module-02-pm-basics.md)).
- **Outcome metric**: A measure of changed customer behavior or business results, as opposed to what the team shipped.
- **Per-seat pricing**: Charging a fixed price for each user of the product.
- **PRD (product requirements document)**: A document describing a feature's problem, users, requirements, success metrics, and open questions.
- **PR/FAQ (Working Backwards press release)**: A launch announcement written before building, with likely questions and answers, used to clarify the customer and outcome.
- **Roadmap**: A plan of what a team intends to build over the coming months, and why.
- **Unit economics**: The cost of serving one customer or transaction compared with what it earns.
- **Willingness to pay**: Whether, and how much, a customer would pay for something.
- **Wizard-of-Oz test**: A prototype in which a person secretly does the work the AI would do, used to test an idea before building it.
