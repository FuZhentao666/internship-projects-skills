# Project Overview HTML Template

Create a complete HTML document with inline CSS. Keep it readable, structured, and suitable for saving as `project-overview.html`.

## Required Sections

- Header: target role, JD summary, evaluation date.
- JD decomposition: technical stack, business domain, model/data requirements, interview signals.
- Candidate ranking table:
  - Rank
  - Project name and repo
  - Task type
  - Tech stack
  - JD fit score
  - Interview depth score
  - Innovation potential score
  - Reproduction risk
  - Recommendation
- Per-project card:
  - Background and task scenario
  - Architecture sketch in text
  - Core method
  - Key modules
  - Why it fits the JD
  - Interview story
  - Innovation surface
  - Risks and exclusions
- Final recommendation: choose one primary project and one backup.

## Scoring Rubric

- JD fit: 1 means weak stack match; 5 means direct role match.
- Interview depth: 1 means shallow demo; 5 means architecture, code, and metrics are all discussable.
- Innovation potential: 1 means hard to modify; 5 means many realistic improvement paths.
- Reproduction risk: Low, Medium, or High with reason.

## Style

- Use concrete evidence from README, repo structure, stars/activity only when inspected.
- If web search was not performed, say the shortlist is based on provided candidates or local evidence.
- Recommend against projects with high training cost even if they look impressive.
