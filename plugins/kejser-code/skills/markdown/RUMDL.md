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

[MD060]
style = "aligned"
```

| Key                      | Why                                                    |
| ------------------------ | ------------------------------------------------------ |
| `extend_enable = MD060`  | MD060 (table alignment) is off by default.             |
| `line-length = 0`        | Turns off the length limit, so long sentences pass.    |
| `tables = false`         | Stops MD013 reflow from compacting wide tables.        |
| `abbreviations`          | Keeps "e.g." and similar from ending a sentence.       |

## VS Code settings

- Set `"rumdl.fixOnSave": true` in the user settings.
- Stop Prettier from formatting Markdown, because it fights rumdl over line breaks.
  Remove `esbenp.prettier-vscode` as the `[markdown]` default formatter, or set `"[markdown]": { "editor.formatOnSave": false }`.
- If Prettier stays on for Markdown, `prettier.proseWrap` must be `"preserve"`, never `"always"`.

## Commands

- `rumdl check .` reports violations.
- `rumdl fmt .` fixes them.
