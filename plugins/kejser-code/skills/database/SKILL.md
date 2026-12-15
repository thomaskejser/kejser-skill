---
name: database
description: Conventions for new databases used by applications (existing databases keep their conventions and names): engine choice, schema and naming, keys, types, migrations, how queries live in code, identifiers rendered by one typed SQL builder, and dropping dead database objects (after asking). PARTLY PLACEHOLDER: engines, naming, types and NULL rules are settled; the rest is TBD. Use whenever creating or changing a database schema, building SQL with run-time table or column names, cleaning up database objects after a rename, writing a migration, choosing a database engine, or modelling tables for an application or warehouse.
---

# Database conventions

How Thomas's projects choose, model and evolve databases.
For designing SQL syntax inside a database engine, see `kejser-code:sql`.

> **Partly placeholder.**
> Sections marked *TBD* are not decided yet.
> Where one applies, don't guess: ask Thomas, then send the answer to the `Skills` agent (see `kejser-code:skill-updates`).

## Scope: new databases only

- These conventions apply when creating a new database.
- A database that already exists, and that data or code already refers to, keeps its existing conventions and names.
  Don't rename its tables or columns, re-key it, retype it, remove its NULLs or move its queries to `.sql` files to make it match this skill.
- New tables in an existing database follow that database's existing style.

## What's settled

### Engines

- **SQLite** is the default for transactional application data.
- **DuckDB** is the default for local analytics, staging and reporting data.
  From Node, use the `duckdb-access` package (github.com/thomaskejser/duckdb-access): `npm i github:thomaskejser/duckdb-access#v0.1.0 @duckdb/node-api`.
  Don't write your own connection code.

### Naming

- Table names are singular, lowercase, words joined by underscores: `customer`, `order_line`, not `Customers` or `orderLines`.
- ID columns are named `<table>_id`: the primary key of `customer` is `customer_id`, and a column referencing it elsewhere is also `customer_id`.
  Never a bare `id`.
- The column holding a row's display name is named after the table: `customer` has a column `customer` with the name shown for that customer.
  Never `name`, `title` or `label`.
- A `TIMESTAMP` or `TIMESTAMPTZ` column ends in `_time`: `measured_time`, `submit_time`, `created_time`.
  Never a bare `measured`, `created_at` or `timestamp`.
- A database engine's own system views and catalog columns follow the naming in `kejser-code:sql`.

### Keys

- Primary keys are surrogate integer keys (`<table>_id`, `BIGINT`).
  The database generates them where it can (a sequence, identity column or similar).
  Where it cannot, as in SQLite, where a `BIGINT` key does not auto-assign, the app generates them.
  Don't switch to `INTEGER PRIMARY KEY` to get SQLite's rowid behaviour.
- Natural keys are declared as a secondary `UNIQUE` index, never as the primary key.

### Types

SQL type names are written in uppercase: `BIGINT`, `TEXT`, `TIMESTAMPTZ`.

Use only these:

| Kind                                                                  | Type                                                                    |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Whole numbers                                                         | `BIGINT`, never `INT`, `INTEGER`, `SMALLINT`, `TINYINT` or similar      |
| Floating point                                                        | `DOUBLE`, never `FLOAT` or `REAL`                                       |
| Exact numbers (money, quantities with fixed scale)                    | `DECIMAL`                                                               |
| Text                                                                  | `TEXT`, never `VARCHAR(n)`, `CHAR(n)` or any length-limited string type |
| A moment in time: events, audit times (`submit_time`, `created_time`) | `TIMESTAMPTZ`, holding UTC                                              |
| A wall-clock time that only means something in a place's time zone    | `TIMESTAMP`                                                             |

- Where the engine has `TIMESTAMPTZ`, every timestamp meant to be in UTC uses it.
- Plain `TIMESTAMP` is only for times that depend on a time zone's context, such as when the sun rises in Estonia.

### NULL and defaults

- Avoid `NULL`.
  Columns are `NOT NULL` with a sensible `DEFAULT` unless the absence of a value means something different from every possible default.
- A date meaning "infinitely into the future" (e.g. `valid_to` on a current row) is `9999-12-31`, never `NULL`.
- `altered_time` on an object that was never altered is `NULL` (see `kejser-code:sql`).
- Where `NULL` is allowed, it stays distinguishable from empty, zero and the default, in the schema and in the code that reads it.

### Example

```sql
CREATE TABLE customer (
    customer_id BIGINT  NOT NULL PRIMARY KEY,
    customer    TEXT    NOT NULL DEFAULT '',
    vat_number  TEXT    NOT NULL,
    credit      DECIMAL NOT NULL DEFAULT 0,
    valid_from  DATE    NOT NULL DEFAULT CURRENT_DATE,
    valid_to    DATE    NOT NULL DEFAULT '9999-12-31'
);

CREATE UNIQUE INDEX customer_vat_number ON customer (vat_number);
```

