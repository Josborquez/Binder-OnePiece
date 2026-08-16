# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Layout

Two-package project, each with its own `package.json` and `node_modules`:

- `server/` — Node.js + Express API + Puppeteer scraper (CommonJS, port 3001)
- `client/` — React 19 + Vite + Tailwind 3.4 SPA (ESM, port 5173)

There is no root `package.json` and no workspace tooling — `npm install` must be run inside each directory.

## Common Commands

Run from inside the relevant package directory:

```bash
# server/
npm run dev          # nodemon src/index.js — auto-restarts on code changes
npm start            # node src/index.js — production
node src/utils/fixDb.js   # rebuild db.json from images on disk (orphan recovery)

# client/
npm run dev          # vite dev server
npm run build        # vite build (output: client/dist)
npm run lint         # eslint .
npm run preview      # serve built bundle
```

There is no test suite. The client must point at a running server on `http://localhost:3001` (hardcoded in `client/src/services/cardService.js`).

## Architecture

### Data flow

1. **Persistence is a single JSON file**: `server/data/db.json` shaped `{ cards: [...] }`. There is no real database. Card images live as files under `server/public/images/cards/` and are served as static assets via `/images/...` (configured in `server/src/index.js`).

2. **Lazy scrape on first request**: `GET /api/cards` (`cardController.getAllCards`) checks if `db.json` exists; if not, it runs the full scraper synchronously before responding. First boot can take a long time and downloads thousands of images.

3. **Scraper is incremental and idempotent**: `server/src/scrapers/officialScraper.js` (`scrapeAllCards`) iterates every series option from https://en.onepiece-cardgame.com/cardlist/, paginates with the `.nextBtn` button, and matches existing cards by `officialFileName`. Existing cards get metadata refreshed in place; new cards get their image downloaded via `utils/downloader.js` and appended. The DB is rewritten after every page so partial runs are safe to interrupt.

4. **Client loads everything once**: `client/src/hooks/useCards.js` fetches the entire card array on mount and does all filtering, searching, and pagination in-memory via `useMemo`. There is no server-side filtering or pagination — the API is essentially a static blob endpoint.

### nodemon must ignore data/public

`server/nodemon.json` excludes `data/*`, `public/*`, and `src/data/*`. The scraper writes constantly to those directories during a refresh; without these ignores, dev mode reload-loops itself to death mid-scrape.

### API surface

- `GET  /api/cards` — returns the cards array (triggers scrape if DB missing)
- `POST /api/cards/refresh` — forces a full scrape, returns `{ success, count }`
- `GET  /images/cards/<file>` — static image serving

### Client filter model

`useCards` exposes five orthogonal filters (text, set, colors[], types[], blockIcons[]). Color matching uses `String.includes` so multi-color cards like `"Red/Green"` match either filter. Changing any filter resets `currentPage` to 1. Page size is fixed at `ITEMS_PER_PAGE = 24`.

## Things that will trip you up

- Card identity is keyed off `officialFileName` (the basename of the remote image URL), not `uuid`. The same logical card can have multiple entries (e.g. parallel/alt-art variants share a uuid but have distinct files). When deduping or merging, match on the filename.
- `fixDb.js` only recovers cards from disk images using filename heuristics; it fills metadata with `"Recuperada (Datos pendientes)"` placeholders and tags the set as `"⚠️ RECOVERED"`. A subsequent scrape is expected to refill real metadata.
- Puppeteer launches with `headless: "new"` and `--no-sandbox`. `protocolTimeout: 0` and `setDefaultNavigationTimeout(0)` are intentional — the official site is slow and the scraper relies on `retryOperation` rather than timeouts.
- `.gitignore` excludes downloaded images and `db.json`; a fresh clone will scrape from scratch on first request.
