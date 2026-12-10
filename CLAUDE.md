# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A browser-based staff attendance tracker. The whole app is `index.html`: CSS in `<style>`, and one IIFE in a single `<script>` block that holds all logic. It must keep working when opened directly from `file://`, with no server and no network.

## Commands

- **Run:** open `index.html` in a browser (double-click, or `start index.html` in PowerShell).
- **Build, lint, test:** none. There is no package manager, build step, or test runner, and no test page yet. Verify changes manually in a real browser.
- **Reset data while testing:** in the devtools console, `localStorage.removeItem("attendance.v1")`, then reload.
- **Syntax check (optional):** Node is not installed on this machine. If you need one, copy the contents of the `<script>` block to a `.js` file and run `node --check` on it.
- **Browser pane caveat:** the built-in browser pane loads the file as a `data:` URL, where localStorage is blocked. Persistence can only be tested in a regular browser opened from `file://`.

## Architecture

- **State:** one in-memory object, `state = { staff: [], records: [] }`, saved as JSON under the localStorage key `attendance.v1`.
  - A staff entry is `{ id, name, role }`.
  - A record is `{ id, staffId, date, inTime, outTime, remark }`. Times are epoch milliseconds. `outTime === null` marks an open session.
  - `date` is the local `YYYY-MM-DD` of the clock-in. Hours are attributed to that date, so an overnight shift counts toward the day it started.
- **Loading:** `load()` validates and normalizes the stored data and drops invalid entries. Any new record or staff field needs a default there, or old saved data breaks.
- **Invariant:** each staff member has at most one open record. `clockIn()` and the Edit dialog both enforce this.
- **Mutation pattern:** every change updates `state`, then calls `commit(msg)`, which runs `save()`, then `render()`, then `toast()`. `render()` rebuilds every view with `innerHTML`-free DOM construction, so do not keep references to elements across renders.
- **Per-row drafts:** unsent remark text on the Today tab lives in the `drafts` Map, keyed by staff id, so it survives re-renders.
- **Events:** listeners are attached once, at the bottom of the script, on stable containers (`closest("button[data-...]")` delegation). Do not attach listeners inside render functions.
- **Views:** the tabs are `<section id="tab-…">` elements, switched by `showTab()` using the `TABS` array. All views are rendered on every `render()` call, whether visible or not.
- **Durations:** `durationOf(r, now)` uses `now` for open records. Date math uses `dateKey()`/`ymd()` on local time. Do not use `toISOString()` for dates, because it returns UTC. Date strings compare correctly with `<` and `>` for range filters.
- **Live updates:** `tick()` runs every second. It refreshes the clock text and the `[data-live-staff]` hours, and refreshes the Daily tab when that tab is visible. On a day change it calls `render()` in full.
- **Analysis views:** the Daily tab, the Calendar tab (state in the module-level `cal` object), and the Summary tab (`summaryRange()` for period presets) all read from `state` and have no separate data.
- **Storage failure:** localStorage access is wrapped in try/catch. If storage is blocked, the app keeps running in memory and shows a toast on save errors.
- **Deletes cascade:** removing a staff member also removes their records, after a confirm.
- **CSV export:** `csvField()` quotes values and prefixes `= + - @` with an apostrophe to block spreadsheet formula injection. Keep this when changing exports. Export files are git-ignored because they contain personal data.
- **Escaping:** user text is only ever written with `textContent` (through `el()`), never with `innerHTML`.

## Conventions

- Keep it dependency-free and single-file. Do not add a build step, framework, or external asset without the user asking.
- Staff names are unique, case-insensitively. Keep that check in the add-staff handler.
