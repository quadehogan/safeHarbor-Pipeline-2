# safeHarbor-Pipeline-2: Intervention Effectiveness & Recommendation

This pipeline provides data-driven intervention recommendations for Safe Harbor (Lighthouse Sanctuary) social workers by analyzing which combinations of services and session types produced the strongest outcomes for residents with similar profiles.

## What it does

- Loads resident records, health/wellbeing assessments, education records, incident reports, and process recordings from CSVs
- Computes longitudinal composite outcome scores per resident
- Groups residents into interpretable clusters using rule-based hierarchical clustering (by case category, risk level, and age band)
- Ranks services and intervention patterns within each cluster by observed outcome improvement
- Outputs per-resident recommendations with confidence tiers (high/medium/low) for use in the social worker dashboard

## Modeling approach

This is a hybrid pipeline — clustering for explanation, ranking for decision support. It does not make causal claims; recommendations reflect historical co-occurrence patterns among similar residents and are intended as structured decision support, not prescriptions.

## Output

A serialized recommendation artifact and a JSON/CSV of per-resident recommended interventions with confidence tiers.

---

> **Warning:** This pipeline will not run without the required CSV data files. It expects the following files to be present in a `./csvs/` directory relative to the notebook:
> - `residents.csv`
> - `health_wellbeing_records.csv`
> - `education_records.csv`
> - `incident_reports.csv`
> - `process_recordings.csv`
>
> These files contain private organizational data and are not included in this repository.
