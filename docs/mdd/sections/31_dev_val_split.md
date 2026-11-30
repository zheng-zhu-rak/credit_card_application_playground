## Dev – Val Split

In the template, this section sits under the chapter for the thick-bureau segment, which is out of scope for the A Card: the population is thin-file applicants only (section Exclusion Rules). The thin-file models have no separate development/validation hold-out. Development used cross-validation within DEV, and OOT served as the independent validation sample (spec 5.2, 5.5). The sample split for both models is therefore the one given in section Split data into training and validation datasets.

| Sample | Period | %Customers | No. of accounts* | Goods | Bads | Bad Rate |
| --- | --- | --- | --- | --- | --- | --- |
| DEV (development; cross-validation within) | 2022-07-01 to 2025-01-01 | [TBC] | {{shared.counts.dev_records}} | {{shared.status.dev_good}} | {{shared.counts.dev_bads}} | {{shared.counts.dev_bad_rate}} |
| OOT (validation) | 2025-01-01 to 2025-07-01 | [TBC] | {{shared.counts.oot_records}} | {{shared.status.oot_good}} | {{shared.counts.oot_bads}} | {{shared.counts.oot_bad_rate}} |

\* GOOD + BAD accounts only.

## TBC items

1. %Customers by sample.
2. Whether this section is kept, re-titled with its parent chapter, or removed (the thick-bureau chapter is out of scope).

## Deviations

1. **No development/validation hold-out.** The template expects a Dev/Val split; the specification uses cross-validation within DEV and OOT as the validation sample, and holds out no random validation set. Reason: spec 5.2 (a further hold-out would dilute the limited bads).
