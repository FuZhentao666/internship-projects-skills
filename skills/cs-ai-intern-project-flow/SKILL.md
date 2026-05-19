---
name: cs-ai-intern-project-flow
description: Orchestrate the full CS/AI internship project preparation workflow for JD-based project selection, architecture understanding, code deep dives, practical innovation design, STAR resume packaging, interview drilling, optional presentation prompts, and gated reproduction or training. Use when the user wants to prepare, package, explain, defend, or optionally reproduce an AI/CS project for internship applications or interviews.
---

# CS/AI Intern Project Flow

## Core Rule

Prioritize interview readiness in this order: architecture understanding, code mastery, innovation design, resume packaging, interview drilling, optional presentation material, optional reproduction/training.

Do not start environment setup, reproduction, fine-tuning, ablation, or training unless the user explicitly asks to do so with language such as "开始复现", "开始训练", "配环境", "跑实验", "微调", or "消融".

## Workflow Router

Use the most specific phase skill for the user's current request:

- JD analysis or project selection: use `$cs-ai-jd-project-scout`.
- Architecture, algorithm, data flow, or method explanation: use `$cs-ai-architecture-deep-dive`.
- Core code walkthrough, call chain, parameters, or minimal demo planning: use `$cs-ai-code-deep-dive`.
- Innovation or "魔改" design: use `$cs-ai-innovation-designer`.
- Resume bullets or STAR packaging: use `$cs-ai-resume-star-packager`.
- Mock interviews, pressure questions, or QA banks: use `$cs-ai-interview-drill-qa`.
- Presentation or PPT prompt material: use `$cs-ai-presentation-prompt-maker`.
- Reproduction, training, environment setup, compute estimation, SSH, AutoDL, or lab server execution: use `$cs-ai-optional-repro-train`.

If the user asks for the whole process, run phases 1-6 in order and treat phases 7-8 as opt-in.

## Operating Defaults

- Prefer lab servers over AutoDL when execution is explicitly requested.
- Treat AutoDL as fallback compute, not the default path.
- Prefer low-to-medium difficulty, well-engineered, interview-explainable projects over hard-to-reproduce top-conference research code.
- Convert open-source work into a defensible personal project by emphasizing user-owned analysis, simplification, innovation, and tradeoff reasoning.
- Produce reusable artifacts, not just chat answers.

## Required Inputs

Work with whatever the user provides, but proactively identify missing items:

- Target JD or target role.
- User background and resume direction.
- Candidate repository links or local project path.
- Chosen project, if selection already happened.
- Whether optional training/reproduction is explicitly requested.

## Output Contract

For end-to-end preparation, produce or update these artifacts when relevant:

- `project-overview.html`
- `architecture-deep-dive.md`
- `code-walkthrough.md`
- `minimal-demo-plan.md`
- `innovation-design.md`
- `resume-star.md`
- `interview-qa-bank.md`
- `presentation-prompts.md`
- `repro-train-plan.md` only when optional reproduction/training is requested

Read `references/flow-checklist.md` when coordinating a multi-phase run.
