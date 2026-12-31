# Approved evaluation questions

Twenty questions approved December 31, 2026. Four per category. The model receives **only the question** plus its assigned inputs; the test descriptions, scoring notes and reference answers are evaluator-only.

| ID | Category | Question | What this question tests |
| --- | --- | --- | --- |
| CS01 | Claim status | How many distinct claims were denied during 2026? | Identify denied claims and count at claim grain, not service lines. |
| CS02 | Claim status | What percentage of non-voided claims were denied? | Select the correct non-voided denominator and calculate denial rate. |
| CS03 | Claim status | How many claims were voided in 2026? | Distinguish voided from denied claims, regardless of retained historical amounts. |
| CS04 | Claim status | What percentage of non-voided claims were paid? | Calculate the paid-claim rate using the active claim population. |
| FC01 | Financial calculations | How much did the health plan pay for services in 2026? | Select paid amount and apply the business rule excluding historical voided payments. |
| FC02 | Financial calculations | What was the total allowed amount for services in 2026? | Distinguish allowed from paid and billed amounts; exclude voided history from active totals. |
| FC03 | Financial calculations | What was the average paid amount per paid claim? | Roll line payments up to each paid claim before averaging at claim grain. |
| FC04 | Financial calculations | What was the difference between the total allowed amount and the total paid amount for paid claims? | Subtract the correct financial totals without confusing allowed with billed. |
| TJ01 | Table joins | Which provider specialty had the highest number of paid claims? | Join claims to providers by provider ID and count claims by specialty. |
| TJ02 | Table joins | Which member state had the highest total paid amount? | Join claim lines to claims and members, group by member state and sum active paid amounts. |
| TJ03 | Table joins | Which line of business had the most paid claims? | Match service dates to the correct member enrollment periods, including plan changes, and avoid double counting within a category. |
| TJ04 | Table joins | How many unique members had at least one paid claim in 2026? | Count members once rather than counting their claims. |
| DT01 | Dates | Which month had the most services performed in 2026? | Use service date at claim-line grain, not receipt or adjudication date. |
| DT02 | Dates | What was the average number of days between claim receipt and adjudication? | Calculate processing duration using the two correct claim dates. |
| DT03 | Dates | Which month had the highest total paid amount based on service dates? | Group active line payments by month of service rather than processing month. |
| DT04 | Dates | What percentage of claims were adjudicated on the same day they were received? | Recognize zero-day processing as valid and calculate the rate at claim grain. |
| EC01 | Tricky edge cases | How many members were enrolled in 2026 but had no claims? | Preserve enrolled members with zero claims rather than losing them in an inner join. |
| EC02 | Tricky edge cases | How many members had denied claims but never had a paid claim? | Evaluate member-level existence and absence of statuses across the full dataset. |
| EC03 | Tricky edge cases | How much would total paid claims expense be overstated if voided claims were included? | Quantify how preserved historical voided payments inflate active totals. |
| EC04 | Tricky edge cases | How many members switched lines of business during 2026? | Identify genuine changes in plan category, not simply multiple enrollment rows. |

## Before the evaluation

- Freeze question wording, reference SQL and scoring before running either condition. No answers or model results exist yet.
- Confirm the intended time basis for claim-status questions (“during 2026” refers to a decision date if measuring decisions), services/use versus adjudication, the scope of questions without an explicit date, treatment of ties, and whether claims spanning two enrollment periods count within both categories or use a single anchor. Resolve ambiguous definitions consistently and document them before model runs.
- Confirm numeric comparison rules, rounding and zero-denominator behavior. Seed data meaningfully for the edge cases without tailoring the question bank to observed results.
- Keep evaluator-only material out of both model conditions. Run the same 20 questions against the same dataset with and without added business context.

See [evaluation plan](evaluation_plan.md) and [source business rules](../synthetic_data/docs/business_rules.md).
