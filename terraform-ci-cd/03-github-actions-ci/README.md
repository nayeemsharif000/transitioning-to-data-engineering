# 03-github-actions-ci

PR workflow: sqlfluff lint + black/ruff + terraform fmt -check + terraform validate; dbt compile + dbt test --select state:modified+ (Slim CI); Airflow DAG validation (parse/import every DAG, fail on error).

Planned: 3 exercises.

Status: planned.
