---
name: code-style
description: Language-agnostic code conventions: minimal comments, guard clauses, fail loudly, DRY, remove dead code, minimal changes, and testing before claiming a result. Use whenever writing, editing or reviewing code in any language.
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
- If you comment or document an interface, describe what the interface is FOR, not how it internally works.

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

## Remove dead code

Remove unused code aggressively.

- Delete dead functions, constants, macros, types and views in the same change that orphans them.
- Never leave them in place and report them as "harmless".
- After a rename or refactor, grep for the old name and remove every leftover.
- Functions, macros and views a rename left behind in a database are dead code too (see "Dead database objects" in `kejser-code:database`).

## Errors

- Fail loudly on an unmet precondition.
  Never degrade around error - fail fast
- Never silently accept input that is then ignored.
  Reject syntax, flags or filters you can't honour, with a clear error.
- Don't add an option whose output a downstream component will reject.
- Optimisations never cause failures.
  A cache miss, a skipped fast path or an unavailable accelerator falls back; it never fails the operation.
- Handle errors close to the statement that can fail, not in one large block around everything.

## Tests and verification

- Build and run the relevant tests locally before reporting a result.
  Never claim something works without having run it.
- Write **negative tests**: prove that things don't work and error correctly
- Cover every branch: success, each option, absence, conflict, downstream failure.
- Beware tests that pass by not running: "no tests ran" often exits 0.
  Check that what you think ran actually ran.
- Measure instead of assuming; read the value back.
- Don't disable build or compilation caches to "be safe".

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
