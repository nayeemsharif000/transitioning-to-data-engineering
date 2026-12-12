# 07 — Pipeline SQL: MERGE, incremental loads and late data

Role: DE — pipeline

Status: planned. These are authored exercises, not platform problems. Nothing in this folder is solved yet.

This folder exists so the full SQL map is visible before the work is done. A category is complete only when each item below has a dataset, a runnable solution, expected output, a traps note and an at-scale note.

## Planned variations (10)

- [ ] MERGE upsert — insert new rows, update changed rows, leave unchanged rows alone
- [ ] Partition overwrite — replace one partition without touching the rest
- [ ] Watermark with lookback — incremental load that safely re-reads a small overlap window
- [ ] Out-of-order latest-wins — late events must not overwrite newer state
- [ ] SCD Type 2 via MERGE — close the old validity row and open the new one
- [ ] Idempotent backfill — running the same load twice produces the same result
- [ ] DDL/DML and table lifecycle — CREATE/ALTER/DROP/TRUNCATE, INSERT/UPDATE/DELETE/MERGE, CTAS, temp vs permanent, views vs materialized views, constraints/keys/defaults/nullability
- [ ] Transactions, ACID and isolation — boundaries, isolation levels, dirty/non-repeatable/phantom reads, concurrent writes and conflicts, locking/deadlocks/retries, transactional vs non-transactional operations
- [ ] CDC merge and tombstones — log vs polling, INSERT/UPDATE/DELETE operation flags, before/after images, soft vs hard deletes and tombstones, offsets/ordering/replay, out-of-order CDC batches, snapshot + log reconciliation, staging + MERGE, delete propagation

- [ ] Stored procedure for an incremental/backfill load, with error handling and logging, plus cursor/scalar-UDF to set-based rewrite — procedure vs function, cursor vs set-based, why scalar UDFs are slow (promoted from optional to must-have by Claude final verification, 2026-12-11)

## Optional lower-priority entries (not counted in the 10, not solved)

- [ ] Streaming SQL — event vs processing time, event-time windows, streaming aggregations/joins, watermarks and late events, state expiration, output modes, checkpoint/restart
- [ ] Time travel / zero-copy clone / restore — query historical state, undelete, compare versions (Snowflake/Delta)

## Done when

For every variation, I can explain the failure it prevents, write the SQL without copying, and state what breaks at a billion rows.
