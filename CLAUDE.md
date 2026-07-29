# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Révizio — a flashcard revision app prototype for French BTS students (subjects, chapters, spaced-repetition-style review sessions, QCM, stats). It's a single-page, no-build, static app: two files, no `package.json`, no test suite, no linter.

- `index.html` — the entire app: markup template + component logic, in the "dc" (Design Component) format used by [claude.ai/design](https://claude.ai/design).
- `support.js` — the `dc-runtime` that parses and executes that format. **Generated, do not hand-edit** (its own header says so: `// GENERATED from dc-runtime/src/*.ts — do not edit. Rebuild with 'cd dc-runtime && bun run build'.`). All app changes go in `index.html`.

The design source of truth lives in the linked claude.ai/design project (imported here via the Claude Design MCP / `/design-sync`). This repo is the exported, deployed copy — pull changes from there rather than trying to reverse-engineer intent purely from this file.

## Running / previewing

No build step. Must be served over `http://`, not opened as `file://` (the runtime does `fetch(location.href)` and loads React/ReactDOM/Babel from `unpkg.com` at runtime).

```bash
npx --yes serve -l 5173 .
```

A matching dev-server config already exists at `.claude/launch.json` (name `revizio-static`) for the `run`/preview tooling.

There is no automated test suite. Verify changes by actually loading the page in a browser and clicking through the affected view(s) — check the console for errors (dc-runtime logs render/logic errors via `console.error`/`console.warn` rather than throwing visibly).

**Note:** on a fresh edit, a stale browser cache serving an older `index.html` while a differently-cached copy loads moments later can produce transient one-frame console errors ("cannot read properties of undefined") on load that self-heal. Confirm any error is real by reproducing it in a brand-new tab against a freshly started server before treating it as a regression.

## Deployment

Served via GitHub Pages from the `main` branch root — that's *why* the app file is named `index.html` rather than `Revizio.dc.html` (its original design-export name): Pages serves whatever `index.html` is at the repo root. Don't rename it back. The Pages CDN cache is `max-age=600`; after pushing, allow it to expire (or bypass with a cache-busting query string) before concluding a deploy didn't take.

## Architecture: the "dc" format

`index.html` has two parts inside `<x-dc>…</x-dc>`:

1. **Template** — plain HTML/CSS extended with a small custom DSL, interpreted by `support.js`:
   - `{{ expr }}` — interpolates a value from whatever `renderVals()` returns (dotted-path/array-index expressions only, no arbitrary JS).
   - `<sc-if value="{{ cond }}">…</sc-if>` — conditional render.
   - `<sc-for list="{{ list }}" as="item">…</sc-for>` — loop, `item` scoped to the block.
   - `onClick`/`onInput`/etc. map to bound handler functions returned by `renderVals()`; `data-*` attributes carry per-element context read back in the handler via `e.currentTarget.dataset`.
   - `style-hover="…"` — inline hover styles (compiled to a pseudo-class by the runtime).

2. **Logic** — a `<script type="text/x-dc" data-dc-script data-props="...">` containing `class Component extends DCLogic { … }`. Its `data-props` attribute is a JSON schema (editable knobs like `theme`, `dailyGoal` with defaults) plus a `$preview` size hint — this is metadata for the claude.ai/design editor, not consumed by the app logic itself.

### The render cycle

- State lives in `this.state`, mutated only via `this.setState(patch | updaterFn)` (React-`setState`-like, provided by the `DCLogic` base class).
- `renderVals()` is called on every render and returns **one flat object** with everything the template's `{{ }}` bindings and event handlers need: computed CSS strings, derived lists (already mapped/filtered/formatted for direct display), booleans like `isLibrary`/`isSubject`/`isCards`/… gating each `<sc-if>` view block, and the bound handler functions themselves. There is no separate "selector" layer — all derivation happens inline in `renderVals()`.
- Views are a single `state.view` string (`library`, `subject`, `cards`, `review`, `discover`, `qcm`, `stats`, `profil`, `settings`); each has one `<sc-if>` block in the template and one `isXxx` flag computed in `renderVals()`. Adding a view means: add the template block, add the `isXxx` flag, add it to the `showNav`/`showBack`/topbar-text logic, and (if it's a nav tab) add it to `tabDefs`.
- Theming: `THEMES` is a dict of color tokens per theme name; the active theme's tokens are written as CSS custom properties (`--p`, `--bg`, …) into the root `stageStyle` string, and the template references them via `var(--x)`. Adding a theme = add an entry to `THEMES`; no template changes needed.
- Editable collections (`cards`, `subjects`) live in `state`, not as class fields, specifically so they can be mutated through in-app editors (`editing` / `editingSubject` hold the modal's current draft object; `null` means the modal is closed).
- Mobile/desktop layout: the outer frame is a fixed `height:100vh`/`100dvh` flex column (header, `flex:1 overflow-y:auto` body, nav) — keep it `height`, not `min-height`, or content taller than the viewport pushes the nav off-screen instead of scrolling internally.
