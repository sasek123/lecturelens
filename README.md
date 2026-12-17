# Lecture Lens

Lecture Lens is an Electron desktop app for macOS and Windows that records Slovak university lectures, transcribes them with ElevenLabs Scribe, and turns the transcript into study notes in Slovak.

- Records from the microphone, with an always-on-top control that stays visible while the main window is minimized
- Imports existing audio files by file picker or drag and drop
- Writes notes with a main idea, key points, terms and names, and exam questions
- Falls back to a basic local outline when no summary key is configured
- Keeps the 50 most recent lectures in a local library

## Install

There are no prebuilt downloads yet. Run it from source with Node.js 20 or newer:

```sh
git clone https://github.com/sasek123/lecturelens.git
cd lecturelens
npm install
cp .env.example .env
npm start
```

## Configuration

Set these in `.env`, or as environment variables. Never commit your real `.env`.

| Variable | Required | Purpose |
| --- | --- | --- |
| `ELEVENLABS_API_KEY` | For transcription | ElevenLabs API key |
| `ELEVENLABS_STT_MODEL` | No | Speech-to-text model, default `scribe_v2` |
| `OCTAVA_API_KEY` | No | OctavApi key for AI summaries |
| `LECTURE_LENS_USERNAME` | No | Local sign-in name, default `student` |
| `LECTURE_LENS_PASSWORD` | No | Local sign-in password, default `philosophy2026` |

The OctavApi key can also be entered in Settings, where it is encrypted with the operating system's secure storage. The ElevenLabs key cannot be entered in Settings.

The sign-in screen is a local placeholder, not a security boundary.

## Usage

1. Sign in and enter a lecture title.
2. Select the record button, or import an audio file.
3. Stop the recording from the main window or the floating control.
4. Read the summary and transcript. Both are saved under All Lectures.

| Shortcut | Action |
| --- | --- |
| Cmd/Ctrl+N | New lecture |
| Cmd/Ctrl+Shift+R | Start recording |
| Cmd/Ctrl+Shift+S | Stop recording |
| Cmd/Ctrl+, | Settings |

## Data and privacy

- Audio is sent to ElevenLabs for transcription when you stop recording or import a file.
- The transcript is sent to OctavApi (`octavapi.shop`) only when an OctavApi key is configured.
- Transcripts and notes are stored locally in the app profile.
- **Recordings are not saved to disk.** Audio is held in memory, so a recording is lost if transcription fails and you start another or close the app.

Ask for permission before recording a lecture.

## Build installers

```sh
npm run build:mac   # universal DMG, run on macOS
npm run build:win   # NSIS installer, run on Windows
```

Builds are unsigned unless you configure signing, and there are no automatic updates. `.env` is not bundled, so an installed build needs `ELEVENLABS_API_KEY` in its environment to transcribe. Do not bundle a shared key: anyone with the installer could extract it.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
