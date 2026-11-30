# DATA OVERVIEW

This chapter describes the data received, how it was processed into the modelling table, and the data-quality checks applied to candidate features. Both models use the same source table, the same population filters and the same sample windows; they differ only in the candidate features admitted to selection.

The observation point is the approval decision time (APPROVEDATE). Every feature was required to use only data that existed before that point and that the approval system could access at that time (spec 2.1). Post-approval data, such as CASA transactions after account opening, the approved limit or first transactions, was not permitted.

## Data Received

One modelling source table holds the application, bureau and salary-transfer features together with the precomputed target. The registries record the source table and extraction date as follows:

| Item | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Source table (configuration at documentation time) | {{fts_c.registry.data_raw_snapshot_table_config_data_current}} | {{nofts_c.registry.data_raw_snapshot_table_config_data_current}} |
| Extraction date (configuration) | {{fts_c.registry.data_extraction_date_config_data_current}} | {{nofts_c.registry.data_extraction_date_config_data_current}} |
| Feature log table | {{fts_c.registry.feature_log_table_config_current}} | {{nofts_c.registry.feature_log_table_config_current}} |

The registries do not record the source table or the extraction date at lock time; the values above are read from the current configuration. The recorded extraction date equals the start of the DEV window and is unlikely to be the actual extraction date [TBC: actual data extraction date].

Candidate features by source:

| S. No. | Data | Candidate features: Model C with FTS | Candidate features: Model C without FTS | Description |
| --- | --- | --- | --- | --- |
| 1 | AECB credit bureau | {{fts_c.funnel_source.aecb_candidates}} | {{nofts_c.funnel_source.aecb_candidates}} | Bureau attributes as at the approval date |
| 2 | FTS salary transfer | {{fts_c.funnel_source.fts_candidates}} | {{nofts_c.funnel_source.fts_candidates}} (all excluded by scope at L0) | Salary-transfer attributes as at the approval date |
| 3 | CASA deposit accounts | [TBC: CASA features received] | [TBC: CASA features received] | Not in the per-source funnel tables |
| 4 | Application form | [TBC: application-form features received] | [TBC: application-form features received] | Not in the per-source funnel tables |

The template also asks for the file name, time duration and number of files for each source. These are not recorded in the evidence [TBC: source file inventory with file names, time duration and number of files per source].

The all-source candidate total is {{fts_c.funnel.all_l0_features_in}} for Model C with FTS and {{nofts_c.funnel.all_l0_features_in}} for Model C without FTS. These totals do not equal the sum of the AECB and FTS rows above [TBC: source of the remaining candidate feature]. Details: {{table:fts_c.funnel_by_source}} and {{table:nofts_c.funnel_by_source}}.

The application windows and the GOOD + BAD counts in each window are given in section Sample Selection.

## Data Processing

Data processing followed spec 4.1 (Step 1):

* Classify every source column into a role (KEY, PERFORMANCE, FLAG, WATCH, FEATURE) by the rules in spec 2.5. Sensitive variables such as nationality and gender are watch variables only. Age is a permitted feature.
* Build the master table with one row per application.
* Derive `sample_status` from the precomputed `target` (section Performance definition).
* Derive the bureau file type, then apply the population filters in order (section Exclusion Rules).
* Produce the exclusion waterfall and the monthly vintage table.
* Reconcile the counts with the confirmed data baseline (spec 1.2).

### Aggregation of Files

The specification describes a join of application, AECB, FTS, CASA and performance data on the application identifier into a master table with one row per application (spec 4.1, task 1.1). In the implementation, features and the target were received in a single source table ({{fts_c.registry.data_raw_snapshot_table_config_data_current}}). No report in the evidence describes how the upstream sources were joined or aggregated into that table [TBC: description of the upstream join and aggregation, with source tables and snapshot dates per source].

