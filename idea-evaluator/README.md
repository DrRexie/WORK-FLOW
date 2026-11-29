# Idea Evaluator

Post an idea and see an on-screen evaluation (score, ratings, strengths, risks, next steps).

- `index.html`: standalone version. Open it in any browser. Evaluation is rule-based and ideas are stored in the browser (localStorage).
- `live-artifact.html`: the claude.ai artifact version. It only works inside a claude.ai artifact, where it asks Claude to write each evaluation and saves ideas to the artifact database. Outside claude.ai it falls back to the rule-based evaluation.
