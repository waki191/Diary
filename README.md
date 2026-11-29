# Diary

[Русская версия](README.ru.md) · [Live demo](https://waki191.github.io/Diary/) · [Changelog](CHANGELOG.md) · [License: MIT](LICENSE)

A private diary that lives in your browser. Write down what happened and how you felt, keep photos and tags, and chat with an AI that can actually work with your entries — using **your own API key**, with no server of its own.

Everything is stored locally in your browser. There is no account, no backend, and no telemetry.

![Diary — new entry screen](docs/screenshots/diary-main.png)

<details>
<summary>More screenshots</summary>

![Entries list](docs/screenshots/diary-list.png)

![AI chat](docs/screenshots/diary-chat.png)

</details>

> Current version: **v30.4** — `index.html` and `diary-v30.4.html`.

## Features

**Journaling**
- Mood slider (1–10) with "easy / hard" scale, free text, tags and emoji.
- Up to 6 compressed photos per entry (stored in IndexedDB), previews in the list.
- Search by text and `#tag`, filters by mood range, "show more" for long histories.
- Daily in-app reminder while the page is open.

**Statistics and insights**
- Mood-over-time chart, mood calendar, "when you write" hourly chart.
- Streak, entries per week, average mood, AI request counter.
- Local insights (tags ↔ mood, weekdays, emotions) and AI-generated reviews for 7/14/30 days.

**AI chat (BYOK)**
- Bring your own key: OpenAI-compatible providers, Anthropic Claude (`/v1/messages` with streaming and tools), Gemini, Groq, OpenRouter, Mistral, free tiers, and custom providers (including a custom `GET ?prompt=` protocol).
- "Auto" mode chains providers with a key first and a free fallback; every response shows which provider answered.
- Voice input and voice output: system speech synthesis, Pollinations TTS, Gemini TTS, ElevenLabs, or any audio-capable model from your own provider.
- Context window indicator, manual context size, per-provider model memory.
- Attach text files/images to a message.

**AI tools (39 in v30.3.1)**
- Work with your data: `search_entries`, `get_entry`, `add_entry`, `edit_entry`, `delete_entry`, `get_stats`, `emotion_stats`, `tag_stats`, `entries_by_date`, `compare_periods`, `missing_days`, `list_photos`, `see_photo`, `export_period`, `tags_rename`.
- Persistent memory: `remember` / `forget` (you confirm every change).
- AI workspace: `fs_list`, `fs_read`, `fs_write`, `fs_edit`, `fs_lines`, `fs_search`, `fs_copy`, `fs_delete` (folders, version snapshots, confirmations for destructive actions).
- Chat history: `list_chats`, `read_chat`.
- Reminders: `reminder_list`, `reminder_get`, `reminder_create`, `reminder_update`, `reminder_delete`.
- Internet: `web_search` via DuckDuckGo, `calc`, `ask_choice`, `think`, `run_js`, `tool_help`, `tools_list`.
- Ask the assistant for `tools_list` to get the up-to-date list straight from the app.

**Backup and control**
- JSON export/import of all local data: entries, chat, AI memory and workspace files, and **all photos** as data URLs, restored into IndexedDB on import. API keys are exported only with an explicit toggle.
- Versioned files in the AI workspace with rollback (up to 5 snapshots).
- Light/dark theme, accent color, logs and errors screen, "delete all data" button.

## Quick start

1. Download or clone the repository:
   ```bash
   git clone https://github.com/waki191/Diary.git
   ```
2. Open `index.html` in a modern browser (Chrome / Edge / Firefox). No build step, no dependencies.
   - Optional local server: `python -m http.server 8000`, then open `http://localhost:8000`.
3. Go to **Profile → Providers and keys**, add your API key, and choose a model in the chat.
4. Optional: enable **GitHub Pages** in the repository settings to host `index.html` as a live demo.

Older releases are kept in [`versions/`](versions/): `diary-v28.3.html`, `diary-v29.3.html`, `diary-v29.4.html`, `diary-v30.html`, `diary-v30.1.html`, `diary-v30.3.1.html`.

## Privacy

- Entries and settings live in `localStorage`; photos live in IndexedDB on your device.
- API keys are kept in the browser and sent only to the provider you selected.
- There is no account, analytics or server-side storage. Clearing site data removes everything — export a backup first.
- Since v30.4 photos are included in the JSON backup as base64 data URLs. Backups can get large — keep a copy somewhere safe.

## Contributing

Issues and pull requests are welcome. For a bug report, include your browser, the version file (shown in **Profile**), and steps to reproduce. Keep changes focused and update the relevant `diary-v*.html` file only when intentionally releasing a new version.

## License

[MIT](LICENSE) — use it, fork it, change it.
