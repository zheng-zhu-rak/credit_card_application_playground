## Fine Tuning

Model C was tuned in three stages (spec 7.2). Model A has no hyperparameters; its features and bins are fixed, so only its cross-validated AUC was recorded.

1. **Stage 1, parameter search on the R-folds** (5 folds × 3 repeats). Optuna TPE search with seed 42. The specification sets 60 trials for Model C and does not allow more, to avoid overfitting the cross-validation itself.
2. **Stage 2, robust choice on the T-folds.** Parameter sets within one standard deviation of the best stage-1 mean AUC were shortlisted (up to 5). Each was evaluated on the three forward time folds T1 to T3. The set with the highest mean T-fold AUC was taken; among sets within 0.005 of it, the simplest was chosen. For LightGBM, “simplest” means fewer leaves, then smaller depth, then more samples per leaf, then a larger L2 penalty.
3. **Stage 3, number of rounds and final fit.** For Model C, `lgb.cv` with early stopping on the first R-fold repeat gave the best iteration. The final model was trained on all of DEV, without early stopping, for the best iteration × 1.1 rounds. OOT was not used for early stopping or for any parameter choice.

Model C search space and fixed settings: binary objective, AUC metric, `monotone_constraints_method = advanced`, seed 42, deterministic mode. Monotone constraints were +1 or −1 according to each feature's L1 binning trend, and 0 for U-shaped, categorical and special-value indicator features (spec 7.5).

| Model C tuning result | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Chosen trial | {{fts_c.tuning.trial}} | {{nofts_c.tuning.trial}} |
| Stage 1 mean CV AUC | {{fts_c.tuning.cv_auc_mean}} | {{nofts_c.tuning.cv_auc_mean}} |
| Stage 1 CV AUC std | {{fts_c.chosen_params.c_cv_auc_std}} | {{nofts_c.chosen_params.c_cv_auc_std}} |
| Stage 2 mean T-fold AUC | {{fts_c.tuning.t_auc_mean}} | {{nofts_c.tuning.t_auc_mean}} |
| learning_rate | {{fts_c.chosen_params.c_params_learning_rate}} | {{nofts_c.chosen_params.c_params_learning_rate}} |
| num_leaves | {{fts_c.chosen_params.c_params_num_leaves}} | {{nofts_c.chosen_params.c_params_num_leaves}} |
| max_depth | {{fts_c.chosen_params.c_params_max_depth}} | {{nofts_c.chosen_params.c_params_max_depth}} |
| min_child_samples | {{fts_c.chosen_params.c_params_min_child_samples}} | {{nofts_c.chosen_params.c_params_min_child_samples}} |
| lambda_l2 | {{fts_c.chosen_params.c_params_lambda_l2}} | {{nofts_c.chosen_params.c_params_lambda_l2}} |
| lambda_l1 | {{fts_c.chosen_params.c_params_lambda_l1}} | {{nofts_c.chosen_params.c_params_lambda_l1}} |
| feature_fraction | {{fts_c.chosen_params.c_params_feature_fraction}} | {{nofts_c.chosen_params.c_params_feature_fraction}} |
| bagging_fraction | {{fts_c.chosen_params.c_params_bagging_fraction}} | {{nofts_c.chosen_params.c_params_bagging_fraction}} |
| min_gain_to_split | {{fts_c.chosen_params.c_params_min_gain_to_split}} | {{nofts_c.chosen_params.c_params_min_gain_to_split}} |
| Stage 3 best iteration | {{fts_c.lgb_rounds.lightgbm_rounds_stage3_best_iter}} | {{nofts_c.lgb_rounds.lightgbm_rounds_stage3_best_iter}} |
| Round multiplier | {{fts_c.lgb_rounds.lightgbm_rounds_round_multiplier}} | {{nofts_c.lgb_rounds.lightgbm_rounds_round_multiplier}} |
| Final rounds | {{fts_c.lgb_rounds.lightgbm_rounds_final_rounds}} | {{nofts_c.lgb_rounds.lightgbm_rounds_final_rounds}} |

All chosen parameters lie inside the search ranges of spec 7.5. Stage 2 shortlist and T-fold results: {{table:fts_c.c_shortlist}}, {{table:nofts_c.c_shortlist}}, {{table:fts_c.c_tfold}}, {{table:nofts_c.c_tfold}}. Fixed parameters: {{table:fts_c.fixed_params}}, {{table:nofts_c.fixed_params}}. Tuning choices: evidence workbooks, sheet `mod_tuning_choice`.

Tuned on the same folds, Model C's DEV cross-validation scores are slightly optimistic (spec 15.1), because feature selection used all of DEV. Conclusions rest on OOT.

## TBC items

None.

## Deviations

None recorded for this section.
