# Research Hub

A browser-based personal research paper library: search for papers, save them
locally, tag and organise them, and generate citations — optionally using Google
Gemini to summarise an abstract or produce a formatted citation.

Everything you add stays in your browser's `localStorage`. There is no account,
no backend database, and nothing is sent anywhere unless you provide your own
Gemini API key.

## What it does

- **Paper library** — add, tag, search and delete papers; persists in `localStorage`
- **Welcome guide** — onboarding shown on first visit, reopened any time from the `?` button in the sidebar
- **AI citations** — generate a formatted citation from a paper's abstract
- **Abstract summarisation** — condense an abstract into a short summary
- **Generated artifacts** — `ArtifactCard` renders generated UI/component output
- **Animated background** — `DottedGlowBackground` canvas effect

## API key & privacy

The Gemini key is optional. If you skip it, the app works fully offline except
for the AI features.

- The key lives in your browser only — it is never committed to the repo
- It is validated for format before each request and placeholder values are rejected
- Requests are rate limited to **60/minute per key** (tracked by hash, not stored)
- A small Express proxy (`server.mjs`) exists for local development; it reads the
  key from `GEMINI_API_KEY` in `.env` and never returns it to the client
- `constants.ts` carries an Apache-2.0 SPDX header; see `LICENSE` for repository terms

## Tech stack

React 19 · TypeScript · Vite · Gemini via `@google/genai` · Express (dev proxy) ·
`mammoth` for document parsing · plain CSS

## Running it

```bash
npm install
npm run dev          # Vite dev server
npm run dev:server   # optional Express proxy on :8787
```

Add your key through the in-app setup panel, or set `GEMINI_API_KEY` in `.env`
for the local proxy.

## Status

A working personal tool, deployed to GitHub Pages. The AI features are optional
add-ons rather than the core of the product.
