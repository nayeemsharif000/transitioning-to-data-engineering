# data-engineering-sql

SQL categorised by data-engineering job, not by plain SQL pattern. Data engineering and analytics engineering are one merged role, so both live under this single parent; the DE/AE distinction is a label in each folder README (`Role: DE — pipeline` / `Role: AE — modeling layer` / `Role: both`), not a directory split.

Status: mapped, not yet solved. Every variation README lists its problems with direct links to LeetCode, DataLemur or StrataScratch. No solutions are claimed for problems not yet solved.

## The complete 10-folder map

| Folder | Role | Build phase | Variations | Checklist items |
|---|---|---|---|---|
| [00-foundations-null-and-execution-traps](00-foundations-null-and-execution-traps/README.md) | DE — pipeline | A | 5 items (README headings) | 2 linked drills + checklist |
| [01-window-function-transforms](01-window-function-transforms/README.md) | both | A | 38 | 166 |
| [02-joins-grain-and-hierarchies](02-joins-grain-and-hierarchies/README.md) | both | A (joins group) / C (self-joins group) | 14 | 53 |
| [03-dedup-and-data-quality](03-dedup-and-data-quality/README.md) | both | A | 6 | 27 |
| [04-analytical-aggregations-and-cohorts](04-analytical-aggregations-and-cohorts/README.md) | AE — modeling layer | B (conditional-aggregation + funnels groups) / C (medians group) | 24 | 100 |
| [05-time-validity-and-date-spines](05-time-validity-and-date-spines/README.md) | both | B (period-over-period group) / C (intervals group) | 16 | 67 |
| [06-strings-json-and-semi-structured](06-strings-json-and-semi-structured/README.md) | DE — pipeline | C | 8 | 25 |
| [07-pipeline-sql-merge-incremental-late-data](07-pipeline-sql-merge-incremental-late-data/README.md) | DE — pipeline | D | 6 planned (authored) | checklist — not solved |
| [08-query-optimization-and-explain](08-query-optimization-and-explain/README.md) | DE — pipeline | D | 5 planned (authored) | checklist — not solved |
| [09-modeling-layer](09-modeling-layer/README.md) | AE — modeling layer | D | 18 planned (authored, 4 groups) | checklists — not solved |

Directory rule: grouped folders (01, 02, 04, 05 and 09) use `folder/group/variation/`; single-family folders (03, 06, 07 and 08) use `folder/variation/`; 00 uses README headings. Folders 07–09 currently hold planned checklists at folder/group level; variation folders are added as each authored exercise is built.

Variation counts for 00–06 are the variation folders that exist today (106, after 13 dedupe demotions to traps sections and 4 new variations: row-swap, strictly-increasing LAG, relational division, join-at-right-grain). Folders 07–09 list 29 planned authored variations (6 + 5 + 18), so the full map is visible before the work is done. The approved plan estimates ~150 variations in total; recount after authoring.

## Totals (honest)

- 201 verified unique real problems (183 base + 1 newly verified + 17 addable must-dos added 2026-12-11).
- 423 counted slots in the base map (313 verified real + 110 syllabus), **of which 66 are empty "to be authored" placeholders** — flagged, not a clean verified base.
- 440 provisional slots after adding the 17 must-dos (still including the 66 placeholders; provisional until the per-variation floor is ruled).
- Dedupe rule: edge-case-only entries (same problem, same code, different edge case) are "traps" sections inside the parent variation, not separate variations.
- Excluded from totals until a live page is found: SS Year Over Year Growth, SS User Sessions (marked HELD in their variation READMEs).

## Held must-dos (5 — identity unresolved, not added, no invented URLs)

- DL Top 3 Artists By Streams — no live page found; identity unresolved (not confirmed distinct from Top Fans Rank while unlinked).
- SS Popularity of Hackers by Country — candidate URL 404s.
- SS Hosts With No Properties — candidate URL 404s.
- SS Cities With Multiple Airports — candidate URL 404s.
- SS Users With Multiple Purchases in Consecutive Months — candidate URL 404s.

## Build order (Phases A–D)

Merged folder numbers group DE work categories with authored-only folders (07–09) last, while build order follows Phases A–D (drilling high-frequency real-problem shapes first and building mixed folders by phase group).

| Phase | What | Folders / groups |
|---|---|---|
| A — real-problem core, first | Foundations, window-function transforms, joins, dedup | 00, 01, 02 (joins group), 03 |
| B — reporting shapes | Conditional aggregation, funnels/retention, period-over-period | 04 (conditional-aggregation + funnels groups), 05 (period-over-period group) |
| C — modeling shapes | SCD2/as-of, medians, self-joins/recursive, strings | 05 (intervals group), 04 (medians group), 02 (self-joins group), 06 |
| D — authored, one at a time, time-boxed | Pipeline SQL, optimization, modeling layer | 07, 08, 09 (groups A→D) |

Done-criteria per category: recognise the shape in 30 seconds, write the skeleton cold, know the traps cold, handle the follow-up, state billion-row behaviour.

## Planned authored folders (07, 08, 09 — visible, not solved)

All three folders are visible from the start so the complete scope is clear. Visibility is not completion: every item is marked planned until it has an authored dataset, a runnable solution, expected output, a traps note and an at-scale line. Phases A and B should meet the done-criteria first, after which Phases C and D may interleave, with D time-boxed. One shared raw schema should be authored once and reused across 07, 08 and 09. Shortfall priority if time runs short: 07, then 08, then 09 groups B (marts) and D (tests).

Planned authored contents — 07 pipeline-sql-merge-incremental-late-data (~6): MERGE upserts, partition overwrite, watermarks with lookback, out-of-order latest-wins, SCD2 via MERGE, idempotent backfill. 08 query-optimization-and-explain (~5): reading EXPLAIN, sargable predicates, predicate pushdown, skew, rewriting correlated subqueries, COUNT DISTINCT cost. 09 modeling-layer (~18): staging-and-conforming-models (6), marts-facts-and-dimensions (4), metrics-and-additivity (3), tests-as-sql (5).
