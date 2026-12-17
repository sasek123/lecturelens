# Contributing to Lecture Lens

Bug reports, fixes and documentation improvements are welcome.

## Setup

Follow the install steps in the [README](README.md). You can work on the interface without any API keys. Transcription needs an ElevenLabs key; summaries fall back to a local outline without an OctavApi key.

## Where things are

| File | Purpose |
| --- | --- |
| `main.js` | Electron main process: windows, menu, key storage, API requests |
| `preload.js` | The bridge exposed to the page as `window.lectureLens` |
| `renderer.js` | Interface logic: recording, import, library, settings |
| `index.html`, `styles.css` | Markup and styles, shared by the main window and the overlay |

## Making a change

1. For anything larger than a small fix, open an issue first so we can agree on the approach.
2. Create a branch and keep the pull request to one change.
3. There is no automated test suite yet. Run the app and check the flow you touched, including the floating control if you changed recording.
4. In the pull request, say what changed, how you tested it and on which operating system. Add a screenshot for interface changes.

## Guidelines

- Keep `contextIsolation` on and `nodeIntegration` off. Expose new main-process features through `preload.js`.
- Escape any user or API text before inserting it as HTML.
- Never commit API keys, recordings or transcripts of real lectures.
- Generated notes are in Slovak; the interface is in English.
