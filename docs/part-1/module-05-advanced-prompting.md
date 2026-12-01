# Module 5: Advanced Prompting Techniques

Once single prompts work, four patterns make results more reliable:

1. **Prompt Chaining**: Do not ask one prompt to make five complex jumps at once. Break the work into steps where **Output A feeds Input B**. Checking the output between steps is the point: you catch an error before the next step builds on it.
    - *Step 1 (Extraction)*: Extract user pain points from messy interview notes into a structured table.
    - *Step 2 (Synthesis)*: Feed that checked table into a second prompt that drafts a Working Backwards press release, a UX flow, or a technical specification.
2. **Context & Retrieval (RAG)**: Combine stored memory, retrieval of relevant company documents (retrieval-augmented generation, or RAG), and user history so responses stay grounded in your facts. A model knows only its training data and what you put in front of it, so choosing that context is the most direct control you have over output quality.
3. **Few-Shot Examples & Fixed Formats**: Provide 2 or 3 strong input and output examples inside the prompt, and require a fixed table or JSON format so downstream code or teammates can use the output reliably.
4. **Reverse Prompting ("Ask Me First")**: Instead of letting the AI guess missing context, tell it to interview you first:

```text
Before drafting this spec, design flow, or plan, ask me 3 to 5 clarifying questions about constraints, edge cases, and success metrics. Wait for my answers before writing the final document.
```
