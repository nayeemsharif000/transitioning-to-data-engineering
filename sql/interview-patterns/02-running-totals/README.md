# 02-running-totals

Cumulative totals over time, e.g. running revenue or balance by month. Uses SUM() OVER (ORDER BY).

Dialect: Postgres.

## Problems to solve: 17 across 5 variations

| Variation | Problems | Easy | Medium | Hard | Syllabus |
|---|---|---|---|---|---|
| [02.1 Plain running total per group](02.1-plain-running-total-per-group/README.md) | 5 | 0 | 2 | 3 | 0 |
| [02.2 Running total that resets per period](02.2-running-total-that-resets-per-period/README.md) | 3 | 0 | 0 | 0 | 3 |
| [02.3 Running total with a condition / exclusion](02.3-running-total-with-a-condition-exclusion/README.md) | 3 | 0 | 1 | 2 | 0 |
| [02.4 Cumulative until a threshold is crossed](02.4-cumulative-until-a-threshold-is-crossed/README.md) | 3 | 0 | 2 | 1 | 0 |
| [02.5 ROWS vs RANGE frame trap](02.5-rows-vs-range-frame-trap/README.md) | 3 | 0 | 0 | 0 | 3 |

Real problems: 11 (7 LeetCode, 1 DataLemur, 3 StrataScratch). Syllabus-authored: 6. Links verified: 11/11.

Status: mapped.
