# Signal — Daily Business Digest

A no-noise, no-server PWA for daily India & world business news. Covers Defense, Telecom, Energy, Infrastructure, Banking, and Policy — facts only, no opinion.

**[Live demo →](https://yourusername.github.io/signal-digest)**

---

## How it works

- Fetches from 10 RSS feeds (ET, Hindu BL, Mint, PIB, Reuters, BBC, FT)
- Filters with Google Gemini AI — keeps only sector-relevant, factual stories
- Runs entirely in your browser — no server, no backend, no subscription
- Your Gemini API key is stored only in your browser's localStorage

## Setup for users

1. Go to the live URL
2. Get a free Gemini API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
3. Paste it in and click **Get started**
4. Hit **Run digest** — done

Optionally install as an app (PWA) for one-tap access.

## Deploy your own copy

### Option A — GitHub Pages (recommended, free)

1. Fork this repo
2. Go to repo **Settings → Pages**
3. Set source to **Deploy from branch → main → / (root)**
4. Your app is live at `https://yourusername.github.io/signal-digest`

### Option B — Netlify / Vercel

Drop the folder in — it's a static site, no build step needed.

## Customise

All configuration is in `index.html`:

- **Add feeds**: add to the `ALL_FEEDS` array (any RSS URL works)
- **Change filter rules**: edit the `FILTER_PROMPT` constant
- **Add sectors**: add to `SECTOR_ORDER` array

## Privacy

- Your API key never leaves your browser
- No analytics, no tracking, no accounts
- On the Gemini free tier, Google may use prompts to improve their models

## Stack

Pure HTML + CSS + vanilla JS. No build tools, no dependencies, no npm.

---

MIT License
