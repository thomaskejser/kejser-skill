# Setting up rumdl

[rumdl](https://github.com/rvben/rumdl) is a Markdown linter and formatter written in Rust.
This file sets it up to enforce the Markdown file rules of the `kejser-code:markdown` skill.

## Install

- VS Code: `code --install-extension rvben.rumdl`.
  The extension bundles the rumdl binary.
- Command line: `brew install rumdl`, `cargo install rumdl` or `pip install rumdl`.

## Configuration

- `~/.config/rumdl/rumdl.toml` applies to every repo.
  rumdl reads `$XDG_CONFIG_HOME/rumdl/rumdl.toml`.
- `.rumdl.toml` in a repo root overrides it for that repo.

Verified with rumdl 0.4.1:

```toml
[global]
extend_enable = ["MD060"]

[MD003]
style = "atx"

[MD004]
style = "dash"

[MD013]
reflow = true
reflow-mode = "sentence-per-line"
line-length = 0
tables = false
code-blocks = false
abbreviations = ["e.g.", "i.e.", "etc.", "vs."]

[MD032]
allow-lazy-continuation = false

[MD060]
style = "aligned"

[MD076]
style = "tight"
```

| Key                               | Why                                                                                                |
| --------------------------------- | -------------------------------------------------------------------------------------------------- |
| `extend_enable = MD060`           | MD060 (table alignment) is off by default.                                                         |
| `line-length = 0`                 | Turns off the length limit, so long sentences pass.                                                |
| `tables = false`                  | Stops MD013 reflow from compacting wide tables.                                                    |
| `abbreviations`                   | Keeps "e.g." and similar from ending a sentence.                                                   |
| `allow-lazy-continuation = false` | Indents an unindented continuation line to align with the item text.                               |
| `MD076 style = "tight"`           | Removes blank lines between list items; the default adds them to every item once one pair has one. |

## VS Code settings

rumdl is the only tool that changes Markdown on save, because Prettier fights it over line breaks.
In the user settings:

```json
"[markdown]": { "editor.formatOnSave": false },
"rumdl.fixOnSave": true
```

- Set no Prettier default formatter and no `prettier.proseWrap` for Markdown.

## Commands

- `rumdl check .` reports violations.
- `rumdl fmt .` fixes them.
