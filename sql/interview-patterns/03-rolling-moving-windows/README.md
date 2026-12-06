# 03-rolling-moving-windows

Moving averages and sums over the last N days, e.g. 7-day rolling sales.

Dialect: Postgres.

## Problems to solve: 16 across 5 variations

| Variation | Problems | Easy | Medium | Hard | Syllabus |
|---|---|---|---|---|---|
| [03.1 Fixed-row 7-day rolling sum/avg](03.1-fixed-row-7-day-rolling-sum-avg/README.md) | 4 | 0 | 3 | 1 | 0 |
| [03.2 Calendar 7-day rolling, missing days must not shrink the window](03.2-calendar-7-day-rolling-missing-days-must-not-shrink-the-window/README.md) | 3 | 0 | 0 | 1 | 2 |
| [03.3 Rolling count of distinct users](03.3-rolling-count-of-distinct-users/README.md) | 3 | 1 | 0 | 0 | 2 |
| [03.4 Partial first window included, not dropped](03.4-partial-first-window-included-not-dropped/README.md) | 3 | 0 | 1 | 1 | 1 |
| [03.5 Trailing window excluding the current row](03.5-trailing-window-excluding-the-current-row/README.md) | 3 | 0 | 0 | 0 | 3 |

Real problems: 8 (3 LeetCode, 2 DataLemur, 3 StrataScratch). Syllabus-authored: 8. Links verified: 8/8.

Status: mapped.
