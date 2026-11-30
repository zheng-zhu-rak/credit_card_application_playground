## Correlation Analysis

Layer L4 removed redundant features on DEV GOOD + BAD records, using WoE-transformed values from the fixed L1 bins (spec 6.5). Features were ranked by L3 status (green, then yellow, then red but kept), then by L2 flag (unflagged first), then by IV in descending order.

The de-duplication walked through this order once. A feature was kept if its absolute Spearman correlation with every feature already kept was at most 0.7. Otherwise it was dropped, and the kept feature it conflicted with was recorded. A variance inflation step followed; see Trends and Multi collinearity.

| L4 result | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Features in | {{fts_c.funnel.all_l4_features_in}} | {{nofts_c.funnel.all_l4_features_in}} |
| Dropped (correlation and VIF) | {{fts_c.funnel.all_l4_dropped}} | {{nofts_c.funnel.all_l4_dropped}} |
| Candidate pool for Model C | {{fts_c.funnel.all_l4_features_out}} | {{nofts_c.funnel.all_l4_features_out}} |

Correlation drops, each with the kept feature it conflicted with: {{table:fts_c.l4_corr_drops}}, {{table:nofts_c.l4_corr_drops}}. Kept features by source: {{table:fts_c.l4_pool_summary}}, {{table:nofts_c.l4_pool_summary}}.

The specification expected a pool of about 40 features (spec 6.5). Both pools are smaller. Model C is trained on this pool and Model A on its L5 subset, so the comparison between them is like for like (spec 7.1).

The source-diversity check asks for a manual review when a source had features with IV of at least 0.05 and all were dropped. The outcome of that review is not in the evidence [TBC: source-diversity review outcome].

## TBC items

1. Outcome of the source-diversity review.

## Deviations

1. **Pool size.** The L4 pool is smaller than the indicative size of about 40 in spec 6.5. This is an expected range, not a rule. Reason: result of the pre-set thresholds; no thresholds were changed.
