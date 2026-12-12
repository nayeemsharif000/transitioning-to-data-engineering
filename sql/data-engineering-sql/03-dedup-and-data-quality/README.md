# 03-dedup-and-data-quality

Role: both · Build phase: A · Dialect: Postgres (see [dialect map](../../dialect-map.md)).

The data-quality gate: keep-latest-per-key ("latest per key" lives only here), windowed duplicate detection, source-to-target reconcile. One job: is this data clean and unique before any model reads it. Assertion-style tests live in the gated modeling layer (09), not here.

Status: mapped, not yet solved. Problems to solve: 27 checklist items across 6 variations (19 direct verified problem links; syllabus-authored drills are marked in the variation READMEs).

| Variation | Checklist items |
|---|---|
| [06.1 Keep latest per key by timestamp/value](06.1-keep-latest-per-key-by-timestamp-value/README.md) | 8 |
| [06.2 Keep earliest / smallest id, DELETE form](06.2-keep-earliest-smallest-id-delete-form/README.md) | 3 |
| [06.3 Dedup on a subset of columns](06.3-dedup-on-a-subset-of-columns/README.md) | 6 |
| [06.4 Exact-duplicate rows, no id at all](06.4-exact-duplicate-rows-no-id-at-all/README.md) | 3 |
| [06.5 Tie on the ordering key when keeping latest/first](06.5-tie-on-the-ordering-key-when-keeping-latest-first/README.md) | 3 |
| [18.1 Duplicate transactions, same amount + account + short window](18.1-duplicate-transactions-same-amount-account-short-window/README.md) | 4 |
