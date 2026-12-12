# 02-joins-grain-and-hierarchies

Role: both · Build phase: A (joins group) / C (self-joins group) · Dialect: Postgres (see [dialect map](../../dialect-map.md)).

One job: relating rows within and across tables. Across tables: grain control and fan-out, anti-joins, set logic (relational division included). Within a table: self-joins, hierarchies and recursive traversal, with the cycle guard kept in the recursive group.

Status: mapped, not yet solved. Problems to solve: 53 checklist items across 14 variations, plus 1 planned must-have checklist variation below (not solved) (42 direct verified problem links; syllabus-authored drills and held items are marked in the variation READMEs).

| Variation group | Variations | Checklist items |
|---|---|
| [joins-grain-anti-joins-and-set-logic](joins-grain-anti-joins-and-set-logic/README.md) | 6 | 19 |
| [self-joins-hierarchies-and-recursive-ctes](self-joins-hierarchies-and-recursive-ctes/README.md) | 8 | 34 |

## subqueries-and-non-recursive-ctes (must-have, added 2026-12-11 — planned, not solved)

- [ ] Scalar and multi-row subqueries; correlated vs non-correlated; derived tables; `EXISTS` / `NOT EXISTS`; non-recursive CTE chains, dependencies and reuse (recursive CTEs stay in the hierarchies group). Optional dialect technique: `LATERAL` / `CROSS APPLY`.
