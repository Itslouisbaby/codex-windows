# codex-windows

A static Windows-inspired Codex desktop concept page based on the provided reference.

> Note: This is **not** a packaged `.exe` app yet. It is a static HTML/CSS mock that you can
> open in any browser for review. If you'd like an installable Windows app, let me know
> your preferred stack (e.g., Electron, Tauri, WinUI) and I can package it.

## Preview

Open `index.html` in a browser, or run a quick local server:

```bash
python -m http.server
```

Then visit http://localhost:8000.

## Electron app (Windows desktop)

If you want to run it as a Windows desktop app, use the Electron wrapper:

```bash
npm install
npm start
```

To build a Windows `.exe` (requires Windows and Node installed):

```bash
npm run package:win
```

If you don’t have `electron-builder` installed, run `npm install` (it installs the dev dependency),
or use `npx electron-builder --win --x64`.

### If you still can’t see it

Try one of these options:

- **Windows (double‑click):** Open `index.html` directly from File Explorer.
- **Windows (terminal):** Run `start index.html` from the repo folder.
- **File URL:** Paste a file URL like `file:///C:/path/to/codex-windows/index.html` into your browser.
