# 00-foundations-null-and-execution-traps

Role: DE — pipeline · Build phase: A · Dialect: Postgres (see [dialect map](../../dialect-map.md)).

The NULL / execution-order / UNION trap checklist that guards every incremental load, explicitly including integer division and type coercion. One job: don't silently drop or duplicate rows.

This folder uses README headings only — no variation subfolders. Items are a timed checklist, plus the foundation drills below. Status: mapped, not yet solved.

## null-and-boolean-traps

- `referee_id != 2` drops NULL referees — three-valued logic: `!=` with NULL is UNKNOWN, not true. Use `IS DISTINCT FROM` / `COALESCE` deliberately.
- `NOT IN (subquery)` returns no rows if the subquery contains a NULL. Prefer `NOT EXISTS`.
- `= NULL` never matches; use `IS NULL`. `COUNT(col)` skips NULLs; `COUNT(*)` does not.
- [ ] [LC 584 Find Customer Referee](https://leetcode.com/problems/find-customer-referee/) — Easy, LeetCode — the classic NULL trap (must-do added 2026-12-11)

## execution-order-and-union-traps

- Logical order: FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT. Aliases from SELECT are not visible in WHERE.
- `UNION` deduplicates (and sorts/hashes); `UNION ALL` keeps duplicates and is cheaper. Pick deliberately.
- Integer division: `5/2 = 2` in Postgres/MySQL integer contexts — cast before dividing for ratios.
- Type coercion: comparing text to numbers/dates coerces silently in some dialects and errors in others; cast explicitly, especially on join/filter keys (also blocks index/partition pruning).

## foundation-filter-and-count-drills

- [ ] [SS 9847 Workers by Department Since April](https://platform.stratascratch.com/coding/9847-find-the-number-of-workers-by-department) — StrataScratch — date-threshold filter plus count (must-do added 2026-12-11)
- SS Cities With Multiple Airports — HELD: no live page found (candidate URL 404s); identity unresolved, not added. See the held list in the [parent README](../README.md).

## case-and-conditional-logic (must-have, added 2026-12-11 — planned, not solved)

- [ ] Searched vs simple `CASE`, nested `CASE`, `COALESCE` / `NULLIF`, and how NULL and type conversion interact inside conditional logic; classify rows without silently dropping them.

## safe-casting-error-handling-collation-timezone-traps (must-have, added 2026-12-11 — planned, not solved)

- [ ] Safe casting and conversion-error handling: `TRY_CAST` / `SAFE_CAST` / `TRY_TO_NUMBER` / `TRY_TO_DATE`; invalid input and overflow; failed conversion vs legitimate NULL; route rejected records instead of crashing or silently nulling them.
- [ ] Collation traps: case/accent sensitivity and trailing spaces change equality, joins, grouping and dedup (detail also captured as an optional entry in 06).
- [ ] Timezone traps at foundation level: never compare naive local timestamps across zones (full semantics in 05).
