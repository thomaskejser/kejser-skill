# kejser-skill

A personal Claude Code plugin marketplace: coding conventions as installable skills.

## Install

The two clients install it differently: `/plugin` is a CLI command and doesn't exist in Cowork.

### Cowork (desktop app)

Customize → Plugins → Add → Add marketplace → `thomaskejser/kejser-skill`, then install `kejser-web` and `kejser-code` from the marketplace listing.
The skills may not register until Cowork restarts.

### Claude Code (CLI)

```
/plugin marketplace add thomaskejser/kejser-skill
/plugin install kejser-web@kejser-skill
/plugin install kejser-code@kejser-skill
```

Pin to a tag or branch for reproducible behaviour across machines:

```
/plugin marketplace add thomaskejser/kejser-skill#v0.1.0
```

### Note on `~/.claude/skills/`

Claude Code reads skills from `~/.claude/skills/` and `.claude/skills/`; Cowork doesn't, and loads skills only from installed plugins and account-level storage.
Distributing them through this marketplace makes the same skills work in both.

## Contents

### `kejser-web`

| Skill           | Covers                                                                                                                                                                                                                                                                                               |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `web-stack`     | Default stack for new web work: SvelteKit on Node, scaffolding commands, tooling, dev loop (restart after every edit, report the localhost URL), DuckDB, integration/secret handling, Firefox extensions via WXT.                                                                                    |
| `sveltekit`     | Svelte 5 + SvelteKit conventions. Central rule: every UX control is a component; pages and layouts are composition only.                                                                                                                                                                             |
| `css`           | No Tailwind, no utility classes. Selectors by meaning (elements, state, ARIA, `data-*`, semantic classes); eight global sheets in cascade layers (`tokens`, `reset`, `text`, `table`, `form`, `navigation`, `layout`, `feedback`); role tokens with `light-dark()`; the page never scrolls sideways. |
| `deploying`     | *Placeholder.* adapter-node build pipeline is settled; server specifics are marked TBD and must be filled in before use.                                                                                                                                                                             |
| `svelte-static` | Static SvelteKit sites: adapter-static, no client JavaScript, broken links fail the build, `src/content` collections rendered by a shared `markdown.ts` and `Prose.svelte`, SEO, sitemap and `robots.txt`.                                                                                           |
| `cpanel`        | Publishing a static build to cPanel over FTPS with `deploy-cpanel.ts`, `<PREFIX>_FTP_*` variables, and the `.htaccess` every site ships.                                                                                                                                                             |
| `social-logos`  | SVG logos for 24 social platforms, with a `SocialLogo` Svelte component, brand colours, sources and licences.                                                                                                                                                                                        |

### `kejser-code`

