## Model Performance

Performance was measured on the OOT window (applications 2025-01 to 2025-06), after both models were locked (spec 7.7, 8.2). OOT holds {{shared.counts.oot_records}} GOOD + BAD accounts with {{shared.counts.oot_bads}} bads. Results are reported overall and by quarter: 2025Q1 has {{shared.oot_counts.oot_good_bad_q1_bads}} bads and 2025Q2 has {{shared.oot_counts.oot_good_bad_q2_bads}}. DEV figures are out-of-fold results from cross-validation, not in-sample fits. Confidence intervals come from 2,000 stratified bootstrap resamples (spec 8.2).

The performance windows of the later OOT application months overlap the external shock that began in 2026-03 (spec 5.4, 15.1). Results for those months may therefore be affected by the shock.

This section shows the main tables only. All detailed tables are in the evidence workbooks, referred to below by sheet name:

* Model C without FTS: `/Volumes/mis_automation/datascience_pbg/pbg_cc_ascore/output/v1.0.1_nofts/reports/mdd/evidence/mdd_evidence_nofts_c.xlsx`
* Model C with FTS: `/Volumes/mis_automation/datascience_pbg/pbg_cc_ascore/output/v1.0.1_nofts/reports/mdd/evidence/mdd_evidence_fts_c.xlsx`

### Model Metrics

| KPI | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| DEV OOF AUC | {{fts_c.dev_oof.auc}} | {{nofts_c.dev_oof.auc}} |
| DEV OOF Gini | {{fts_c.dev_oof.gini}} | {{nofts_c.dev_oof.gini}} |
| DEV OOF KS | {{fts_c.dev_oof.ks}} | {{nofts_c.dev_oof.ks}} |
| OOT AUC (95% CI) | {{fts_c.oot.auc_overall}} [{{fts_c.oot.auc_ci_low_overall}}, {{fts_c.oot.auc_ci_high_overall}}] | {{nofts_c.oot.auc_overall}} [{{nofts_c.oot.auc_ci_low_overall}}, {{nofts_c.oot.auc_ci_high_overall}}] |
| OOT Gini (95% CI) | {{fts_c.oot.gini_overall}} [{{fts_c.oot.gini_ci_low_overall}}, {{fts_c.oot.gini_ci_high_overall}}] | {{nofts_c.oot.gini_overall}} [{{nofts_c.oot.gini_ci_low_overall}}, {{nofts_c.oot.gini_ci_high_overall}}] |
| OOT KS (95% CI) | {{fts_c.oot.ks_overall}} [{{fts_c.oot.ks_ci_low_overall}}, {{fts_c.oot.ks_ci_high_overall}}] | {{nofts_c.oot.ks_overall}} [{{nofts_c.oot.ks_ci_low_overall}}, {{nofts_c.oot.ks_ci_high_overall}}] |
| DEV to OOT Gini decay | {{fts_c.oot.gini_decay_overall}} | {{nofts_c.oot.gini_decay_overall}} |
| DEV to OOT KS decay | {{fts_c.oot.ks_decay_overall}} | {{nofts_c.oot.ks_decay_overall}} |
| OOT Gini 2025Q1 / 2025Q2 | {{fts_c.oot.gini_q1}} / {{fts_c.oot.gini_q2}} | {{nofts_c.oot.gini_q1}} / {{nofts_c.oot.gini_q2}} |
| OOT KS 2025Q1 / 2025Q2 | {{fts_c.oot.ks_q1}} / {{fts_c.oot.ks_q2}} | {{nofts_c.oot.ks_q1}} / {{nofts_c.oot.ks_q2}} |
| T-fold AUC mean (std) | {{fts_c.tfold.t_auc_mean}} ({{fts_c.tfold.t_auc_std}}) | {{nofts_c.tfold.t_auc_mean}} ({{nofts_c.tfold.t_auc_std}}) |

Full OOT metrics: sheet `oot_metrics`; DEV out-of-fold metrics: sheets `mod_oof_metrics` and `mod_oof_fold_metrics`.

Both models lost little discrimination from DEV to OOT. Both had lower Gini and KS in 2025Q2 than in 2025Q1. This is consistent with the shock overlap and the small quarterly bad counts, but it cannot be attributed to either with this sample.

### Comparison with the current A-Score and the AECB score

Both LightGBM models were compared with the current decision score (A_SCORE) and the AECB bureau score (AECB_SCORE) on the common OOT sample: the GOOD + BAD records with all scores available ({{shared.benchmark.a_score_common_all_n}} records, {{shared.benchmark.a_score_common_all_n_bad}} bads). AECB_SCORE is shown for reference only: in OOT it is the pre-upgrade bureau score version, and it is not a model input.

