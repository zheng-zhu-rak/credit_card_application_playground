## Scaling

### Calibration

The raw outputs of Models A and C were calibrated with logistic (Platt) calibration: logit(PD) = a + b × logit(p_raw) (spec 9.1). Calibration was fitted on DEV out-of-fold predictions from the first R-fold repeat, in which each fold, including binning, was fitted from scratch (spec 7.6). It was not fitted on in-sample predictions or on OOT. Isotonic regression was not used, because with the DEV bad count it produces a step function that overfits and breaks the score mapping.

| Platt parameters | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Model C intercept a | {{fts_c.platt.a}} | {{nofts_c.platt.a}} |
| Model C slope b | {{fts_c.platt.b}} | {{nofts_c.platt.b}} |
| Model A intercept a (benchmark) | {{fts_c.platt.model_a_a}} | {{nofts_c.platt.model_a_a}} |
| Model A slope b (benchmark) | {{fts_c.platt.model_a_b}} | {{nofts_c.platt.model_a_b}} |
| Fitting records | {{fts_c.platt.n}} | {{nofts_c.platt.n}} |
| Fitting bads | {{fts_c.platt.n_bad}} | {{nofts_c.platt.n_bad}} |

All parameters: {{table:fts_c.platt}}, {{table:nofts_c.platt}}. OOT calibration results are reported under Model Results KPI’s:.

### Central tendency adjustment

The plan adjusts only the intercept of the production model, after the full-data refit, so that the mean PD equals a long-run target bad rate set by Risk Management (spec 9.2). This leaves rank-ordering unchanged. The target is null in the human inputs, and no adjustment has been applied [TBC: central tendency target bad rate from Risk Management].

The PD is P(Bad | Good or Bad, approved). It excludes Indeterminate accounts.

### Score mapping

Scores are defined on Good:Bad odds, and a higher score means lower risk (spec 9.3):

* odds = (1 − PD) / PD
* Factor = PDO / ln(2)
* Offset = base score − Factor × ln(base odds)
* Score = Offset + Factor × ln(odds), rounded and capped to [300, 900]

| Score mapping | Model A (benchmark), with FTS | Model A (benchmark), without FTS |
| --- | --- | --- |
| PDO | {{fts_c.scaling_a.a_scaling_pdo}} | {{nofts_c.scaling_a.a_scaling_pdo}} |
| Base odds (Good:Bad) | {{fts_c.scaling_a.a_scaling_odds}} | {{nofts_c.scaling_a.a_scaling_odds}} |
| Base score | {{fts_c.scaling_a.a_scaling_scorecard_points}} | {{nofts_c.scaling_a.a_scaling_scorecard_points}} |
| Factor | {{fts_c.scaling_a.a_factor}} | {{nofts_c.scaling_a.a_factor}} |
| Offset | {{fts_c.scaling_a.a_offset}} | {{nofts_c.scaling_a.a_offset}} |

The Factor and Offset match the values derived in spec 9.3. Approval cut-offs are set on the score, so a later model change does not require changes to the strategy system as long as the scale is kept.

The evidence holds the scaling parameters for Model A only. The Model C score mapping parameters and the share of scores capped at 300 and at 900 are not in the evidence [TBC: Model C score mapping parameters and capped-score shares for both models].

## TBC items

1. Central tendency target bad rate (Risk Management).
2. Model C score mapping parameters, and the share of capped scores at each end, for both models.

## Deviations

1. **Central tendency adjustment not applied.** Reason: target is null in the human inputs; the production refit has not been done.
2. **Model C score mapping not evidenced.** The evidence holds scaling sheets for Model A only. Reason: [TBC].
3. **Superseded figure in spec 9.2.** Spec 9.2 quotes a DEV average bad rate that differs from the observed {{shared.counts.dev_bad_rate}}. Reason: [TBC; spec text not updated].
