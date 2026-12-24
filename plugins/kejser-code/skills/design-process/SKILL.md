---
name: design-process
description: The order in which systems and features are designed and built: design document, agreed data structures, type scaffolding, implementation, then review, with parked work in TODO.md. Use when designing or starting a new system or major feature, writing a design document, finishing a feature, or parking work.
---

# Design process

How a new system or major feature goes from idea to finished code.
How the code itself is written is in `kejser-code:code-style`.

## Steps

1. Write the [design document](#design-documents).
2. Write down the [data structures](#data-structures-first) in it.
   **Gate:** The user agrees them before any functionality.
3. Scaffold the data structures in code as types only.
4. Implement the functions.
5. [Review](#review-after-a-feature) every changed file against the skills, and report what the review changed.
6. Park what is left in [`TODO.md`](#parked-work-todomd).
7. Iteration on each sub system in turn, keeping context focused on the expected behaviour and
   benchmarking and system testing the sub system.
   Switch between subsystem designs only after consulting with the user.

## Design documents

- Design document are markdown files and live in the same folder as the subsystem they describe
  - the entrypoint is `DESIGN.md` in the subsystem's root folder.
- If a repo represents a single subsystem, the design document lives at the repo root.
  - If multiple subsystems live in the same repo, each has its own `DESIGN.md` in its root folder and
    there will be a `DESIGN.md` at the repo root linking to each subsystem's design document.
- A design document starts with these sections, in this order, after its `#` title and a short intro:

  | Section      | Holds                                            |
  | ------------ | ------------------------------------------------ |
  | Design goals | What the design must achieve                     |
  | Assumptions  | What it takes as given                           |
  | Architecture | The diagram of how data flows through the system |
  | Measurements | What was measured                                |
  | Settings     | The settings the design adds                     |

- UX and aesthetic decisions go in `DESIGN_UX.md` next to the stylesheets, not in `DESIGN.md` (see `kejser-code:design-ux`).
- Measurements has a `### Stack traces` subsection holding profiles with call stacks.
- When you hit a constraint, write it down where the next author will read it (e.g. `LIMITATIONS.md`) rather than leaving it to be rediscovered.
- Design that have been confirmed not valid are allowed to kept in `DESIGN-REJECTED.md` with a short explanation of why they were rejected. The main design documents never hold history of how the design got there.

## Data structures first

Data structure before functionality.

- Every new system or major feature starts with its data structures, written down in the design document and agreed with the user before any functionality.
  - For each: its fields and their types, size and bit layout where it matters, who owns it, which locks or atomics guard it, and which memory budget it is charged to.
- Designs using a database will also include the schema of the database at this stage, with the same level of detail. (See `kejser-code:database` and `kejser-code:sql`)
- Scaffold them in code as types only: structs, enums, constants and compile-time size assertions.
  No functions, no tests and no wiring between components yet.
- Write functions only once the user agrees the data structures are clear.
- The design documents and the scaffolded types say the same thing; when one changes, update the other in the same change.

## Implementing functions

Functions are implemented after the data structures are agreed and scaffolded.

- Implement and test one data structure at a time, summarising the work for the user to review
- Discuss performance measurements of full subsystem with the user and then build a performance suite

## Review after a feature

After finishing a new feature or reworking one, go back over every file the work changed and bring it in line with the coding rules.

- Check the changed code against each skill that applies: `kejser-code:code-style`, the language skill, and any others such as `kejser-web:css` or `kejser-code:design-ux`.
- Do this on your own initiative, before reporting the work as done.
- If the review can't happen now, for example because the cleanup would be large or touches code others depend on, prompt the user to schedule it.
  Don't leave it unmentioned.
- Report what the review changed.
- Update the design doc after consulting with the user

## Parked work: `TODO.md`

Every project has a `TODO.md` at its root and optionally in each sub system folder.
This lists work the user has parked for later.

- Add an item when the user parks something, or when work is deliberately left out of the current change.
- One bullet per item, saying what is left to do and, if it isn't obvious, why it waits.
- Delete an item when it is done; never tick it off or mark it done.
- It holds only parked work, never ideas nobody asked for or a log of what was done.

## Terminology: `TERMINOLOGY.md`

- The `TERMINOLOGY.md` is located in the repo root
- Contains definitions of new words, abbreviations and concepts introduced by the repo
- Clarifies, in plain English, what each concept means
- Links to relevant design documents for each concept
- Each concept or word is a `##` sub-heading
- The document also maintains a table of contents under the top level header.
  - Use a regular markdown table for the table of contents
- Agents should read this document before working with the repo

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
