---
name: markdown
description: How to write everything: main point first, plain words, active voice, concrete facts, no AI writing tropes, and for Markdown files one sentence per line, padded tables and relative links. Use whenever writing prose a person or agent will read, and whenever creating or editing any .md file.
---

# Writing and Markdown files

- [Prose](#prose) and [AI tropes](#ai-tropes) apply to everything written: chat replies, reports, commit messages, PR descriptions, messages to other sessions, error messages, UI text, code comments and `.md` files.
- The sections after them apply to `.md` files only, including, but limited to: READMEs, `CLAUDE.md`/`AGENTS.md`, `SKILL.md`.

## Prose

- Lead with the main point.
  The conclusion, answer or decision comes first; the background follows.
- Write for a reader who lacks the context.
  Say briefly what the problem was before saying what changed.
- Every sentence states a fact, gives an instruction, names a decision, or helps the reader act.
  Delete a sentence that only sounds helpful.
- Use active voice, with the actor first: "The server rejects the token", not "The token is rejected by the server".
  Passive is fine when it keeps the right subject in focus.
- State things in positive form: "The request failed after 30 seconds", not "The request did not complete successfully".
- Be concrete: numbers, names, files and measured results instead of abstractions.
  "Cache entries expire after 10 minutes", not "The system improves freshness".
- Omit needless words: "It is important to note that", "in order to", recap sentences, generic transitions.
- Use plain, everyday words.
  An established technical term is fine when it is the most precise word; define it if the reader may not know it.
  Never invent jargon, shorthand, or hyphenated compounds that not listed in a dictionary.
- Once something has a name, keep using that name; don't vary it for elegance.
- State the claim in one sentence and put its qualifications in the sentences after it, not inside it.
  Bertrand Russell: "if you want to make a statement with a great many qualifications, put some of the qualifications in separate sentences."
- Never let the start of a sentence set up an expectation its end contradicts.
  Put "not", "except", "unless" and "only if" early, so the reader never takes in a claim the sentence later withdraws.
- Hedge only real uncertainty, and say what is unknown.
  Drop "might potentially" and "in certain situations"; never invent plausible specifics to fill a gap.
- Describe the actual mechanism in literal terms, without analogies or metaphors.
- Name the thing a pronoun points at when the reader could guess wrong: "this lock", not "this".
- Never use an em dash (—).
  Use a period, comma, colon or parentheses instead.
- Keep formatting plain.
  Bold marks only a term the reader must find while scanning, never emphasis on ordinary words.
  Use no emoji, sentence case in headings, and straight quotes.
- A commit message or PR title says what the change does, in a short imperative line: "Add user authentication with error handling".

## AI tropes

These patterns mark text as machine-written and hide what it says.
Replace each with the fact it stands in for.
Don't ban a word mechanically: if it names a real thing, keep it.

- Puffery and promotional adjectives: pivotal, crucial, vital, robust, seamless, powerful, cutting-edge, groundbreaking, comprehensive, "a testament to".
- Overused AI vocabulary: delve, leverage, landscape, realm, tapestry, multifaceted, foster, underscore, showcase.
- Empty "-ing" tails: "…, ensuring reliability", "…, highlighting its flexibility".
- Negative parallelism: "not just X, it's Y", "not only X but also Y".
  Say what it is.
- Groups of three added for rhythm: three adjectives or three examples when there aren't three things to say.
- Announced counts such as "Three things to note:".
  Start with the first point.
- Stacked rhetorical questions.
  State the problem.
- Vague attributions: "experts say", "it is widely considered".
  Name the source or drop the claim.
- Boilerplate openings and endings: "Great question", "I hope this helps", "Let me know if you have any questions", "In summary", a closing paragraph that repeats what was said.
- Chatty framing: "Let's dive in", "Here's the thing", "Happy to help".
- A bold label and colon on every bullet, when plain bullets say the same.

## One sentence per line

- Every sentence starts on a new line in MD files
- A paragraph is consecutive lines; a blank line separates paragraphs.
- Markdown joins adjacent lines into one paragraph, so the rendered output is unchanged and diffs show exactly which sentence changed.
- In a list item, a second sentence goes on its own line, indented to align with the item's text:

  ```markdown
  - Primary keys are surrogate integers.
    The database generates them where it can.
  ```

- Never hard-wrap a sentence at a fixed column.
- Code blocks, tables and front matter are exempt.

## Tables look like tables

- Pad every cell so the pipes line up in each column, and the raw `.md` reads as a grid.
- The separator row spans each column's full width; alignment markers stay at the ends: `| ------: |`.
- One space between each pipe and the cell text, as Prettier formats it.
- Numbers go in right-aligned columns, padded on the left so their digits line up.

  ```markdown
  | Engine | Default for        | Rows |
  | ------ | ------------------ | ---: |
  | SQLite | Application data   |   12 |
  | DuckDB | Analytics, staging |  340 |
  ```

- After editing a table, re-pad the whole table, not just the changed row.

## Bullets over prose

- State intent in bullets: what the thing is for, what to do, what not to do.
- Each bullet carries one point.
- No blank lines between the items of a list.
- A continuation line of a list item is indented to align with the item's text.
- In a bullet, the claim comes first; the reason follows only when it isn't obvious.
- Prose is for short context: one to three sentences under a heading, not paragraphs.
- Prefer a table when bullets would repeat the same attributes for several items.

## Present tense, current state

- A Markdown file describes what the code does now, not how it got there.
- No changelog sections, "previously…", "now uses…", or dated update notes.
- When the code changes, rewrite the affected text instead of appending to it.
- History lives in git, not in prose.

## Standard Files

- A directory with a library contains one or more of these standard Markdown files, each with a single top-level heading:
  - `README.md` describes the library's purpose and how to use it.
  - `DESIGN.md` describes the high level design decisions and rationale.
  - `DESIGN-<topic>.md` describes a specific design topic in detail.
    Linked to via a table or section in `DESIGN.md`.
  - `DESIGN_UX.md` holds the UX and aesthetic design decisions.
    It sits next to the stylesheets, not beside `DESIGN.md` (see `kejser-code:design-ux`).
  - `TODO.md` lists tasks and ideas for future work.
    Agents may park context here for revisiting later
    - While designing and iterating locally, this file may be kept out of git commits.

## Keep files Small

- Markdown files should be small enough to read quick quickly and not bloat agent context.
- Prefer cross linking between files over creating larger files

## Link and reference rules

- A reference to another Markdown file is a relative link: `[CACHE_DISK.md](CACHE_DISK.md)`, `[the design](../DESIGN.md)`.
- A reference to a section links to its heading anchor: `[Memory budget](DESIGN.md#memory-budget)`.
- Never write a bare file name or a quoted section name in prose, such as "see DESIGN.md" or "(CACHE_INDEX.md, Concurrency)".
- Links are relative to the file they are in, never absolute paths or URLs to the repo's own files.
- A skill refers to another skill by its name, `kejser-code:database`, and to a section of it by name in quotes, because installed plugins don't keep the repo's folder layout.

## File names

- Name Markdown files in uppercase with a lowercase `.md` extension: `README.md`, `DESIGN.md`, `SOURCES.md`.
- Separate words with underscores: `DEAD_ENDS.md`.
- Never `Sources.md` or `sources.md`.
- Exception: content files a site renders as pages keep lowercase names, because the file name is the URL slug (see `kejser-web:svelte-static`).

## Headings

- Exactly one `#` heading, at the top, as the document's title.
- Sections use `##`, subsections `###`.
  Don't skip levels.
- In a file with YAML front matter, the `#` title comes right after it.

## Formatting and linting with rumdl

- rumdl, a Markdown linter and formatter, enforces most of the Markdown file rules: one sentence per line, no hard wrap, padded tables with right-aligned numbers, dash bullets, ATX headings, one `#` heading, no skipped levels and valid section links.
- When the user edits Markdown without rumdl set up, tell them to install it and point them to the setup in [RUMDL.md](RUMDL.md): the VS Code extension, the `rumdl.toml` config and the Prettier settings.
- Run `rumdl fmt` on `.md` files you change when rumdl is installed.
- rumdl has no custom rules, so check these by hand: the em dash ban, AI tropes, sentence-case headings, uppercase file names and bare file names in prose.

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
