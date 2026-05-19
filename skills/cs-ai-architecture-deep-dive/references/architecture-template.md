# Architecture Deep Dive Template

Write `architecture-deep-dive.md` with these sections.

## 1. Interview-Ready Summary

Explain the project in 5-8 sentences: problem, input, output, core method, why it matters, and what the user can claim.

## 2. Overall Architecture

- Data source and input format
- Preprocessing
- Model or algorithm core
- Training or fitting path
- Inference path
- Evaluation and metrics
- Demo, API, or deployment surface

## 3. Data Flow

Describe the full path: raw input -> processed features -> model/algorithm -> output -> post-processing -> metric or user-facing result.

## 4. Core Method Principle

Explain the baseline idea, assumptions, strengths, and likely failure cases. Include formulas only if they are useful for interview defense.

## 5. Module Responsibilities

Group files by responsibility rather than listing every file.

## 6. Comparison With Alternatives

Compare against 2-4 mainstream approaches. State where this project wins and where it loses.

## 7. Industrial Fit And Pain Points

Explain how this maps to real company scenarios, deployment constraints, latency/accuracy tradeoffs, data quality issues, and maintenance risks.

## 8. Interview Talking Points

Include 8-12 short bullets the user can memorize.

## Rubric

A strong architecture explanation is accurate, layered, connected to code, and exposes innovation opportunities.
