# Reproduction And Training Plan Template

Create `repro-train-plan.md` only when this optional phase is explicitly requested.

## Request Mode

State one:

- Estimate only
- Original project reproduction
- Innovation training
- Fine-tuning
- Ablation
- Environment setup

## Compute Plan

- Preferred environment: lab server
- Fallback: AutoDL
- GPU and VRAM estimate
- Disk estimate
- Dataset needs
- Expected runtime
- Network or proxy needs
- Main risks

## Execution Plan

List steps for:

- SSH or environment access
- Repository setup
- Dependency installation
- Dataset preparation
- Baseline run
- Innovation run
- Evaluation
- Log and artifact collection

## Metrics And Artifacts

Separate measured values from expected values. Include logs, checkpoints, metrics, plots, and error notes when available.

## Interview Follow-Up

After execution or estimation, prepare answers for result interpretation, failed experiments, compute limits, and next-step optimization.

## Gate Reminder

If the user did not explicitly ask to execute, stop at this plan and do not run commands.
