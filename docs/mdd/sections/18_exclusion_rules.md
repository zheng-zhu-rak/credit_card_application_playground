## Exclusion Rules

The population filters remove records that policy does not allow in scorecard training. They were agreed with Risk Analysis and confirmed by the model owner on 2026-10-13 (spec 2.3). Both models use the same filters and the same resulting population.

Before comparison, every flag value was converted to text, trimmed and upper-cased, and empty strings were treated as null. The rules were applied in the order below. Each record is attributed to the first rule it fails, so the waterfall adds up exactly.

There are two kinds of rule:

* **Application-time rules** (1 to 9) are known when the application is decided. Failing records become EXCLUDED and are removed from training and from PSI.
* **Performance-related rules** (10 and 11) depend on information that changes after approval. Failing records become EXCLUDED_PERF. They are removed from training, IV, WoE and OOT validation, but kept in PSI. Applying these filters in PSI would compare older applications, which have had more time to be flagged, with newer ones.

| Order | Rule | Condition (spec 2.3) | Kind | Records removed | Records remaining | GOOD + BAD remaining | Bads remaining |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | Start | All records in the source table | not applicable | {{shared.waterfall.start_removed}} | {{shared.waterfall.start_remaining}} | {{shared.waterfall.start_remaining_good_bad}} | {{shared.waterfall.start_remaining_bads}} |
| 1 | VIP | Exclude if VIP = "1" | Application-time | {{shared.waterfall.application_time_exclude_vip_removed}} | {{shared.waterfall.application_time_exclude_vip_remaining}} | {{shared.waterfall.application_time_exclude_vip_remaining_good_bad}} | {{shared.waterfall.application_time_exclude_vip_remaining_bads}} |
| 2 | RULING_FAMILY | Exclude if RULING_FAMILY_FLAG = "Y" | Application-time | {{shared.waterfall.application_time_exclude_ruling_family_removed}} | {{shared.waterfall.application_time_exclude_ruling_family_remaining}} | {{shared.waterfall.application_time_exclude_ruling_family_remaining_good_bad}} | {{shared.waterfall.application_time_exclude_ruling_family_remaining_bads}} |
| 3 | SUPPLEMENTARY_CARD | Exclude if PRIMARYCARD = "0" | Application-time | {{shared.waterfall.application_time_exclude_supplementary_card_removed}} | {{shared.waterfall.application_time_exclude_supplementary_card_remaining}} | {{shared.waterfall.application_time_exclude_supplementary_card_remaining_good_bad}} | {{shared.waterfall.application_time_exclude_supplementary_card_remaining_bads}} |
| 4 | SALARIED_IM | Exclude if F_SEGMENT_NEW = "SALARIED-IM" | Application-time | {{shared.waterfall.application_time_exclude_salaried_im_removed}} | {{shared.waterfall.application_time_exclude_salaried_im_remaining}} | {{shared.waterfall.application_time_exclude_salaried_im_remaining_good_bad}} | {{shared.waterfall.application_time_exclude_salaried_im_remaining_bads}} |
| 5 | SEGMENT_POLICY_EXCL | Exclude if SEGMENT_POLICY in (PL_CUSTOMERS, AUTO-LOAN CUSTOMERS, MORTGAGE CXMS, STAFF) | Application-time | {{shared.waterfall.application_time_exclude_segment_policy_excl_removed}} | {{shared.waterfall.application_time_exclude_segment_policy_excl_remaining}} | {{shared.waterfall.application_time_exclude_segment_policy_excl_remaining_good_bad}} | {{shared.waterfall.application_time_exclude_segment_policy_excl_remaining_bads}} |
| 6 | CLASSCODE_STAFF_SME | Exclude if CLASSCODE in (STAFF, SME); all other values, null and empty kept | Application-time | {{shared.waterfall.application_time_exclude_classcode_staff_sme_removed}} | {{shared.waterfall.application_time_exclude_classcode_staff_sme_remaining}} | {{shared.waterfall.application_time_exclude_classcode_staff_sme_remaining_good_bad}} | {{shared.waterfall.application_time_exclude_classcode_staff_sme_remaining_bads}} |
| 7 | CARDS_ONLY | Keep only if CARD_BUSINESS_SEGMENT = "CARDS" | Application-time | {{shared.waterfall.application_time_include_cards_only_removed}} | {{shared.waterfall.application_time_include_cards_only_remaining}} | {{shared.waterfall.application_time_include_cards_only_remaining_good_bad}} | {{shared.waterfall.application_time_include_cards_only_remaining_bads}} |
| 8 | SALARIED_ONLY | Keep only if CUSTOMER_SEGMENT = "SALARIED" | Application-time | {{shared.waterfall.application_time_include_salaried_only_removed}} | {{shared.waterfall.application_time_include_salaried_only_remaining}} | {{shared.waterfall.application_time_include_salaried_only_remaining_good_bad}} | {{shared.waterfall.application_time_include_salaried_only_remaining_bads}} |
| 9 | THIN_FILE_ONLY | Keep only if FILE_TYPE = "THIN" | Application-time | {{shared.waterfall.application_time_include_thin_file_only_removed}} | {{shared.waterfall.application_time_include_thin_file_only_remaining}} | {{shared.waterfall.application_time_include_thin_file_only_remaining_good_bad}} | {{shared.waterfall.application_time_include_thin_file_only_remaining_bads}} |
| 10 | FRAUD_STATUS | Exclude if GENERALSTAT = "FRUD" | Performance-related | {{shared.waterfall.performance_related_exclude_fraud_status_removed}} | {{shared.waterfall.performance_related_exclude_fraud_status_remaining}} | {{shared.waterfall.performance_related_exclude_fraud_status_remaining_good_bad}} | {{shared.waterfall.performance_related_exclude_fraud_status_remaining_bads}} |
| 11 | ACTIVE_REPORTING_Y | Keep only if ACTIVE_REPORTING = "Y" | Performance-related | {{shared.waterfall.performance_related_include_active_reporting_y_removed}} | {{shared.waterfall.performance_related_include_active_reporting_y_remaining}} | {{shared.waterfall.performance_related_include_active_reporting_y_remaining_good_bad}} | {{shared.waterfall.performance_related_include_active_reporting_y_remaining_bads}} |

