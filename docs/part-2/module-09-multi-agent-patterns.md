# Module 9: Core Multi-Agent Patterns

Four arrangements cover most multi-agent work, both in your own process and in a product's backend:

| Pattern | How It Works | Best Used For | Main Risk to Manage |
| :--- | :--- | :--- | :--- |
| **1. Orchestrator and Workers** | A coordinating agent breaks down the goal, sends self-contained tasks to worker agents, tracks them, and combines their findings. | Complex research, deliverables with several parts, cross-functional workflows. | The orchestrator leaves a constraint out of a worker's brief. |
| **2. Parallel Fan-Out and Gather** | Several agents work at the same time on separate slices; a final step merges the results. | Competitive benchmarking, multi-persona rehearsals, batch document analysis. | A slow or failed worker holds up the final result. |
| **3. Sequential Handoff** | Agent A finishes a stage and passes a fixed-format result to Agent B (e.g., Researcher, then Spec Writer, then QA Critic). | Structured document generation, code plus automated tests. | An error in A's output carries through every later stage unless it is checked. |
| **4. Generator and Critic** | One agent drafts (code, PRD, customer reply) while another scores it against a rubric and asks for specific revisions. | High-stakes customer messages, design or code critique, compliance checks. | Endless revision loops unless rounds are capped (e.g., at most 2). |
