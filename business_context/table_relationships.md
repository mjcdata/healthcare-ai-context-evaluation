# Table relationships

Draft, pending phase 3 review. Claims link to members and providers by their IDs. Claim lines link to claims by claim ID. Enrollment joins require member ID and service date within the enrollment period. Claims and claim lines have different grains; avoid counting one claim multiple times after joining service lines. See [schema design](../synthetic_data/docs/schema.md).
