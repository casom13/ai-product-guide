# Module 4: Prompting, the Interface for Intelligence

In traditional software, teams communicate intent through user stories, wireframes, and tickets. When building with AI, **the prompt is the functional specification for the model's behavior**: part product spec, part interaction design, and part system configuration. Vague instructions produce generic, unusable output.

## A Five-Part Checklist for Prompts

Most strong prompts, whether typed into your own chat or embedded in your product's backend, cover five parts. Treat this as a checklist, not a rule: a short task may need only two or three.

1. **Role**: Who the AI is and what expertise it brings (e.g., *"You are a senior B2B SaaS product analyst specializing in discovery validation"*).
2. **Context & Constraints**: The situation, audience, data boundaries, and what to avoid (e.g., *"We are evaluating an early-stage workflow tool for mid-market HR teams; do not invent market figures"*).
3. **Goal / Task**: The specific decision, analysis, or document required.
4. **Tone**: The communication style (e.g., *"Direct, analytical, skeptical, and concise"*).
5. **Output Format**: The exact structure (e.g., a Markdown table with named columns, or a JSON schema).

Of the five, context usually matters most. A model with the right material and a plain instruction often beats a model with a clever role and no material.

## System Prompts vs. User Prompts

- **System Prompts (the standing spec)**: Set standing rules, a role, limits, and an output format when the tool supports them. In a product, the application supplies them; in your daily work, the nearest thing is a saved project or custom instruction, and how much weight it carries depends on the tool. Instructions typed into an ordinary chat are user messages. Neither kind enforces permissions or business rules; [Module 10](../part-2/module-10-agent-management.md) covers what does.
- **User Prompts (the task at hand)**: Supply the specific task, customer transcript, or live user input for one run.

## Prompt Evolution in Practice

**Weak Prompt:**

```text
Tell me if this product is going to work in the market.
```

**Stronger Prompt:**

```text
You are a B2B software product analyst who gives concise market insight on ideas in active discovery. For the proposed product below, help us judge viability with a structured summary of target buyer sentiment, existing alternatives, and comparable past products. Use only the material provided and mark anything you are inferring. Format your output as a Markdown table followed by a 3-bullet risk assessment.
```