The bureau file type was not derived from the three bureau inputs of spec Appendix G. The implementation reads the precomputed column `aecb_file_type_revised`, set in `config.file_type.source_column`. Spec 2.3 permits this when the source already has a file-type column. Whether this column follows the Appendix G definitions as at the approval date is not documented [TBC: confirmation of the file-type column definition (TBC-16)].

### Data Quality and Observations

Layer 0 of the feature-selection funnel (spec 6.1) checked each candidate feature for data quality and compliance. It removed features that were out of scope, not found in the data, took a single value, had excessive missing values, or were not permitted by compliance. Features whose missingness carries risk information were flagged and kept. Missing and special values were not imputed; they receive their own bins in later layers.

| Data Type | Remarks: Model C with FTS | Remarks: Model C without FTS | Solution |
| --- | --- | --- | --- |
| Features excluded by scope (FTS prefix) | not applicable | {{nofts_c.l0.source_excluded_by_scope}} | Removed at L0 |
| Single-value features | {{fts_c.l0.single_value}} | {{nofts_c.l0.single_value}} | Removed at L0 |
| Features failing the missing-rate check | {{fts_c.l0.missing}} | {{nofts_c.l0.missing}} | Removed at L0 |
| Features with informative missingness (flagged, pass L0) | {{fts_c.l0.informative_missing}} | {{nofts_c.l0.informative_missing}} | Missing values kept as their own bin |
| Features listed in the dictionary but not found in the data | {{fts_c.l0.not_in_data}} | not listed as an L0 reason | Removed at L0 |
| Compliance exclusions | {{fts_c.l0.compliance}} | {{nofts_c.l0.compliance}} | Removed at L0 |
| Features passing L0 | {{fts_c.funnel.all_l0_features_out}} | {{nofts_c.funnel.all_l0_features_out}} | Passed to L1 |

Full results: {{table:fts_c.l0_counts_by_reason}}, {{table:nofts_c.l0_counts_by_reason}}, {{table:fts_c.l0_counts_by_source}}, {{table:nofts_c.l0_counts_by_source}}, and feature-level detail in {{table:fts_c.l0_feature_detail}} and {{table:nofts_c.l0_feature_detail}}. {{figure:funnel_counts}} shows the full feature funnel for both models.

The template asks for a data-quality chart. The evidence contains the funnel figure only. The missing-rate matrix by application quarter (spec 4.1, task 1.7) is not in the evidence [TBC: missing-rate by quarter chart, or confirmation that the funnel figure is sufficient].

## TBC items

1. Actual data extraction date (the configured value equals the DEV start date).
2. CASA features received, if any.
3. Application-form features received, if any.
4. Source file inventory: file names, time duration and number of files per source.
5. Source of the candidate feature not listed in the per-source tables.
6. Description of the upstream join and aggregation, with source tables and snapshot dates per source.
7. Confirmation that `aecb_file_type_revised` implements the Appendix G file-type definitions as at the approval date (TBC-16).
8. Data-quality chart; missing-rate matrix by quarter.

## Deviations

1. **Data sources.** CASA and application-form features were planned (spec 1.1) but do not appear in the per-source funnel tables. Reason: [TBC].
2. **FTS excluded from Model C without FTS.** All FTS candidate features were excluded by scope at L0. Reason: FTS removal request (Abhinav, 2026-11-03, card product team).
3. **File type.** The file type was taken from the precomputed column `aecb_file_type_revised` instead of being derived per spec Appendix G. Spec 2.3 permits this. Reason: the source already holds a file-type column; the definition still needs confirmation [TBC].
4. **Master table build.** A single pre-joined source table was used instead of the join described in spec 4.1, task 1.1. Reason: [TBC].
5. **Extraction date.** Spec 2.1 requires the extraction date to be recorded; the recorded value is the DEV start date. Reason: [TBC].
6. **Missing-rate matrix.** The matrix by application quarter (spec 4.1, task 1.7) is not in the evidence. Reason: [TBC].
