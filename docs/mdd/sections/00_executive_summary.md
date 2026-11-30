# Executive Summary

This document describes two credit card application scorecards for thin-file salaried applicants. Both estimate the probability that an approved account reaches 90 or more days past due within 12 months. Both are monotonic LightGBM models (Model C), built with the same population, target, sample windows, selection funnel, tuning procedure and decision rules.

The two models differ only in their candidate features. {{fts_c.meta.label}} uses AECB bureau features and FTS salary-transfer features. {{nofts_c.meta.label}} excludes the FTS features, following the FTS removal request (Abhinav, 2026-11-03).

Neither model has been approved for deployment. Which one is proposed depends on whether FTS data is approved for production use and available at decision time (decision expected 2026-12-12).

## Purpose and use

The models are intended to support approve/decline decisions for thin-file salaried applicants, where bureau data is sparse and the current A-Score discriminates poorly. Credit Policy will set the cut-off; the target approval rate is not yet set (human inputs).

## Data and sample

One source table supplied the features and the precomputed target ({{fts_c.registry.data_raw_snapshot_table_config_data_current}}). The policy and scope filters were applied in a fixed order ({{figure:waterfall}}).

| Sample | Applications | GOOD + BAD records | Bads | Bad rate |
| --- | --- | --- | --- | --- |
| Development (DEV) | 2022-07 to 2024-12 | {{shared.counts.dev_records}} | {{shared.counts.dev_bads}} | {{shared.counts.dev_bad_rate}} |
| Out-of-time (OOT) | 2025-01 to 2025-06 | {{shared.counts.oot_records}} | {{shared.counts.oot_bads}} | {{shared.counts.oot_bad_rate}} |

Indeterminate accounts (1 to 89 days past due) and immature accounts were excluded from all label-based work, so the PD excludes indeterminate accounts. The DEV bad rate fell from {{shared.counts.dev_early_bad_rate}} in early DEV to {{shared.counts.dev_late_bad_rate}} in late DEV; this difference is not yet explained (section Reject Inference and Policy-Change Impact).

## Feature selection

Both models started from the same {{fts_c.funnel.all_l0_features_in}} candidates and passed through the six-layer selection funnel ({{figure:funnel_counts}}). Without FTS, the {{nofts_c.l0.source_excluded_by_scope}} FTS candidates were excluded by scope at L0.

| Funnel | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Candidates (L0) | {{fts_c.funnel.all_l0_features_in}} | {{nofts_c.funnel.all_l0_features_in}} |
| Features selected (L5) | {{fts_c.funnel.all_l5_features_out}} | {{nofts_c.funnel.all_l5_features_out}} |

## Results on OOT

Both models were locked in their registries before the OOT labels were read ({{fts_c.registry.locked_at}} with FTS, {{nofts_c.registry.locked_at}} without FTS).

