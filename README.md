# ADR Reporting & Documentation

Completed structured ADR reporting forms (Yellow Card / MedWatch style) for 18
fictional, de-identified ICSR case narratives.

## Deliverables
- [`adr_reporting_forms.md`](./adr_reporting_forms.md) — field completion rules, mandatory-fields register, supplementary register, three worked reporting forms, completeness audit, follow-up queries, and a glossary.
- [`data/completed_reporting_template.md`](./data/completed_reporting_template.md) — the reporting template completed for this dataset.
- [`data/intake_cases.md`](./data/intake_cases.md) — source cases rendered as a table.

## Raw source data (CSV)
- [`data/intake_cases.csv`](./data/intake_cases.csv)
- [`data/blank_reporting_template.csv`](./data/blank_reporting_template.csv)

> GitHub shows `.csv` as plain text. The `.md` mirrors render as tables for review.

## Headline finding
All 18 cases are valid ICSRs on minimum criteria, but **0 of 18 have patient
initials and 0 of 18 have a calendar reaction start date**. Neither is derivable
from the source. Both are recorded as "Not provided" and raised as follow-up
queries. No value was invented to make a form look complete.

## Scope
Structured reporting-form completion only. No causality assessment (no Naranjo or
WHO-UMC scoring) and no signal evaluation is performed.

## Limitations
Medical history absent in all 18 cases; 8 cases have unknown sex; 6 cases show
dechallenge fields conflicting with narrative outcome; reporter identity (as
opposed to reporter type) is not recorded.

All cases and identifiers are fictional. Not clinical care, not a regulatory submission.
