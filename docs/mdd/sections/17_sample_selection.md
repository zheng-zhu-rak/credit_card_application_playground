## Sample Selection

The sample was split by application date into four consecutive windows. Each interval includes its start date and excludes its end date (spec 5.1). Both models use the same windows and the same records.

| Window | Application dates (spec 5.1) | Labels | Use |
| --- | --- | --- | --- |
| DEV | 2022-07-01 to 2025-01-01 | Mature | Binning, feature selection, tuning, cross-validation, calibration fitting |
| OOT | 2025-01-01 to 2025-07-01 | Mature | Final independent validation and model comparison only (after model lock) |
| FWD | 2025-07-01 to 2026-03-01 | Immature | Feature PSI and score PSI only; labels not used |
| STRESS | 2026-03-01 to 2026-10-01 | Immature | Stress test and early-delinquency diagnosis only (report only) |

GOOD + BAD records by window:

| Sample | Accounts (GOOD + BAD) | Bads | Bad Rate |
| --- | --- | --- | --- |
| DEV | {{shared.counts.dev_records}} | {{shared.counts.dev_bads}} | {{shared.counts.dev_bad_rate}} |
| of which DEV early | {{shared.counts.dev_early_records}} | {{shared.counts.dev_early_bads}} | {{shared.counts.dev_early_bad_rate}} |
| of which DEV late | {{shared.counts.dev_late_records}} | {{shared.counts.dev_late_bads}} | {{shared.counts.dev_late_bad_rate}} |
| OOT | {{shared.counts.oot_records}} | {{shared.counts.oot_bads}} | {{shared.counts.oot_bad_rate}} |
| FWD | {{shared.counts.fwd_records}} | {{shared.counts.fwd_bads}} | {{shared.counts.fwd_bad_rate}} |
| STRESS | {{shared.counts.stress_records}} | {{shared.counts.stress_bads}} | not applicable |
| Outside the windows | {{shared.counts.out_of_scope_records}} | {{shared.counts.out_of_scope_bads}} | {{shared.counts.out_of_scope_bad_rate}} |

The template also asks for the number of disbursals and the percentage of accounts in each sample. Neither is tabulated in the evidence [TBC: disbursals and % accounts by sample]. Counts by sample status for every window are in {{table:shared.status_by_window}}; the per-window table is {{table:shared.counts_by_window}}.

FWD records carry labels in the source table, but these labels were not used, because FWD is an immature window. STRESS has no GOOD + BAD records. Its records are IMMATURE ({{shared.status.stress_immature}}) or excluded.

The evidence contains a window, OUT_OF_SCOPE, that the specification does not define. Its definition is not documented in the evidence; it presumably holds records whose application dates fall outside the four windows [TBC: definition and date range of OUT_OF_SCOPE records]. It is not one of the DEV or OOT samples.

**Reconciliation with the data baseline.** Step 1 reconciled the master table to the counts confirmed by the model owner on 2026-10-13 (spec 1.2); the specification requires Step 1 to stop on any difference. The observed counts equal the confirmed counts:

| Segment | Confirmed records | Observed records | Confirmed bads | Observed bads |
| --- | --- | --- | --- | --- |
| DEV | {{shared.confirmed_counts.expected_counts_dev_records}} | {{shared.counts.dev_records}} | {{shared.confirmed_counts.expected_counts_dev_bads}} | {{shared.counts.dev_bads}} |
| DEV early | {{shared.confirmed_counts.expected_counts_dev_early_records}} | {{shared.counts.dev_early_records}} | {{shared.confirmed_counts.expected_counts_dev_early_bads}} | {{shared.counts.dev_early_bads}} |
| DEV late | {{shared.confirmed_counts.expected_counts_dev_late_records}} | {{shared.counts.dev_late_records}} | {{shared.confirmed_counts.expected_counts_dev_late_bads}} | {{shared.counts.dev_late_bads}} |
| OOT | {{shared.confirmed_counts.expected_counts_oot_records}} | {{shared.counts.oot_records}} | {{shared.confirmed_counts.expected_counts_oot_bads}} | {{shared.counts.oot_bads}} |
| All matured (DEV + OOT) | {{shared.confirmed_counts.expected_counts_all_records}} | DEV + OOT | {{shared.confirmed_counts.expected_counts_all_bads}} | DEV + OOT |

Confirmed counts as configured: {{table:shared.confirmed_counts_cfg}}.

**Bad rate over time.** The bad rate falls from {{shared.counts.dev_early_bad_rate}} in early DEV to {{shared.counts.dev_late_bad_rate}} in late DEV, and is {{shared.counts.oot_bad_rate}} in OOT. Spec 1.2 requires this change to be explained from the approval-policy change log (TBC-06): a change in population, a tightening of policy, or random variation. The evidence contains no such explanation [TBC: explanation of the change in bad rate, using the approval-policy change log]. The bad rates of the four DEV sub-periods used for the stability layer L2 are in {{table:shared.l2_periods}}.

## TBC items

1. Disbursals and percentage of accounts by sample.
2. Definition and date range of the OUT_OF_SCOPE records.
3. Explanation of the change in bad rate between early DEV, late DEV and OOT, using the approval-policy change log (TBC-06).

## Deviations

1. **Bad-rate explanation.** Spec 1.2 requires an explanation of the change in bad rate; the evidence has none. Reason: [TBC].
2. **OUT_OF_SCOPE window.** Records outside the four windows of spec 5.1 are reported as a separate window. The specification does not mention them. Reason: [TBC].
