---
name: sveltekit
description: Conventions for SvelteKit (Svelte 5) code: component structure, routing, data loading, every UX control as a component, and SvelteKit 3 changes. Use whenever creating or editing .svelte files, routes or load functions.
---

# SvelteKit conventions

Apply these when writing or editing any SvelteKit code: `.svelte` files, `+page.ts` / `+page.server.ts` load functions, routes, hooks, or project layout.

## Every UX control is a component

This is the central rule.
Pages and layouts contain no raw interactive or presentational markup.
Every UX control (anything the end user sees, reads or interacts with) lives in its own `.svelte` component under `src/lib/components/`.

This includes:

- Form controls: buttons, inputs, selects, checkboxes, radios, textareas, file pickers, toggles, sliders
- Navigation: links styled as nav items, breadcrumbs, tabs, pagination, menus
- Containers and surfaces: cards, panels, modals, drawers, accordions, tooltips, popovers
- Feedback: alerts, toasts, badges, spinners, progress bars, empty states, error states
- Data display: tables, table rows and cells, lists, list items, key-value pairs, avatars, icons

Pages (`+page.svelte`) and layouts (`+layout.svelte`) are composition only: they fetch nothing of their own beyond `data`, and their markup is a tree of components plus layout structure.
A bare `<button>` or `<input>` in a page, or a hand-rolled block of markup with its own styling, is a bug: extract it into a component.

Wrap native elements rather than using them directly:

```svelte
<!-- src/lib/components/Button.svelte -->
<script lang="ts">
	import type { Snippet } from 'svelte';

	let {
		variant = 'primary',
		type = 'button',
		disabled = false,
		onclick,
		children
	}: {
		variant?: 'primary' | 'secondary' | 'danger';
		type?: 'button' | 'submit' | 'reset';
		disabled?: boolean;
		onclick?: (event: MouseEvent) => void;
		children: Snippet;
	} = $props();
</script>

<button class="button button--{variant}" {type} {disabled} {onclick}>
	{@render children()}
</button>
```

Pages then use `<Button variant="danger" onclick={remove}>Delete</Button>`, never `<button class="...">`.

Why: accessibility and behaviour are fixed in one place, and the global stylesheets (see `kejser-web:css`) only have to target the small set of elements that components emit.

## Component rules

- One component per file, with a PascalCase file name matching the component's purpose (`SubmitButton.svelte`, not `btn2.svelte`).
  Route directories are kebab-case; TypeScript modules and identifiers are camelCase.
- Emit the semantic element for the job and no more: no wrapper `<div>` unless layout needs it.
- Components live in `src/lib/components/`, grouped into subfolders by domain once a folder exceeds ~10 files.
- Type props with `$props()` and an inline type annotation.
  No `export let`: this is Svelte 5.
- Components accept content through snippets (`children`, named snippets) rather than hardcoding text.
- Components are presentation-first: they take data and callbacks as props and don't reach into stores, `$app/state`, or fetch data themselves unless that is their explicit job.
- Never add a `<style>` block to a component.
  Styling comes from the global stylesheets (see `kejser-web:css`).
- Components only display.
  Work that needs Node or heavy libraries (reading files, rendering Markdown, highlighting code) happens in a server `load` function, and the component takes the result as a prop.
  A component can't be server-only, so anything it imports may ship to the browser.
  Markdown is the example: `markdown.ts` renders it and `Prose.svelte` shows it (see `kejser-web:svelte-static`).

## Svelte 5 runes

Use runes everywhere; don't mix in Svelte 4 idioms.

- `$state()` for mutable local state
- `$derived()` / `$derived.by()` for computed values; never recompute in an effect
- `$effect()` only for side effects (DOM measurement, subscriptions, logging).
  Reaching for `$effect` to keep two pieces of state in sync means `$derived` was the right answer.
- `$props()` for props, `$bindable()` only when two-way binding is required
- Event handlers are properties: `onclick={fn}`, not `on:click={fn}`
- Content projection uses snippets and `{@render ...}`, not `<slot>`

## Routing and data loading

- Load data in `+page.ts` / `+page.server.ts` / `+layout.server.ts`.
  Components never fetch on mount to populate their initial view.
- Anything touching secrets, a database, or private APIs goes in `.server.ts`.
- Mutations go through form actions in `+page.server.ts` with progressive enhancement through `use:enhance`, not hand-rolled `fetch` calls in click handlers.
- Use `error()` and `redirect()` from `@sveltejs/kit` rather than returning ad-hoc error shapes.
- Give every route an `+error.svelte` where a failure is plausible.

## TypeScript

- All scripts are `<script lang="ts">`.
- Use generated `./$types` for `PageData`, `PageServerLoad`, `Actions`, `LayoutData`.
- No `any`.
  If a type is unknown, use `unknown` and narrow.

## SQL

SQL lives in standalone `.sql` files: queries in `src/lib/server/sql/`, DDL in `src/lib/server/schema/`, one file per object (see "Where SQL files live" in `kejser-code:database`).
Import the files with Vite's `?raw` suffix and run them as raw SQL, with the driver binding named parameters.
Never inline SQL as template strings in TypeScript, and use no ORM or query builder.

```ts
import topEngines from '#lib/server/sql/top-engines.sql?raw';
```

## Project layout

```
src/
  lib/
    components/     # every UX control
    server/         # server-only modules
    styles/         # global stylesheets (see css skill)
    *.ts            # domain logic, pure and testable
  routes/
  app.html
```

Import through `#lib/...` (`$lib/...` in SvelteKit 2) rather than long relative paths.

## SvelteKit 3

New projects scaffold SvelteKit 3.
Where it differs from SvelteKit 2:

| Concern                      | SvelteKit 3                                                                                          | SvelteKit 2                                                          |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Config                       | `sveltekit({...})` in `vite.config.ts`                                                               | `kit` in `svelte.config.js`, which SvelteKit 3 refuses to start with |
| `src/lib`                    | `#lib/...` with the file's extension (`#lib/server/db.ts`), from `"imports"` in `package.json`       | `$lib/...`                                                           |
| Other import aliases         | Entries in `package.json` `"imports"`, e.g. `"#components/*": "./src/components/*"`                  | `kit.alias`                                                          |
| Environment variables        | Declared in `src/env.ts` with `defineEnvVars`, imported from `$app/env/private` or `$app/env/public` | `$env/static/private`, `$env/dynamic/private` and the `public` pair  |
| `browser`, `dev`, `building` | `$app/env`                                                                                           | `$app/environment`                                                   |

- `#lib/server/db` without `.ts` builds, but `svelte-check` can't resolve it; always write the extension.
- `$lib` is removed, and the `alias` option is deprecated; don't add `alias: { $lib: ... }` back to keep old imports working.
- An existing SvelteKit 2 project stays on 2 and keeps its `$lib` imports until the user asks to migrate.

## Accessibility

Because every control is a component, accessibility is fixed once per control: correct semantic element, label association, `aria-*` only where a native attribute won't do, visible focus, and keyboard operability.
A component that renders a `<div>` with an `onclick` is wrong: render a `<button>`.

## Testing

Unit tests use Vitest; component tests use `vitest-browser-svelte`.
Small, prop-driven components make this cheap: test the component, not the page.

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
