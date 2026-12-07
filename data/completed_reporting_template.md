# Reporting Template — Completed

Completed from `blank_reporting_template.csv`. `StudentEntry` records the finding
per criterion; `SourceEvidence` cites the column or narrative sentence it rests on.
The blank `.csv` is retained unchanged as the audit baseline.

| Field | RequiredForValidCase | StudentEntry | SourceEvidence |
|---|---|---|---|
| Identifiable patient | Yes | Met in 18 / 18 on age, but **incomplete as a reporting record**: patient initials absent in 18 / 18 and sex unknown in 8 / 18 (SYN-PV-009, 011, 016, 017, 019, 020, 021, 024). Initials recorded as "Not provided" and queried; not derived from CaseID or demographics. | `Age`, `Sex` columns; narrative provides no name or initials |
| Identifiable reporter | Yes | Met in 18 / 18 for reporter **type** (3 Consumer, 5 Pharmacist, 10 Physician). Reporter **identity and contact details** absent in 18 / 18, so no case is contactable for follow-up without a query. | `Reporter` column |
| Suspect product | Yes | Met in 18 / 18. One named suspect product per case with dose and route. Concomitant medicines held separate and not promoted to suspect. | `SuspectProduct`, `Dose`, `Route`, `ConcomitantMedicines` columns |
| Adverse event | Yes | Met in 18 / 18. One named reaction per case in reporter terminology. No severity grade, laboratory value, duration or clinical course recorded in any case. | `Reaction` column; narrative |
| Chronology | No | **Partial.** Onset interval present in 18 / 18 (range 2–21 days, median 9). Calendar reaction start date present in **0 / 18** — no treatment start date exists to anchor it to. Recorded as "Not provided"; interval reported instead; not converted into a date. | `OnsetDays` column and narrative ("was reported N day(s) after treatment began") |
| Seriousness | No | Present in 18 / 18: Medically important 7, Hospitalisation 7, Not serious 4. Copied as recorded, not re-derived, and not conflated with clinical severity. | `Seriousness` column |
| Outcome | No | Present in 18 / 18 from narrative: Recovered 4, Recovering 9, Not recovered at follow-up 5. In 6 cases the narrative outcome conflicts with the structured `Dechallenge` field (SYN-PV-007, 008, 013, 014, 016, 023); both recorded and the conflict flagged. | Narrative ("treatment was stopped and the patient was/was not…") cross-checked against `Dechallenge` |

## Additional fields required by this task

| Field | Present in source? | StudentEntry | SourceEvidence |
|---|---|---|---|
| Patient initials (mandatory) | No | **0 / 18.** Recorded as "Not provided" in every case. Not fabricated. Raised as a follow-up query for all 18. | Absent from `intake_cases.csv`; cases de-identified by CaseID only |
| Reaction start date (mandatory) | No | **0 / 18.** Recorded as "Not provided". Onset expressed only as days after first dose. Not inferred from any other field. | Only `OnsetDays` exists; no therapy start date anywhere in the dataset |
| Concomitant medications | Yes, as reported | 18 / 18 as reported: Paracetamol 8, Vitamin D 3, "None reported" 7. "None reported" retained verbatim and not treated as confirmed absence. | `ConcomitantMedicines` column |
| Relevant medical history | No | **0 / 18.** Recorded as "Not provided" in every case. Raised as a follow-up query for all 18. | Absent from `intake_cases.csv` |
