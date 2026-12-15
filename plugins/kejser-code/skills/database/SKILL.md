---
name: database
description: Which database engine to use (SQLite, DuckDB, Postgres; nothing else), how to access it without an ORM, schema files, migrations, NULL rules and dropping dead objects. Use whenever choosing a database engine, creating or changing a schema, writing a migration, or connecting an app to a database.
---

# Database conventions

How database are chosen and specific guidance for each one.

For general design process, see `kejser-code:design-process`.

## Database Engines

- SQLite is the default for small transactional application data
- DuckDB is the default for local analytics, staging, reporting and ETL
- Postgres is the default for server-based transactional application data.

Database that is expected to grown beyond a single machine or larger than 100GB should prompt the
user for a design discussion before chosing an engine.

Never:

- MySQL, MariaDB, Oracle, SQL Server, or any other database engine not listed above.
- NoSQL Databases, including MongoDB, DynamoDB, Cassandra, Couchbase, Redis, or any other non-relational database engine.

## Acessing Databases

- Never use an ORM, use a lightweight access library that allows executing raw SQL from `.sql` files.
- From Node, use the `duckdb-access` package (github.com/thomaskejser/duckdb-access): `npm i github:thomaskejser/duckdb-access#v0.1.0 @duckdb/node-api`.
  Don't write your own connection code.
- Generally avoid external cache of data - instead attempt to optimise the database schema and queries to achieve the desired performance.

## NULL and defaults

- Generally try avoid nullable column.
  - Columns are `NOT NULL` with a sensible `DEFAULT` unless the absence of a value means
    something different from every possible default.
- A date or timestamp meaning "infinitely into the future" (e.g. `valid_to` on a current row)
  is `9999-12-31`, never `NULL`.

## SQL Schema Files

- `schema/` holds the DDL that defines the data model: `CREATE TABLE`, `CREATE SCHEMA` or namespace, views, indexes.
- One file per object, named after it: `schema/customer.sql`, `schema/namespace.sql`.
- `sql/` holds only queries and statements that read or change data or the session.
- schema files are idempotent
- A small script, `schema/deploy.ts` is responsible for create a new database an deploying the schema files in the right order.

## Versioning and migrations

- A database will contain a table called `schema_version` that records the schema version
- A script in `schema/upgrade.ts` will contain the migration scripts that will update the schema from one version to another.
- Migration scripts are idempotent and can be run multiple times without causing errors.
- Migrations are written in SQL and stored in `schema/migrations/` with a name that indicates the version they upgrade to, e.g. `schema/migrations/1.0.0.sql`, `schema/migrations/1.1.0.sql`.
- Migrations are applied in order, and the `schema_version` table is updated after each successful migration. Transactionally when the database engine allows it.

## Dead database objects

- After a rename or refactor, find the functions, macros and views the old name left behind in the database.
  - In DuckDB, query `duckdb_functions()` and `duckdb_views()`.
- Ask the user before dropping them, then drop them in the same change.
- This covers code-like objects only, never tables of recorded data.
  - A repo rule such as "merge, never drop" on data tables still stands.

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
The skill agent replaces the matching *TBD* bullet with the concrete rule and moves it into the settled sections.
