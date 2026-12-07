# ADR Reporting & Documentation
## Completed Structured ADR Reporting Forms

**Repository:** adr-reporting-documentation
**Analyst:** Jeremy Samuel Titus
**Date:** 7<sup>th</sup> December 2026
**Cases analysed:** 18 (SYN-PV-007 to SYN-PV-024)
**Scope:** Educational analysis of fictional, de-identified case narratives.
**Disclaimer:** All cases and identifiers are fictional. This is not clinical
care and not a regulatory submission. No causality is inferred from reporting
frequency or from any temporal association.

---

## 0. Glossary of terms used in this report

| Term | Meaning as used here |
|---|---|
| ADR (adverse drug reaction) | An adverse event judged to be caused by a medicine. |
| Adverse event | Anything untoward that happened while on the medicine, whether or not the medicine caused it. |
| ICSR | Individual Case Safety Report — one report about one patient. Each of the 18 cases is one ICSR. |
| Valid ICSR | A report meeting the four minimum criteria: identifiable patient, identifiable reporter, suspect product, adverse event. |
| Suspect product | The medicine suspected of causing the event. |
| Concomitant medicine | Any other medicine taken at the same time; context, not a suspect. |
| Dechallenge | What happened when the drug was stopped. Positive = improved; negative = did not improve; unknown = not known. |
| Rechallenge | What happened when the drug was given again. Positive = event returned (strongest single-case evidence); not done = not attempted. |
| Seriousness | Regulatory category (death, hospitalisation, life-threatening, disability, congenital anomaly, medically important). Not the same as severity. |
| Severity | How bad the event was clinically (mild / moderate / severe). Not recorded in this dataset. |
| Expectedness | Whether the reaction is already listed in the product's approved information. "Known" = listed; "Unexpected" = not listed, or more severe than listed. |
| Yellow Card / MedWatch | The UK and US national ADR reporting schemes respectively; used here as generic style references. |
| ICH E2D / GVP Module VI | International and EU guidance defining what a valid ICSR requires. |
| Follow-up query | A request back to the reporter for missing or conflicting information. |
| Duplicate detection | Establishing whether two reports describe the same patient, to avoid double counting. |
| Denominator | The number of people exposed to the drug; without it, counts cannot be turned into risk. |
| Signal | A hint of an unrecognised harm worth investigating. Not produced by this exercise. |
| Verbatim | Copied word-for-word without tidying or reinterpretation. |
| De-identified | Names and identifiers removed so the patient cannot be recognised. |

---

## 1. Objective

Complete an industry-standard ADR reporting form (Yellow Card / MedWatch style)
for each case, populating patient demographics, suspect drug details, reaction
description, reaction start date and outcome, and documenting concomitant
medications and relevant medical history.

## 2. Data source

`intake_cases.csv` — 18 structured case records (SYN-PV-007 to SYN-PV-024).
Each record contains a narrative plus structured fields for age, sex, suspect
product, dose, route, indication, reaction, onset interval in days, expectedness
reference, seriousness, dechallenge, rechallenge, concomitant medicines and
reporter type.

The record does **not** contain patient names, initials, dates of birth,
treatment start dates, calendar reaction dates, or medical history. Because the
cases are de-identified, no patient identifier exists anywhere in the dataset.

## 3. Field completion rules

Two of the five mandatory fields required by this task cannot be sourced. The
rule applied throughout is: **record the gap, do not fill it.**

