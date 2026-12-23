---
name: sql
description: How to write SQL: column types, naming of tables, keys and timestamp columns, join syntax, precise SQLSTATEs, and SQL kept in .sql files. Use whenever writing SQL, designing tables or columns, or deciding where SQL text lives in an application.
---

# SQL Language Conventions

Rules for writing SQL code and naming database objects.

For database engines specific guidance, see: `kejser-code:database`.

## Type usage

- All timestamps are `TIMESTAMPTZ`.
- Strings are `TEXT` / `STRING`, not `VARCHAR(n)`.
  - Prefer **''** over **NULL** for default values.
  - If string length is enforced, use a check constraint not a type
- 64bit integers for all integer types
- 64bit floats for all floating-point types (`DOUBLE PRECISION`).
- Columns holding enum-style values are `TEXT`
  - The values are UPPERCASE: `ICEBERG_REST`.
- Primary keys are generally integer types, not strings.
  - Prefer snowflake ID when possible
  - In distributed systems where snowflake ID is not possible, use a UUID.
  - Use surrogate keys over natural keys,
  - If natural key is already a single-column integer type known to be stable it can be used
    after prompting the user
- `DECIMAL` / `NUMERIC` is for money and other fixed-point values
- `DOUBLE PRECISION` for scentific and statistical values where the precision loss is acceptable.
- Prefer good defaults with `NOT NULL` columns over nullable columns with `NULL` defaults

Forbidden:

- `CHAR(n)` or `CHARACTER(n)`.
- Integers smaller than 64 bits (`INT`, `SMALLINT`, `TINYINT`).
- Unsigned integers (`UINT`, `BIGINT UNSIGNED`).
- 32-bit floats (`REAL`, `FLOAT`).

## Naming Conventions

How a database engine names the views and columns it exposes about itself.

- Table and view names are singular, not plural.
  - `item`, not `items`
  - Tables are types, not collections of rows.
  - Lowercase, words joined by underscores: `customer`, `order_line`, not `Customers` or `orderLines`.
- Do NOT abbreviate names, unless the abbreviation is widely known and unambiguous.
  - `customer`, not `cust`
- Primary key is always called`<object>_id`
  - Never a bare `id` column.
  - The database generates them where it can (ideally using a snowflake id).
  - Where it cannot, as in SQLite, where a `BIGINT` key does not auto-assign, the app generates them.
  - Don't switch to `INTEGER PRIMARY KEY` to get SQLite's rowid behaviour.
- Natural keys are declared as a secondary `UNIQUE` index, never as the primary key except for the rule above.
- A foreign key has exactly the same name and type as the key it points at, so `JOIN … USING (account_id)` works.
  - If columns pointing at the same object are told apart by a `_<purpose>` suffix
    on the foreign key's name.
- Historical counterparts of tables/view have the suffix `_log`.
- Every timestamp column ends in `_time` (see `kejser-code:database`).
  - Never a bare `measured`, `created_at` or `timestamp`
- `created_time` is when the object was created.
  - Defaults to current time (`now()`)
- `updated_time` if the row was updated.
  - Rows that have never been updated have `updated_time IS NULL`.
- A table may have a column with the same name as the table. This column holds the row's display name.
  - `customer.customer` is the name shown for that customer.
  - Never a bare `name`, `title` or `label`.

## Join Syntax

- `INNER JOIN` is written just `JOIN`.
- `NATURAL JOIN` is forbidden.
- `USING` is preferred over `ON` when the join columns have the same name.
- Never use `RIGHT JOIN`, always state as `LEFT JOIN` with the tables swapped.

## Errors and results

- Raise and catch precise SQLSTATEs, not a generic catch-all.
- Re-Throw errors that are not handled

## Comments are Documentation

The schema of the database is documented in the comments on its tables, views and columns.

### SQLite

SQLite has no `COMMENT ON`, so the DDL carries the documentation instead.

- Document every column with a `/* */` comment after its definition, after the comma.
- SQLite keeps comments inside the parentheses in `sqlite_schema.sql`, so they can be read from the database too.
- `CREATE TABLE IF NOT EXISTS` doesn't add comments to a table that already exists.

```sql
CREATE TABLE IF NOT EXISTS human_group (
	human_group_id BIGINT NOT NULL PRIMARY KEY, /* Surrogate key. */
	human_group    TEXT   NOT NULL UNIQUE       /* Name of the group, as shown to the user. */
);
```

## SQL in applications

- SQL text lives in standalone `.sql` files that the application loads or imports, never in strings inlined in host-language code.
  - To change a query, edit its `.sql` file.
  - Placeholder values in `sql` are named `{{placeholder}}`. They are filled by the host language,
    thin data access layer while preventing SQL injection before replacment.
- DDL goes in `schema/` - see `kejser-code:database`.
- Queries in `sql/` (see `kejser-code:database`).
- ETL goes in `etl/` (see `kejser-code:etl`).

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
