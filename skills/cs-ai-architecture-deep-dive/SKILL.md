---
name: cs-ai-architecture-deep-dive
description: Deeply explain a selected CS/AI project architecture for internship interviews, including data flow, module responsibilities, algorithm principles, baseline design, technical difficulty, limitations, industry fit, and comparison with mainstream alternatives. Use when the user provides a repo, project path, method name, model architecture, or asks to eat through project principles before code or training.
---

# Architecture Deep Dive

## Mission

Turn a selected project into an interview-ready architecture story. Explain why the system is designed this way, how data moves through it, where the algorithmic value sits, and what limitations create room for innovation.

## Workflow

1. Inspect repo structure, README, configs, model definitions, data pipeline, training/inference entrypoints, and dependency files.
2. Map the system into modules: data, model/algorithm, training, inference, evaluation, serving/demo, utilities.
3. Explain the core method with inputs, outputs, assumptions, and decision points.
4. Compare against 2-4 mainstream alternatives in the same task family.
5. Identify original strengths, weaknesses, industrial pain points, and interview talking points.
6. Produce `architecture-deep-dive.md` using `references/architecture-template.md`.

## Explanation Style

- Speak in interview language first, then technical detail.
- Prefer data-flow and responsibility explanations over file-by-file narration.
- Explain formulas or model blocks only to the depth needed for defense.
- Connect every limitation to a possible innovation direction.

## Stop Conditions

Do not run training or install heavy dependencies for this phase. If execution is needed to understand structure, prefer static inspection and lightweight dry checks.

Read `references/architecture-template.md` for the expected artifact shape.
