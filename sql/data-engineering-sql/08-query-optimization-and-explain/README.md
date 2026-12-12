# 08 — Query optimization and EXPLAIN

Role: DE — pipeline

Status: planned. These are authored exercises, not platform problems. Nothing in this folder is solved yet.

This folder exists so the full SQL map is visible before the work is done. Reading an `EXPLAIN` plan is the shared skill across all seven variations.

## Planned variations (7)

- [ ] Sargable predicates — rewrite filters so an index or partition can be used
- [ ] Predicate pushdown — filter early instead of scanning and joining everything
- [ ] Skew — one hot key makes one worker do most of the work
- [ ] Rewrite correlated subqueries — replace row-by-row work with a join or window
- [ ] COUNT DISTINCT cost — exact distinct counts at scale and when approximation is acceptable
- [ ] Indexes and physical table design — B-tree/composite/covering indexes, selectivity, index vs table scan, partitioning and pruning, clustering/sort/distribution keys, indexes vs warehouse layout
- [ ] Cloud warehouse cost optimization — bytes scanned, slots/compute/credits, scan and column reduction, partition/cluster for cost, caching, materialization, incremental vs full recompute, performance–cost trade-off

## Done when

For every variation, I can read the plan, name the expensive step, rewrite the query, and explain the trade-off at a billion rows.
