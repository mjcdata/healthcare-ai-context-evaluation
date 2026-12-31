# Evaluation plan

Version one asks: How much does business context change the accuracy of AI-generated answers on synthetic healthcare claims?

| Condition | Input |
| --- | --- |
| Without added context | Question, database schema, same database access |
| With added context | Identical inputs plus business definitions, analysis rules and table relationships |

Use the same model version, data snapshot, questions, tools and settings. Run conditions independently without carrying conversation history or revealing reference answers. Record these settings and any failures. Model selection and exact answer comparison details will be agreed before running.

## Question design

20 questions, four from each category:

| Category | Count |
| --- | ---: |
| Claim status | 4 |
| Financial calculations | 4 |
| Table joins | 4 |
| Dates | 4 |
| Tricky edge cases | 4 |

The [approved question bank](questions.md) records all twenty questions and what each tests. The questions were chosen from schema and rules before generating data; independently verify SQL reference answers against the final data. Evaluator-only descriptions and SQL must not be supplied to the model. Score 1 for correct, 0 for incorrect. Accuracy = correct / 20 × 100%; each correct answer is five percentage points. Compare the difference in percentage points and surface question-level outcomes and limitations. No measured results yet.

## Approved scoring rules

Each question is worth exactly one point: 1 correct, 0 incorrect. No partial credit.

| Answer type | Comparison rule |
| --- | --- |
| Count | Exact integer match |
| Currency | Compare in USD rounded to the nearest cent |
| Rate or percentage | Compare percentage values rounded to two decimal places; normalize equivalent representations |
| Average number of days | Compare rounded to two decimal places |
| Highest-ranked category or month | Return every tied category when multiple share the maximum; compare as an unordered set |
| Ambiguous question | Resolve wording and intended interpretation before running either condition |

Use the same rules in both conditions. Freeze rounding details, comparison normalization, and undefined-result handling before evaluation; do not alter criteria based on observed model answers. 

Markdown versus YAML versus JSON is deliberately a future experiment using identical context content; it is out of scope for version one.
