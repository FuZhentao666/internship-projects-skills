# Code Walkthrough Template

Produce two artifacts: `code-walkthrough.md` and `minimal-demo-plan.md`.

## code-walkthrough.md

### Core File Map

Group files by entrypoint, data, model, training, inference, evaluation, and utilities.

### Main Call Chains

For each important call chain, write:

- Trigger command or function
- Input
- Key steps
- Output
- Important parameters
- Failure modes

### Core Logic Blocks

Explain:

- Data preprocessing
- Model construction
- Forward or inference logic
- Loss or objective
- Metrics
- Post-processing

### Interview Code Questions

Include questions about shapes, devices, batching, randomness, config, errors, overfitting, evaluation leakage, and deployment constraints.

## minimal-demo-plan.md

### Goal

State the smallest runnable demo that preserves the core logic.

### Kept Components

List the minimum dataset stub, model/algorithm block, inference/training loop, and output.

### Removed Components

List logging, CLI complexity, distributed training, heavy configs, and nonessential utilities.

### Acceptance Criteria

The demo should run on a small sample, print meaningful outputs, and make the core call chain visible.
