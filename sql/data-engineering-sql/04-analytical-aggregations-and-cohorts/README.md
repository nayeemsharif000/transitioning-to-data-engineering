# 04-analytical-aggregations-and-cohorts

Role: AE — modeling layer · Build phase: B (conditional-aggregation + funnels groups) / C (medians group) · Dialect: Postgres (see [dialect map](../../dialect-map.md)).

Groups analytical reporting query families that produce business figures—conditional/multi-grain aggregation (CASE WHEN, GROUPING SETS/ROLLUP/CUBE), funnel/cohort retention, and percentiles/outliers—bridging into the modeling layer (09) where metrics are standardized. One job: produce accurate analytical summaries and business metrics with clear grain and denominator handling. Percentiles are grouped here by production use rather than skeleton; cross-link them to 01 for ROW_NUMBER/NTILE.

Status: mapped, not yet solved. Problems to solve: 100 checklist items across 24 variations (84 direct verified problem links; syllabus-authored drills and held items are marked in the variation READMEs).

| Variation group | Variations | Checklist items |
|---|---|
| [conditional-aggregation-pivot-and-multi-grain](conditional-aggregation-pivot-and-multi-grain/README.md) | 7 | 27 |
| [funnels-cohorts-and-retention](funnels-cohorts-and-retention/README.md) | 11 | 52 |
| [medians-percentiles-and-outliers](medians-percentiles-and-outliers/README.md) | 6 | 21 |

## Optional lower-priority entries (added 2026-12-11 — not counted in core totals, not solved)

- [ ] UNPIVOT / wide-to-long, NULL handling, `UNION ALL` / UNNEST alternatives (PIVOT itself is already covered above).
- [ ] Approximate aggregations: `APPROX_COUNT_DISTINCT`, approximate quantiles, HyperLogLog/sketches, sampling, accuracy–performance trade-off (cross-link: COUNT DISTINCT cost in 08).
