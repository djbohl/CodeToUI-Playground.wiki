# Architecture

## The core idea

The project is **just files on disk**. The app is a live-reloading preview +
editor + prototyping surface over that folder, and it doesn't care *who* edits
the files — the built-in editor, Claude Code, Codex CLI, or any text editor.
**Guarantee:** the preview always reflects disk truth.

## Pieces

- **Dev server** — a Vite plugin (`server/plugin.js`) mounting a shared backend
  (`server/create-api.js`). The same backend is mounted by the Electron app, so
  dev and desktop can't drift.
- **File watching** — `server/watcher.js` uses chokidar with **hash-based echo
  detection**: content the app just wrote is recognized and ignored; genuine
  external edits are pushed to the browser over a WebSocket (on a dedicated
  port, to avoid clashing with Vite's HMR socket).
- **Editor sync** — `src/editor-sync.js` tracks dirty state, debounces saves,
  and resolves conflicts non-destructively (never silently overwrites
  keystrokes). Auto-save can be toggled off.
- **Preview** — a sandboxed `<iframe>` (`allow-scripts`, deliberately **not**
  same-origin) fed via `srcdoc`. All parent↔iframe comms go through
  **postMessage** (sizing, zoom/pan, link selection, play navigation).
- **Stable IDs** — on save, `server/stable-ids.js` injects `data-proto-id` into
  elements so prototype links survive HTML edits. IDs are never regenerated.
- **Projects** — `server/projects.js` manages a projects root; one active
  project at a time, switchable without a restart (the watcher re-points).

## Prototype data

`links.json` is the canonical store: `{ id, screen, elementId, target, mode,
transition }`, where `target` is a screen name or `$back` / `$home`.

## Exports

Lightweight exports are **client-side**: the standalone prototype uses
same-origin iframes (so no postMessage bridge is needed), the code zip uses a
small dependency-free ZIP writer, and PDF uses the browser's print. Raster/video
exports will need a **headless-browser pipeline** (see **[[Roadmap]]**).

## Why no in-app AI

Subscription AI tools (Claude Code/Desktop, Codex) already edit local files and
already take voice via dictation. Keeping the project file-based means they all
work for free, and the app stays a focused preview/prototyping surface.
