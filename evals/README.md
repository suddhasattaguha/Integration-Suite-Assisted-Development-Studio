# Evals

Evals are the contract for skills (vision → GOVERN). Levels: skill · pattern · end-to-end (A10 proposed).

```
evals/
  cases/<id>.yaml     input + fixtures (knowledge/catalog versions) + assertions (each tied to a rule ID) + grader
  golden/             human-approved reference artefacts (with approval record)
  runs/               run records (skill version, model, score) — git-ignored later if large
  cases/legacy/       old-format cases from the previous app, to migrate
```
Graders: `code` (deterministic, shares checkers with the validator) · `llm-judge` (rubric) · `golden` (diff vs approved reference).
A skill change and an eval change are never approved together (A12 proposed).
