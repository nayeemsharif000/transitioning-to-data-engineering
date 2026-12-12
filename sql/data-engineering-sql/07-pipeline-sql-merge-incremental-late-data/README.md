# 07 — Pipeline SQL: MERGE, incremental loads and late data

Role: DE — pipeline

Status: planned. These are authored exercises, not platform problems. Nothing in this folder is solved yet.

This folder exists so the full SQL map is visible before the work is done. A category is complete only when each item below has a dataset, a runnable solution, expected output, a traps note and an at-scale note.

## Planned variations (6)

- [ ] MERGE upsert — insert new rows, update changed rows, leave unchanged rows alone
- [ ] Partition overwrite — replace one partition without touching the rest
- [ ] Watermark with lookback — incremental load that safely re-reads a small overlap window
- [ ] Out-of-order latest-wins — late events must not overwrite newer state
- [ ] SCD Type 2 via MERGE — close the old validity row and open the new one
- [ ] Idempotent backfill — running the same load twice produces the same result

## Done when

For every variation, I can explain the failure it prevents, write the SQL without copying, and state what breaks at a billion rows.