| Form field | Source in data | Rule applied | Completeness |
|---|---|---|---|
| Patient initials | Not present | Recorded as "Not provided". Not derived from CaseID, age or sex — doing so would fabricate an identifier and defeat duplicate detection. | **0 / 18** |
| Age | `Age` | Copied verbatim | 18 / 18 |
| Sex | `Sex` | Copied verbatim; "Unknown" preserved as unknown | 10 / 18 known, 8 unknown |
| Suspect drug | `SuspectProduct`, `Dose`, `Route` | Copied verbatim | 18 / 18 |
| Indication | `Indication` | Copied verbatim | 18 / 18 |
| Reaction | `Reaction` | Copied verbatim in reporter terminology | 18 / 18 |
| Reaction start date | `OnsetDays` only | No treatment start date exists, so no calendar date is derivable. Recorded as "Not provided"; onset expressed as **days after first dose**. Not converted to a date. | **0 / 18 calendar date**, 18 / 18 interval |
| Outcome | Narrative sentence | Copied from narrative (recovered / recovering / not recovered at follow-up) | 18 / 18 |
| Concomitant medicines | `ConcomitantMedicines` | Copied verbatim. "None reported" retained as-is — it is not evidence that none were taken. | 18 / 18 as reported |
| Medical history | Not present | Recorded as "Not provided" | **0 / 18** |
| Seriousness | `Seriousness` | Copied, not re-derived; not conflated with clinical severity | 18 / 18 |
| Expectedness | `ExpectednessReference` | Copied | 18 / 18 |
| Dechallenge / rechallenge | `Dechallenge`, `Rechallenge` | Copied verbatim; conflicts with narrative outcome flagged | 18 / 18 |
| Reporter type | `Reporter` | Copied. Reporter **identity** and contact details are not present. | 18 / 18 type, 0 / 18 identity |

## 4. Section A — Mandatory fields register

| CaseID | Patient initials | Age | Sex | Suspect drug | Reaction | Reaction start date | Outcome |
|---|---|---|---|---|---|---|---|
| SYN-PV-007 | Not provided | 63 | Male | Omeprazole 20 mg once daily, oral | Headache | Not provided (onset 16 days) | Recovered |
| SYN-PV-008 | Not provided | 36 | Male | Losartan 50 mg once daily, oral | Fatigue | Not provided (onset 2 days) | Recovering |
| SYN-PV-009 | Not provided | 78 | Unknown | Amoxicillin 500 mg three times daily, oral | Rash | Not provided (onset 7 days) | Recovering |
| SYN-PV-010 | Not provided | 57 | Female | Atorvastatin 10 mg once daily, oral | Myalgia | Not provided (onset 21 days) | Recovered |
| SYN-PV-011 | Not provided | 23 | Unknown | Metformin 500 mg twice daily, oral | Nausea | Not provided (onset 19 days) | Recovering |
| SYN-PV-012 | Not provided | 24 | Female | Amlodipine 5 mg once daily, oral | Peripheral oedema | Not provided (onset 4 days) | Not recovered at follow-up |
| SYN-PV-013 | Not provided | 75 | Female | Ciprofloxacin 500 mg twice daily, oral | Tendon pain | Not provided (onset 5 days) | Not recovered at follow-up |
| SYN-PV-014 | Not provided | 75 | Female | Sertraline 50 mg once daily, oral | Dizziness | Not provided (onset 9 days) | Recovering |
| SYN-PV-015 | Not provided | 33 | Male | Omeprazole 40 mg once daily, oral | Headache | Not provided (onset 16 days) | Recovered |
| SYN-PV-016 | Not provided | 66 | Unknown | Losartan 100 mg once daily, oral | Fatigue | Not provided (onset 10 days) | Not recovered at follow-up |
| SYN-PV-017 | Not provided | 57 | Unknown | Amoxicillin 500 mg three times daily, oral | Rash | Not provided (onset 21 days) | Recovering |
| SYN-PV-018 | Not provided | 56 | Female | Atorvastatin 40 mg once daily, oral | Myalgia | Not provided (onset 17 days) | Not recovered at follow-up |
| SYN-PV-019 | Not provided | 29 | Unknown | Metformin 500 mg twice daily, oral | Nausea | Not provided (onset 9 days) | Recovering |
| SYN-PV-020 | Not provided | 56 | Unknown | Amlodipine 5 mg once daily, oral | Peripheral oedema | Not provided (onset 7 days) | Recovering |
| SYN-PV-021 | Not provided | 33 | Unknown | Ciprofloxacin 500 mg twice daily, oral | Tendon pain | Not provided (onset 9 days) | Recovered |
| SYN-PV-022 | Not provided | 43 | Female | Sertraline 50 mg once daily, oral | Dizziness | Not provided (onset 21 days) | Not recovered at follow-up |
| SYN-PV-023 | Not provided | 26 | Male | Omeprazole 20 mg once daily, oral | Headache | Not provided (onset 4 days) | Recovering |
| SYN-PV-024 | Not provided | 79 | Unknown | Losartan 50 mg once daily, oral | Fatigue | Not provided (onset 3 days) | Recovering |

