---
name: cs-ai-presentation-prompt-maker
description: Generate high-quality PPT structure, slide copy, visual prompts, diagram prompts, and image-generation prompts for presenting CS/AI internship projects in interviews. Use when the user asks for project presentation material, PPT prompts, architecture diagrams, visual storytelling, interview demo slides, or GPT-ready prompts for creating project visuals.
---

# Presentation Prompt Maker

## Mission

Create concise presentation prompts that help the user turn a project into a clear interview story. This skill prepares prompts and slide structure; it does not need to build the deck unless the user separately asks for a presentation artifact.

## Workflow

1. Identify the target audience, time limit, and project story.
2. Build a 6-8 slide narrative: problem, baseline, architecture, core code, innovation, metrics, deployment or demo, interview takeaway.
3. Generate diagram prompts for architecture, data flow, and innovation comparison.
4. Generate image or visual prompts only when they clarify the actual project.
5. Produce `presentation-prompts.md` using `references/presentation-prompt-template.md`.

## Style Rules

- Avoid marketing fluff.
- Keep claims consistent with resume and QA artifacts.
- Make architecture and innovation visible in the first half of the deck.
- Prefer diagrams, tables, and before/after comparisons over decorative visuals.

Read `references/presentation-prompt-template.md` before writing prompts.
