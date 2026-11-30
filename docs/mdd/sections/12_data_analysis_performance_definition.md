# DATA ANALYSIS

This chapter defines the target and describes the sample. Both models share the same target, sample statuses and windows, so all content in this chapter applies equally to Model C with FTS and Model C without FTS.

The template asks for a table of customers by quarter. The evidence holds monthly counts by sample status in {{table:shared.vintage_monthly}}, and GOOD + BAD counts for the two OOT quarters, but no quarterly table for the full period [TBC: customers-by-quarter table]. OOT GOOD + BAD counts by quarter:

| Quarter | Customers (GOOD + BAD) | Bads |
| --- | --- | --- |
| 2025Q1 | {{shared.oot_counts.oot_good_bad_q1_records}} | {{shared.oot_counts.oot_good_bad_q1_bads}} |
| 2025Q2 | {{shared.oot_counts.oot_good_bad_q2_records}} | {{shared.oot_counts.oot_good_bad_q2_bads}} |

## Performance Definition

The target was not derived in this project. The column `target` was precomputed in the source table from the worst delinquency bucket within the 12-month performance window, including the maturity check. It was used unchanged (spec 2.2). The Policy Team decided the definition on 2026-10-07 [TBC: evidence reference; the human inputs cite the e-mail "RE: [Placeholder] CC Application scorecard update" as a placeholder].

### Roll Rate Analysis: Delinquency Severity

No roll-rate analysis was performed. The specification has no roll-rate step, because the bad definition (bucket 4 or worse, 90+ days past due) was fixed by the Policy Team and supplied in the precomputed target. The roll-forward, roll-backward and stationary tables requested by the template are therefore not available [TBC: roll-rate tables, or confirmation that the Policy Team decision replaces them].

### Vintage Analysis: Length of Assessment period

The performance window is 12 months from the approval date (spec 2.1, TBC-05 confirmed). An account is mature only if its 12-month window, plus the data lag, has ended by the data extraction date. Maturity was determined in the source table (`target` = −2 for immature records).

Spec 4.1 planned cumulative 90+ DPD vintage curves by months on book (1 to 12), to confirm that the curves for applications up to 2025-06 have flattened by month 12. These curves and the bad capture rate by months on book requested by the template are not in the evidence [TBC: vintage curves and capture rate by months on book]. The evidence contains monthly counts by sample status, the monthly bad rate and the indeterminate share ({{table:shared.vintage_monthly}}). The approval-policy change overlay on the monthly bad-rate chart (spec 4.1, task 1.6) is also not in the evidence [TBC: policy-change overlay chart].

### Performance definition

Every application has exactly one sample status. It is derived from `target`, then the population filters in section Exclusion Rules may overwrite it with EXCLUDED or EXCLUDED_PERF:

| Sample status | Definition | target value | Training, IV, WoE | PSI |
| --- | --- | --- | --- | --- |
| BAD | Worst delinquency bucket within the 12-month window is 4 or worse (90+ days past due) | 1 | Used | Used |
| GOOD | Window complete; bucket 0 throughout (never past due) | 0 | Used | Used |
| INDETERMINATE | Window complete; worst bucket 1, 2 or 3 (1 to 89 days past due) | −1 | Not used | Used |
| IMMATURE | Performance window not complete | −2 | Not used | Used |
| EXCLUDED | Fails an application-time policy filter | source value kept | Not used | Not used |
| EXCLUDED_PERF | Fails a performance-related filter (fraud status or ACTIVE_REPORTING ≠ Y) | source value kept | Not used | Used |

All label-based work (training, binning, IV, WoE, validation) selected `sample_status` in GOOD or BAD. Filtering on `target` in (0, 1) is not equivalent, because excluded records keep their source target value. The PD therefore excludes indeterminate accounts.

Records by sample status and window: {{table:shared.status_by_window}}. In DEV, {{shared.status.dev_indeterminate}} records are INDETERMINATE and {{shared.status.dev_immature}} are IMMATURE; in OOT, {{shared.status.oot_indeterminate}} and {{shared.status.oot_immature}}. The OOT window should be fully mature (spec 5.1), yet it holds IMMATURE records. The reason is not documented [TBC: reason for IMMATURE records in OOT, for example a late approval date or the data lag].

The central tendency target is recorded as null in the human inputs [TBC: central tendency target].

## TBC items

1. Customers-by-quarter table for the full period.
2. Evidence reference for the target-definition decision (the cited e-mail is a placeholder).
3. Roll-rate tables, or confirmation that the Policy Team decision replaces them.
4. Vintage curves and bad capture rate by months on book.
5. Approval-policy change overlay on the monthly bad-rate chart.
6. Reason for IMMATURE records in the OOT window.
7. Central tendency target.

## Deviations

1. **Roll-rate analysis.** Not performed. The template expects it; the specification does not include it. Reason: the target is precomputed and the bad definition was fixed by the Policy Team (2026-10-07).
2. **Vintage curves.** The curves by months on book (spec 4.1, task 1.5) are not in the evidence. Reason: [TBC].
3. **Policy overlay.** The overlay on the monthly bad-rate chart (spec 4.1, task 1.6) is not in the evidence. Reason: [TBC].
