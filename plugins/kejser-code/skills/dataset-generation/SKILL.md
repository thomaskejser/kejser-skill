---
name: dataset-generation
description: Thomas's default design for dataset generators: programs that produce synthetic data for benchmarks, tests and demos. Every generator takes a variety of scale factors (SF1 as the base, linear growth, a larger SF only adds rows, users growing with the square root of SF), runs on DuckDB with every DuckDB process held under a 2 GB memory limit so one runs per core, draws every random value from a hash of a key so any slice generates alone and identically, plants needles that hold at every SF, writes JSON as VARIANT, splits work into small memory-bounded chunks, measures its own speed per chunk and per run, and scales out with a coordinator container that hands chunks to pull-based worker containers and does every commit. Use whenever creating, changing or reviewing a dataset generator, synthetic or benchmark data, test data at several sizes, anything that takes a scale factor, or distributed generation with workers.
---

# Dataset generation

A dataset generator is a program that produces synthetic data for benchmarks, tests and demos.
The reference implementation is `agenttelemetry` in the `sql-arena-data` repo; read it before building a new generator.

- [Thomas's rules](#thomass-rules) are settled.
- [Default design](#default-design) is how the reference generator does it.
  Follow it unless the dataset needs something else, and say so when you deviate.

## Thomas's rules

### Scale factors

- Every generator takes a scale factor and supports a variety of them, not one fixed size: small ones for tests and CI, medium ones for development and demos, large ones for benchmarks.
- The scale factor is an input to the generator, never a constant in its code.
- Users grow with the square root of the scale factor (`user_id` scales with √SF), so a larger scale factor has more activity per user.

### Engine and memory

- DuckDB generates the data.
- Every DuckDB process stays under 2 GB of memory, so a generator machine runs one DuckDB per core.
  - Each process sets `SET memory_limit = '2GB'` and `SET threads = 1` before generating.
  - The 2 GB budget is the process's peak RSS, not only DuckDB's memory.
    `memory_limit` bounds only DuckDB's buffer manager; the host process, extensions and allocator retention come on top.
  - Chunks are sized so their peak memory stays below the limit without spilling to disk.
  - A chunk that hits the limit is a bug in the chunk size; make chunks smaller, never raise the limit.
- Generator machines have at least 2 GB of RAM per core plus headroom for the OS, e.g. EC2 m-family (4 GB per vCPU), not c-family (2 GB per vCPU).

### Data types

- JSON is generated as `VARIANT`, never as JSON text, in every copy of the data, Parquet included.

### Chunks

- Work is split into chunks small enough to bound the memory each one needs.
  Prefer more, smaller chunks: the compactor cleans up the small files.
- Generation is restartable from the last completed chunk.

### Speed

- Every generator measures its own speed as it generates, with no separate profiling step.
- The numbers must show straight away whether a run is CPU-bound and using the whole machine or waiting on I/O, and how long it will take.

### Distributed generation

- Two containers:
  - a **coordinator**, which holds the list of every chunk to generate and serves the web interface;
  - a **worker**, which asks the coordinator for work.
- Work is never divided up front.
  The coordinator hands out chunks as workers ask, so workers can join or leave while generation runs.
- A worker uses every CPU, by running several processes that each ask the coordinator for work.
- The coordinator does every commit: a worker tells the coordinator its chunk is ready, and the coordinator commits it.
  That way the coordinator also tracks progress.

### Where it runs

- Ask Thomas before starting a heavy job on a local machine.
- Large scale factors are generated on EC2.

## Default design

### Scale factors

- SF1 is the base size, defined in the dataset's README by its main unit (e.g. about 100,000 agent runs a year).
- Supported so far: SF1, SF10 and SF1000; larger ones are sized before they are added.
- Fact rows grow linearly with SF.
  Dimensions (tenants, products, prices) and the calendar stay fixed; users grow with √SF.
- A larger scale factor only adds rows: row n of a partition (e.g. session n of a day) has the same attributes at every SF.
- Data covers a fixed period (e.g. one year), so time filters select real fractions of it.

### Engine

- The generator is SQL: table DDL in `<dataset>/schema/`, generating statements in `<dataset>/sql/*.sql`, run by DuckDB from thin TypeScript (see `kejser-code:etl` and `kejser-code:language-choice`).
- One entry point: `uv run generate.py <dataset> --sf N`.
- A web app, such as the coordinator's, is SvelteKit on Node.js with DuckDB through `duckdb-access`.

### Determinism

- No random-number state.
  Every random value is a hash of a salt and the row's key, e.g. `md5('tenant|s|<day>|<n>')`.
- Any slice can then be generated alone, in any order, on any machine, and comes out identical.
  Sharded, chunked and whole runs give the same data.

### Needles

- Needles are planted values that pick out a few rows, for lookups and text search.
- They sit in the first rows of a partition (e.g. sessions 0–39 of a day), so they are the same rows at every SF.
- Computed needles come from SQL macros of a partition and a slot, so a query can use a different needle each run.
- The chunk starting at row 0 of a partition holds its needles, so it must hold at least that partition's SF1 rows.

### Output

- Parquet, one folder per table: `<dataset>/sf<N>/<table>/<table>_NNNN.parquet`, files of about 500 MB.
- Tables are stored sorted by their time column.
- Queries are checked in once as templates in `<dataset>/queries/qNN.sql`, rendered per scale factor into `<dataset>/sf<N>/queries/`, never generated.
- Distributed runs write Iceberg v3 tables in S3 Tables instead, partitioned by day and compacted to 512 MB files (see [Coordinator and workers](#coordinator-and-workers)).

### Chunks and resuming

- A chunk is a slice of one partition, capped by a row count (e.g. up to 2,500 of one day's sessions), never a whole partition.
  Chunk memory is then the same at every SF and on every day; a busier day has more chunks.
- Chunk size is set by the 2 GB limit: measure peak RSS per process at the largest SF, on the busiest partition, with 1 thread and the limit set.
- Measure the curve at several chunk sizes; never scale from one point.
  Measure on Linux, where the workers run; RSS on macOS can differ.
  Peak memory is a fixed cost per process plus a cost per row, so halving a chunk barely halves its memory.
  In the reference generator the fixed cost is about 1.1 GB (generator setup, extensions, allocator), plus about 0.25 GB per 1,000 sessions.
- The reference generator's chunks are 2,500 sessions of one day: about 45,000 spans and 1.83–1.88 GB peak RSS from SF100 to SF1000, Black Friday included.
  DuckDB's own share of that is about 0.5 GB, so DuckDB never nears its limit and never spills.
- A plan step fixes the list of chunks, so a restart resumes against the same list.
- Progress is recorded in a manifest or ledger, so a restart skips completed chunks.
- Without containers, `--shard K/N` generates every N-th chunk from chunk K, and `--merge-shards N` combines the manifests.

### Speed logging

The reference is `common/speed.py` in `sql-arena-data`, called from agenttelemetry's generate loop.

- After each chunk, log one line with:
  - the chunk's wall time, split by phase (e.g. generate and write);
  - the rows and bytes it wrote, as totals and as rates (rows/s, MB/s);
  - cores kept busy: process CPU time (`time.process_time()`, which counts every DuckDB thread) divided by wall time, shown against the cores available;
  - progress so far: chunks done of total, MB/s over the run, and an expected end time.
- At the end, log a summary: chunks, total wall time, rows, GB, rows/s, MB/s, average cores busy and CPU hours.
- Count only the chunks this run generates, so a resumed run measures itself correctly.

### Coordinator and workers

- The coordinator hands out one chunk per request, with a 30-minute lease; an expired lease puts the chunk back.
- A failed chunk is retried up to 3 times.
- A worker runs one process per core by default, each one DuckDB with one thread and a 2 GB memory limit.
- A worker writes Parquet straight into each table's S3 Tables storage, with Iceberg field ids and one file per day partition.
- The coordinator never reads or rewrites data.
  It commits the workers' files as an Iceberg v3 append: it writes the manifest and manifest list itself, including the mandatory v3 row lineage (`first-row-id`, `added-rows`), and commits through the REST catalog.
  Commit cost then doesn't depend on data size.
  The reference is `agenttelemetry/iceberg_append.py`.
- One commit at a time per table, and a JSONL ledger so a restart resumes.
- The coordinator has no authentication, so workers reach it over a private network only.

### Command line

| Command                                              | Does                               |
| ---------------------------------------------------- | ---------------------------------- |
| `generate.py <dataset> --sf N [--shard K/N]`         | Generates Parquet                  |
| `generate.py <dataset> --sf 1 --days 14 --no-upload` | A quick test, written to `temp/`   |
| `<plan> --sf N --out plan.json`                      | Plans the chunks of a scale factor |
| `<work> --coordinator URL [--processes N]`           | Runs a worker                      |
| `<validate> --sf N`                                  | Checks the generated data          |

### Validation

- `sql/validate.sql` measures row counts, distributions and every needle, and compares them with the README's claims within tolerances.
- The step fails if any check is outside its tolerance.

### Documentation

- The dataset's `README.md` states what SF1 is, what scales and what stays fixed, and the rows, size and generation time at each supported SF.
- It lists the needles and the events on known dates that queries depend on.

## Updating this skill

Changes go through a skill agent (see `kejser-code:skill-updates`).
