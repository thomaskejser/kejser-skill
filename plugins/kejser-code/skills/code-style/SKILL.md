---
name: code-style
description: Thomas's language-agnostic code conventions: data structures designed, agreed and scaffolded as types before any functionality, minimal comments (contract only, rationale in docs), comments and docs describe the code as it is now (never its history), guard clauses, fail loudly, domain types (SQL identifiers, literals, paths, ids) converted once at the boundary and rendered by one typed builder instead of strings escaped at every use, no silently-ignored input, DRY, aggressively removing dead code (including database objects a rename left behind), minimal local changes, a root TODO.md of parked work, the fixed opening sections of a design document (design goals, assumptions, architecture, measurements), how to test and verify, and revisiting changed code against the rules after every feature or rework. Use whenever designing or scaffolding a new system or feature, writing, editing, or reviewing code in any language, writing code comments, deciding where design rationale goes, writing a design document, parking work for later in TODO.md, or finishing a feature or rework.
---

# Code style

These rules apply in every language.
Language-specific skills (e.g. `kejser-code:cpp`, `kejser-web:sveltekit`) build on them.
Where a repo's own `CLAUDE.md`/`AGENTS.md` is stricter, the repo wins.

## Data structures first

Thomas: "this is how I want to go about designing things in general. Data structure before functionality."

- A new system or major feature starts with its data structures, written down and agreed with Thomas before any functionality.
  - For each: its fields and their types, size and bit layout where it matters, who owns it, which locks or atomics guard it, and which memory budget it is charged to.
- Scaffold them in code as types only: structs, enums, constants and compile-time size assertions.
  No functions, no tests and no wiring between components yet.
- Write functions only once Thomas agrees the data structures are clear.
- The design documents and the scaffolded types say the same thing; when one changes, update the other in the same change.

## Comments: default to none

Write a comment only for what the code cannot say:

- the contract a caller must know: preconditions, invariants, ownership, what a return value means
- an external constraint: a licence obligation, a protocol or API quirk, a bug in a dependency
- a non-obvious invariant between two places in the code
- a deliberate choice that looks like a mistake, so nobody "fixes" it

Never write:

