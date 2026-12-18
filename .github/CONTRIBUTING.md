# Contributing

How to run, change and deploy Grievance Map. The [README](../README.md) says what the map shows. [CLAUDE.md](../CLAUDE.md) holds the full architecture notes.

## Run it

The commands come from the old README's Getting Started section:

```bash
cd server && npm install
cd ../client && npm install

# Backend (localhost:3001 - first run fetches ~300k records, takes 2-5 min)
cd server && npm run dev

# Frontend (localhost:5173)
cd client && npm run dev
```

From the root, `npm run install:all` runs both installs. Vite sends `/api` and `/health` to port 3001.

## Check your change

No test runner is configured. TypeScript is the primary correctness check:

```bash
cd server && npx tsc --noEmit
cd client && npx tsc --noEmit
```

## How the pieces fit

| Part | Folder | Job |
|---|---|---|
| Data fetch | `server/src/services/` | Pages through the CKAN grievance datasets and the Fix My Street pothole counts |
| Aggregator | `server/src/services/aggregator.ts` | Fetches once, slices the records into the five time windows, scores each ward |
| Score | `server/src/utils/frustrationScore.ts` | Min-max scales each signal and applies the weights |
| Ward names | `server/src/utils/wardNormalizer.ts` | Matches ward names across the three datasets |
| Cache and cron | `server/src/cache/store.ts`, `server/src/cron.ts` | Holds the results in memory and refreshes them every 15 minutes |
| API | `server/src/routes/` | Serves the ward and city numbers, see [docs/api.md](../docs/api.md) |
| Map | `client/src/` | React, Leaflet and Zustand: the ward fill, the pulse markers, the ward panel and the filters |

## Deploy

The server deploys to Render from `render.yaml` (free plan, root folder `server`). Set `CLIENT_ORIGIN` there to the client URL. The client deploys to Vercel. Set `VITE_API_BASE_URL` there to the Render server URL.

## Pages

- [docs/frustration-score.md](../docs/frustration-score.md): how the code builds the score
- [docs/accuracy.md](../docs/accuracy.md): ideas for improvement and known limitations
- [docs/api.md](../docs/api.md): the server endpoints
- [docs/changelog.md](../docs/changelog.md): changes by date