### Where SQL files live

Thomas: "I want schema files to live in a schema/ directory, the sql/ directory is for queries".

- `schema/` holds the DDL that defines the data model: `CREATE TABLE`, `CREATE SCHEMA` or namespace, views, indexes.
  One file per object, named after it: `schema/customer.sql`, `schema/namespace.sql`.
- `sql/` holds only queries and statements that read or change data or the session: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `ATTACH`, `SET`.
- Each component that owns SQL has both folders side by side, e.g. `common/schema/` and `common/sql/`.
- Benchmark or workload query sets may use `queries/` in place of `sql/`; the DDL still goes in `schema/`.

### Query access from apps

- Apps always execute raw SQL read from `.sql` files.
  To change a query, edit its `.sql` file.
- No ORM, in any language, with no exception for prototypes or small projects: no Prisma, Drizzle, TypeORM, Sequelize, SQLAlchemy ORM, Django ORM, Diesel, SeaORM, Entity Framework, Hibernate.
- No query builder that generates SQL from host-language calls (Kysely, Knex, SQLAlchemy Core), and no SQL assembled from strings in host-language code.
- Logic over data belongs in SQL rather than in host-language loops over fetched rows.
  That includes moving data between tables and databases.
- Use stored procedures, where the engine has them, only to cut round trips or to run a complex transaction as one unit inside the database.
- A file may contain parameters that are filled in at execution time.
  Use named placeholders written `$customer_id` (SQLite and DuckDB both accept that form) and bind values through the driver; never splice values into the SQL text.
- A parameter is always a value; it cannot supply a table or column name.

```sql
-- customer-by-id.sql
SELECT customer_id, customer, credit
FROM customer
WHERE customer_id = $customer_id
  AND valid_to = '9999-12-31';
```

### Identifiers in SQL

Where a query must take a table or column name at run time, follow "Domain types at the boundary" in `kejser-code:code-style`:

- The name enters the program once as an `Identifier` type, and a literal that must be spliced in as a `Literal` type.
  Interior code never holds either as a plain string.
- One SQL builder renders and quotes them, e.g. a tagged template ``sql`SELECT ${columns} FROM ${table}` ``.
  It accepts only typed fragments and rejects a raw string at runtime.
- Never quote or escape a plain string inside each query.

### Dead database objects

- After a rename or refactor, find the functions, macros and views the old name left behind in the database.
  In DuckDB, query `duckdb_functions()` and `duckdb_views()`.
- Ask Thomas before dropping them, then drop them in the same change.
  Renaming the macro `wr_cross` to `void_cross` means dropping `wr_cross` from the database as well.
- This covers code-like objects only, never tables of recorded data.
  A repo rule such as "merge, never drop" on data tables still stands.

## TBD: fill in before relying on this skill

- Naming: other column names; index naming; schema/namespace layout
- Types: booleans; enums vs lookup tables; JSON columns
- Constraints: check constraints; foreign keys enforced or not (SQLite needs `PRAGMA foreign_keys = ON` per connection)
- Warehouse modelling: staging/`dw` layering (loading itself is in `kejser-code:etl`), star schema vs wide tables, naming of facts and dimensions
- Migrations: tool, file naming, forward-only or reversible, where they run relative to the app deploy
- Connection handling: pooling, pragmas set per connection, transactions
- Indexing and performance: when to index, how to verify a plan
- Test data: fixtures, seeding, synthetic data

## SQLite caveats for these type rules

SQLite maps declared types to storage affinities, so the type list above behaves differently there:

- `BIGINT PRIMARY KEY` is not an alias for the rowid; only the exact spelling `INTEGER PRIMARY KEY` is.
  The app generates `BIGINT` keys (see [Keys](#keys)).
- `DECIMAL` gets NUMERIC affinity and is stored as an integer or 8-byte float, so it is not exact.
  Exact money needs integer minor units or `TEXT`.
- SQLite has no `TIMESTAMPTZ` or `TIMESTAMP` type; how to store timestamps there is not decided yet, so ask Thomas.
- `STRICT` tables accept only `INT`, `INTEGER`, `REAL`, `TEXT`, `BLOB`, `ANY`, so the type list above cannot be used in a `STRICT` table.

## Updating this skill

When a convention is decided, send it to the `Skills` agent (see `kejser-code:skill-updates`).
The agent replaces the *TBD* bullet with the concrete rule and moves it into [What's settled](#whats-settled).