- a restatement of the code (`// Returns the schema` above `Schema()`)
- section banners (`// ---- Helpers ----`)
- history or narration: what changed, why an alternative was rejected, task or ticket cross-references (see [Describe the code as it is now](#describe-the-code-as-it-is-now))
- prose written to convince a reviewer; tests and assertions carry that burden
- a comment longer than the code it documents

If a block needs a comment to explain its role, extract it into a well-named function instead.
If an explanation needs a paragraph, it belongs in `docs/<TOPIC>.md` (or the README that owns the area), with at most a one-line pointer from the code.
If it isn't worth a doc, it goes nowhere.

## Describe the code as it is now

Comments and Markdown files (READMEs, `docs/`, `CLAUDE.md`, `SKILL.md`) describe what the code does now.
They never tell the story of how it got here.

- No "previously", "now uses", "was changed to", "after the refactor", "we tried X first", "new:" or "fixed:".
- No changelog sections, dated notes or "update" paragraphs in docs.
- When behaviour changes, rewrite the affected text so it reads as if it had always been this way.
- History lives in git: commit messages, and `git log`/`git blame` for whoever needs it.
- Document a rejected alternative only as a present-tense constraint, e.g. "X is not used because it fails under Y."

## Shape

- Use guard clauses and early returns.
  Handle a case and return; don't wrap the rest of the function in an `else`.
  Keep nesting shallow.
- Each branch of a `switch`/`match` produces its complete result; no shared epilogue that every case falls into.
- Keep changes minimal and local.
  Add no generic abstraction until several places need the operation.
- DRY: reuse existing helpers, clients and dispatchers before writing new ones.
  Never create two code paths for the same thing.
- When editing someone else's code, match its idioms, even where you would do it differently.

## Domain types at the boundary

Thomas: "We need to be MUCH better at making this dry … columns are obviously of type identifier."

- Convert a value whose meaning changes how it is checked or rendered (a SQL identifier, a SQL literal, a path, a URL, an id) to its own type once, where it enters the program.
  - The conversion is the only way to build the type, so holding one proves the value was checked.
  - Interior code takes the type, never a plain string.
- The boundary is where input arrives: a CLI flag, an API or tool input, a config file, a row read from outside.
  - Where the boundary has a schema, the schema does the conversion, e.g. a zod schema that transforms a string into an `Identifier`, so the MCP TypeScript SDK advertises the input side and hands the handler the parsed value.
- One builder assembles text in another language (SQL, shell commands, HTML); it accepts only typed fragments and rejects raw strings at runtime too, e.g. a tagged template ``sql`SELECT ${columns} FROM ${table}` ``.
  - Escaping then lives in one place and cannot be forgotten.
  - Never pass raw strings around and escape them at each use site.
- A type the compiler does not check enforces nothing.
  - TypeScript branded types count only if `tsc --noEmit` runs in the test script; Node's type stripping checks nothing.
  - Otherwise the builder's runtime check is the guard.

## Remove dead code

Remove unused code aggressively.

- Delete dead functions, constants, macros, types and views in the same change that orphans them.
- Never leave them in place and report them as "harmless".
- After a rename or refactor, grep for the old name and remove every leftover.
- Check databases too: drop the functions, macros and views a rename left behind (e.g. find them with DuckDB's `duckdb_functions()` and `duckdb_views()`).
  Renaming the macro `wr_cross` to `void_cross` means dropping `wr_cross` from the database as well.
- This covers code and code-like objects, never recorded data.
  A repo rule such as "merge, never drop" on data tables still stands.

## Errors

- Fail loudly on an unmet precondition.
  Never degrade around it: a program running half-configured reports success while doing the wrong thing.
- Never silently accept input that is then ignored.
  Reject syntax, flags or filters you can't honour, with a clear error.
- Don't add an option whose output a downstream component will reject.
- Optimisations never cause failures.
  A cache miss, a skipped fast path or an unavailable accelerator falls back; it never fails the operation.
- Handle errors close to the statement that can fail, not in one large block around everything.

## Tests and verification

- Build and run the relevant tests locally before reporting a result.
  Never claim something works without having run it.
- Write **negative tests**: prove the rewrite does not fire, the parser rejects what is out of scope, the handler fails correctly downstream.
- Cover every branch: success, each option, absence, conflict, downstream failure.
- Beware tests that pass by not running: "no tests ran" often exits 0, and a stale server can answer on the port you meant to test.
  Check that what you think ran actually ran.
- Measure instead of assuming; read the value back.
- Don't disable build or compilation caches to "be safe".

## Review after a feature

After finishing a new feature or reworking one, go back over every file the work changed and bring it in line with Thomas's coding rules.

- Check the changed code against each skill that applies: this one, the language skill, and any others such as `kejser-web:css` or `kejser-code:ux-design`.
- Do this on your own initiative, before reporting the work as done.
- If the review can't happen now, for example because the cleanup would be large or touches code others depend on, prompt Thomas to schedule it.
  Don't leave it unmentioned.
- Report what the review changed.

## Docs

- Rationale and design live in `docs/` (or `doc/`) as one file per topic, not in source.
- A design document starts with these sections, in this order, after its `#` title and a short intro:

  | Section      | Holds                                            |
  | ------------ | ------------------------------------------------ |
  | Design goals | What the design must achieve                     |
  | Assumptions  | What it takes as given                           |
  | Architecture | The diagram of how data flows through the system |
  | Measurements | What was measured                                |

  - Measurements has a `### Stack traces` subsection holding profiles with call stacks.
  - The detailed sections of the design follow them.
  - A `## Settings` section, listing the settings the design adds, comes last.
- When you hit a constraint, write it down where the next author will read it (e.g. `docs/LIMITATIONS.md`) rather than leaving it to be rediscovered.
- Every project has a `TODO.md` at its root, listing work Thomas has parked for later.
  - Add an item when Thomas parks something, or when work is deliberately left out of the current change.
  - One bullet per item, saying what is left to do and, if it isn't obvious, why it waits.
  - Delete an item when it is done; never tick it off or mark it done.
  - It holds only parked work, never ideas nobody asked for or a log of what was done.
- Keep command examples generic: no personal usernames, local credential paths or secrets.
