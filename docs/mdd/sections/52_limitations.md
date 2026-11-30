## Modelling Assumptions , Limitations & Weaknesses

Unless a point names one model, it applies to both.

### Assumptions

* **Target.** BAD is 90+ days past due within 12 months; GOOD is never delinquent; 1 to 89 days past due is INDETERMINATE (Policy Team, 2026-10-07). The target is precomputed in the source table and was not recomputed.
* **PD definition.** The PD is P(Bad | Good or Bad, approved). It excludes Indeterminate accounts (spec 9.2).
* **Availability.** All model features are available at decision time, with the same definitions as in development [TBC: availability attestation per source].
* **Population.** The thin-file, salaried population and the filters agreed with Risk Analysis (2026-10-13) remain in force after launch.
* **Stability.** Relationships observed in 2022-07 to 2025-06 continue to hold, apart from the external shock from 2026-03, which is monitored separately.

### Limitations

1. **Short OOT.** OOT covers only the six months of H1 2025. The seasonality check relies on the supplementary back-test, whose test period was used in feature selection. No back-test results are yet in the evidence.
2. **OOT sample size.** OOT has {{shared.counts.oot_bads}} bads ({{shared.oot_counts.oot_good_bad_q1_bads}} in 2025Q1, {{shared.oot_counts.oot_good_bad_q2_bads}} in 2025Q2). It can detect only material cross-period decay (about 8 to 10 KS points or more).
3. **Shock overlap.** The performance windows of the last four OOT application months overlap the external shock that began in 2026-03.
4. **Not a deployment simulation.** OOT measures cross-period transfer on fixed historical data, not a true deployment simulation.
5. **Optimistic cross-validation.** Feature selection used all of DEV, so cross-validation scores are slightly optimistic. Conclusions rest on OOT.
6. **Approved population only.** The models represent the approved population only. The reject-inference work is a distribution comparison, not an inference of declined performance (section Reject Inference and Policy-Change Impact).
7. **Indeterminates excluded.** The PD excludes Indeterminate accounts.

### Weaknesses

1. **Small gain over the benchmark.** Model C's Gini gain over Model A is statistically above zero in both versions. The lower bound is below the pre-registered margin of 0.02, so Model C fails R1: lower bounds {{fts_c.oot_boot.c_a_dgini_ci_low_overall}} with FTS and {{nofts_c.oot_boot.c_a_dgini_ci_low_overall}} without FTS. Model C is documented through an approved override.
2. **Difference between the two versions.** The model with FTS has a small Gini advantage; the lower bound of its CI is close to zero (section Comparison of the two models).
3. **Pending approvals.** Without FTS, R4 (compliance approval of reason codes) is pending, and the OOT evaluation is {{nofts_c.registry.oot_evaluation_status}}. With FTS, production use depends on FTS approval, expected 2026-12-12.
4. **Data sources.** CASA and application-form features may be missing from the candidate set [TBC: confirm which planned sources were not available]. The AECB score is excluded by policy (Abhinav, 2026-10: “the score is a blackbox to us and it may change”).
5. **Grey-box model.** Model C is a tree ensemble with no closed-form equation. It is explained through monotone constraints, feature importance and TreeSHAP reason codes.
6. **Calibration.** OOT calibration-in-the-large is {{fts_c.calibration.citl_overall}} with FTS and {{nofts_c.calibration.citl_overall}} without FTS. The 2025Q2 calibration slope is below 1 in both versions ({{fts_c.calibration.cal_slope_q2}} and {{nofts_c.calibration.cal_slope_q2}}), so PDs in that quarter are more spread out than the observed bad rates. No central tendency target has been set.
7. **Extrapolation on declined applicants.** For Model C, the share of declined applicants with at least one feature outside the approved range is {{fts_c.ri.extrapolation_fts_c_share_of_declined_with_1_feature_out_of_approved_range_sparse_bin}} with FTS and {{fts_c.ri.extrapolation_nofts_c_share_of_declined_with_1_feature_out_of_approved_range_sparse_bin}} without FTS.
8. **Reproducibility records.** The registries record the git commit as {{fts_c.registry.git_commit}} (with FTS) and {{nofts_c.registry.git_commit}} (without FTS). The code state at lock time cannot be identified from the registry alone (section Governance and version control).

The OOT diagnosis was not triggered in either version ({{fts_c.oot_summary.diagnosis_triggered}} with FTS, {{nofts_c.oot_summary.diagnosis_triggered}} without FTS). Spec 8.5 lists the actions to take if it is. Diagnosis tables and evidence gaps per model: evidence workbooks, sheets `oot_diagnosis` and `gaps`.

## TBC items

1. Availability-at-decision attestation per source.
2. Planned data sources that were not available (CASA, application form).

## Deviations

1. **Superseded OOT bad count in spec 15.1.** Spec 15.1 quotes an OOT bad count that differs from the observed {{shared.counts.oot_bads}}. Reason: [TBC; spec text not updated].
2. **Back-test not available.** Limitation 1 relies on it. Reason: [TBC].
