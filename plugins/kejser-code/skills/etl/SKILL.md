---
name: etl
description: How Thomas's projects fetch, stage and load external data: TypeScript scripts that download files and run .sql files in DuckDB, all transformation in SQL, a staging schema, and partitioned loads. Use whenever fetching, importing or loading datasets or writing a load or transform step.
---

# ETL

How Thomas's projects fetch external data, stage it and load it into a database.

> **Placeholder.** Sections marked _TBD_ are not decided yet.
> Where one applies, do not guess: ask Thomas, then send the answer to the `Skills` agent (see `kejser-code:skill-updates`).

## Database ETL Schema

- Data imported is first put into the schema `staging` which uses the same naming as the source files
- Data types are chosen to match the source data and be flexible enough to hold even bad values
- Data is then transformed into the target schema, which follows `kejser-code:database` conventions.
- During load, source rows are checked for referential integrity.
  - Do not use DuckDB foreign keys, instead check in SQL and log any rows that fail the check to a `rejected` table.

## ETL Engine and coordination

- The target database follows `kejser-code:database`: naming, keys, types, NULL rules.
- DuckDB is the ETL engine, and holds staged and loaded analytics data.
- ETL is TypeScript scripts that run `.sql` files in DuckDB, through the `duckdb-access` package (see `kejser-code:database`).
  - SQL does all reading, transforming and writing using DuckDB functions like: `read_csv`, `read_parquet` and `read_json`
  - TypeScript fetches sources, decides which `.sql` files run in what order with which parameters, wraps a load that must land whole in a transaction, and logs.
  - TypeScript never transforms data: no loops reshaping, joining, filtering, aggregating or cleaning rows.
  - TypeScript may pass data through untouched, such as writing a downloaded file to staging for DuckDB to read.
- An app that reads a database an ETL job rebuilds opens it with `readOnly: true, reopenOnChange: true`.

## Downloading files

- Download of external files - such as over HTTP or FTP is done in TypeScript
- Dowloaded files are stored in a `etl/staging/` folder, with a subfolder for each source, and the filename is the last part of the URL.
- Downloads are idempotent where possible, and the ETL script checks if a file is already downloaded before fetching it again.
  - Use file hashes or timestamps to check if a file has changed since the last download, and only download it again if it has.

## Parallelism and partitioning

- Using TypeScrip threading and async features, ETL scripts that touch large tables are partitioned into
  smaller chunks
- Use a range partitioning if a natural one exists in the data, use hash partitioning if not.
- Each partition is sized to fit the memory of the machine running the ETL job to avoid spilling to disk
- Hash partitioning is done in power of two buckets to make it easy to split further subdivide work or merge it if the target machine has different memory configurations

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
The skill agent replaces the matching *TBD* bullet with the concrete rule and moves it into the settled sections.
