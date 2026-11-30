## Variable creation

Candidate variables were supplied as columns of the modelling source table. This project created no new variables, apart from the treatment of special values described below [TBC: description of the upstream process that derived the candidate variables].

Each column was given a role from `config.column_roles` and the rules in spec 2.5. Only columns with role FEATURE entered the funnel. The pipeline stopped if any column was UNASSIGNED. Nationality, gender and other sensitive variables are watch variables only; age is a permitted feature.

Candidate features by source:

| Source | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| AECB | {{fts_c.funnel_source.aecb_candidates}} | {{nofts_c.funnel_source.aecb_candidates}} |
| FTS | {{fts_c.funnel_source.fts_candidates}} | {{nofts_c.funnel_source.fts_candidates}} (excluded by scope at L0) |
| All sources | {{fts_c.funnel.all_l0_features_in}} | {{nofts_c.funnel.all_l0_features_in}} |

Detail: {{table:fts_c.funnel_by_source}}, {{table:nofts_c.funnel_by_source}}.

For Model C, special values (for example −999) were converted to missing values, and an indicator variable was added for each special code (spec 7.4, 7.5). This prevents a code such as “no bureau record” from being treated as an extreme numeric value under a monotone constraint. For Model A, special values receive their own WoE bins (spec 6.2.1).

The feature dictionary holds, for each candidate, its description, special codes, availability at decision time, compliance status and expected direction. It is not part of the evidence, and the derivation logic of individual variables is not documented here [TBC: feature dictionary and derivation logic of the final variables].

## TBC items

1. Description of the upstream process that derived the candidate variables.
2. Feature dictionary and the derivation logic of the final variables.

## Deviations

1. **Data sources.** CASA and application-form candidates were planned (spec 1.1) but do not appear in the per-source tables. Reason: [TBC].
2. **FTS candidates excluded from Model C without FTS.** Reason: FTS removal request (Abhinav, 2026-11-03, card product team).
