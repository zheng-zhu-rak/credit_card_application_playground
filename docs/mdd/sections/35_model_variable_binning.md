## Model Variable binning

The template has one sub-section per variable of the previous model. None of those variables is used by both models here; for example, `aecb_l24m_cnt_prov_cc_90util` is in the final list of Model C without FTS only (template map). The sub-sections therefore follow the final features of the models in this document, not the template's variable headings.

Bins were fitted once with OptBinning on all DEV GOOD + BAD records (spec 6.2.1), and the same bins were used in L2 to L4, for Model A and in the OOT report. Model C uses raw values and does not use these bins. For Model C, the bins describe each input's univariate risk relationship and were the basis for its monotone constraint direction (spec 7.5).

### Bin definitions and DEV results

* IV, number of bins and trend by feature: {{table:fts_c.l1_iv_table}}, {{table:nofts_c.l1_iv_table}}.
* Points by bin for the Model A features: {{table:fts_c.a_points}}, {{table:nofts_c.a_points}}.

### OOT behaviour of the final features (L6)

For each final feature, the L6 report gives the OOT IV, whether the WoE direction matches DEV, and the PSI against DEV, overall and by quarter (spec 6.7). No feature was dropped on the basis of this report.

* {{table:fts_c.oot_l6_summary}}
* {{table:nofts_c.oot_l6_summary}}

The template asks for per-bin Dev and OOT population, bad rate, stability index and partial score for each final variable. Per-bin OOT counts and bad rates, and partial scores for the Model C inputs, are not in the evidence [TBC: per-bin DEV/OOT population, bad rate and stability index for each final variable of both models].

## TBC items

1. Per-bin DEV/OOT population, bad rate and stability index for each final variable of both models.

## Deviations

1. **Template variable sub-sections not used.** The ten sub-sections of template 36.0 to 45.0 name variables of the previous model. Reason: template map, which requires sub-sections to follow this model's final features.
2. **No Ultra-OOT columns.** No Ultra-OOT sample exists in this design. Reason: spec 5 sample windows.
