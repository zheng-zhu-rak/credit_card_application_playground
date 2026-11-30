## Model KPIs

The template's score-tranche table has Development, Validation and OOT columns. This development has no separate validation sample: DEV performance comes from cross-validation out-of-fold predictions (spec 5.2, 8.2). The table is therefore given for DEV and OOT.

The tranche cut-points are the DEV score deciles. They were fixed on DEV and applied unchanged to OOT (spec 8.2). The tranche tables, which include each tranche's DEV share:

* Model C with FTS: {{table:fts_c.oot_bands}}
* Model C without FTS: {{table:nofts_c.oot_bands}}

OOT bad rate by tranche, both models: {{figure:oot_band_bad_rates}}.

DEV bad rates by tranche and the reverse cumulative bad rate are not in the evidence [TBC: DEV bad rate by tranche and reverse cumulative bad rate].

## TBC items

1. DEV bad rate by score tranche and reverse cumulative bad rate (template T20).

## Deviations

1. **No validation column.** No separate validation sample exists; DEV results are out-of-fold. Reason: spec 5.2.
