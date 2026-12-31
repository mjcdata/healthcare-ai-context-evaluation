# Schema design

Agreed logical design for DuckDB. Exact SQL types and constraints are draft until reviewed during implementation.

| Table | Grain | Primary key | References |
| --- | --- | --- | --- |
| members | One fictional member | member_id | — |
| providers | One fictional provider | provider_id | — |
| enrollment | One member enrollment period | enrollment_id | member_id → members |
| claims | One claim | claim_id | member_id → members; provider_id → providers |
| claim_lines | One service on a claim | claim_line_id | claim_id → claims |

See [field definitions](data_dictionary.md) for every field and [business rules](business_rules.md) for validation. Provider state is an attribute, not a join key. For enrollment, match member ID and the service date within the enrollment period, not member ID alone. A claim may contain multiple lines: count distinct claims when joining to lines.
