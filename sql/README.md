# SQL

SQL categorised by data-engineering job. Start with the shape-recognition index, then drill the folder it points to.

- [`data-engineering-sql/`](data-engineering-sql/README.md) — the complete 10-folder DE SQL map (00–06 hold linked problems; 07–09 hold planned authored checklists), ~150 planned variations, problems listed with direct LeetCode / DataLemur / StrataScratch links. Status: mapped, not yet solved.
- [`dialect-map.md`](dialect-map.md) — the same construct across MySQL (LeetCode), Postgres (DataLemur), Redshift, Snowflake, BigQuery and Databricks.
- [`case-studies/`](case-studies/README.md) — business case studies and the fraud scenario index. Fraud is a scenario, not a SQL shape; each scenario cross-links the variation that drills its shape.

Dialect for solutions: Postgres, unless a problem's platform dictates otherwise.

## Shape-recognition index — prompt phrasing → family → skeleton

| If the prompt says… | Go to | Skeleton |
|---|---|---|
| "top N per group", "highest/second-highest", "rank with ties" | 01 · top-n-ranking-and-ties | `ROW_NUMBER`/`RANK`/`DENSE_RANK` over partition, cutoff filter |
| "running total", "rolling 7-day", "cumulative until…" | 01 · running-and-rolling-windows | Window frame `ROWS`/`RANGE BETWEEN`, cumulative `SUM` |
| "consecutive days", "longest streak", "gaps" | 01 · gaps-islands-and-streaks | `ROW_NUMBER` minus date arithmetic = island key |
| "first/last event", "session", "previous/next row", "swap adjacent" | 01 · sessionization-and-event-sequencing | `LAG`/`LEAD`, cumulative-sum session id |
| "customers who never…", "missing in the other table", "bought ALL products" | 02 · joins-grain-anti-joins-and-set-logic | Anti-join (`NOT EXISTS`), grain check, relational division `COUNT(DISTINCT)=total` |
| "manager hierarchy", "all reports", "pairs", "cycle A→B→C→A" | 02 · self-joins-hierarchies-and-recursive-ctes | Self-join; recursive CTE with cycle guard |
| "keep latest per key", "remove duplicates", "reconcile source vs target" | 03 · dedup-and-data-quality | `ROW_NUMBER()=1` per key; duplicate detection |
| "pivot", "percentage split", "subtotals by region and overall" | 04 · conditional-aggregation-pivot-and-multi-grain | `SUM(CASE WHEN…)`, `GROUPING SETS`/`ROLLUP`/`CUBE` |
| "conversion rate", "retention", "cohort", "churn" | 04 · funnels-cohorts-and-retention | Denominator-safe conditional aggregation; cohort month × activity month |
| "median", "90th percentile", "outliers" | 04 · medians-percentiles-and-outliers | Positional statistics; `PERCENTILE_CONT` where available |
| "month-over-month", "year-over-year", "missing months/days" | 05 · period-over-period-and-date-spines | Date spine + `LAG`; zero-fill missing periods |
| "price in force at the time", "SCD Type 2", "overlapping intervals" | 05 · intervals-scd-type-2-and-as-of-joins | Range join on validity window; open-ended NULL end date |
| "parse the email/domain", "JSON field", "list as one string" | 06 · strings-json-and-semi-structured | Regex/string functions, JSON extraction, `STRING_AGG` |
| "`!=` drops rows", "NOT IN returns nothing", "integer division" | 00 · foundations | Three-valued NULL logic; execution order; cast before dividing |

Authored folders 07 (pipeline SQL: MERGE/incremental/late data), 08 (query optimization/EXPLAIN) and 09 (modeling layer) are visible as planned checklists — see the [parent README](data-engineering-sql/README.md). They are part of the complete map, but nothing in them is solved yet.

## Old → new mapping

The previous 21 interview-pattern folders were merged into DE categories on 2026-12-11: top-N + ranking-with-ties + running/rolling + gaps/islands + sessionization → 01; anti-joins + self-joins/recursive → 02; deduplication (+ duplicate-transaction detection) → 03; pivoting + funnel + retention + median/percentiles (+ salary bands, anomaly outliers) → 04; period-over-period + date-spine + as-of/SCD2 + overlapping intervals → 05; text-parsing → 06. Fraud/anomaly dissolved into the families above by shape, with scenarios indexed in `case-studies/`. Edge-case-only variations became "traps" sections inside their parent variation.
