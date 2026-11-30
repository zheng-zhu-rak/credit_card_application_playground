## Model Parameters & Equation

The template's coefficient table (estimate, standard error, Wald chi-square, p-value, IV) applies to a logistic regression. Model C is a monotonic LightGBM: a sum of shallow decision trees with no closed-form equation. It is described by its parameters, monotone constraints and feature importance. The logistic coefficient table is given for Model A, the benchmark.

### Model C

The PD is computed in two steps:

* raw score p_raw = LightGBM ensemble output (sum of tree outputs, mapped to a probability);
* PD = 1 / (1 + exp(−(a + b × logit(p_raw)))), with the Platt parameters a and b from section Scaling.

| Model C | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Number of trees (final rounds) | {{fts_c.chosen_params.c_final_rounds}} | {{nofts_c.chosen_params.c_final_rounds}} |
| num_leaves | {{fts_c.chosen_params.c_params_num_leaves}} | {{nofts_c.chosen_params.c_params_num_leaves}} |
| max_depth | {{fts_c.chosen_params.c_params_max_depth}} | {{nofts_c.chosen_params.c_params_max_depth}} |
| learning_rate | {{fts_c.chosen_params.c_params_learning_rate}} | {{nofts_c.chosen_params.c_params_learning_rate}} |
| Monotone constraint method | {{fts_c.chosen_params.c_params_monotone_constraints_method}} | {{nofts_c.chosen_params.c_params_monotone_constraints_method}} |
| Monotone constraints (per input, in input order) | {{fts_c.chosen_params.c_monotone_constraints}} | {{nofts_c.chosen_params.c_monotone_constraints}} |
| Input features (in order) | {{fts_c.chosen_params.c_input_features}} | {{nofts_c.chosen_params.c_input_features}} |
| Platt a / b | {{fts_c.platt.a}} / {{fts_c.platt.b}} | {{nofts_c.platt.a}} / {{nofts_c.platt.b}} |
| Feature importance | {{table:fts_c.c_importance}} | {{table:nofts_c.c_importance}} |

The full tuning results are in section Fine Tuning. The model files, feature lists, parameters, number of rounds, code version and configuration hash are in the locked model registry, with a SHA-256 hash for each model file (spec 7.7).

### Model A (benchmark)

Model A is a logistic regression on WoE-transformed features: logit(p_raw) = β₀ + Σ βᵢ × WoEᵢ. It was fitted with statsmodels `Logit` on all of DEV (spec 7.3). Coefficients, standard errors, p-values and VIF: {{table:fts_c.a_coefficients}}, {{table:nofts_c.a_coefficients}}. Points table: {{table:fts_c.a_points}}, {{table:nofts_c.a_points}}.

The Wald chi-square column and the agreement check between the sklearn and statsmodels coefficients are not reported in the evidence [TBC: Wald statistics and the sklearn/statsmodels coefficient agreement check for Model A].

## TBC items

1. Wald statistics and the sklearn/statsmodels coefficient agreement check for Model A.

## Deviations

1. **Coefficient table replaced for Model C.** The template's logistic coefficient table does not apply to LightGBM. Parameters, constraints and importance are given instead. Reason: model type (spec 7.5).
