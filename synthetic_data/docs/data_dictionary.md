# Data dictionary

Draft schema and illustrative synthetic examples, not actual generated values. Proposed types and nullability will be confirmed when we create the database. Actual blank counts and representative values will be filled after generation.

## Members

Grain: one row per fictional member.

| Field | Proposed type | Description | Sample value | Nullable (draft) | Actual blanks | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| member_id | VARCHAR | Unique fictional member identifier | M0001 | No | Pending | Primary key |
| date_of_birth | DATE | Date the member was born | 1985-04-12 | No | Pending | Plausible; age derived as of relevant date |
| state | VARCHAR | Member's state | MO | No | Pending | Same state as provider for each claim |

## Providers

Grain: one row per fictional provider.

| Field | Proposed type | Description | Sample value | Nullable (draft) | Actual blanks | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| provider_id | VARCHAR | Unique fictional provider identifier | P001 | No | Pending | Primary key |
| specialty | VARCHAR | Provider's clinical specialty | Family Medicine | No | Pending | Synthetic |
| state | VARCHAR | Provider's state | MO | No | Pending | Not part of the join key |

## Enrollment

Grain: one row per member enrollment period.

| Field | Proposed type | Description | Sample value | Nullable (draft) | Actual blanks | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| enrollment_id | VARCHAR | Unique enrollment record identifier | E0001 | No | Pending | Primary key |
| member_id | VARCHAR | Enrolled member identifier | M0001 | No | Pending | Foreign key |
| line_of_business | VARCHAR | Broad health plan category | Commercial, Medicare, Medicaid | No | Pending | Illustrative categories |
| start_date | DATE | First day of enrollment | 2026-01-01 | No | Pending | Inclusive |
| end_date | DATE | Last day of enrollment | 2026-06-30 | No | Pending | Inclusive; no overlap per member |

## Claims

Grain: one row per claim.

| Field | Proposed type | Description | Sample value | Nullable (draft) | Actual blanks | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| claim_id | VARCHAR | Unique claim identifier | C00001 | No | Pending | Primary key |
| member_id | VARCHAR | Member associated with claim | M0001 | No | Pending | Foreign key |
| provider_id | VARCHAR | Provider associated with claim | P001 | No | Pending | Foreign key |
| claim_status | VARCHAR | Final outcome of claim processing | Paid, Denied, Voided | No | Pending | See business rules |
| received_date | DATE | Date the claim was received | 2026-02-12 | No | Pending | On or after service dates |
| adjudication_date | DATE | Date the claim decision was made | 2026-02-15 | No | Pending | On or after receipt |

## Claim lines

Grain: one row per individual service within a claim.

| Field | Proposed type | Description | Sample value | Nullable (draft) | Actual blanks | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| claim_line_id | VARCHAR | Unique claim line identifier | L00001 | No | Pending | Primary key |
| claim_id | VARCHAR | Parent claim identifier | C00001 | No | Pending | Foreign key |
| service_date | DATE | Date the service was provided | 2026-02-10 | No | Pending | During enrollment |
| procedure_code | VARCHAR | Code identifying service | PROC001 | No | Pending | Illustrative fictional code, not a real coding standard |
| billed_amount | DECIMAL(12,2) | Amount originally billed for service | 150.00 | No | Pending | Currency USD |
| allowed_amount | DECIMAL(12,2) | Amount recognized under the simplified plan rules | 100.00 | No | Pending | Zero for denied claims |
| paid_amount | DECIMAL(12,2) | Amount paid by the plan under the simplified rules | 80.00 | No | Pending | Zero for denied; exclude voided from active totals |

See [business rules](business_rules.md). No actual null counts are available until data is generated.
