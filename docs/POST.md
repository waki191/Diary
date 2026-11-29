# Post text for communities

Use this as a basis for Show HN, r/SideProject, Хабр or a Telegram post. Attach the screenshot from docs/screenshots/.

## English (Show HN / Reddit)

**Title:** Show HN: Diary – a private local-first journal that runs from a single HTML file

**Body:**

I built a diary that lives entirely in the browser. No account, no backend, no telemetry — open `index.html` and it works, even offline.

- mood entries with tags, emoji and up to 6 compressed photos each;
- local stats: mood chart, calendar, 'when you write' heatmap, streaks, AI reviews and non-AI insights;
- an AI chat with **your own API key** (OpenAI-compatible, Claude, Gemini, Groq, OpenRouter, free tiers, custom providers), with automatic fallback;
- 39 AI tools that search entries, maintain a file workspace, remember facts, manage reminders and search the web — destructive actions ask for confirmation;
- full JSON backup since v30.4, including all photos as data URLs.

The whole app is one ~410 KB HTML file. Try it: https://waki191.github.io/Diary/
Source: https://github.com/waki191/Diary

Feedback on the backup flow and AI tool permissions is especially welcome.

## Русский (Хабр / Telegram)

**Заголовок:** Сделал дневник, который целиком живёт в браузере и не знает про сервер

**Текст:**

Давно хотел дневник, которому можно доверять. Получился один HTML-файл на 410 КБ: открываешь — и всё работает, даже офлайн.

- записи с настроением 1–10, тегами и фото;
- локальная статистика: график настроения, календарь, «когда ты пишешь», серии дней и обзоры;
- AI-чат со своим ключом (OpenAI-совместимые провайдеры, Claude, Gemini, Groq, OpenRouter и свои), с цепочкой фолбэков;
- 39 инструментов ИИ: поиск по записям, папка файлов, память, напоминания, веб-поиск. Опасные действия подтверждаются;
- с v30.4 полный JSON-бэкап, включая все фото.

Демо: https://waki191.github.io/Diary/
Код: https://github.com/waki191/Diary

Особенно интересны замечания по бэкапу и правам инструментов ИИ.
