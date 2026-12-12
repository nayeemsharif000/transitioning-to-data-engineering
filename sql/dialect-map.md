# SQL dialect map

The same construct across the dialects that matter here: MySQL (LeetCode), Postgres (DataLemur, and the dialect solutions in this repo are written in), and the warehouse targets Redshift, Snowflake, BigQuery and Databricks. Check the target engine's docs before relying on an edge case — this map is a recognition aid, not a substitute.

| Construct | MySQL (LeetCode) | Postgres (DataLemur) | Redshift | Snowflake | BigQuery | Databricks |
|---|---|---|---|---|---|---|
| Filter after window function | Subquery/CTE then filter | Subquery/CTE then filter | Subquery/CTE then filter | `QUALIFY` | `QUALIFY` | `QUALIFY` |
| Truncate to month | `DATE_FORMAT(d,'%Y-%m-01')` | `DATE_TRUNC('month',d)` | `DATE_TRUNC('month',d)` | `DATE_TRUNC('month',d)` | `DATE_TRUNC(d, MONTH)` | `DATE_TRUNC('month',d)` |
| Date spine / series | Recursive CTE | `GENERATE_SERIES` | Recursive CTE / numbers table | `GENERATOR` + `SEQ4()` | `GENERATE_DATE_ARRAY` + `UNNEST` | `SEQUENCE` + `EXPLODE` |
| String aggregation | `GROUP_CONCAT(x ORDER BY y SEPARATOR ',')` | `STRING_AGG(x, ',' ORDER BY y)` | `LISTAGG(x, ',') WITHIN GROUP (ORDER BY y)` | `LISTAGG(x, ',') WITHIN GROUP (ORDER BY y)` | `STRING_AGG(x, ',' ORDER BY y)` | `COLLECT_LIST` + `ARRAY_JOIN`, or `STRING_AGG` |
| Median / percentile | No `PERCENTILE_CONT` — positional `ROW_NUMBER` workaround | `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x)` | `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x)` | `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x)`, `MEDIAN` | `PERCENTILE_CONT(x, 0.5) OVER ()`, `APPROX_QUANTILES` | `PERCENTILE_APPROX`, `MEDIAN` |
| Multi-grain subtotals | `GROUP BY … WITH ROLLUP` only | `GROUPING SETS` / `ROLLUP` / `CUBE` | `GROUPING SETS` / `ROLLUP` / `CUBE` | `GROUPING SETS` / `ROLLUP` / `CUBE` | `GROUPING SETS` / `ROLLUP` / `CUBE` | `GROUPING SETS` / `ROLLUP` / `CUBE` |
| Upsert | `INSERT … ON DUPLICATE KEY UPDATE` | `INSERT … ON CONFLICT DO UPDATE`; `MERGE` (PG15+) | `MERGE` | `MERGE` | `MERGE` | `MERGE INTO` (Delta) |
| Safe cast | `CAST` (truncates with warning) | `CAST` errors; no `TRY_CAST` | `CAST` errors | `TRY_CAST` | `SAFE_CAST` | `TRY_CAST` |
| JSON field extract | `JSON_EXTRACT(j,'$.a')`, `->>` | `j->>'a'`, `jsonb` operators | `JSON_EXTRACT_PATH_TEXT` | `j:a::string`, `PARSE_JSON` | `JSON_VALUE(j,'$.a')` | `GET_JSON_OBJECT`, `from_json` |
| Explode array to rows | `JSON_TABLE` | `UNNEST(arr)` | — (SUPER type, PartiQL) | `FLATTEN` | `UNNEST(arr)` | `EXPLODE(arr)` |
| Integer division | `5 DIV 2`; `5/2` is decimal | `5/2 = 2` (integer) | `5/2 = 2` (integer) | `5/2` is decimal | `DIV(5,2)`; `5/2` is float | `5/2` is decimal; `DIV` for integer |
| NULL-safe equality | `<=>` | `IS DISTINCT FROM` | `IS DISTINCT FROM` (via `NVL` patterns in older versions) | `EQUAL_NULL` / `IS DISTINCT FROM` | `IS DISTINCT FROM` | `<=>` |

Notes:

- LeetCode runs MySQL: no `QUALIFY`, no `PERCENTILE_CONT`, `WITH ROLLUP` only. Window functions are available (MySQL 8).
- DataLemur runs Postgres: `GENERATE_SERIES`, `STRING_AGG … ORDER BY`, regex with `~`.
- Warehouse targets support `QUALIFY` (Snowflake/BigQuery/Databricks) — the cleanest top-N-per-group form; know the subquery form for engines without it.