| Measure (OOT) | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Gini (95% CI) | {{fts_c.oot.gini_overall}} [{{fts_c.oot.gini_ci_low_overall}}, {{fts_c.oot.gini_ci_high_overall}}] | {{nofts_c.oot.gini_overall}} [{{nofts_c.oot.gini_ci_low_overall}}, {{nofts_c.oot.gini_ci_high_overall}}] |
| KS | {{fts_c.oot.ks_overall}} | {{nofts_c.oot.ks_overall}} |
| Gini of the logistic scorecard benchmark (Model A) | {{fts_c.oot.model_a_gini_overall}} | {{nofts_c.oot.model_a_gini_overall}} |
| Gini gain over Model A (95% CI) | {{fts_c.oot_boot.c_a_dgini_mean_overall}} [{{fts_c.oot_boot.c_a_dgini_ci_low_overall}}, {{fts_c.oot_boot.c_a_dgini_ci_high_overall}}] | {{nofts_c.oot_boot.c_a_dgini_mean_overall}} [{{nofts_c.oot_boot.c_a_dgini_ci_low_overall}}, {{nofts_c.oot_boot.c_a_dgini_ci_high_overall}}] |
| Gini gain over the current A-Score, common sample (95% CI) | {{fts_c.benchmark_delta.vs_a_score_dgini_delta_observed_all}} [{{fts_c.benchmark_delta.vs_a_score_dgini_ci_low_all}}, {{fts_c.benchmark_delta.vs_a_score_dgini_ci_high_all}}] | {{nofts_c.benchmark_delta.vs_a_score_dgini_delta_observed_all}} [{{nofts_c.benchmark_delta.vs_a_score_dgini_ci_low_all}}, {{nofts_c.benchmark_delta.vs_a_score_dgini_ci_high_all}}] |
| Gini gain over AECB_SCORE (reference only), common sample (95% CI) | {{fts_c.benchmark_delta.vs_aecb_score_dgini_delta_observed_all}} [{{fts_c.benchmark_delta.vs_aecb_score_dgini_ci_low_all}}, {{fts_c.benchmark_delta.vs_aecb_score_dgini_ci_high_all}}] | {{nofts_c.benchmark_delta.vs_aecb_score_dgini_delta_observed_all}} [{{nofts_c.benchmark_delta.vs_aecb_score_dgini_ci_low_all}}, {{nofts_c.benchmark_delta.vs_aecb_score_dgini_ci_high_all}}] |
| Calibrated log loss | {{fts_c.calibration.log_loss_overall}} | {{nofts_c.calibration.log_loss_overall}} |
| Calibration-in-the-large | {{fts_c.calibration.citl_overall}} | {{nofts_c.calibration.citl_overall}} |
| Calibration slope, 2025Q2 | {{fts_c.calibration.cal_slope_q2}} | {{nofts_c.calibration.cal_slope_q2}} |
| Score PSI, OOT vs DEV | {{fts_c.score_psi.score_psi_overall}} | {{nofts_c.score_psi.score_psi_overall}} |
| Rule R1 (Gini gain over Model A) | {{fts_c.rules.c_r1_result}} | {{nofts_c.rules.c_r1_result}} |
| Rule R4 (reason-code approval) | {{fts_c.rules.c_r4_result}} | {{nofts_c.rules.c_r4_result}} |
| OOT evaluation status | {{fts_c.registry.oot_evaluation_status}} | {{nofts_c.registry.oot_evaluation_status}} |

Both models rank-order risk better than the current A-Score and than the AECB bureau score on the common OOT sample; in both, the confidence intervals of the gains exclude zero (section Model Performance).

Both models also improve on Model A, and the confidence interval of that gain is above zero. However, its lower bound is below the 0.02 margin required by rule R1, so both fail R1.

In 2025Q2 the calibration slope is below 1 in both models, so the PDs are more spread out than the observed bad rates in that quarter. No central tendency adjustment has been applied, because no target has been set.

## Comparison of the two models

On the common sample, the Gini of Model C with FTS is higher than that of Model C without FTS by {{diff.benchmark_delta.fts_c_vs_nofts_c_dgini_delta_observed_all}} (95% CI [{{diff.benchmark_delta.fts_c_vs_nofts_c_dgini_ci_low_all}}, {{diff.benchmark_delta.fts_c_vs_nofts_c_dgini_ci_high_all}}]). The AUC gain is also above zero. The KS difference is not statistically distinguishable from zero.

## Model choice

The pre-registered decision rules selected Model A in both versions ({{fts_c.selection.rule_selected_model}} with FTS, {{nofts_c.selection.rule_selected_model}} without FTS), because Model C failed R1. Model C is documented through an approved override (approved by {{fts_c.meta.override_approved_by}}, {{fts_c.meta.override_approved_date}}).

The recorded reason is that Model C beats Model A on OOT in both versions (override reason recorded in the registry: more net bads avoided). Model A is retained as the benchmark and fallback.

Without FTS, rule R4 is pending compliance approval of the reason codes, so that evaluation remains provisional. If R4 fails, the recorded fallback is {{nofts_c.oot_summary.fallback_if_pending_r4_fails}}.

The developer's recommendation depends on FTS (human inputs):

* If FTS is approved and available at decision time, Model C with FTS is deployed.
* If not, Model C without FTS is deployed, and Model C with FTS follows later as a challenger.
* If no new model is approved, the current A-Score stays in use.

## Reject inference

The reject-inference work is a distribution comparison of declined applicants; it gives no estimate of their performance. Declined applicants are concentrated in the highest-PD DEV score decile.

For Model C, the share of declined applicants with at least one feature outside the approved range is {{fts_c.ri.extrapolation_fts_c_share_of_declined_with_1_feature_out_of_approved_range_sparse_bin}} with FTS and {{fts_c.ri.extrapolation_nofts_c_share_of_declined_with_1_feature_out_of_approved_range_sparse_bin}} without FTS. The models therefore represent the approved population only. They must be reassessed if approval policy is relaxed.

## Governance

