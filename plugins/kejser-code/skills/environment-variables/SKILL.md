---
name: environment-variables
description: How Thomas's projects name, store, set and read environment variables and secrets: <PREFIX>_<NAME> names, ~/.zshenv or the Windows user environment, and failing loudly when one is missing. Use whenever a project needs a credential or setting from the environment, or Thomas asks to set or change one.
---

# Environment variables

Settings and secrets reach programs through environment variables.
They never live in the repo.

- There will never be `.env` files in git
- Agents set or change a variable only when Thomas asks.
  - Otherwise they name the variable and ask Thomas to set it.

## Naming

- `<PREFIX>_<NAME>` in upper snake case: `DOGS_FTP_HOST`, `DOGS_FTP_PWD`.
- The prefix is a short name for the project or site, so variables of different projects never collide.
- Reuse the names a skill already defines, such as the `<PREFIX>_FTP_*` and `<PREFIX>_SITE_URL` set in `kejser-web:cpanel`.

## Where values live

| OS           | Home                                            | Takes effect in                                                               |
| ------------ | ----------------------------------------------- | ----------------------------------------------------------------------------- |
| macOS, Linux | `export` lines in `~/.zshenv`                   | Every new zsh, including the non-interactive shells agents and scripts run in |
| Windows      | User environment variables (`HKCU\Environment`) | Every process started after the change                                        |

## Setting them

### macOS and Linux: `~/.zshenv`

- Write one line per variable, value in single quotes: `export DOGS_FTP_PWD='…'`.
  A `'` inside the value is written `'\''`.
- If the file already has an `export NAME=` line, replace that line; never add a second one.
- Check for an existing line without printing the file, which holds other secrets:

  ```sh
  grep -c '^export DOGS_FTP_PWD=' ~/.zshenv
  ```

- Never `cat` or otherwise print `~/.zshenv`, and never echo a value back.
- Confirm a variable is set without showing it:

  ```sh
  zsh -c '[[ -n $DOGS_FTP_PWD ]] && echo set || echo missing'
  ```

### Windows: the system API

- Set user variables through `SetEnvironmentVariable`, which writes `HKCU\Environment` and tells running programs the environment changed.
  From PowerShell:

  ```powershell
  [Environment]::SetEnvironmentVariable('DOGS_FTP_PWD', '…', 'User')
  ```

- Remove one by setting it to `$null`.
- Not `setx`: it cuts values at 1024 characters.
- Confirm without showing the value:

  ```powershell
  if ([Environment]::GetEnvironmentVariable('DOGS_FTP_PWD', 'User')) { 'set' } else { 'missing' }
  ```

### After setting

- Programs already running keep their old environment: dev servers, terminals, other agents' shells.
- Tell Thomas which ones must restart to see the change.

## Reading them in code

- Read a variable in one place, at startup, and fail loudly when it is missing,
  naming the variable but never printing its value.
- Never fall back to a default for a secret.
- Never log, print or return a secret's value; report only whether it is set.
- SvelteKit 3 declares variables in `src/env.ts` and reads them from `$app/env/private` (see `kejser-web:sveltekit`).

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
