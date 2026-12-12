# 05-time-validity-and-date-spines

Role: both · Build phase: B (period-over-period group) / C (intervals group) · Dialect: Postgres (see [dialect map](../../dialect-map.md)).

Combines time-validity modeling (SCD2, intervals, as-of joins, NULL end dates) with time-series completeness and period comparisons (date spines, YoY/MoM) so time handling is consistent across dimensions and reporting facts. One job: time is modeled accurately without broken validity windows or missing periods. The two groups remain separate directories.

Status: mapped, not yet solved. Problems to solve: 67 checklist items across 16 variations (46 direct verified problem links; syllabus-authored drills and held items are marked in the variation READMEs).

| Variation group | Variations | Checklist items |
|---|---|
| [intervals-scd-type-2-and-as-of-joins](intervals-scd-type-2-and-as-of-joins/README.md) | 9 | 35 |
| [period-over-period-and-date-spines](period-over-period-and-date-spines/README.md) | 7 | 32 |
