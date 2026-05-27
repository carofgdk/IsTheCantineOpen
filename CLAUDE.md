# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running locally

Start the dev server (PowerShell, port 3000):
```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1
```

Or use the Claude Code preview launcher:
```
/preview cantine
```

Then open `http://localhost:3000` in a browser.

## Architecture

Single static file: everything lives in `index.html` — HTML, CSS, and JS are all inline. No build step, no dependencies.

**Open/closed logic** (inside the `check()` function in `index.html`):
- Open = weekday (Mon–Fri) AND time between 11:30–14:00 (local browser time)
- `check()` runs on load and every 10 seconds via `setInterval`
- A `<meta http-equiv="refresh" content="60">` provides a hard page reload fallback

**`serve.ps1`** is a minimal PowerShell `HttpListener` used only for local development. It is not needed in production — `index.html` can be served by any static host or opened directly as a file.

## Cantine hours

Open: weekdays 11:30–14:00. To change hours, edit the single condition in `check()`:
```js
const isDuringLunch = totalMinutes >= 11 * 60 + 30 && totalMinutes < 14 * 60;
```
