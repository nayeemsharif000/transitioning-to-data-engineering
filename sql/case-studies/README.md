# SQL Case Studies

Business case studies with a custom dataset, a business question, and a full SQL solution. Separate from the DE-category folders in [`sql/data-engineering-sql/`](../data-engineering-sql/README.md).

Status: planned. No case study is claimed complete until its dataset, question and solution are in this folder.

## Fraud scenario index

Fraud is a scenario, not a SQL shape. Each scenario below cross-links the variation that drills its shape in `data-engineering-sql/`; the scenario itself is worked here as a case study.

| Scenario | SQL shape | Drill it in |
|---|---|---|
| Cyclic money movement A→B→C→A | Two self-joins or a recursive CTE with a cycle guard | [02 · self-joins-hierarchies-and-recursive-ctes](../data-engineering-sql/02-joins-grain-and-hierarchies/self-joins-hierarchies-and-recursive-ctes/README.md) — authored variation `18.2-cyclic-money-movement-a-b-c-a` (not counted toward totals until authored) |
| Duplicate / repeated payments | Windowed dedup on amount + account + short window | [03 · dedup-and-data-quality](../data-engineering-sql/03-dedup-and-data-quality/README.md) |
| Velocity — many transactions in N minutes | Rolling window count | [01 · running-and-rolling-windows](../data-engineering-sql/01-window-function-transforms/running-and-rolling-windows/README.md) |
| Shared device / account across users | Pair self-join on the shared identifier | [02 · self-joins-hierarchies-and-recursive-ctes](../data-engineering-sql/02-joins-grain-and-hierarchies/self-joins-hierarchies-and-recursive-ctes/README.md) |
| Compensation / amount outliers | Percentile / outlier detection | [04 · medians-percentiles-and-outliers](../data-engineering-sql/04-analytical-aggregations-and-cohorts/medians-percentiles-and-outliers/README.md) |
