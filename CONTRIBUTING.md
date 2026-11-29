# Contributing to Diary

Thanks for wanting to help. Diary is a single-file browser app, so a small, focused change is much easier to review than a big refactor.

## Before you start

- Open an issue first for anything bigger than a typo. Describe the behaviour you expect and the behaviour you see.
- Include your browser, the version shown in **Profile → Version of file** (for example `v30.4`), and steps to reproduce.

## How the versions work

- `index.html` is always the latest version and is also what GitHub Pages serves.
- The matching `diary-vX.Y.Z.html` is a frozen copy of that release.
- Older releases live in `versions/`. Do not edit them unless you are explicitly fixing an old release.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Edit `index.html` only (unless the change is intentionally about docs or an archived version).
3. Test in a real browser: create an entry, add a photo, search, export and import the backup.
4. Keep the app dependency-free and able to run from `file://`.
5. Open a pull request. Describe what changed and how you tested it.

## What is especially welcome

- Bug reports with a minimal reproduction.
- Accessibility and mobile UX improvements.
- Tests for backup/restore and the AI tool layer.
- Translations and documentation improvements.

## Privacy note

Never include real API keys, diary entries or personal data in issues, screenshots or pull requests. Use dummy data.

By contributing you agree that your change is licensed under the project's [MIT license](LICENSE).
