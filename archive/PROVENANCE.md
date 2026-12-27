# Provenance

`sts_cobp_q-homes.tsv.gz` (sha256 6bcdf7492562db81d2927e960f8467923db5c3e11ad1f49a14f0ac75d3a66858): first of three extracts from Eurostat's table "Building permits - quarterly data" (sts_cobp_q, https://doi.org/10.2908/STS_COBP_Q), taken from its API on 27 December 2026 with User-Agent `DataHub (+https://datahub.io)`: number of dwellings (BPRM_DW), adjusted for season and working days, 2021 = 100.

- `sts_cobp_q-homes.tsv.gz`: residential buildings except those for communities, such as student halls and care homes (CPA_F41001_X_410014).
- `sts_cobp_q-houses.tsv.gz`: one-dwelling buildings (CPA_F410011).
- `sts_cobp_q-flats.tsv.gz`: buildings with two or more dwellings (CPA_F410012_410013).

They are snapshots; the scheduled job updates `data/` only.

Licence: Eurostat allows reuse, commercial or not, with credit (https://ec.europa.eu/eurostat/help/copyright-notice). This dataset is CC BY 4.0. Eurostat is not responsible for the result.

Changes made: the three joined into one row per country and quarter; averages of four quarters worked out; older make-ups of the euro area left out; Greece coded GR. No figure altered.
