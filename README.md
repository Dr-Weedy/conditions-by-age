---
license: cc-by-4.0
language:
- en
pretty_name: "Why Patients Seek Medical Cannabis, by Age"
size_categories:
- n<1K
tags:
- medical-cannabis
- patient-reported
- health
- united-states
configs:
- config_name: conditions
  data_files: "conditions-by-age.csv"
  default: true
- config_name: conditions_per_patient
  data_files: "conditions-per-patient.csv"
---

# Why Patients Seek Medical Cannabis, by Age

Share of patients in each age group who selected a condition on the intake form before a telehealth evaluation for a medical cannabis card with Dr. Weedy. Aggregated shares only, self-reported, one provider.

Edition 2026-12. Author: Andrew Damian. Published by [Dr. Weedy](https://dr-weedy.com/). Charts, pairs of conditions and answers to common questions: https://dr-weedy.com/research/conditions-by-age/

## Files

- `conditions-by-age.csv`: one row per condition, 13 rows, 8 columns. `share_pct_age_*` is the percentage of patients in that age group who selected the condition, `share_pct_all_ages` is the same for everyone.
- `conditions-per-patient.csv`: average number of conditions per patient and the share of patients who listed one condition or three and more, by age group.

## How to read the numbers

- **Self-reported.** Patients select conditions on an intake form before they talk to a doctor. These are not diagnoses.
- **Several answers allowed.** A patient who lists anxiety and chronic pain counts in both rows, so a column adds up to more than 100%.
- **Adults only.** Age is the patient's age at the first evaluation, 18 and older.
- **Listed options only.** Conditions typed into the "other" field are not counted.
- **One provider.** The data comes from Dr. Weedy patients and is not a national sample.
- **No patient counts or personal data.** The files contain rounded shares for whole age groups and nothing about any single person.
- **Not about results.** The data shows why patients come for an evaluation. It does not show whether cannabis helps with these conditions.

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the source with a link:

> Andrew Damian, Dr. Weedy (2026). Why Patients Seek Medical Cannabis, by Age. Edition 2026-12. https://dr-weedy.com/research/conditions-by-age/ https://doi.org/10.5281/zenodo.25597493
