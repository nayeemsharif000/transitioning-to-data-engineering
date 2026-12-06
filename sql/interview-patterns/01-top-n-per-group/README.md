# 01-top-n-per-group

Top N rows in each group, e.g. top 3 products per category, highest-paid employee per department. Uses ROW_NUMBER / RANK.

Dialect: Postgres.

## Problems to solve: 44 across 8 variations

| Variation | Problems | Easy | Medium | Hard | Syllabus |
|---|---|---|---|---|---|
| [01.1 Top N by value, ties kept](01.1-top-n-by-value-ties-kept/README.md) | 12 | 1 | 8 | 3 | 0 |
| [01.2 Most recent N per group by date](01.2-most-recent-n-per-group-by-date/README.md) | 5 | 2 | 2 | 1 | 0 |
| [01.3 Top per group, ranked value via a join](01.3-top-per-group-ranked-value-via-a-join/README.md) | 4 | 0 | 4 | 0 | 0 |
| [01.4 Aggregate-then-rank](01.4-aggregate-then-rank/README.md) | 7 | 0 | 4 | 3 | 0 |
| [01.5 Top N by composite key (value, then date/id tiebreak)](01.5-top-n-by-composite-key-value-then-date-id-tiebreak/README.md) | 3 | 0 | 2 | 0 | 1 |
| [01.6 Top N and bottom N in one query](01.6-top-n-and-bottom-n-in-one-query/README.md) | 3 | 0 | 0 | 3 | 0 |
| [01.7 N supplied per group by another table](01.7-n-supplied-per-group-by-another-table/README.md) | 3 | 0 | 0 | 0 | 3 |
| [01.8 Second-highest per group](01.8-second-highest-per-group/README.md) | 7 | 0 | 4 | 3 | 0 |

Real problems: 40 (20 LeetCode, 5 DataLemur, 15 StrataScratch). Syllabus-authored: 4. Links verified: 40/40.

Status: mapped.
