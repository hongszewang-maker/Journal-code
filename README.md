# Recall — Coding Journal

A lightweight coding mistake journal that runs locally in your browser. Entries and screenshots are stored in local browser storage.

## Run locally

From this directory, start a small local server:

```bash
python3 -m http.server 4173
```

Then open <http://localhost:4173>.

You can also open `index.html` directly, though using the local server is more reliable for browser storage.

## Data and backups

Data stays in the browser where the app is opened. Use **Export backup** regularly to download a JSON copy. Clearing browser data can remove saved entries.

## Features

- Paste and parse Markdown problem statements
- Attach a problem screenshot
- Keep problem and code side by side with independent scrolling and resizable panels
- Adjust code font size and view VS Code inspired syntax colors
- Record approach, mistakes, notes, language, and review status
