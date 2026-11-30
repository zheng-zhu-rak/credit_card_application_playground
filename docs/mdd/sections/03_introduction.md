# INTRODUCTION

This document describes the development of the thin-file credit card application scorecard (A Card). It covers data preparation, sample design, feature selection, model development, out-of-time (OOT) validation, calibration and score scaling, and the comparison with the current A-Score and the AECB bureau score. The development followed the A Card model development specification (spec v1.0.5), which fixed the method, thresholds and decision rules before OOT labels were read.

Two models are documented with equal standing:

| Item | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Model label | {{fts_c.meta.label}} | {{nofts_c.meta.label}} |
| Registry version | {{fts_c.registry.version}} | {{nofts_c.registry.version}} |
| Data sources used as features | AECB bureau and FTS salary-transfer features | AECB bureau features; FTS features excluded by scope |

Both models are LightGBM models (Model C in the specification's candidate set). Neither model has been approved for deployment. The model owner will choose between them on two open decisions: whether FTS data is approved for production use and available at decision time, and the cut-off set by Credit Policy (see Open items).

**Purpose and scope.** The model estimates, for each thin-file salaried credit card applicant, the probability that the account reaches 90 or more days past due (delinquency bucket 4 or worse) at any month-end within 12 months of the approval date. It supports approve/decline decisions at a cut-off set by Credit Policy. The business aim is to reduce bad accounts at the current approval rate, or to increase approvals at the same risk, in a segment where bureau data is sparse and the current A-Score discriminates poorly.

The population is thin-file, salaried credit card applications, as defined by the population filters in spec 2.3 and the bureau file-type definitions in spec Appendix G. Thick-file and no-file applicants, staff and SME class codes and the other policy exclusions are out of scope (section Exclusion Rules).

**Business background.** The specification planned four data sources: the AECB credit bureau, FTS salary-transfer data, CASA deposit accounts and application-form data, with about 300 candidate features from automated feature engineering (spec 1.1). The candidate features actually received come from AECB and FTS only (section Data Received). The model is deployed as an API, so a points table is not required. For this reason a logistic regression scorecard (Model A) and LightGBM (Model C) were compared.

The specification recorded the following constraints and responses (spec 1.3):

* **Few bads in DEV ({{shared.counts.dev_bads}}).** Repeated cross-validation, stability selection, conservative model parameters and a final list of 10 to 20 features.
* **OOT covers 6 months only.** A supplementary back-test on the second half of 2024 (spec 5.3).
* **External shock from 2026-03.** OOT results are reported overall and by quarter (spec 5.4).
* **Training data contains approved applicants only.** A reject-inference assessment and disclosure of the limitation (spec Chapter 12).
* **Thin-file data has many missing values.** Missing and special values get their own bins; no imputation.
* **API deployment.** Reason codes, replay testing and a shadow run (spec Chapter 13).

## Model Inventory Information:

| Sr. No. | Item Type | Item Details: Model C with FTS | Item Details: Model C without FTS |
| --- | --- | --- | --- |
| 1 | Model ID | [TBC: model ID from the model inventory] | [TBC: model ID from the model inventory] |
| 2 | Model Materiality | [TBC: materiality rating] | [TBC: materiality rating] |
| 3 | Model Owner | Rehan Riaz Ahmad, Business Head - Cards, Cards Product | Rehan Riaz Ahmad, Business Head - Cards, Cards Product |
| 4 | Model Developer | Zheng Zhu | Zheng Zhu |
| 5 | Model Users | [TBC: model users; Credit Policy owns the cut-off] | [TBC: model users; Credit Policy owns the cut-off] |
| 6 | Model Validator | Girish Govinda Shenoy (validation contact) | Girish Govinda Shenoy (validation contact) |
| 7 | Modeling Data Owner | [TBC: data owner] | [TBC: data owner] |
| 8 | Model Management Committee | [TBC: committee name] | [TBC: committee name] |
| 9 | Model Usage Areas | Approve/decline decisions for thin-file salaried credit card applications | Approve/decline decisions for thin-file salaried credit card applications |
| 10 | Model Implementation | API deployment (spec 1.1); platform and timing [TBC: after SAS migration; owner; date] | API deployment (spec 1.1); platform and timing [TBC: after SAS migration; owner; date] |
| 11 | Model Performance Monitoring | Post-launch monitoring and review triggers as in spec Chapter 14; [TBC: monitoring owner and frequency] | Post-launch monitoring and review triggers as in spec Chapter 14; [TBC: monitoring owner and frequency] |
| 12 | Independent Validation | [TBC: validation scope and date] | [TBC: validation scope and date] |

The business sponsor is not yet named [TBC: business sponsor name and role].

## Key dates of Model Life-Cycle:

| Sr. No. | Model Life Cycle | Completion Date: Model C with FTS | Completion Date: Model C without FTS |
| --- | --- | --- | --- |
| 1 | Development (model lock in the registry) | {{fts_c.registry.locked_at}} | {{nofts_c.registry.locked_at}} |
| 2 | Pre Implementation Validation | [TBC: validation completion date] | [TBC: validation completion date] |
| 3 | Model Management Committee Approval | [TBC: approval date] | [TBC: approval date] |
| 4 | Implementation | [TBC: implementation date] | [TBC: implementation date] |
| 5 | Monitoring* | [TBC: first monitoring date] | [TBC: first monitoring date] |
| 6 | Periodic Independent Validation* | [TBC: date] | [TBC: date] |

Other recorded development milestones:

| Milestone | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Decision rules signed (registry sign-off) | {{fts_c.registry.signoff_signed_date}} | {{nofts_c.registry.signoff_signed_date}} |
| OOT evaluation run | {{fts_c.registry.oot_evaluation_run_time}} | {{nofts_c.registry.oot_evaluation_run_time}} |
| OOT evaluation status | {{fts_c.registry.oot_evaluation_status}} | {{nofts_c.registry.oot_evaluation_status}} |
| Model C override approved | {{fts_c.meta.override_approved_date}} | {{nofts_c.meta.override_approved_date}} |

The target definition was decided by the Policy Team on 2026-10-07. The population filters were agreed with Risk Analysis on 2026-10-13. The FTS removal request behind the variant without FTS was made on 2026-11-03 (Abhinav, card product team).

## Open items

* FTS approval for production use, and FTS availability at decision time. The decision owner is not named [TBC: decision owner]; the expected decision date is 2026-12-12.
* Target approval rate and cut-off (Credit Policy) [TBC].
* Deployment platform and timing after the SAS migration [TBC].
* Implementation plan [TBC].
* Fallback recorded in the human inputs: if FTS is not approved by go-live, or FTS data is not available at decision time, Model C without FTS is deployed and Model C with FTS is introduced later as a challenger. If no new model is approved, the current A-Score stays in use. If bureau data is unavailable, no score is produced and the application goes to manual review.

## TBC items

1. Model ID (inventory item 1).
2. Model materiality (item 2).
3. Model users (item 5).
4. Modelling data owner (item 7).
5. Model management committee (item 8).
6. Deployment platform, owner and date after the SAS migration (item 10).
7. Monitoring owner and frequency (item 11).
8. Independent validation scope and date (item 12).
9. Business sponsor name and role.
10. Validation, committee approval, implementation, monitoring and periodic validation dates (life-cycle items 2 to 6).
11. Decision owner for FTS approval.
12. Target approval rate and cut-off.
13. Implementation plan.
14. This section was drafted from `template_map.xlsx`, because `template_map_approved.xlsx` does not exist. Confirm that the agreed map is the approved one.

## Deviations

1. **Data sources.** The specification planned CASA and application-form features in addition to AECB and FTS (spec 1.1). The candidate features received come from AECB and FTS only. Reason: [TBC].
2. **Model without FTS.** The variant without FTS excludes all FTS candidate features. This is not part of the specification. Reason: FTS removal request (Abhinav, 2026-11-03, card product team).
3. **Model C documented instead of the rule-selected Model A.** The pre-registered decision rules selected Model A in both versions ({{fts_c.selection.rule_selected_model}} with FTS; {{nofts_c.selection.rule_selected_model}} without FTS). Model C is documented by approved override (basis {{fts_c.selection.documented_basis}} with FTS and {{nofts_c.selection.documented_basis}} without FTS; approved by {{fts_c.meta.override_approved_by}}). Reason (human inputs, Deviations): Model C beats Model A on OOT data in both versions and declines more bad applicants at the same approval rate. Model C fails rule R1 in both versions, because the lower 95% CI bound of its Gini gain over Model A is below the required 0.02. Model A is retained as the benchmark and fallback model.
4. **Template headings.** The template inventory fields Model ID, Model Materiality, Modeling Data Owner and Model Management Committee are not covered by the specification or the evidence. Reason: [TBC].
