# Scam Alert App (React + Node.js + SQLite)

Tell it where you are and what kind of scam you're watching for, and it
shows two separate lists: recent news-sourced reports for your region, and
the common patterns for that scam type.

This is a React rewrite of the frontend from an earlier Flutter version.
The backend is unchanged.

## How the pieces fit together

```
React app (frontend/, Vite, port 5173)
      |
      |  fetch() calls to http://localhost:3000/api
      v
Node.js + Express (backend/, port 3000)
      |                         |
      | reads                   | fetches + caches
      v                         v
scamCatalog.js            NewsAPI.org  --->  SQLite (scam_alert.db)
(static, offline)          (needs a free API key)
```

I built and ran this end to end: both servers running together, the
catalog and a seeded cached-news row both rendering correctly, and tab
switching working, confirmed with actual screenshots of the running app,
not just a code read-through.

## 1. Run the backend

```bash
cd backend
npm install
cp .env.example .env
```

Add a free NewsAPI key from https://newsapi.org/register to `.env` (optional
— without it, the "common scams" list still works fully, and "recent in your
region" will say no key is configured instead of showing live news).

```bash
npm start
```
You should see: `Scam Alert backend running at http://localhost:3000`

## 2. Run the React frontend

```bash
cd frontend
npm install
npm run dev
```
Open the URL it prints (usually `http://localhost:5173`).

Because both the frontend (Vite dev server) and backend run on your own
machine, `src/api.js` just points at `http://localhost:3000/api` directly —
no special emulator address needed, unlike the earlier Flutter version.

## Design notes

The visual design is deliberately a "civic noticeboard" look rather than a
generic app template: a muted green-black/off-white palette, a serif
wordmark (Fraunces) paired with a plain sans body face (Inter), and the two
result types are visually distinct — amber accent bar for live news
entries, teal accent bar for the reference catalog — rather than identical
grey cards for both. Fonts load from Google Fonts in `index.html`.

## What's deliberately simple (and how to extend it)

- **No push notifications.** The backend's `/api/preferences` endpoint
  saves what a browser wants alerts for (keyed by a random id stored in
  `localStorage`), ready for a future notification feature, but nothing
  currently pushes alerts out. That would need a service worker + Web Push
  (or just email) plus a scheduled backend job — a solid next step.
- **Region matching is a text search, not real geolocation.** "Kerala,
  India" and "Kochi" return different news results even though Kochi is in
  Kerala.
- **The scam catalog is hand-written**, in `backend/scamCatalog.js`. Add
  more scam types or entries directly there — it's a plain JS array, no
  migration needed.

## API reference

| Method | Route | What it does |
|---|---|---|
| GET | /api/health | Liveness check |
| GET | /api/scam-types | List of scam type ids + labels |
| GET | /api/scams?region=X&type=Y | The two scam lists for that region+type |
| POST | /api/preferences | Save what a browser wants alerts for |
| GET | /api/preferences/:deviceId | Read back a saved preference |