| Score (common OOT sample) | AUC (95% CI) | Gini (95% CI) | KS (95% CI) | Top 10% / 20% bad capture |
| --- | --- | --- | --- | --- |
| Model C with FTS (LightGBM) | {{fts_c.benchmark.common_all_auc}} [{{fts_c.benchmark.common_all_auc_ci_low}}, {{fts_c.benchmark.common_all_auc_ci_high}}] | {{fts_c.benchmark.common_all_gini}} [{{fts_c.benchmark.common_all_gini_ci_low}}, {{fts_c.benchmark.common_all_gini_ci_high}}] | {{fts_c.benchmark.common_all_ks}} [{{fts_c.benchmark.common_all_ks_ci_low}}, {{fts_c.benchmark.common_all_ks_ci_high}}] | {{fts_c.benchmark.common_all_top10_capture}} / {{fts_c.benchmark.common_all_top20_capture}} |
| Model C without FTS (LightGBM) | {{nofts_c.benchmark.common_all_auc}} [{{nofts_c.benchmark.common_all_auc_ci_low}}, {{nofts_c.benchmark.common_all_auc_ci_high}}] | {{nofts_c.benchmark.common_all_gini}} [{{nofts_c.benchmark.common_all_gini_ci_low}}, {{nofts_c.benchmark.common_all_gini_ci_high}}] | {{nofts_c.benchmark.common_all_ks}} [{{nofts_c.benchmark.common_all_ks_ci_low}}, {{nofts_c.benchmark.common_all_ks_ci_high}}] | {{nofts_c.benchmark.common_all_top10_capture}} / {{nofts_c.benchmark.common_all_top20_capture}} |
| A_SCORE (current decision score) | {{shared.benchmark.a_score_common_all_auc}} [{{shared.benchmark.a_score_common_all_auc_ci_low}}, {{shared.benchmark.a_score_common_all_auc_ci_high}}] | {{shared.benchmark.a_score_common_all_gini}} [{{shared.benchmark.a_score_common_all_gini_ci_low}}, {{shared.benchmark.a_score_common_all_gini_ci_high}}] | {{shared.benchmark.a_score_common_all_ks}} [{{shared.benchmark.a_score_common_all_ks_ci_low}}, {{shared.benchmark.a_score_common_all_ks_ci_high}}] | {{shared.benchmark.a_score_common_all_top10_capture}} / {{shared.benchmark.a_score_common_all_top20_capture}} |
| AECB_SCORE (reference only) | {{shared.benchmark.aecb_score_common_all_auc}} [{{shared.benchmark.aecb_score_common_all_auc_ci_low}}, {{shared.benchmark.aecb_score_common_all_auc_ci_high}}] | {{shared.benchmark.aecb_score_common_all_gini}} [{{shared.benchmark.aecb_score_common_all_gini_ci_low}}, {{shared.benchmark.aecb_score_common_all_gini_ci_high}}] | {{shared.benchmark.aecb_score_common_all_ks}} [{{shared.benchmark.aecb_score_common_all_ks_ci_low}}, {{shared.benchmark.aecb_score_common_all_ks_ci_high}}] | {{shared.benchmark.aecb_score_common_all_top10_capture}} / {{shared.benchmark.aecb_score_common_all_top20_capture}} |

Gains of each LightGBM model over the two scores, from a paired stratified bootstrap (2,000 resamples, all scores on the same resampled records):

