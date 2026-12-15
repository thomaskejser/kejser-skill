---
name: code-style
description: Thomas's language-agnostic code conventions: minimal comments (contract only, rationale in docs), comments and docs describe the code as it is now (never its history), guard clauses with nesting at most three levels deep, fail loudly, domain types (identifiers, literals, paths, ids) converted once at the boundary and rendered by one typed builder, no silently-ignored input, DRY, aggressively removing dead code, minimal local changes, and how to test and verify. Use whenever writing, editing, or reviewing code in any language, or writing code comments.
---

# Code style

These rules apply in every language.
Language-specific skills (e.g. `kejser-code:cpp`, `kejser-web:sveltekit`) build on them.
The order of designing, building and reviewing a feature is in `kejser-code:design-process`.
Where a repo's own `CLAUDE.md`/`AGENTS.md` is stricter, the repo wins.

## Comments: default to none

Write a comment only for what the code cannot say.

Allowed:

- The contract a caller must know: preconditions, invariants, ownership, what a return value means.
- An external constraint: a licence obligation, a protocol or API quirk, a bug in a dependency.
- A non-obvious invariant between two places in the code.
- A deliberate choice that looks like a mistake, so nobody "fixes" it.
  Prefix it with `HACK:`.
- The human-readable message of an assertion that throws.

Never:

- A restatement of the code: `// Returns the schema` above `Schema()`.
- Section banners: `// ---- Helpers ----`.
- History or narration: what changed, why an alternative was rejected, task or ticket cross-references (see [Describe the code as it is now](#describe-the-code-as-it-is-now)).
- Prose written to convince a reviewer; tests and assertions carry that burden.
- A comment longer than the code it documents.
  That explanation belongs in the design document.

If a block needs a comment to explain its role, extract it into a well-named function instead.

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
  - Handle a condition and return; don't wrap the rest of the function in an `else`.
- Keep nesting shallow.
  Code nested more than three levels deep fails review.
- Each branch of a `switch`/`match` produces its complete result; no shared epilogue that every case falls into.
- Keep changes minimal and local, without breaking DRY.
  - Add no generic abstraction until several places need it.
- DRY: reuse existing helpers, clients and dispatchers before writing new ones.
  - Never create two code paths for the same thing.
- When editing someone else's code, match its idioms, even where the rules in this doc would do it differently.

## Domain types at the boundary

- Convert a value whose meaning changes how it is checked or rendered (an identifier, a literal, a path, a URL, an id) to its own type once, where it enters the program.
  - The conversion is the only way to build the type, so holding one proves the value was checked.
  - Interior code takes the type, never a plain string.
- The boundary is where input arrives: a CLI flag, an API or tool input, a config file, a row read from outside.
  - Where the boundary has a schema, the schema does the conversion, e.g. a zod schema that transforms a string into an `Identifier`, so the MCP TypeScript SDK advertises the input side and hands the handler the parsed value.
- One builder assembles text in another language (SQL, shell commands, HTML); it accepts only typed fragments and rejects raw strings at runtime too.
  - For SQL, see "Identifiers in SQL" in `kejser-code:database`.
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
- Functions, macros and views a rename left behind in a database are dead code too (see "Dead database objects" in `kejser-code:database`).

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

## Docs

- Rationale and design live in `docs/`, not in source; how design documents are laid out is in `kejser-code:design-process`.
- Keep command examples generic: no personal usernames, local credential paths or secrets.
