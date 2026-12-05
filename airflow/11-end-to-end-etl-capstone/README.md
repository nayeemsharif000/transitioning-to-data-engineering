# 11-end-to-end-etl-capstone

Daily NYC-taxi-style pipeline: sensor waits for file -> Spark/dbt/SQL task (orchestrated, not implemented in Airflow) -> load -> branch on row-count -> alert on failure; backfill + rerun a 7-day window with no duplicates.

Planned: 3 labs.

Status: planned.