| Gain (common OOT sample) | Model C with FTS (95% CI) | Model C without FTS (95% CI) |
| --- | --- | --- |
| Gini gain over A_SCORE | {{fts_c.benchmark_delta.vs_a_score_dgini_delta_observed_all}} [{{fts_c.benchmark_delta.vs_a_score_dgini_ci_low_all}}, {{fts_c.benchmark_delta.vs_a_score_dgini_ci_high_all}}] | {{nofts_c.benchmark_delta.vs_a_score_dgini_delta_observed_all}} [{{nofts_c.benchmark_delta.vs_a_score_dgini_ci_low_all}}, {{nofts_c.benchmark_delta.vs_a_score_dgini_ci_high_all}}] |
| KS gain over A_SCORE | {{fts_c.benchmark_delta.vs_a_score_dks_delta_observed_all}} [{{fts_c.benchmark_delta.vs_a_score_dks_ci_low_all}}, {{fts_c.benchmark_delta.vs_a_score_dks_ci_high_all}}] | {{nofts_c.benchmark_delta.vs_a_score_dks_delta_observed_all}} [{{nofts_c.benchmark_delta.vs_a_score_dks_ci_low_all}}, {{nofts_c.benchmark_delta.vs_a_score_dks_ci_high_all}}] |
| Gini gain over AECB_SCORE | {{fts_c.benchmark_delta.vs_aecb_score_dgini_delta_observed_all}} [{{fts_c.benchmark_delta.vs_aecb_score_dgini_ci_low_all}}, {{fts_c.benchmark_delta.vs_aecb_score_dgini_ci_high_all}}] | {{nofts_c.benchmark_delta.vs_aecb_score_dgini_delta_observed_all}} [{{nofts_c.benchmark_delta.vs_aecb_score_dgini_ci_low_all}}, {{nofts_c.benchmark_delta.vs_aecb_score_dgini_ci_high_all}}] |
| KS gain over AECB_SCORE | {{fts_c.benchmark_delta.vs_aecb_score_dks_delta_observed_all}} [{{fts_c.benchmark_delta.vs_aecb_score_dks_ci_low_all}}, {{fts_c.benchmark_delta.vs_aecb_score_dks_ci_high_all}}] | {{nofts_c.benchmark_delta.vs_aecb_score_dks_delta_observed_all}} [{{nofts_c.benchmark_delta.vs_aecb_score_dks_ci_low_all}}, {{nofts_c.benchmark_delta.vs_aecb_score_dks_ci_high_all}}] |

Overall, both LightGBM models discriminate better than A_SCORE and AECB_SCORE, and every confidence interval of the Gini and KS gains lies above zero. By quarter, the KS gain over AECB_SCORE in 2025Q1 is not statistically distinguishable from zero for either model. Results by quarter, AUC gains, deciles, capture rates, rank correlations, segments and the ROC and capture curves are in sheets `benchmark_step1_discrimination` to `benchmark_step6_capture_curve`.

### Risk tranches

Tranche cut-points are the DEV score deciles, applied unchanged to OOT; a quintile version is also reported (spec 8.2). OOT bad rate by tranche: {{figure:oot_band_bad_rates}}. Tranche tables: sheet `oot_bands` (deciles in `oot_decile_csv`).

| Rank-ordering and stability | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Deciles monotonic, overall (reversals) | {{fts_c.band_monotonic.decile_overall_monotonic}} ({{fts_c.band_monotonic.decile_overall_n_reversals}}) | {{nofts_c.band_monotonic.decile_overall_monotonic}} ({{nofts_c.band_monotonic.decile_overall_n_reversals}}) |
| Deciles monotonic, 2025Q1 (reversals) | {{fts_c.band_monotonic.decile_q1_monotonic}} ({{fts_c.band_monotonic.decile_q1_n_reversals}}) | {{nofts_c.band_monotonic.decile_q1_monotonic}} ({{nofts_c.band_monotonic.decile_q1_n_reversals}}) |
| Deciles monotonic, 2025Q2 (reversals) | {{fts_c.band_monotonic.decile_q2_monotonic}} ({{fts_c.band_monotonic.decile_q2_n_reversals}}) | {{nofts_c.band_monotonic.decile_q2_monotonic}} ({{nofts_c.band_monotonic.decile_q2_n_reversals}}) |
| Quintiles monotonic, overall (reversals) | {{fts_c.band_monotonic.quintile_overall_monotonic}} ({{fts_c.band_monotonic.quintile_overall_n_reversals}}) | {{nofts_c.band_monotonic.quintile_overall_monotonic}} ({{nofts_c.band_monotonic.quintile_overall_n_reversals}}) |
| Quintiles monotonic, 2025Q1 (reversals) | {{fts_c.band_monotonic.quintile_q1_monotonic}} ({{fts_c.band_monotonic.quintile_q1_n_reversals}}) | {{nofts_c.band_monotonic.quintile_q1_monotonic}} ({{nofts_c.band_monotonic.quintile_q1_n_reversals}}) |
| Quintiles monotonic, 2025Q2 (reversals) | {{fts_c.band_monotonic.quintile_q2_monotonic}} ({{fts_c.band_monotonic.quintile_q2_n_reversals}}) | {{nofts_c.band_monotonic.quintile_q2_monotonic}} ({{nofts_c.band_monotonic.quintile_q2_n_reversals}}) |
| Top 10% bad capture | {{fts_c.oot.top10_capture_overall}} | {{nofts_c.oot.top10_capture_overall}} |
| Top 20% bad capture | {{fts_c.oot.top20_capture_overall}} | {{nofts_c.oot.top20_capture_overall}} |
| Score PSI, OOT vs DEV (overall) | {{fts_c.score_psi.score_psi_overall}} | {{nofts_c.score_psi.score_psi_overall}} |
| Score PSI 2025Q1 / 2025Q2 | {{fts_c.score_psi.score_psi_q1}} / {{fts_c.score_psi.score_psi_q2}} | {{nofts_c.score_psi.score_psi_q1}} / {{nofts_c.score_psi.score_psi_q2}} |

