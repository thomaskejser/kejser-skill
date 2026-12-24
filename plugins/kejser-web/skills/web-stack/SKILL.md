---
name: web-stack
description: Default web stack and project setup: SvelteKit on Node, scaffolding, favicons, the dev loop, npm audit before every push, DuckDB for analytics, integrations and secrets, browser extensions. Use before scaffolding a web app, editing one the user is iterating on, choosing a library, adding an external integration, or pushing code in any Node.js project.
---

# Web stack

These are the defaults for any new web app or site.
Code and styling conventions live in the sibling skills: `kejser-web:sveltekit` (every UX control is a component) and `kejser-web:css` (semantic global stylesheets and tokens, no Tailwind, no `<style>`).

## Framework

Use SvelteKit on Node.js, with Svelte 5 runes and TypeScript throughout.
No other server runtime: not Deno, Bun, PHP or Java web frameworks.

```sh
npx sv create <dir> --template minimal --types ts
npx sv add sveltekit-adapter="adapter:node" prettier eslint vitest
```

This creates a SvelteKit 3 project; `kejser-web:sveltekit` lists what differs from SvelteKit 2.

Use `@sveltejs/adapter-node`, because we deploy to our own servers (see `kejser-web:deploying`).
A static content site uses `@sveltejs/adapter-static` instead (see `kejser-web:svelte-static`).

Don't pick React, Vue/Nuxt, Next or a static-site generator for new work unless asked.
An existing project on another framework stays on it; follow its conventions rather than migrating it.

## Design document

Scaffolding a new web app or site creates `src/lib/styles/DESIGN_UX.md` next to the stylesheets, recording the design decisions made so far (see `kejser-code:design-ux`).

## Favicon

- Every web app and site has its own favicon.
  Never ship the scaffold's Svelte logo, and never ship without one.
- By default the agent draws it as an SVG, by hand, without asking first.
  Use a supplied logo or image instead when the user provides one.
- Keep it simple enough to read at 16px: a letter, a monogram or one or two shapes, on a square `viewBox` such as `0 0 32 32`.
- Use the colour values of the app's accent tokens (see `kejser-web:css`), with enough contrast on both light and dark browser tabs.
  A favicon can't read CSS custom properties, so copy the values in.
- It replaces `src/lib/assets/favicon.svg`, which the scaffold already links from the root `+layout.svelte` with `<link rel="icon" href={favicon} />`.

## Tooling

- Use npm as the package manager, and commit the lockfile.
- Use Prettier, ESLint and `svelte-check`.
  All three must pass.
- Use Vitest for unit and component tests (browser mode via Playwright, `vitest-browser-svelte`).

## Before pushing

In every Node.js project, not only web apps:

- Run `npm audit` before pushing new code, and fix what it reports before the push.
- `npm audit fix` doesn't raise pinned versions.
  Raise those by hand in `package.json`.
- After any dependency change, rerun the tests and the checks above, and fix what breaks.
- Commit the updated lockfile with the fix.

## Dev loop

The user iterates on running apps with the agent.

- Start the dev server, and restart it after every edit.
- Then tell the user the localhost URL that shows the change, such as `http://localhost:5310/`.
- Before reporting the URL, check that it responds.
- Run the server in the background so the session stays free.
- Use a dedicated port per project with `--strictPort`, never a shared default like `5173`.
  Another project may already hold that port.
- Only restart a server you started yourself.
  Never stop one you didn't start (see `kejser-code:collaboration`).

## Data

- DuckDB is the default for analytics and reporting data: staged files, a local warehouse, read-mostly query backends.
- To access DuckDB from Node, use the `duckdb-access` package (github.com/thomaskejser/duckdb-access): `npm i github:thomaskejser/duckdb-access#v0.1.0 @duckdb/node-api`.
  Don't write your own connection code.
- SQL lives in `.sql` files, not inlined in TypeScript (see `kejser-web:sveltekit`).

## Third-party integrations

- Never store passwords for external services.
  Connect them via OAuth (or another delegated login that yields a token), and keep only the token, encrypted at rest.
- When a service has no OAuth (such as FTP), the secret comes from an environment variable whose name the end user chooses in the UI.
  Store only the variable name, show only whether it is set, and refuse names of the app's own secrets.
- Provide an integrations page where the end user adds, reconnects and disconnects services, and sees which are authenticated and when their tokens expire.

## Browser extensions

Target Firefox (Manifest V3), built with WXT.

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
Don't record a web preference in a project's own files.
