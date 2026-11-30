## Split data into training and validation datasets

The data was split by time, not at random. DEV, the 30 months up to 2024-12, was used for all development work: binning, feature selection, tuning, cross-validation and calibration fitting. OOT, the six months 2025-01 to 2025-06, was held back as the independent validation sample. The specification forbids reading its labels before the model lock (spec 3.2, 7.7); in both registries the OOT evaluation run time is later than the lock time (section Key dates of Model Life-Cycle). Both models use the same split.

| Sample | Period (application date, spec 5.1) | %Customers | No. of accounts* | Goods | Bads | Bad Rate |
| --- | --- | --- | --- | --- | --- | --- |
| DEV | 2022-07-01 to 2025-01-01 | [TBC] | {{shared.counts.dev_records}} | {{shared.status.dev_good}} | {{shared.counts.dev_bads}} | {{shared.counts.dev_bad_rate}} |
| OOT | 2025-01-01 to 2025-07-01 | [TBC] | {{shared.counts.oot_records}} | {{shared.status.oot_good}} | {{shared.counts.oot_bads}} | {{shared.counts.oot_bad_rate}} |

\* GOOD + BAD accounts only. The percentage of customers by sample is not in the evidence [TBC: %Customers by sample].

**Why the split is at 2024-12.** The specification compared a split at 2024-06 with a split at 2024-12 (spec 5.2). It adopted 2024-12 because it gives DEV more bads, which feature selection needs, and keeps the training data closer to the current population. The cost is a 6-month OOT, which cannot show second-half seasonality.

No separate random test set was held out, because OOT already serves as the independent test and a further hold-out would dilute the limited bads. Purged or embargoed cross-validation was not used. DEV spans only 30 months, and application-scorecard labels are independent per applicant, so overlapping-label leakage does not arise. OOT measures cross-period transfer on fixed historical data; it is not a true deployment simulation.

**Splits within DEV.** The specification defines two kinds of cross-validation split for model development (spec 5.5); the fold counts below are the time folds as built:

* **Repeated stratified K-fold (R-folds).** 5 folds repeated 3 times (15 folds), seed 42, stratified on target and application quarter. Used for the hyperparameter search and for out-of-fold predictions (the first repeat's 5 folds).
* **Time folds (T-folds, expanding window).** Used to pick the most time-robust parameter set from the candidates shortlisted in the first tuning stage.

Binning and the WoE transformation use the labels, so the specification requires them to be refitted on the training part of each fold and applied to its validation part. The evidence in this batch does not show the fold-level refit [TBC: confirmation from the model-development evidence that binning was refitted per fold].

| Fold | Train period (spec 5.5.2) | Validate period | Train accounts | Train bads | Validate accounts | Validate bads |
| --- | --- | --- | --- | --- | --- | --- |
| T1 | 2022-07-01 to 2023-07-01 | 2023-07-01 to 2024-01-01 | {{shared.tfold.fold_t1_train_n}} | {{shared.tfold.fold_t1_train_bads}} | {{shared.tfold.fold_t1_valid_n}} | {{shared.tfold.fold_t1_valid_bads}} |
| T2 | 2022-07-01 to 2024-01-01 | 2024-01-01 to 2024-07-01 | {{shared.tfold.fold_t2_train_n}} | {{shared.tfold.fold_t2_train_bads}} | {{shared.tfold.fold_t2_valid_n}} | {{shared.tfold.fold_t2_valid_bads}} |
| T3 | 2022-07-01 to 2024-07-01 | 2024-07-01 to 2025-01-01 | {{shared.tfold.fold_t3_train_n}} | {{shared.tfold.fold_t3_train_bads}} | {{shared.tfold.fold_t3_valid_n}} | {{shared.tfold.fold_t3_valid_bads}} |

Source: {{table:shared.tfold_stats}}. Each validation block has few bads, so single-fold results are noisy. The time folds were therefore not used for broad parameter search.

**Supplementary back-test (seasonality).** Spec 5.3 planned a back-test that trains on early DEV ({{shared.counts.dev_early_records}} accounts, {{shared.counts.dev_early_bads}} bads) and tests on late DEV ({{shared.counts.dev_late_records}} accounts, {{shared.counts.dev_late_bads}} bads); see {{table:shared.dev_early_late}}. This split is identical to time fold T3. The late-DEV test period was used in feature selection and tuning, so the back-test is supporting evidence only and cannot replace OOT. The evidence contains no back-test results (refitted binning and model, AUC, KS and score-band bad rates on the test period) [TBC: back-test results].

**Limitations of the split.**

* OOT covers only the six months of H1 2025. The seasonality check relies on the supplementary back-test, whose test period was used in feature selection.
* OOT has {{shared.counts.oot_bads}} bads. It can detect only material cross-period decay, about 8 to 10 KS points or more (spec 5.2 and 15.1).
* The OOT quarters have {{shared.oot_counts.oot_good_bad_q1_bads}} bads (2025Q1) and {{shared.oot_counts.oot_good_bad_q2_bads}} bads (2025Q2). Differences between the quarters are interpreted with bootstrap confidence intervals.
* The performance windows of the last four OOT application months overlap the external shock that began in 2026-03 (spec 5.4).
* Feature selection used all of DEV, so cross-validation scores are slightly optimistic. Performance conclusions rest on OOT.

## TBC items

1. %Customers by sample.
2. Supplementary back-test results (spec 5.3).
3. Confirmation that binning and WoE were refitted per fold.

## Deviations

1. **Superseded counts in the specification.** Spec 5.2 and 5.3 quote DEV, early-DEV, late-DEV and OOT counts that differ from the confirmed baseline in spec 1.2 and from the observed counts above. The observed counts match spec 1.2. Reason: [TBC; spec 5.2 and 5.3 appear not to have been updated when spec 1.2 was revised].
2. **Supplementary back-test.** Planned in spec 5.3; no results are in the evidence. Reason: [TBC].
