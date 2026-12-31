# Synthetic data

Phase 2: in progress. All records will be fictional.

- [Schema design](docs/schema.md): table grain, fields and joins.
- [Business rules](docs/business_rules.md): agreed generation and validation rules.
- [Data dictionary](docs/data_dictionary.md): draft field definitions and example values.

## Planned implementation (not yet built)

```text
synthetic_data/
  docs/
    schema.md
    business_rules.md
    data_dictionary.md
  schema.sql                  # DuckDB table definitions
  generate_data.py            # generation entry point
  validate_data.py            # checks data against documented rules
  generators/
    generate_members.py
    generate_providers.py
    generate_enrollment.py
    generate_claims.py
    generate_claim_lines.py
  output/
    healthcare_claims.duckdb  # generated locally, not committed
```

The generator will reference the rules in `docs/business_rules.md`. Keep configurable rules in one place and validate independently. Build the schema together, generate a small sample, inspect and validate it, then scale to the agreed dataset. The local database is reproducible from a fixed seed; its binary file is excluded from Git.
