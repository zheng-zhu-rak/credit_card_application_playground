## Information Value

Layer L1 measured univariate predictive power on all DEV GOOD + BAD records (spec 6.2). Each feature was binned with OptBinning:

* constraint-programming solver, with a monotonic trend chosen automatically (ascending or descending);
* at least 5% of records and at least 20 bads per bin, at most 8 bins;
* missing and special values in their own bins; categories below 5% merged.

These bins were fixed for all later layers and for Model A.

The IV rules were:

* IV below 0.02: drop.
* IV from 0.02 to below 0.05 (borderline): re-check with 5-fold cross-validated IV, and drop if the re-checked IV is below 0.02.
* IV above 0.5: leakage review plus cross-validated re-check; drop only if leakage is confirmed.
* A binned trend that contradicts the expected direction is flagged for business review.

| L1 result | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Features in | {{fts_c.funnel.all_l1_features_in}} | {{nofts_c.funnel.all_l1_features_in}} |
| Dropped | {{fts_c.funnel.all_l1_dropped}} | {{nofts_c.funnel.all_l1_dropped}} |
| Features out | {{fts_c.funnel.all_l1_features_out}} | {{nofts_c.funnel.all_l1_features_out}} |

IV, number of bins, trend, cross-validated IV and direction conflicts by feature: {{table:fts_c.l1_iv_table}}, {{table:nofts_c.l1_iv_table}}. Drop reasons: {{table:fts_c.l1_counts_by_reason}}, {{table:nofts_c.l1_counts_by_reason}}.

The outcome of the leakage reviews for features with IV above 0.5, if any, is not recorded in the evidence [TBC: leakage-review conclusions for high-IV features]. The business review of direction conflicts is also not recorded [TBC: direction-conflict review outcomes].

## TBC items

1. Leakage-review conclusions for features with IV above 0.5.
2. Outcomes of the direction-conflict business review.

## Deviations

None recorded for this section.
