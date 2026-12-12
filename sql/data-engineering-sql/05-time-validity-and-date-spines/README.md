# 05-time-validity-and-date-spines

Role: both · Build phase: B (period-over-period group) / C (intervals group) · Dialect: Postgres (see [dialect map](../../dialect-map.md)).

Combines time-validity modeling (SCD2, intervals, as-of joins, NULL end dates) with time-series completeness and period comparisons (date spines, YoY/MoM) so time handling is consistent across dimensions and reporting facts. One job: time is modeled accurately without broken validity windows or missing periods. The two groups remain separate directories.

Status: mapped, not yet solved. Problems to solve: 67 checklist items across 16 variations, plus 1 planned must-have checklist variation below (not solved) (46 direct verified problem links; syllabus-authored drills and held items are marked in the variation READMEs).

| Variation group | Variations | Checklist items |
|---|---|
| [intervals-scd-type-2-and-as-of-joins](intervals-scd-type-2-and-as-of-joins/README.md) | 9 | 35 |
| [period-over-period-and-date-spines](period-over-period-and-date-spines/README.md) | 7 | 32 |

## timezone-and-timestamp-semantics (must-have, added 2026-12-11 — planned, not solved)

- [ ] UTC vs local time; `timestamptz` vs naive `timestamp`; conversion; DST ambiguous and nonexistent times; calendar date vs UTC date; business-day boundaries; timezone-aware comparisons.
