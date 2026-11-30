# MODEL DEVELOPMENT AND VALIDATION

Development followed the steps of the specification in order. Both models went through the same steps with the same thresholds; only the candidate set differed.

1. **Feature selection funnel (L0 to L5, DEV only).** Data quality and compliance (L0), univariate predictive power (L1), stability of the risk relationship over time (L2), distribution stability (L3), redundancy and collinearity (L4), and multivariate stability selection for Model A (L5). The binning was fitted once on DEV GOOD + BAD records in L1 and reused by later layers. OOT was not used in the funnel.
2. **Candidate models.** Model A (benchmark): OptBinning, WoE and logistic regression on the L5 features. Model C (grey-box challenger): LightGBM with monotone constraints, on the L4 pool. Both were tuned by the same three-stage procedure, calibrated with Platt scaling on DEV out-of-fold predictions, and locked in the model registry with pre-registered decision rules before OOT was read.
3. **OOT validation and selection.** Discrimination, rank-ordering, calibration and stability were measured on OOT overall and by quarter. Models were compared with a paired stratified bootstrap, and the decision rules R1 to R4 were applied.

Feature funnel, both models: {{figure:funnel_counts}}.

| Layer | Remaining: Model C with FTS | Remaining: Model C without FTS |
| --- | --- | --- |
| Candidates | {{fts_c.funnel.all_l0_features_in}} | {{nofts_c.funnel.all_l0_features_in}} |
| After L0 | {{fts_c.funnel.all_l0_features_out}} | {{nofts_c.funnel.all_l0_features_out}} |
| After L1 | {{fts_c.funnel.all_l1_features_out}} | {{nofts_c.funnel.all_l1_features_out}} |
| After L2 | {{fts_c.funnel.all_l2_features_out}} | {{nofts_c.funnel.all_l2_features_out}} |
| After L3 | {{fts_c.funnel.all_l3_features_out}} | {{nofts_c.funnel.all_l3_features_out}} |
| After L4 (pool for Model C) | {{fts_c.funnel.all_l4_features_out}} | {{nofts_c.funnel.all_l4_features_out}} |
| After L5 (Model A features) | {{fts_c.funnel.all_l5_features_out}} | {{nofts_c.funnel.all_l5_features_out}} |

The template asks for a data-sufficiency table by information type. It is not in the evidence [TBC: data-sufficiency table]. The main sufficiency constraint is the number of DEV bads ({{shared.counts.dev_bads}}). The specification responded with repeated cross-validation, stability selection, conservative parameters and a small, pre-registered candidate set (spec 1.3, 7.1).

## TBC items

1. Data-sufficiency table (template T18).

## Deviations

1. **Superseded counts in the specification.** Spec 7.1 and 9.1 quote a DEV bad count that differs from the confirmed baseline in spec 1.2 and from the observed count above. Reason: [TBC; spec text not updated when spec 1.2 was revised].
