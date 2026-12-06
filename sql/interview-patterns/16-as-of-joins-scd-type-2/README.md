# 16-as-of-joins-scd-type-2

Point-in-time joins and slowly changing dimensions, e.g. price or status as of a given date.

Dialect: Postgres.

## Problems to solve: 17 across 5 variations

| Variation | Problems | Easy | Medium | Hard | Syllabus |
|---|---|---|---|---|---|
| [16.1 Price/version in force at transaction time](16.1-price-version-in-force-at-transaction-time/README.md) | 4 | 1 | 3 | 0 | 0 |
| [16.2 Latest record before a date, no end date stored](16.2-latest-record-before-a-date-no-end-date-stored/README.md) | 4 | 1 | 3 | 0 | 0 |
| [16.3 Total covered time from start/stop pairs](16.3-total-covered-time-from-start-stop-pairs/README.md) | 3 | 1 | 0 | 2 | 0 |
| [16.4 Building SCD Type 2 ranges from a change log](16.4-building-scd-type-2-ranges-from-a-change-log/README.md) | 3 | 0 | 2 | 1 | 0 |
| [16.5 Open-ended current version, NULL end date = still live](16.5-open-ended-current-version-null-end-date-still-live/README.md) | 3 | 0 | 2 | 1 | 0 |

Real problems: 17 (14 LeetCode, 3 DataLemur, 0 StrataScratch). Syllabus-authored: 0. Links verified: 17/17.

Status: mapped.
