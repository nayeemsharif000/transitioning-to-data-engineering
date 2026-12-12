# 01-window-function-transforms

Role: both · Build phase: A · Dialect: Postgres (see [dialect map](../../dialect-map.md)).

The transform step that computes derived values over ordered partitions. One skeleton family: window functions — ROW_NUMBER / RANK, LAG/LEAD, window frames, cumulative sums. "Latest per key" lives only in 03; 01 keeps most-recent-N.

Status: mapped, not yet solved. Problems to solve: 166 checklist items across 38 variations (127 direct verified problem links; syllabus-authored drills and held items are marked in the variation READMEs).

| Variation group | Variations | Checklist items |
|---|---|
| [gaps-islands-and-streaks](gaps-islands-and-streaks/README.md) | 6 | 28 |
| [running-and-rolling-windows](running-and-rolling-windows/README.md) | 11 | 36 |
| [sessionization-and-event-sequencing](sessionization-and-event-sequencing/README.md) | 9 | 34 |
| [top-n-ranking-and-ties](top-n-ranking-and-ties/README.md) | 12 | 68 |
