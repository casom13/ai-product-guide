# Module 6: Skills and Reusable Workflow Libraries

Ad-hoc prompting wastes time when everyone on a team rewrites the same instructions. **A skill** turns a proven prompt chain into a reusable, versioned asset that serves both your own work and your product.

## What Is a Skill?

A skill is a self-contained, reusable set of instructions (stored as a `SKILL.md` file, a custom GPT or Gem, a saved project instruction, or a module in your product) that tells an AI when to use it and how to carry out a specialized workflow from start to finish.

## Anatomy of a Reusable Skill

1. **Name & Trigger Description**: The skill's name and exactly when to use it (e.g., *"Use this skill whenever synthesizing raw customer interview transcripts into scored opportunity tables"*).
2. **Step-by-Step Workflow & Rules**: The sequence of actions (e.g., Step 1: Check for missing participant details; Step 2: Extract verbatim quotes; Step 3: Score each pain point with the opportunity rubric).
3. **Output Templates**: The exact table columns, document sections, or JSON fields, so every run produces the same structure.
4. **Reference Material & Guardrails**: Strong examples, domain glossaries, and explicit rules against invention (e.g., *"Never state a figure that is not in the source transcript"*).

## Process Skills vs. Product Skills

- **Team Process Skills**: Build a shared, versioned **team skill library** for your recurring workflows, such as a *Discovery Transcript Synthesizer*, *Spec & Edge-Case Auditor*, *UX Copy & Accessibility Reviewer*, *Interview Guide Drafter*, and *Release Notes Generator*.
- **Product Skills**: Build your AI product as a set of modular skills rather than one large prompt. When a user makes a request, a router or agent loads only the relevant instructions, which keeps costs down and makes the model follow instructions more reliably.

## Story from the Field: Rakuten Turned Its Finance Procedures into Skills

When Anthropic launched Agent Skills in October 2025, Rakuten's AI team reported using them for management accounting and finance work that had needed manual coordination across departments. Yusuke Kaji, Rakuten's general manager of AI, said Claude now processes multiple spreadsheets, catches anomalies, and produces reports following the company's own procedures, and that work which once took a day now takes about an hour.

The gain came from writing the company's procedure down once and reusing it, not from a cleverer one-off prompt. Treat the figure as a vendor-announced customer result, not an independent study, and measure your own before and after. ([VentureBeat](https://venturebeat.com/technology/how-anthropics-skills-make-claude-faster-cheaper-and-more-consistent-for); [Claude: Introducing Agent Skills](https://claude.com/resources/articles/skills))