| Skill                   | Covers                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `language-choice`       | Which language for which work, and which skill holds its conventions: Rust for executables, TypeScript on Node.js for the web, ETL glue, instrumentation and scripts, SQL for all logic over data, C++ only after asking the user. Never Python or shell scripts.                                                                                                                                                                   |
| `environment-variables` | `<PREFIX>_<NAME>` names; values in `~/.zshenv`, or the Windows user environment via the system API; agents set them only when asked; code fails loudly on a missing one.                                                                                                                                                                                                                                                          |
| `code-style`            | Any language. Comments default to none (contract only, rationale in `docs/`), guard clauses, fail loudly, domain types at the boundary, no silently-ignored input, dead code removed, testing and verification.                                                                                                                                                                                                                   |
| `design-process`        | Designing and building a system or feature: design document sections, data structures agreed before functionality, scaffolding as types, review after a feature, parked work in `TODO.md`.                                                                                                                                                                                                                                        |
| `design-rules`          | Ask before adding third-party libraries, no home-made lock-free structures, async work passed between states through queues, atomic-counter instrumentation, `poll()`/`wait()` APIs, unbuffered direct I/O, benchmarking I/O with `fio`.                                                                                                                                                                                          |
| `cpp`                   | Modern C++: smart pointers, `optional`/`expected`, RAII, `const` everywhere, free functions, no `using namespace`, braces always, CLI11, vcpkg manifest mode, Makefile over raw CMake.                                                                                                                                                                                                                                            |
| `code-signing`          | Free and open-source releases ship unsigned with SHA-256 checksums; only a paid app is signed, never through SignPath-style programmes. Reference for certificates, SmartScreen, signtool and Inno Setup.                                                                                                                                                                                                                         |
| `rust`                  | *Placeholder.* Fully self-contained binaries (musl on Linux, static CRT on Windows, bundled C libraries, rustls, assets compiled in); Windows APIs only through Microsoft's `windows` or `windows-sys` crates. The rest is TBD.                                                                                                                                                                                                   |
| `sql`                   | Designing SQL surfaces: established statement forms, presence semantics, precise SQLSTATEs, rejecting unsupported syntax, naming of system views and catalog columns; SQL kept in `.sql` files.                                                                                                                                                                                                                                   |
| `etl`                   | *Placeholder.* TypeScript scripts running `.sql` files in DuckDB, no ETL tools, are settled; acquisition, provenance, staging and re-runs are TBD.                                                                                                                                                                                                                                                                                |
| `dataset-generation`    | Default design for dataset generators: a variety of scale factors (users grow with √SF), SQL in DuckDB, hash-based determinism, needles, VARIANT for JSON, small chunks, and a coordinator handing chunks to pull-based workers.                                                                                                                                                                                                  |
| `database`              | *Partly placeholder.* SQLite for OLTP, DuckDB for analytics; singular snake_case tables; surrogate integer `<table>_id` keys, natural keys as unique indexes; display-name column named after the table; only `BIGINT`/`DOUBLE`/`DECIMAL`/`TEXT`; avoid NULL (`9999-12-31` for open-ended dates); apps run raw SQL from `.sql` files with bound parameters. Migrations and more are TBD.                                          |
| `docker`                | One image per project, its role chosen by an environment variable; `docker/` holds only what the container needs, the application lives outside it; build from the project root.                                                                                                                                                                                                                                                  |
| `design-ux`             | Principles for any UI, any toolkit: show each fact once, let icons/colour/position carry information instead of annotations, detail at the next zoom level, same actions on every representation, one filter drives every view, anchor to edges and centres, space is scarce, high-contrast outlined text, never hide content, one central colour palette.                                                                        |
| `markdown`              | All writing, in chat and files: main point first, plain concrete words, no AI tropes. For `.md` files also one sentence per line, bullets over prose, a single `#` title, relative links, uppercase file names.                                                                                                                                                                                                                   |
| `skill-updates`         | Only the skill agents `Skills` (Mac) and `kejser-skill` (Windows) change this repo and coordinate with each other; other agents message one of them, or ask the user to start one.                                                                                                                                                                                                                                                  |
| `collaboration`         | Pull and rebase at session start and after idling, explicit-path staging, one author per commit with session trailers, shared trees and dev servers, honest reporting, credential and production safety.                                                                                                                                                                                                                          |

Installed skills are referenced as `/<plugin>:<skill>`, e.g. `/kejser-web:css`, `/kejser-code:cpp`.

## What stays out of this repo

- Repo-specific workflows (dbprove `/prove` `/publish`, iceberg-bench `/bench`, sql-arena `refresh-data`) stay in their own repos, because they hardcode that checkout's paths.
- The FLOE brand stays in the `floe-brand` package: it is unlicensed company material with licensed fonts, and this repo is public.
- Repo facts (build commands, architecture) stay in each repo's `CLAUDE.md`/`AGENTS.md`.
  A repo's own file wins where it is stricter than these skills.

## Layout

```
.claude-plugin/
  marketplace.json          # marketplace manifest: lists plugins
plugins/
  kejser-web/
    .claude-plugin/plugin.json
    skills/{web-stack,sveltekit,css,deploying,svelte-static,cpanel,social-logos}/
  kejser-code/
    .claude-plugin/plugin.json
    skills/{language-choice,environment-variables,code-style,design-process,design-rules,cpp,rust,code-signing,sql,database,etl,dataset-generation,docker,design-ux,markdown,skill-updates,collaboration}/SKILL.md
```

## Adding a skill

Only the skill agents `Skills` and `kejser-skill` change this repo (see `kejser-code:skill-updates`).

1. Run `git pull --rebase`: the other skill agent works on the same repo from a different machine.
2. Create `plugins/<plugin>/skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`).
3. Write the `description` as a trigger: Claude reads it to decide whether the skill is relevant, so state the situations that should invoke it.
4. Bump `version` in both `plugin.json` and `marketplace.json`.
5. Commit and push.
   Installed copies pick it up when the marketplace is re-pulled.

Supporting files (`scripts/`, `references/`, `assets/`) can sit alongside `SKILL.md` and are loaded on demand when the skill points at them.

## Caveat

Don't make `plugins/<plugin>/skills/` itself a symlink: plugin validation doesn't follow symlinks at that level and reports an error.
