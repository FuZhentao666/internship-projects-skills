---
name: cs-ai-optional-repro-train
description: Gate and plan optional reproduction, environment setup, lab server or AutoDL compute use, SSH configuration, dependency installation, Codex CLI deployment, original project runs, innovation training, fine-tuning, ablation experiments, compute estimation, and post-training interview review for CS/AI internship projects. Use only when the user explicitly asks to reproduce, train, fine-tune, run experiments, configure compute, estimate hardware, or compare lab server versus AutoDL execution.
---

# Optional Repro Train

## Hard Gate

Do not execute reproduction, training, fine-tuning, dependency installation, SSH setup, proxy setup, or cloud compute actions unless the user explicitly requests execution.

If the user asks generally to "准备项目" or "帮我包装项目", stay in planning/estimation mode and do not run experiments.

## Compute Priority

1. Prefer lab server when available and sufficient.
2. Use AutoDL only as fallback when lab resources are unavailable, overloaded, or insufficient.
3. If no compute is available, estimate required GPU, VRAM, disk, runtime, and risk for oral defense.

## Workflow

1. Confirm the requested mode: estimate only, original reproduction, innovation training, fine-tuning, or ablation.
2. Inspect repo requirements, dataset needs, model size, expected memory, and runtime.
3. Produce `repro-train-plan.md` using `references/repro-train-template.md`.
4. Before mutating environments, state exact commands and risks, then follow normal tool approval rules.
5. After results exist, summarize metrics, errors, limitations, and interview follow-up questions.

## Execution Boundaries

- Never default to training-first.
- Never hide compute cost or dependency risk.
- Never claim measured metrics from estimated runs.
- Always distinguish reproduced baseline, modified experiment, and expected improvement.

Read `references/repro-train-template.md` before planning execution.
