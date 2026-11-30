# Revision History

## Document versions

| DATE | VERSION | Description | Author | Reviewer |
| --- | --- | --- | --- | --- |
| [TBC] | 0.1 (draft) | First draft for validation, covering Model C with FTS and Model C without FTS | Zheng Zhu (model developer) | [TBC: Girish Govinda Shenoy (validation contact)?] |
| 2026-11-30 | 0.2 (draft) | Cut-off analysis removed; Model B removed; comparison of the LightGBM models with A_SCORE and AECB_SCORE added to Model Performance; detailed tables replaced by references to the evidence workbook sheets | Zheng Zhu (model developer) | [TBC] |

The document version is held in `config.mdd.doc_version`. The revision rows (dates, versions, authors, reviewers) are not in the human inputs [TBC: revision rows].

## Model versions covered

| Item | Model C with FTS | Model C without FTS |
| --- | --- | --- |
| Model | {{fts_c.meta.label}} | {{nofts_c.meta.label}} |
| Registry version | {{fts_c.registry.version}} | {{nofts_c.registry.version}} |
| Locked at | {{fts_c.registry.locked_at}} | {{nofts_c.registry.locked_at}} |
| OOT evaluation | {{fts_c.registry.oot_evaluation_run_time}} ({{fts_c.registry.oot_evaluation_status}}) | {{nofts_c.registry.oot_evaluation_run_time}} ({{nofts_c.registry.oot_evaluation_status}}) |
| Model choice override approved | {{fts_c.meta.override_approved_date}} | {{nofts_c.meta.override_approved_date}} |

The specification version used is v1.0.5 (human inputs, Deviations). The version history of the models and controls is described in section Governance and version control.

## TBC items

1. Document version and date (`config.mdd.doc_version`).
2. Revision rows: dates, versions, authors and reviewers.
3. Reviewer of this draft.

## Deviations

None recorded for this section.
