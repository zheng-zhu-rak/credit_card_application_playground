## Challenger Models

In each version the documented challenger is compared with the benchmark, both built on the same pool and folds (spec 7.1):

* **Model A** (benchmark): OptBinning, WoE and logistic regression, on the L5 features;
* **Model C** (challenger): monotonic LightGBM.

The decision rules and their thresholds were written to the model registry and signed before OOT was read (spec 8.1). A challenger is better than the benchmark only if it passes all four rules:

| Rule | Requirement | Threshold |
| --- | --- | --- |
| R1 Discrimination | Lower bound of the 95% CI of the OOT Gini gain over A | {{fts_c.oot_summary.threshold_r1_gini_lift_lower}} |
| R2 Calibration | Calibrated OOT log loss at most A's | Point estimate |
| R3 Time stability | T-fold AUC std at most 1.5 × A's; KS drop from 2025Q1 to 2025Q2 at most A's drop + 0.03 | As stated |
| R4 Explainability | Reason codes approved by compliance | Pass / fail |

Requiring the lower bound of the Gini gain to exceed 0.02, rather than 0, gives extra protection against multiple comparisons.

Gini differences come from a paired, stratified bootstrap: 2,000 resamples, seed 42, with both models scored on the same resampled customers (spec 8.3). DeLong tests on AUC were run as a cross-check.

### Performance on OOT

| OOT (overall) | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Model A Gini (95% CI) | {{fts_c.oot.model_a_gini_overall}} [{{fts_c.oot.model_a_gini_ci_low_overall}}, {{fts_c.oot.model_a_gini_ci_high_overall}}] | {{nofts_c.oot.model_a_gini_overall}} [{{nofts_c.oot.model_a_gini_ci_low_overall}}, {{nofts_c.oot.model_a_gini_ci_high_overall}}] |
| Model C Gini (95% CI) | {{fts_c.oot.gini_overall}} [{{fts_c.oot.gini_ci_low_overall}}, {{fts_c.oot.gini_ci_high_overall}}] | {{nofts_c.oot.gini_overall}} [{{nofts_c.oot.gini_ci_low_overall}}, {{nofts_c.oot.gini_ci_high_overall}}] |
| Model A / C KS | {{fts_c.oot.model_a_ks_overall}} / {{fts_c.oot.ks_overall}} | {{nofts_c.oot.model_a_ks_overall}} / {{nofts_c.oot.ks_overall}} |
| Gini gain C − A (95% CI) | {{fts_c.oot_boot.c_a_dgini_mean_overall}} [{{fts_c.oot_boot.c_a_dgini_ci_low_overall}}, {{fts_c.oot_boot.c_a_dgini_ci_high_overall}}] | {{nofts_c.oot_boot.c_a_dgini_mean_overall}} [{{nofts_c.oot_boot.c_a_dgini_ci_low_overall}}, {{nofts_c.oot_boot.c_a_dgini_ci_high_overall}}] |
| P(gain C − A ≤ 0) | {{fts_c.oot_boot.c_a_dgini_p_le_0_overall}} | {{nofts_c.oot_boot.c_a_dgini_p_le_0_overall}} |
| DeLong p-value, C vs A (AUC) | {{fts_c.oot_delong.c_a_p_two_sided_overall}} | {{nofts_c.oot_delong.c_a_p_two_sided_overall}} |
| DeLong agrees with bootstrap, C vs A | {{fts_c.oot_delong.c_a_agree_sign_of_lower_bound_overall}} | {{nofts_c.oot_delong.c_a_agree_sign_of_lower_bound_overall}} |

Results by quarter are in the evidence workbooks, sheets `oot_paired_bootstrap` and `oot_delong` (see section Model Performance for the workbook paths).

In both versions, Model C has a higher OOT Gini than Model A, and the 95% CI of the gain lies above zero. The gain is small, and the lower bound is below the R1 threshold. The DeLong tests agree with the bootstrap on the sign of the lower bound, overall and in each quarter.

### Decision rule results

| Rule, Model C | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| R1 | {{fts_c.rules.c_r1_result}}: {{fts_c.rules.c_r1_reason}} | {{nofts_c.rules.c_r1_result}}: {{nofts_c.rules.c_r1_reason}} |
| R2 | {{fts_c.rules.c_r2_result}}: {{fts_c.rules.c_r2_reason}} | {{nofts_c.rules.c_r2_result}}: {{nofts_c.rules.c_r2_reason}} |
| R3 | {{fts_c.rules.c_r3_result}}: {{fts_c.rules.c_r3_reason}} | {{nofts_c.rules.c_r3_result}}: {{nofts_c.rules.c_r3_reason}} |
| R4 | {{fts_c.rules.c_r4_result}}: {{fts_c.rules.c_r4_reason}} | {{nofts_c.rules.c_r4_result}}: {{nofts_c.rules.c_r4_reason}} |
| Qualifies | {{fts_c.rules.c_qualifies_result}} | {{nofts_c.rules.c_qualifies_result}} |

All rule details: evidence workbooks, sheet `oot_rules_R1_R4`.

Model C did not qualify in either version. The rule-based selection is therefore Model A: {{fts_c.selection.rule_selected_model}} with FTS and {{nofts_c.selection.rule_selected_model}} without FTS ({{fts_c.oot_summary.selection_reason}}). Without FTS, Model C's R4 is pending compliance approval of the reason codes, and its OOT evaluation status is {{nofts_c.registry.oot_evaluation_status}}; with FTS the status is {{fts_c.registry.oot_evaluation_status}}.

### Rationale for choosing final model as champion model

This document proposes Model C in both versions. This departs from the rule-based selection and is documented as an approved override: basis {{fts_c.selection.documented_basis}} (with FTS) and {{nofts_c.selection.documented_basis}} (without FTS). It was approved by {{fts_c.meta.override_approved_by}} on {{fts_c.meta.override_approved_date}}.

The recorded rationale (human inputs) is as follows:

* Model C beats Model A on OOT in both versions. The Gini gain is positive, and its CI excludes zero.
* Model C passes R2 and R3 in both versions.
* Model C fails R1 only because the lower bound of the gain is below the 0.02 margin. It does not fail because the gain is absent.
* Model C passes R4 with FTS; R4 is pending without FTS.

The override has these consequences, stated plainly:

* The pre-registered rule set selected Model A, and the evidence does not show Model C to be better by the pre-agreed margin.
* Model A is retained as the benchmark and fallback.
* Without FTS, the choice of Model C stays conditional on compliance approval of its reason codes (R4). The OOT summary records the fallback if R4 fails as: {{nofts_c.oot_summary.fallback_if_pending_r4_fails}}.
* The evidence references of the override records are incomplete in the registry (EVIDENCE_REF_MISSING) [TBC: evidence reference for the override approval].

The template's champion versus challenger variable table is covered by section Final Model Variables (Models A and C).

## TBC items

1. Evidence reference for the override approval in both registries.

## Deviations

1. **Model C documented instead of the rule-selected Model A.** Reason: approved override (human inputs, Deviations).
2. **R4 pending for Model C without FTS.** OOT evaluation is provisional. Reason: compliance approval of reason codes outstanding (human inputs, Model C override rationale).
3. **Model B (EBM) not reported.** The specification's candidate set included Model B; its results are omitted from version 0.2 and remain in the evidence workbooks. Reason: model owner's request.
