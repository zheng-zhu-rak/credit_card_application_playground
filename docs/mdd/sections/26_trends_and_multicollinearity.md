## Trends and Multi collinearity

### Trends (L2: stability of the risk relationship over time)

DEV GOOD + BAD records were sorted by application month and cut into four periods, S1 to S4, each holding about a quarter of the DEV bads (spec 6.3). Periods were balanced on bad count rather than on months because volumes rose over time. Period boundaries: {{table:shared.l2_periods}}.

For each period, the IV, the bin bad rates and the rank correlation with the full-DEV bin bad rates were computed on the fixed L1 bins. The rules were:

* IV below 0.02 in two or more periods: drop.
* Head-tail reversal (the highest-risk bin's bad rate is at or below the lowest-risk bin's) in any period: drop.
* Rank correlation below 0.8 without a head-tail reversal, or a max/min IV ratio above 3: yellow flag. The feature is kept, but is dropped first within its correlation group in L4.

| L2 result | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Features in | {{fts_c.funnel.all_l2_features_in}} | {{nofts_c.funnel.all_l2_features_in}} |
| Dropped | {{fts_c.funnel.all_l2_dropped}} | {{nofts_c.funnel.all_l2_dropped}} |
| Features out | {{fts_c.funnel.all_l2_features_out}} | {{nofts_c.funnel.all_l2_features_out}} |

Results by feature and period: {{table:fts_c.l2_period_results}}, {{table:nofts_c.l2_period_results}}. Drop rules by layer: {{table:fts_c.funnel_drop_rules}}, {{table:nofts_c.funnel_drop_rules}}.

### Multicollinearity (L4 VIF)

After correlation de-duplication, the variance inflation factor (VIF) was computed for the remaining features. While the maximum VIF exceeded 5, the feature with the highest VIF was dropped and the VIF recomputed (spec 6.5). The final VIF values are in {{table:fts_c.l4_vif}} and {{table:nofts_c.l4_vif}}. Model A's final features were re-checked against the same limit in L5 (spec 6.6.3).

## TBC items

None.

## Deviations

None recorded for this section.