Source table: {{table:shared.waterfall}}. Chart: {{figure:waterfall}}.

The waterfall covers all application windows (DEV, OOT, FWD, STRESS and the OUT_OF_SCOPE records). The records it removes under rules 1 to 9 agree with the EXCLUDED counts by window, and the records it removes under rules 10 and 11 agree with the EXCLUDED_PERF counts by window ({{table:shared.status_by_window}}).

**Observations.**

* The rules CARDS_ONLY, SALARIED_ONLY and THIN_FILE_ONLY removed no records, and neither did VIP, RULING_FAMILY or SALARIED_IM. The source table appears to be restricted upstream to card, salaried and thin-file applications [TBC: confirmation that the source table is restricted upstream, and by which definition of file type].
* The file type used by THIN_FILE_ONLY is the precomputed column `aecb_file_type_revised` (section Aggregation of Files).
* GENERALSTAT = FRUD records are removed from training because fraud is not credit risk. The fraud flag is known only after the event, so these records stay in PSI.

**ACTIVE_REPORTING disclosure.** Risk Analysis requires the ACTIVE_REPORTING filter in training. The cross-tab of ACTIVE_REPORTING against the target is in {{table:shared.active_reporting_xtab}}:

| ACTIVE_REPORTING | Records | Bads | Bad Rate |
| --- | --- | --- | --- |
| N (removed) | {{shared.active_reporting.n_count}} | {{shared.active_reporting.n_bads}} | {{shared.active_reporting.n_bad_rate}} |
| Y (kept) | {{shared.active_reporting.y_count}} | {{shared.active_reporting.y_bads}} | {{shared.active_reporting.y_bad_rate}} |

The removed records have a much lower bad rate than the kept records. Spec 2.3 asks for this cross-tab in DEV. The population of the cross-tab in the evidence is not stated; its total does not equal the DEV GOOD + BAD count [TBC: population of the ACTIVE_REPORTING cross-tab].

The template asks for three exclusion tables. The waterfall above provides counts. The percentage of total and the bad rate of each exclusion (template tables T10 and T11) are not in the evidence. Neither is the stability of the exclusions over time (T12) [TBC: % of total and bad rate by exclusion; exclusion shares by period].

The human inputs date the agreement with Risk Analysis as 2026-10-13 and also mention 2026-09 [TBC: agreement date and evidence reference].

## TBC items

1. Confirmation that the source table is restricted upstream to card, salaried and thin-file applications, and by which file-type definition.
2. Population of the ACTIVE_REPORTING cross-tab.
3. Percentage of total and bad rate by exclusion (template T10, T11).
4. Exclusion shares by period (template T12, stability).
5. Agreement date and evidence reference for the population filters.

## Deviations

1. **ACTIVE_REPORTING cross-tab population.** Spec 2.3 asks for the cross-tab in DEV; the evidence does not show that it is restricted to DEV. Reason: [TBC].
2. **Exclusion stability.** The stability of exclusions over time (template T12) is not reported. Reason: [TBC].
