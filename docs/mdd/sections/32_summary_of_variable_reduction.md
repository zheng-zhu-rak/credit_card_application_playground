## Summary of Variable Reduction

| Modelling stage | Removed: with FTS | Remaining: with FTS | Removed: without FTS | Remaining: without FTS |
| --- | --- | --- | --- | --- |
| Candidates | – | {{fts_c.funnel.all_l0_features_in}} | – | {{nofts_c.funnel.all_l0_features_in}} |
| L0 Data quality and compliance | {{fts_c.funnel.all_l0_dropped}} | {{fts_c.funnel.all_l0_features_out}} | {{nofts_c.funnel.all_l0_dropped}} | {{nofts_c.funnel.all_l0_features_out}} |
| L1 Information value | {{fts_c.funnel.all_l1_dropped}} | {{fts_c.funnel.all_l1_features_out}} | {{nofts_c.funnel.all_l1_dropped}} | {{nofts_c.funnel.all_l1_features_out}} |
| L2 Risk-relationship stability | {{fts_c.funnel.all_l2_dropped}} | {{fts_c.funnel.all_l2_features_out}} | {{nofts_c.funnel.all_l2_dropped}} | {{nofts_c.funnel.all_l2_features_out}} |
| L3 Distribution stability (PSI) | {{fts_c.funnel.all_l3_dropped}} | {{fts_c.funnel.all_l3_features_out}} | {{nofts_c.funnel.all_l3_dropped}} | {{nofts_c.funnel.all_l3_features_out}} |
| L4 Correlation and VIF (pool for Model C) | {{fts_c.funnel.all_l4_dropped}} | {{fts_c.funnel.all_l4_features_out}} | {{nofts_c.funnel.all_l4_dropped}} | {{nofts_c.funnel.all_l4_features_out}} |
| L5 Stability selection (Model A only) | {{fts_c.funnel.all_l5_dropped}} | {{fts_c.funnel.all_l5_features_out}} | {{nofts_c.funnel.all_l5_dropped}} | {{nofts_c.funnel.all_l5_features_out}} |

Model C uses the L4 pool. L5 applies to Model A only.

The funnel provides for expert judgement in one place: the keep or drop decision on red PSI features in L3, recorded in `psi_decisions.csv`. Decisions: {{table:fts_c.psi_decisions}}, {{table:nofts_c.psi_decisions}}. No other expert inclusion or exclusion is recorded in the evidence [TBC: confirm there were no other expert inclusions or exclusions].

Counts by layer and source, and drop rules: {{table:fts_c.funnel_by_layer}}, {{table:nofts_c.funnel_by_layer}}, {{table:fts_c.funnel_by_layer_source}}, {{table:nofts_c.funnel_by_layer_source}}, {{table:fts_c.funnel_drop_rules}}, {{table:nofts_c.funnel_drop_rules}}. Every feature keeps its row in the feature log with the layer and rule at which it was dropped (spec 6.8).

Both models were locked in the model registry before OOT was read (lock times are given in INTRODUCTION). The L6 OOT feature report is diagnostic only and drops no feature (spec 6.7).

## TBC items

1. Confirmation that no expert inclusions or exclusions were made outside the PSI decisions.

## Deviations

1. **Model without FTS.** The FTS candidates were excluded at L0 for Model C without FTS. Reason: FTS removal request (Abhinav, 2026-11-03, card product team).
