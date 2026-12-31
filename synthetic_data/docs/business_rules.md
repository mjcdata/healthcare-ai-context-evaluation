# Synthetic data business rules

These are simplified rules for a fictional experiment, not assertions about real healthcare industry rates or universal claim processing.

| Rule | Agreed behavior |
| --- | --- |
| Scope | All 365 days of 2026 (January 1–December 31 inclusive); approximately 500 members, 50 providers, 5,000 claims |
| Paid | Nonnegative line amounts: paid ≤ allowed ≤ billed |
| Denied | Preserve billed amount; allowed and paid amounts are zero |
| Voided | Preserve original billed, allowed and paid amounts as historical evidence; exclude voided claims from active financial totals |
| Status mix | Approximate targets: 85% paid, 10% denied, 5% voided; not hard quotas or real industry rates |
| Claim lines | Each claim has 1–5 service lines |
| Date order | Service date ≤ received date ≤ adjudication date; same-day processing allowed |
| Enrollment | Each service date falls within that member's enrollment period; plan switches allowed, periods must not overlap |
| Member and provider state | For every claim, member and provider are in the same state; use IDs for joins |
| Birth dates | Plausible fictional dates, varied ages, no future dates or birth after service |
| Reproducibility | Fixed random seed; exact seed value to be chosen during implementation |
| Referential integrity | Unique primary keys; all foreign keys resolve |

Use the full calendar year for service activity. Decide and document treatment of late adjudication at year-end before generating. Validate dates, amounts, row counts, uniqueness, nullability, relationships, status mix and repeatability on a small sample before scaling.
