# 06-strings-json-and-semi-structured

Role: DE — pipeline · Build phase: C · Dialect: Postgres (see [dialect map](../../dialect-map.md)).

Extracting structure from text and semi-structured data: string functions and aggregation, e-mail validation, JSON extraction, UNNEST/FLATTEN/EXPLODE, regex. Boundary: 06 extracts structure from raw text/payloads; the modeling layer standardizes columns that already exist. Anchored by LC 2118 (string building) and LC 1517 (e-mail regex).

Status: mapped, not yet solved. Problems to solve: 25 checklist items across 8 variations, plus 1 planned must-have checklist variation below (not solved) (8 direct verified problem links; syllabus-authored drills are marked in the variation READMEs).

| Variation | Checklist items |
|---|---|
| [17.1 Split first/middle/last name](17.1-split-first-middle-last-name/README.md) | 3 |
| [17.2 Regex extraction in Postgres](17.2-regex-extraction-in-postgres/README.md) | 3 |
| [17.3 Email validation by regex](17.3-email-validation-by-regex/README.md) | 3 |
| [17.4 IP validation by split + per-segment rules](17.4-ip-validation-by-split-per-segment-rules/README.md) | 3 |
| [17.5 Extract a part (domain/username) from a string](17.5-extract-a-part-domain-username-from-a-string/README.md) | 3 |
| [17.6 Split a delimited string into rows](17.6-split-a-delimited-string-into-rows/README.md) | 3 |
| [17.7 String aggregation per group, distinct + sorted](17.7-string-aggregation-per-group-distinct-sorted/README.md) | 4 |
| [17.8 Clean/normalise text](17.8-clean-normalise-text/README.md) | 3 |

## native-array-struct-map (must-have, added 2026-12-11 — planned, not solved)

- [ ] Native ARRAY / STRUCT / MAP construction and indexing, nested-field access, map keys/values, higher-order transforms and aggregation over collections, correlated UNNEST, safe indexing, empty vs NULL collections.

## Optional lower-priority entry (added 2026-12-11 — not counted in core totals, not solved)

- [ ] Collation and string-comparison semantics: case/accent sensitivity, locale sorting, Unicode normalization, trailing spaces; effects on joins, grouping, sorting and dedup.
