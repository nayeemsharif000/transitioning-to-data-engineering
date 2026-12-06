# 06-deduplication

Remove duplicate rows and keep the first or latest per key, e.g. latest record per customer.

Dialect: Postgres.

## Problems to solve: 23 across 5 variations

| Variation | Problems | Easy | Medium | Hard | Syllabus |
|---|---|---|---|---|---|
| [06.1 Keep latest per key by timestamp/value](06.1-keep-latest-per-key-by-timestamp-value/README.md) | 8 | 2 | 5 | 1 | 0 |
| [06.2 Keep earliest / smallest id, DELETE form](06.2-keep-earliest-smallest-id-delete-form/README.md) | 3 | 1 | 0 | 0 | 2 |
| [06.3 Dedup on a subset of columns](06.3-dedup-on-a-subset-of-columns/README.md) | 6 | 2 | 4 | 0 | 0 |
| [06.4 Exact-duplicate rows, no id at all](06.4-exact-duplicate-rows-no-id-at-all/README.md) | 3 | 0 | 0 | 0 | 3 |
| [06.5 Tie on the ordering key when keeping latest/first](06.5-tie-on-the-ordering-key-when-keeping-latest-first/README.md) | 3 | 0 | 0 | 0 | 3 |

Real problems: 15 (10 LeetCode, 2 DataLemur, 3 StrataScratch). Syllabus-authored: 8. Links verified: 15/15.

Status: mapped.
