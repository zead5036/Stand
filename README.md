# Stand

Real-time multilingual meeting secretary — listens to spoken conversation in one language and produces formal written bullets in another.

Built for scenarios like a Thai professional quietly listening in a Chinese-language meeting, or an English speaker in a Thai sync — capturing decisions, action items, and discussion points as they happen.

## Features

- **6 language pairs** — Chinese ↔ Thai ↔ English (any direction)
- **Live transcription** — Deepgram STT with speaker diarization
- **AI secretary** — Gemini 2.5 Flash synthesizes formal bullets every ~10s
- **Meeting brief** — plain text, manual bullets, or auto-generated from uploaded PDF
- **In-session search** — ask "did we discuss X yet?" mid-meeting, get a synthesized answer with cited bullets
- **History** — past sessions saved in memory, reviewable with read-only summary
- **PDF annotation** — highlight relevant sections of the source document based on what was discussed

## Try it

1. Open `stand_v5.html` via GitHub Pages or a local server (`python -m http.server 8000`)
2. Paste your API keys (Gemini or OpenRouter · Deepgram)
3. Tap **+ NEW SESSION** → pick language pair → name the meeting → start

Keys are stored in memory only — re-enter after refresh. No data leaves your browser.

## Requirements

- **Browser mic access** — must be served over HTTPS or localhost (`file://` will not work)
- **Gemini / OpenRouter API key** — OpenRouter recommended as proxy for geo-restricted regions
- **Deepgram API key** — for WebSocket STT

## Stack

Single HTML file, no build step. Vanilla JS + Tailwind-inspired custom CSS. Libraries loaded from CDN:
- pdf.js — PDF text extraction
- pdf-lib — PDF annotation output

## Status

Hackathon prototype. Not production-ready — no persistence, no auth, no error recovery.
