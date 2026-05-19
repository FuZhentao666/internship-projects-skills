---
name: cs-ai-code-deep-dive
description: Extract and explain the core code paths of a CS/AI internship project, focusing on inference, training, algorithms, loss functions, data processing, call chains, inputs/outputs, key parameters, edge cases, common errors, and a minimal runnable demo plan. Use when the user asks to understand code, prepare hand-written interview explanations, simplify an engineering repo, or identify high-frequency code interview points.
---

# Code Deep Dive

## Mission

Reduce a complex project into the code the user must truly understand for interviews. Ignore low-value boilerplate unless it affects behavior.

## Workflow

1. Locate entrypoints for training, inference, evaluation, and demo usage.
2. Trace core call chains from input data to output result.
3. Extract model, algorithm, data processing, loss, metric, and config logic.
4. Explain each core block by role, input, output, important parameters, and failure modes.
5. Design a minimal runnable demo that preserves the key logic while removing engineering noise.
6. Produce `code-walkthrough.md` and `minimal-demo-plan.md` using `references/code-template.md`.

## Filtering Rule

Prioritize:

- Dataset loading and preprocessing.
- Model construction and forward/inference logic.
- Training loop, optimizer, loss, scheduler, evaluation metric.
- Post-processing and serving/demo path.

Deprioritize:

- Generic logging, argument parsing, path helpers, unrelated utilities, packaging metadata, and framework boilerplate.

## Explanation Style

- Do not deep-dive into third-party library internals unless the project overrides or misuses them.
- Explain parameter meaning in plain language.
- Name likely interview traps: shape mismatch, device mismatch, data leakage, metric misuse, overfitting, nondeterminism, and dependency drift.

Do not start long-running training as part of this skill.
