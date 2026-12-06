# 07-anti-joins

Rows in one table but not the other, e.g. customers who never ordered. Uses NOT EXISTS / LEFT JOIN ... IS NULL.

Dialect: Postgres.

## Problems to solve: 18 across 5 variations

| Variation | Problems | Easy | Medium | Hard | Syllabus |
|---|---|---|---|---|---|
| [07.1 Customers who never ordered](07.1-customers-who-never-ordered/README.md) | 5 | 3 | 2 | 0 | 0 |
| [07.2 Missing information across two tables](07.2-missing-information-across-two-tables/README.md) | 4 | 1 | 1 | 2 | 0 |
| [07.3 Users with no activity in a period](07.3-users-with-no-activity-in-a-period/README.md) | 3 | 1 | 1 | 0 | 1 |
| [07.4 Anti-join where the key can be NULL](07.4-anti-join-where-the-key-can-be-null/README.md) | 3 | 1 | 0 | 0 | 2 |
| [07.5 Time-bounded anti-join, never in last N days but did before](07.5-time-bounded-anti-join-never-in-last-n-days-but-did-before/README.md) | 3 | 0 | 1 | 0 | 2 |

Real problems: 13 (10 LeetCode, 1 DataLemur, 2 StrataScratch). Syllabus-authored: 5. Links verified: 13/13.

Status: mapped.
