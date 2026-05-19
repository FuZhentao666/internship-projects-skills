---
name: cs-ai-jd-project-scout
description: Analyze CS/AI internship job descriptions, extract required skills and interview signals, shortlist 2-3 GitHub projects that are low-to-medium difficulty, high JD fit, easy to explain, and suitable for practical innovation, then produce an HTML project overview. Use when the user provides a JD, target role, company preference, GitHub candidate list, or asks for project selection for internship resumes and interviews.
---

# JD Project Scout

## Mission

Select interview-ready CS/AI projects from the JD backward. Optimize for fit, explainability, modification potential, and resume value rather than academic prestige.

## Selection Workflow

1. Parse the JD into hard skills, soft signals, business domain, likely interview topics, and project preferences.
2. Build a project profile: task type, stack, data modality, deployment story, interview depth, innovation surface.
3. Shortlist 2-3 GitHub projects that meet the project filter below.
4. For each project, explain fit, risks, expected interview story, and likely innovation angles.
5. Produce `project-overview.html` using `references/project-overview-template.md`.

## Project Filter

Prefer projects that are:

- Easy to clone, inspect, and explain from code.
- Built around mainstream frameworks such as PyTorch, TensorFlow, scikit-learn, FastAPI, Streamlit, React, or common data tooling.
- Narrow enough for an intern candidate to own.
- Rich enough to support architecture, code, innovation, and metrics discussion.
- Adaptable to an industry scenario or domain dataset.

Avoid projects that:

- Require rare private datasets, very expensive training, or brittle academic dependencies.
- Are mostly paper reproduction with weak engineering value.
- Hide core logic behind notebooks or unmaintained scripts.
- Are difficult to explain in a 3-5 minute project pitch.

## Output Standards

- Include a recommendation ranking with rationale.
- State concrete tradeoffs instead of generic praise.
- Mark reproduction difficulty separately from interview value.
- Do not recommend training-first execution.

Read `references/project-overview-template.md` before producing the HTML overview.
