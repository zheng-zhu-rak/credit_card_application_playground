## Final Model Variables

Model C uses the L4 candidate pool as input (spec 7.1). LightGBM with monotone constraints decides how much each input contributes, measured by its importance; there is no further selection step. Model A, the benchmark, uses the L5 stability-selection features.

| Final variables | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Model C inputs (L4 pool) | {{fts_c.funnel.all_l4_features_out}} | {{nofts_c.funnel.all_l4_features_out}} |
| Model C variables and importance | {{table:fts_c.c_importance}} | {{table:nofts_c.c_importance}} |
| Model A (benchmark) features | {{fts_c.l5.n_final}} | {{nofts_c.l5.n_final}} |
| Model A feature list | {{table:fts_c.l5_final_list}} | {{table:nofts_c.l5_final_list}} |

The template asks for a description and trait for each variable. These come from the feature dictionary, which is not in the evidence [TBC: description and trait of each final variable from the feature dictionary].

The Model C importance tables list the model's input columns, which can include special-value indicator variables (spec 7.5). Whether every input row corresponds to an L4 pool feature has not been checked here [TBC: reconcile Model C input columns with the L4 pool].

### Model A stability selection (L5)

The regularisation strength C* was chosen by the 1-SE rule: the smallest C whose 5-fold cross-validated AUC lay within one standard error of the best mean AUC. C* was taken from a grid of 30 values from 10⁻³ to 10. Then 100 stratified subsamples of 80% were drawn, and the selection frequency of each feature was recorded. Features at or above the frequency threshold went into an unregularised logistic regression. That model was checked for consistent signs, p-values below 0.05, VIF of at most 5, and points concentration (spec 6.6).

| L5 result | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Best mean CV AUC | {{fts_c.l5.best_mean_auc}} | {{nofts_c.l5.best_mean_auc}} |
| Standard error | {{fts_c.l5.best_se_auc}} | {{nofts_c.l5.best_se_auc}} |
| C* | {{fts_c.l5.c_star}} | {{nofts_c.l5.c_star}} |
| Mean CV AUC at C* | {{fts_c.l5.c_star_mean_auc}} | {{nofts_c.l5.c_star_mean_auc}} |
| Subsamples | {{fts_c.l5.n_subsamples}} | {{nofts_c.l5.n_subsamples}} |
| Subsample fraction | {{fts_c.l5.subsample_frac}} | {{nofts_c.l5.subsample_frac}} |
| Selection-frequency threshold used | {{fts_c.l5.select_freq_threshold_used}} | {{nofts_c.l5.select_freq_threshold_used}} |
| Selected at threshold | {{fts_c.l5.n_selected_at_threshold}} | {{nofts_c.l5.n_selected_at_threshold}} |
| Final features after the logistic checks | {{fts_c.l5.n_final}} | {{nofts_c.l5.n_final}} |

With FTS, the threshold was raised from 0.60 in steps to its highest permitted value. More than 20 features still remained at that value, and the final logistic checks reduced the set to the final count shown. Spec 6.6.2 does not say what to do if more than 20 remain at the highest threshold.

C* was chosen with cross-validation on the fixed L1 bins, without refitting the binning in each fold. Spec 6.6.1 allows this, provided it is disclosed. This disclosure is that statement.

## TBC items

1. Description and trait of each final variable (feature dictionary).
2. Reconciliation of the Model C input columns with the L4 pool.
3. Handling when more than 20 features remain at the highest selection-frequency threshold (Model A, with FTS).

## Deviations

1. **L5 count above the range at the highest threshold (with FTS).** The number selected exceeded the 20-feature limit at the highest threshold. The final logistic checks brought the count within 10 to 20. Reason: [TBC; rule not covered by spec 6.6.2].
2. **Binning not refitted per fold when choosing C*.** Reason: permitted by spec 6.6.1.
