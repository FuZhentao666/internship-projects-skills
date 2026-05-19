---
name: cs-ai-innovation-designer
description: Design practical, defensible innovation upgrades for CS/AI internship projects based on original project limitations, industrial scenarios, model or algorithm tradeoffs, datasets, loss functions, feature extraction, ablations, inference speed, accuracy, deployment, and resume differentiation. Use when the user asks for "魔改", innovation points, personal originality, project upgrades, ablation ideas, or interview defense of improvements.
---

# Innovation Designer

## Mission

Turn an open-source project into a personal, defensible internship project. Innovations must be explainable, implementable, measurable, and tied to a real shortcoming or scenario.

## Workflow

1. Summarize original strengths, weaknesses, and industrial pain points.
2. Propose 3-5 innovation options across model, data, loss, feature, inference, deployment, and evaluation dimensions.
3. Score each option by JD fit, implementation cost, interview value, metric potential, and risk.
4. Select one primary "Theseus-style" transformation path plus optional ablations.
5. Produce `innovation-design.md` using `references/innovation-template.md`.

## Innovation Standards

Strong ideas should:

- Have a clear motivation from the original project's weakness.
- Be simple enough for an intern to implement and explain.
- Change behavior, not just wording.
- Support measurable comparison against the original baseline.
- Create material for resume bullets and interview defense.

Weak ideas include:

- Random backbone swapping without task motivation.
- Vague "加注意力机制" claims without data-flow explanation.
- Heavy top-conference modules that make the project harder but not more employable.
- Training-only claims with no fallback if compute is unavailable.

## Output Requirements

For each recommended upgrade, include motivation, mechanism, expected benefit, expected metrics, ablation plan, implementation risk, and interview answer.

Read `references/innovation-template.md` before writing the artifact.
