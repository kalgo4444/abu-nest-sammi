<h1 align="center">Abu Nest Journal</h1>

A small journal where anyone can write, browse, edit, and delete text entries. No accounts, no moderation — every visitor can do everything.

## What you can do

- **Browse** all entries as a numbered card grid on the home page.
- **Search** instantly as you type, matching titles and excerpts.
- **Read** an entry in full, with line breaks preserved.
- **Write** a new entry with a title, a short excerpt, and the entry text.
- **Edit** any entry, prefilled with its current values.
- **Delete** an entry, always behind a Confirm/Keep step.
- **Switch** between light and dark themes; the choice is remembered.

## Pages

| Path | Purpose |
| --- | --- |
| `/` | Hero, search, and the entry index |
| `/blog/new` | Write a new entry |
| `/blog/:id` | Read one entry |
| `/blog/:id/edit` | Edit an entry |

## Entries

Each entry has a title, an excerpt, and the full text. The form enforces limits (title 3–140, excerpt 10–300, text at least 20 characters) and shows live character counts; an invalid field keeps the submission from being sent and explains why.

## When things go wrong

- If the archive can't be reached, the index explains why instead of crashing.
- An unknown entry address shows a friendly "not here" page.
- An empty index or an empty search result invites you to write or adjust.
- Failed saves and deletes show the reason inline and keep your work.

The full behaviour and known limitations are documented in [`docs/spec.md`](./docs/spec.md); build, run, and conventions live in [`docs/index.md`](./docs/index.md).
