---
name: design-process
description: The order in which Thomas's systems and features are designed and built, and where Thomas approves: a design document with fixed opening sections (design goals, assumptions, architecture, measurements; settings last), data structures written down and agreed with Thomas before any functionality, scaffolded as types only, then implemented, then every changed file reviewed against the skills, with parked work kept in a root TODO.md and constraints written down for the next author. Use whenever designing, scaffolding or starting a new system or major feature, writing a design document, finishing a feature or rework, or parking work for later in TODO.md.
---

# Design process

How a new system or major feature goes from idea to finished code.
How the code itself is written is in `kejser-code:code-style`.

## Steps

1. Write the [design document](#design-documents).
2. Write down the [data structures](#data-structures-first) in it.
   **Gate:** Thomas agrees them before any functionality.
3. Scaffold the data structures in code as types only.
4. Implement the functions.
5. [Review](#review-after-a-feature) every changed file against the skills, and report what the review changed.
6. Park what is left in [`TODO.md`](#parked-work-todomd).

## Design documents

- Rationale and design live in `docs/` (or `doc/`) as one Markdown file per topic, not in source.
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

## Data structures first

Data structure before functionality.

- Every new system or major feature starts with its data structures, written down in the design document and agreed with Thomas before any functionality.
  - For each: its fields and their types, size and bit layout where it matters, who owns it, which locks or atomics guard it, and which memory budget it is charged to.
- Scaffold them in code as types only: structs, enums, constants and compile-time size assertions.
  No functions, no tests and no wiring between components yet.
- Write functions only once Thomas agrees the data structures are clear.
- The design documents and the scaffolded types say the same thing; when one changes, update the other in the same change.

## Review after a feature

After finishing a new feature or reworking one, go back over every file the work changed and bring it in line with Thomas's coding rules.

- Check the changed code against each skill that applies: `kejser-code:code-style`, the language skill, and any others such as `kejser-web:css` or `kejser-code:ux-design`.
- Do this on your own initiative, before reporting the work as done.
- If the review can't happen now, for example because the cleanup would be large or touches code others depend on, prompt Thomas to schedule it.
  Don't leave it unmentioned.
- Report what the review changed.

## Parked work: TODO.md

Every project has a `TODO.md` at its root, listing work Thomas has parked for later.

- Add an item when Thomas parks something, or when work is deliberately left out of the current change.
- One bullet per item, saying what is left to do and, if it isn't obvious, why it waits.
- Delete an item when it is done; never tick it off or mark it done.
- It holds only parked work, never ideas nobody asked for or a log of what was done.

## Updating this skill

Changes go through the `Skills` agent (see `kejser-code:skill-updates`).
