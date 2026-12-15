---
name: etl
description: Conventions for ETL: acquiring external datasets, staging them, loading and transforming them into a database, and recording provenance. TypeScript scripts for running .sql files in DuckDB, all transformation in SQL, and no dbt, Airflow or other ETL tool; Use whenever fetching, importing or loading datasets, writing a load or transform step, building a warehouse or research database, or tracking where data came from.
---

# ETL

How Thomas's projects fetch external data, stage it and load it into a database.

> **Placeholder.** Sections marked _TBD_ are not decided yet.
> Where one applies, do not guess: ask Thomas, then send the answer to the `Skills` agent (see `kejser-code:skill-updates`).

## What's settled

- The target database follows `kejser-code:database`: naming, keys, types, NULL rules.
- DuckDB is the ETL engine, and holds staged and loaded analytics data.
- ETL is TypeScript scripts that run `.sql` files in DuckDB, through the `duckdb-access` package (see `kejser-code:database`).
  - SQL does all reading, transforming and writing: `read_csv`, `read_parquet` and `read_json` load files, and `.sql` files transform them.
  - TypeScript fetches sources, decides which `.sql` files run in what order with which parameters, wraps a load that must land whole in a transaction, and logs.
  - TypeScript never transforms data: no loops reshaping, joining, filtering, aggregating or cleaning rows.
  - TypeScript may pass data through untouched, such as writing a downloaded file to staging for DuckDB to read.
- Transforms are SQL in `.sql` files, run as they are, with bound parameters; TypeScript never assembles them from strings.
- Never dbt, Airflow, Dagster, Prefect, Luigi, Mage, Meltano, Airbyte, Fivetran, SSIS, Spark or any other ETL or orchestration tool or framework.
- An app that reads a database an ETL job rebuilds opens it with `readOnly: true, reopenOnChange: true`.

## TBD: fill in before relying on this skill

- Source acquisition: how datasets are fetched (download, API, scrape), where credentials come from, rate limits.
- Licensing and provenance: how each source's URL, licence, version and fetch date are recorded, and how a loaded row traces back to its source.
- Raw and staging layout: where raw downloads live, whether they are committed, and the staging schema or file layout.
- Script conventions: script layout, how scripts are run, how they find their `.sql` files.
- Re-runs: idempotent loads, full rebuild versus incremental, and how a rebuilt file replaces the live one.
- Validation and rejected rows: checks run after a load, where rejected rows go, and what fails the run.
- Scheduling: manual, cron or CI (never an orchestration tool), and how failures are reported.

## Updating this skill

When a convention is decided, send it to the `Skills` agent.
The agent replaces the _TBD_ bullet with the concrete rule and moves it into [What's settled](#whats-settled).