The registries hold the locked models, the decision rules and the pinned library versions. The git commit is recorded as {{fts_c.registry.git_commit}} (with FTS) and {{nofts_c.registry.git_commit}} (without FTS), so the code state at lock time cannot be identified from the registry alone. The model owner recorded in the sign-off file differs from the model owner in the human inputs (section Governance and version control).

## Limitations

* OOT covers only six months (H1 2025). The seasonality check relies on a supplementary back-test whose test period was used in feature selection, and no back-test results are yet in the evidence.
* With {{shared.counts.oot_bads}} OOT bads, only material cross-period decay (about 8 to 10 KS points or more) can be detected.
* The performance windows of the last four OOT application months overlap the external shock that began in 2026-03.
* OOT measures cross-period transfer on fixed historical data; it is not a true deployment simulation.
* Feature selection used all of DEV, so cross-validation scores are slightly optimistic; conclusions rest on OOT.
* The models represent the approved population only.
* The PD excludes indeterminate accounts.
* The gains of Model C over Model A, and of the model with FTS over the model without FTS, are small relative to their uncertainty.

## Open items

* FTS approval for production use (decision expected 2026-12-12); the decision owner is not named.
* Target approval rate and cut-off (Credit Policy).
* Compliance approval of the reason codes for Model C without FTS (rule R4).
* Central tendency target.
* Deployment platform and timing after the SAS migration; the implementation plan; the full-data refit, replay test and shadow run.
* Monitoring owner and reporting.
* Supplementary back-test, policy-change overlay, and the explanation of the early vs late DEV bad-rate difference.

## TBC items

1. Placement of this summary: the template has no Executive Summary heading [TBC: confirm placement before INTRODUCTION].
2. The document was drafted from `template_map.xlsx`, because `template_map_approved.xlsx` does not exist [TBC: confirm that the agreed map is the approved map].
3. Target approval rate and cut-off (Credit Policy).
4. Supplementary back-test results.
5. Owner of the FTS approval decision.
6. Explanation of the early vs late DEV bad-rate difference.

## Deviations

The main deviations from the specification, recorded in detail in the sections listed:

1. **Model C documented instead of the rule-selected Model A.** Reason: approved override (human inputs, Deviations; approved by {{nofts_c.meta.override_approved_by}}, {{nofts_c.meta.override_approved_date}}). Sections Challenger Models and Rationale.
2. **Second model without FTS.** The specification has one model. Reason: FTS removal request (Abhinav, 2026-11-03, card product team).
3. **Data sources.** The planned CASA and application-form features do not appear in the candidate set; a single pre-joined source table was used, and the file type was taken from a precomputed column. Reason: [TBC]. Sections DATA OVERVIEW and Variable creation.
4. **Supplementary back-test not reported** (spec 5.3, 8.4). Reason: [TBC].
5. **Analyses not in the evidence:** vintage curves, missing-rate matrix by quarter, policy-change overlay, and the explanation of the bad-rate change (spec 1.2, 4.1, 12.3). Reason: [TBC].
6. **Central tendency adjustment not applied, and no Model C score-mapping evidence.** Reason: no target set in the human inputs; production refit not done; [TBC] for the score mapping. Section Scaling.
7. **No cut-off proposed** (spec 8.2). Reason: target approval rate not set by Credit Policy.
8. **Different reject-inference runs for the two versions.** Reason: [TBC].
9. **Code version not traceable to a git commit, and sign-off model owner differs from the human inputs** (spec 7.7). Reason: [TBC].
10. **Superseded counts and rates quoted in the specification** (spec 5.2, 5.3, 7.1, 9.1, 9.2, 12.3, 15.1). The observed values are used throughout. Reason: [TBC; spec text not updated].
11. **Template structure.** The template has no Dev/Val hold-out, Ultra-OOT or validation columns, and no logistic coefficient table applies to LightGBM. Sections were added for the FTS comparison, implementation, monitoring and governance. Reason: spec 5.2 sample design and the requested batches.
12. **Implementation and monitoring not yet carried out** (spec 10, 13, 14). Reason: open items in the human inputs.
13. **Executive summary added** although the template has no such heading. Reason: requested.
14. **Cut-off analysis and Model B omitted from version 0.2.** The cut-off analysis section and the Model B (EBM) challenger results are not reported in this document; they remain in the evidence workbooks (sheets `cut_*`, `mod_B_shortlist`, `mod_B_shape_check`, `oot_rules_R1_R4`). Reason: model owner's request for version 0.2.