## 5. Section B — Supplementary fields register

| CaseID | Indication | Seriousness | Expectedness | Dechallenge | Rechallenge | Concomitant medicines | Medical history | Reporter |
|---|---|---|---|---|---|---|---|---|
| SYN-PV-007 | Gastro-oesophageal reflux disease | Medically important | Known | Negative | Negative | Paracetamol | Not provided | Consumer |
| SYN-PV-008 | Diabetic nephropathy | Not serious | Unexpected | Negative | Not done | Paracetamol | Not provided | Pharmacist |
| SYN-PV-009 | Respiratory tract infection | Medically important | Known | Positive | Not done | Vitamin D | Not provided | Physician |
| SYN-PV-010 | Cardiovascular risk reduction | Hospitalisation | Known | Unknown | Negative | Paracetamol | Not provided | Pharmacist |
| SYN-PV-011 | Type 2 diabetes mellitus | Medically important | Known | Unknown | Positive | None reported | Not provided | Consumer |
| SYN-PV-012 | Hypertension | Medically important | Known | Unknown | Positive | None reported | Not provided | Pharmacist |
| SYN-PV-013 | Urinary tract infection | Medically important | Known | Negative | Positive | Vitamin D | Not provided | Physician |
| SYN-PV-014 | Obsessive-compulsive disorder | Hospitalisation | Known | Negative | Negative | Paracetamol | Not provided | Physician |
| SYN-PV-015 | Gastro-oesophageal reflux disease | Hospitalisation | Known | Unknown | Positive | None reported | Not provided | Physician |
| SYN-PV-016 | Hypertension | Not serious | Unexpected | Positive | Negative | None reported | Not provided | Physician |
| SYN-PV-017 | Respiratory tract infection | Medically important | Known | Unknown | Positive | Vitamin D | Not provided | Physician |
| SYN-PV-018 | Cardiovascular risk reduction | Hospitalisation | Known | Unknown | Positive | None reported | Not provided | Physician |
| SYN-PV-019 | Type 2 diabetes mellitus | Not serious | Known | Positive | Negative | None reported | Not provided | Pharmacist |
| SYN-PV-020 | Hypertension | Hospitalisation | Known | Unknown | Not done | Paracetamol | Not provided | Pharmacist |
| SYN-PV-021 | Infectious diarrhoea | Medically important | Known | Positive | Not done | Paracetamol | Not provided | Physician |
| SYN-PV-022 | Anxiety disorder | Not serious | Known | Negative | Positive | Paracetamol | Not provided | Consumer |
| SYN-PV-023 | Peptic ulcer | Hospitalisation | Known | Negative | Negative | None reported | Not provided | Physician |
| SYN-PV-024 | Hypertension | Hospitalisation | Unexpected | Positive | Positive | Paracetamol | Not provided | Physician |

## 6. Section C — Worked reporting forms

Three cases presented in full form layout: one serious/known/recovered, one
serious/unexpected with positive rechallenge, one non-serious/unexpected.

### Form C1 — SYN-PV-010

| Field | Entry |
|---|---|
| Case ID | SYN-PV-010 |
| Patient initials | **Not provided** — no name or initials in source; not derivable |
| Age | 57 |
| Sex | Female |
| Weight / height | Not provided |
| Suspect drug | Atorvastatin |
| Dose and frequency | 10 mg once daily |
| Route | Oral |
| Indication | Cardiovascular risk reduction |
| Therapy start date | **Not provided** |
| Therapy stop date | **Not provided** — narrative states treatment was stopped |
| Reaction | Myalgia |
| Reaction start date | **Not provided** — no calendar date in source; onset 21 days after first dose |
| Reaction description | Myalgia reported 21 days after treatment began. No further detail in source: no severity grade, no anatomical location, no creatine kinase or other laboratory result, no duration. |
| Outcome | Recovered |
| Seriousness (as recorded) | Hospitalisation |
| Expectedness (as recorded) | Known |
| Dechallenge | Unknown (structured field) — narrative states recovered after stopping |
| Rechallenge | Negative |
| Concomitant medicines | Paracetamol |
| Relevant medical history | **Not provided** |
| Reporter | Pharmacist (identity and contact not provided) |

