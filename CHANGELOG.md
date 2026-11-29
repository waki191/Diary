# Changelog

All notable changes to Diary are documented here. Each release is also kept as a standalone HTML file (`diary-vX.Y.Z.html`); `index.html` always points to the latest version. Older versions live in [`versions/`](versions/).

## v30.4 — 2026-11-29

- Full photo backup: every photo is exported as a data URL in the `photos` field and restored into IndexedDB on import (both "Add" and "Replace" modes).
- Fixed the outdated note that claimed photos were not included in backups.
- Added meta description and Open Graph / Twitter Card tags for link previews.
- Repository presentation: English/Russian READMEs, MIT license, screenshots.
- See `diary-v30.4.html`.

## v30.3.1 — 2026-11-29

Fixes for AI tools, mostly web search.

- Stability fixes for AI tools (`web_search` in the first place).
- Added `tools_list` and `tool_help` so the assistant can report the current tool set (39 tools in total).
- See `diary-v30.3.1.html`.

## v30.1 — 2026-11-29

More tools for the AI, plus a few bug fixes.

- 37 AI tools: reminders (`reminder_create`, `reminder_get`, `reminder_list`, `reminder_update`, `reminder_delete`), `web_search` via DuckDuckGo and `run_js` joined the tool set.
- Various fixes.
- See `diary-v30.1.html`.

## v30 — 2026-11-29

- Base release of the v30 line (30 AI tools).
- See `diary-v30.html`.

## v29.4(.1) — 2026-11-29

- Fix of the backup: export/import, with a follow-up fix.
- See `diary-v29.4.html`.

## v29.3 — 2026-11-29

- UX fixes on the new-thought screen: buttons for adding a tag and attaching an image moved into the input field; minor fixes.
- See `diary-v29.3.html`.

## v28.3 — 2026-11-29

- First public version: journal, tags, stats, AI chat, AI memory, AI workspace, photos in IndexedDB.
- See `diary-v28.3.html`.
