# 09-pivoting-conditional-aggregation

Turn rows into columns, e.g. monthly sales per product. Uses CASE inside SUM / COUNT.

Dialect: Postgres.

## Problems to solve: 23 across 7 variations

| Variation | Problems | Easy | Medium | Hard | Syllabus |
|---|---|---|---|---|---|
| [09.1 Monthly transactions by state](09.1-monthly-transactions-by-state/README.md) | 3 | 0 | 2 | 0 | 1 |
| [09.2 Sales by day of week, missing days → 0](09.2-sales-by-day-of-week-missing-days-0/README.md) | 3 | 0 | 0 | 2 | 1 |
| [09.3 Pivot without PIVOT, with ordering inside columns](09.3-pivot-without-pivot-with-ordering-inside-columns/README.md) | 3 | 0 | 1 | 1 | 1 |
| [09.4 YoY/QoQ pivoted across time in one query](09.4-yoy-qoq-pivoted-across-time-in-one-query/README.md) | 3 | 0 | 1 | 1 | 1 |
| [09.5 Percentage split across columns](09.5-percentage-split-across-columns/README.md) | 4 | 0 | 3 | 1 | 0 |
| [09.6 Pivot with a derived category + zero-fill for missing combos](09.6-pivot-with-a-derived-category-zero-fill-for-missing-combos/README.md) | 4 | 1 | 1 | 2 | 0 |
| [09.7 Unpivot, columns → rows](09.7-unpivot-columns-rows/README.md) | 3 | 1 | 1 | 0 | 1 |

Real problems: 18 (14 LeetCode, 2 DataLemur, 2 StrataScratch). Syllabus-authored: 5. Links verified: 18/18.

Status: mapped.