Monotonicity checks by band: sheet `oot_band_monotonic`. Score PSI: sheet `oot_score_psi`.

With {{shared.counts.oot_bads}} OOT bads spread over ten deciles, and fewer in each quarter, sampling noise can be expected to cause some reversals between adjacent deciles. Quintile results are the more reliable rank-ordering check at this sample size. Score PSI is far below the 0.10 green limit for both models.

DEV bad rates and bad capture rates by tranche are not in the evidence [TBC: DEV bad rate and DEV bad capture rate by tranche].

### Model Results KPI’s:

**Primary metrics (discrimination and calibration on OOT)**

| KPI | Description | Model C with FTS | Model C without FTS | RAG status |
| --- | --- | --- | --- | --- |
| Gini | 2 × AUC − 1 | {{fts_c.oot.gini_overall}} | {{nofts_c.oot.gini_overall}} | [TBC] |
| KS | max(TPR − FPR) | {{fts_c.oot.ks_overall}} | {{nofts_c.oot.ks_overall}} | [TBC] |
| Calibration-in-the-large | Mean PD − actual bad rate | {{fts_c.calibration.citl_overall}} | {{nofts_c.calibration.citl_overall}} | [TBC] |
| Calibration slope | Logistic regression of outcome on logit(PD) | {{fts_c.calibration.cal_slope_overall}} | {{nofts_c.calibration.cal_slope_overall}} | [TBC] |

**Secondary metrics.** Mean calibrated PD {{fts_c.calibration.mean_pd_overall}} vs OOT bad rate {{fts_c.calibration.bad_rate_overall}} with FTS, and {{nofts_c.calibration.mean_pd_overall}} vs {{nofts_c.calibration.bad_rate_overall}} without FTS. Brier score {{fts_c.calibration.brier_overall}} with FTS and {{nofts_c.calibration.brier_overall}} without FTS; calibrated log loss {{fts_c.calibration.log_loss_overall}} and {{nofts_c.calibration.log_loss_overall}}. Calibration slope 2025Q1 / 2025Q2: {{fts_c.calibration.cal_slope_q1}} / {{fts_c.calibration.cal_slope_q2}} with FTS and {{nofts_c.calibration.cal_slope_q1}} / {{nofts_c.calibration.cal_slope_q2}} without FTS.

Calibration by decile, both models: {{figure:calibration}}. Tables: sheets `oot_calibration` and `oot_calibration_by_decile`.

With FTS, the mean calibrated PD matches the OOT bad rate closely. Without FTS, the model over-predicts the OOT bad rate slightly (positive CITL). In both models the 2025Q2 calibration slope is below 1, so predictions are somewhat too spread out in that quarter. The central tendency adjustment planned before launch (section Scaling) changes the PD level but not the slope.

ROC and capture curves are available as data on the common benchmark sample (sheets `benchmark_step6_roc_curve` and `benchmark_step6_capture_curve`). The charts are not among the document figures [TBC: ROC, KS and lift charts]. RAG thresholds are not defined in the specification [TBC: RAG thresholds for primary and secondary KPIs].

### Back-test (seasonality)

The plan includes a supplementary back-test of Models A and C covering a full seasonal cycle (spec 5.3, 8.4). It is supporting evidence of seasonal robustness only and does not enter the decision rules. Its test period was used in feature selection, so it is not independent (spec 15.1).

No back-test results are in the evidence. The back-test has not been reported [TBC: back-test results (discrimination and rank-ordering, per spec 8.2) for both models].

Without it, the seasonal robustness of both models rests on the six-month OOT window only. The 2025Q1 and 2025Q2 split gives limited evidence on seasonality.

## TBC items

1. DEV bad rate and DEV bad capture rate by tranche.
2. ROC, KS and lift charts.
3. RAG thresholds for primary and secondary KPIs.
4. Back-test results for both models.

## Deviations

1. **Back-test not reported.** Planned in spec 5.3 and 8.4. Reason: [TBC].
2. **No Ultra-OOT and no validation columns.** The template expects them. Reason: spec 5.2 sample design.