### Form C2 — SYN-PV-024

| Field | Entry |
|---|---|
| Case ID | SYN-PV-024 |
| Patient initials | **Not provided** — no name or initials in source; not derivable |
| Age | 79 |
| Sex | Unknown |
| Weight / height | Not provided |
| Suspect drug | Losartan |
| Dose and frequency | 50 mg once daily |
| Route | Oral |
| Indication | Hypertension |
| Therapy start date | **Not provided** |
| Therapy stop date | **Not provided** — narrative states treatment was stopped |
| Reaction | Fatigue |
| Reaction start date | **Not provided** — no calendar date in source; onset 3 days after first dose |
| Reaction description | Fatigue reported 3 days after treatment began. No further detail in source: no severity grade, no functional impact, no laboratory result. |
| Outcome | Recovering |
| Seriousness (as recorded) | Hospitalisation |
| Expectedness (as recorded) | **Unexpected** |
| Dechallenge | Positive |
| Rechallenge | Positive |
| Concomitant medicines | Paracetamol |
| Relevant medical history | **Not provided** |
| Reporter | Physician (identity and contact not provided) |

### Form C3 — SYN-PV-008

| Field | Entry |
|---|---|
| Case ID | SYN-PV-008 |
| Patient initials | **Not provided** — no name or initials in source; not derivable |
| Age | 36 |
| Sex | Male |
| Weight / height | Not provided |
| Suspect drug | Losartan |
| Dose and frequency | 50 mg once daily |
| Route | Oral |
| Indication | Diabetic nephropathy |
| Therapy start date | **Not provided** |
| Therapy stop date | **Not provided** — narrative states treatment was stopped |
| Reaction | Fatigue |
| Reaction start date | **Not provided** — no calendar date in source; onset 2 days after first dose |
| Reaction description | Fatigue reported 2 days after treatment began. No further detail in source. |
| Outcome | Recovering |
| Seriousness (as recorded) | Not serious |
| Expectedness (as recorded) | **Unexpected** |
| Dechallenge | Negative — conflicts with narrative "recovering" after stopping; flagged |
| Rechallenge | Not done |
| Concomitant medicines | Paracetamol |
| Relevant medical history | **Not provided** |
| Reporter | Pharmacist (identity and contact not provided) |

## 7. Section D — Completeness audit

| Field | Complete | Notes |
|---|---|---|
| Valid ICSR on minimum criteria | 18 / 18 | Patient, reporter, suspect product and event all present in every case |
| Patient initials | **0 / 18** | Not in source. Raised as query for all 18. |
| Age | 18 / 18 | |
| Sex | 10 / 18 | Unknown in 8 cases (009, 011, 016, 017, 019, 020, 021, 024) |
| Suspect drug with dose and route | 18 / 18 | |
| Indication | 18 / 18 | |
| Reaction term | 18 / 18 | |
| Calendar reaction start date | **0 / 18** | Not derivable. Onset interval available in 18 / 18. |
| Outcome | 18 / 18 | From narrative |
| Concomitant medicines | 18 / 18 as reported | 7 cases state "None reported" — retained verbatim, not treated as confirmed absence |
| Medical history | **0 / 18** | Not in source. Raised as query for all 18. |
| Seriousness | 18 / 18 | Copied as recorded, not re-derived |
| Expectedness | 18 / 18 | |
| Dechallenge / rechallenge | 18 / 18 | Conflicts with narrative in 6 cases (see Section F) |
| Reporter type | 18 / 18 | Reporter identity and contact: 0 / 18 |

**Conclusion of audit:** every case is a valid, reportable record on minimum
criteria, but **no case is a fully complete reporting form**. Three fields —
patient initials, calendar reaction start date, medical history — are absent
across the entire dataset. This is a property of the source, not an analysis
error, and is stated per case rather than concealed.

## 8. Section E — Descriptive summary (non-causal)

