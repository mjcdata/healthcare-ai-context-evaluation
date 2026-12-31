# Healthcare AI Context & Evaluation

## Business question

How much does healthcare business context affect the accuracy of AI generated answers?

## Project phases

| Phase | Status | Completion criterion |
| --- | --- | --- |
| 1. Experiment design | In progress | Agree on questions, controls, and scoring rules |
| 2. Synthetic database | Not started | Generate reproducible claims and validate the schema |
| 3. Business context | Not started | Define and test business rules, joins, and terminology |
| 4. AI evaluation | Not started | Run both conditions and score against verified SQL |
| 5. Visualization | Not started | Visualize accuracy, error patterns, and limitations |
| 6. Portfolio integration | Not started | Verify the case study in a portfolio preview and review release |

## Experiment

Use synthetic healthcare claims to compare the same AI model and questions under two conditions.

| Baseline | Business context |
| --- | --- |
| Database schema and question | Same schema and question, plus business definitions, relationships, and rules |

Compare both sets of answers with independently verified reference SQL. Keep the data, model, tools, questions, and scoring criteria consistent.

## Evaluation

- Answer accuracy and change in accuracy
- Errors involving claim status, joins, and financial definitions
- Cases where context helps, has no effect, or introduces errors
- Reproducibility and limitations

## Planned structure

```text
data/           Synthetic claims and database setup
context/        Business definitions, relationships, and rules
evaluation/     Questions, reference SQL, and scoring
visualization/  Results and error analysis
tests/          Validation and automated checks
```

Favor modular design, clear responsibilities, and SOLID principles where they simplify the work. Lead the visualization with the comparison of results.

## Scope

Synthetic or explicitly licensed public data only. No real patient records, employer data, credentials, or proprietary business rules.

## Status

Phase 1: experiment design in progress. No evaluation results or improvement are claimed.
