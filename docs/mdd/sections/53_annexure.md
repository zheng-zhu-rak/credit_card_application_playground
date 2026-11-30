# Annexure

## Datasets

| Table | Dataset name |
| --- | --- |
| Modelling source table (both models) | {{fts_c.registry.data_raw_snapshot_table_config_data_current}} |
| Feature log, Model C with FTS | {{fts_c.registry.feature_log_table_config_current}} |
| Feature log, Model C without FTS | {{nofts_c.registry.feature_log_table_config_current}} |
| Master table | [TBC: master table name per model] |
| Evidence workbook, Model C without FTS | `/Volumes/mis_automation/datascience_pbg/pbg_cc_ascore/output/v1.0.1_nofts/reports/mdd/evidence/mdd_evidence_nofts_c.xlsx` |
| Evidence workbook, Model C with FTS | `/Volumes/mis_automation/datascience_pbg/pbg_cc_ascore/output/v1.0.1_nofts/reports/mdd/evidence/mdd_evidence_fts_c.xlsx` |
| Document facts | `mdd_facts.json`, tables/ and figures/ (reports/mdd/) |

## People and roles

| Sr. No. | Name | Role in the Bank |
| --- | --- | --- |
| 1 | Rehan Riaz Ahmad | Model owner; Business Head - Cards, Cards Product |
| 2 | Zheng Zhu | Model developer |
| 3 | Girish Govinda Shenoy | Validation contact |
| 4 | [TBC] | Business sponsor |
| 5 | {{fts_c.meta.override_approved_by}} | Approvers of the model choice override (registry) |

Source: human inputs (Roles) for rows 1 to 4; the registries for row 5.

## Model name form

| Model Name | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Model Inventory Number | [TBC] | [TBC] |
| Portfolio | Credit cards, thin-file salaried applicants | Credit cards, thin-file salaried applicants |
| Model Type | Application scorecard; monotonic LightGBM | Application scorecard; monotonic LightGBM |
| Product | Credit card | Credit card |
| Target | 12-month 90+ DPD (bucket 4+) | 12-month 90+ DPD (bucket 4+) |
| Model version | {{fts_c.registry.version}} | {{nofts_c.registry.version}} |
| Date of Model Development (lock) | {{fts_c.registry.locked_at}} | {{nofts_c.registry.locked_at}} |
| Data Used for Development | DEV 2022-07 to 2024-12; OOT 2025-01 to 2025-06 | DEV 2022-07 to 2024-12; OOT 2025-01 to 2025-06 |
| Model Developer | Zheng Zhu | Zheng Zhu |
| Approved by | [TBC: model approval] | [TBC: model approval] |

## Appendices

* **A. Thresholds and parameters.** All thresholds come from `config/config.yaml` (spec Appendix B). Pre-registered decision-rule thresholds: R1 {{fts_c.oot_summary.threshold_r1_gini_lift_lower}}; R3 T-fold standard-deviation ratio {{fts_c.oot_summary.threshold_r3_tfold_std_ratio}} and KS-drop margin {{fts_c.oot_summary.threshold_r3_q2_ks_drop_margin}}. Bootstrap settings: {{fts_c.oot_summary.bootstrap}}.
* **B. Reason-code maps.** {{table:fts_c.reason_code_map}}, {{table:nofts_c.reason_code_map}}.
* **C. Evidence gaps.** Evidence workbooks, sheet `gaps`.
* **D. Benchmark details.** Evidence workbooks, sheets `benchmark_step1_discrimination` to `benchmark_step6_capture_curve` (discrimination, paired deltas, deciles, capture, rank correlation, segments, ROC and capture curves).
* **E. Population and sample tables.** {{table:shared.waterfall}}, {{table:shared.counts_by_window}}, {{table:shared.status_by_window}}.

## Review comments

The reviewers complete the review-comment tables [TBC: validation and audit comments].

## TBC items

1. Master table name per model.
2. Model inventory numbers.
3. Business sponsor.
4. Model approval (approved by).
5. Review comments.

## Deviations

None recorded for this section.