- Cases: 18.
- Age: range 23–79 years, median 56 years.
- Sex: Male 4, Female 6, Unknown 8.
- Time to onset: range 2–21 days, median 9 days.
- Seriousness as recorded: Medically important 7, Hospitalisation 7, Not serious 4.
- Expectedness as recorded: Known 15, Unexpected 3 (SYN-PV-008, SYN-PV-016, SYN-PV-024).
- Outcome: Recovered 4, Recovering 9, Not recovered at follow-up 5.
- Reporter type: Consumer 3, Pharmacist 5, Physician 10.
- Suspect products: Omeprazole 3, Losartan 3, and two cases each for Amoxicillin, Atorvastatin, Metformin, Amlodipine, Ciprofloxacin and Sertraline.

These are counts of how this dataset was constructed. **They carry no signal
meaning and must not be read as evidence of relative drug risk.** With no
denominator, they cannot be converted into incidence.

**Seriousness is not severity.** "Medically important" and "Hospitalisation" are
regulatory seriousness categories as recorded in the source. They do not grade
how ill the patient was, and a "Not serious" case is not a trivial one.

## 9. Section F — Limitations

1. **Two mandatory fields are structurally unfillable.** Patient initials and
   calendar reaction start date are absent from the source for all 18 cases.
   They are recorded as not provided, not estimated. Any submission that shows
   these fields populated for this dataset has fabricated them.
2. **Medical history absent in all 18 cases**, so no comorbidity, prior reaction,
   or confounder can be assessed.
3. **No reaction detail beyond the term.** No severity grade, no laboratory
   values, no duration, no clinical course — so the reaction cannot be
   characterised beyond its label.
4. **Dechallenge fields conflict with narrative outcome in 6 cases** — SYN-PV-007,
   008, 013, 014, 016 and 023. Both values are reported; the conflict is flagged
   rather than resolved by assumption.
5. **Sex unknown in 8 of 18 cases**, limiting any demographic breakdown.
6. **Reporter identity not recorded** — only reporter type. A real form requires
   a named, contactable reporter.
7. **No denominator.** No exposure counts are provided, so no incidence,
   reporting rate, or comparison between products can be derived.
8. **Synthetic data.** Nothing here generalises to real clinical practice.
9. **No causality assessment performed.** This task is form completion only; no
   Naranjo or WHO-UMC scoring was applied.

## 10. Section G — Follow-up queries raised

What a safety unit would send back to the reporter, per case as applicable:

| Query | Cases affected | Purpose |
|---|---|---|
| Patient initials (and date of birth if available) | All 18 | Duplicate detection and re-identification |
| Calendar date of first dose and of reaction onset | All 18 | Convert onset interval into an auditable timeline |
| Relevant medical history | All 18 | Identify comorbidities and alternative aetiologies |
| Reaction severity, description and any laboratory results | All 18 | Characterise the event beyond its label |
| Confirmation of dechallenge outcome | 007, 008, 013, 014, 016, 023 | Resolve conflict between structured field and narrative |
| Patient sex | 009, 011, 016, 017, 019, 020, 021, 024 | Complete demographic record |
| Confirmation that no concomitant medicines were taken | 011, 012, 015, 016, 018, 019, 020, 023 | "None reported" is not confirmed absence |
| Reporter name and contact details | All 18 | Required for a contactable, valid report |

## 11. Section H — Conclusion

All 18 cases (SYN-PV-007 to SYN-PV-024) support a structured ADR reporting form
on minimum ICSR criteria: patient, reporter, suspect product and adverse event
are present in every case, with age, sex where known, dose, route, indication,
seriousness, expectedness and outcome recorded.

Completeness is nevertheless **partial by construction**. Patient initials and
calendar reaction start dates are absent for all 18 cases, and medical history is
absent for all 18. These are recorded as not provided and raised as follow-up
queries; no value was invented to make a form look complete. Six cases carry a
dechallenge field that contradicts the narrative outcome and are flagged
accordingly.

On that basis the dataset supports **reporting and documentation**, but not a
regulatory-grade submission without reporter follow-up. No causality assessment
has been performed, and the counts in Section E are descriptive of the dataset
only.
