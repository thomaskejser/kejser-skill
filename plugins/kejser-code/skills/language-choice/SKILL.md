---
name: language-choice
description: Which language to use for each kind of work: Rust for executables, TypeScript on Node.js for web and scripts, SQL for logic over data, C++ only after asking, never Python or shell. Use whenever starting a project, tool, script or component.
---

# Language choice

Which language each kind of work uses.
The skills named under each language hold its conventions, including the frameworks and tools it may and may not use.

- Only the languages below are allowed.
  Never Python or raw shell scripts.
- An existing repo keeps its languages; don't rewrite working code in another language to match this skill.

## Rust

Use for any program shipped as an executable for people or machines to run: CLI tools, agents, services.

Skills: `kejser-code:rust`, `kejser-code:code-signing`.

## TypeScript on Node.js

Use for:

- Web apps, built with SvelteKit: `kejser-web:web-stack`, `kejser-web:sveltekit`, `kejser-web:deploying`.
- Static sites, built with SvelteKit and hosted on cPanel: `kejser-web:svelte-static`, `kejser-web:cpanel`.
- ETL glue that runs SQL in DuckDB: `kejser-code:etl`.
- Instrumentation: measuring, benchmark harnesses, collecting and reporting metrics.
- Scripts, run with `npx`, in place of shell scripts.

## SQL

Use for all logic over data: queries, transformations, business rules, and moving data between tables and databases.

Skills: `kejser-code:database`, `kejser-code:sql`, `kejser-code:etl`.

## C++, only with the user's OK

Use only for code inside a C++ system, such as a DuckDB extension, and only after the user says yes.

Skill: `kejser-code:cpp`.

## Markdown files for all prose

Use for:

- Design Documents
- Specs
- README files, including the one at the root of a repo.
- TODO.md notes

Skills: `kejser-code:markdown`

## JSON

Use for:

- Configuration files, such as `package.json`, `tsconfig.json`, `.eslintrc.json`, `.prettierrc.json`.
- Data files where storage space isn't a priority
- Front matter in markdown files

Never:

- YAML
- XML

## Database Engines

See: `kejser-code:database` for which database engine to use for each kind of data.

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
