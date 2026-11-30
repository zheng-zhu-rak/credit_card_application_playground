## Data Quality

Layer L0 checked every candidate feature on all opened DEV accounts (GOOD, BAD and INDETERMINATE), without using labels (spec 6.1). Rules were applied in order, and a feature was dropped on the first rule it failed:

* data not available at decision time, or timing leakage;
* role not FEATURE, or not permitted by compliance (sensitive variables are watch variables only; age is permitted);
* single-value share above 98% (special values count towards it);
* missing rate above 95%, unless the missing group's bad rate differs from the rest by a factor of at least 1.5 with at least 30 bads (“informative missing”: kept, with missing as its own bin);
* a definition change during DEV that cannot be restated.

| L0 result | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Features in | {{fts_c.funnel.all_l0_features_in}} | {{nofts_c.funnel.all_l0_features_in}} |
| Dropped | {{fts_c.funnel.all_l0_dropped}} | {{nofts_c.funnel.all_l0_dropped}} |
| of which excluded by scope (FTS) | not applicable | {{nofts_c.l0.source_excluded_by_scope}} |
| of which single value | {{fts_c.l0.single_value}} | {{nofts_c.l0.single_value}} |
| of which missing rate | {{fts_c.l0.missing}} | {{nofts_c.l0.missing}} |
| of which not in data | {{fts_c.l0.not_in_data}} | not listed |
| of which compliance | {{fts_c.l0.compliance}} | {{nofts_c.l0.compliance}} |
| Informative missing (kept) | {{fts_c.l0.informative_missing}} | {{nofts_c.l0.informative_missing}} |
| Features out | {{fts_c.funnel.all_l0_features_out}} | {{nofts_c.funnel.all_l0_features_out}} |

Feature-level results, with single-value share, missing rate and the missing-group bad-rate ratio: {{table:fts_c.l0_feature_detail}}, {{table:nofts_c.l0_feature_detail}}. The data-quality observations at source level are in section Data Quality and Observations.

The timing-leakage check relies on the attestation of `available_at_decision` per source (spec 2.5). The attestation record (source, owner, date, code reference) is not in the evidence [TBC: availability-at-decision attestation per source].

## TBC items

1. Availability-at-decision attestation per source.

## Deviations

None recorded for this section.
