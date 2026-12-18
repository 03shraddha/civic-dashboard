# Server API

The endpoints the client reads, from `server/src/routes/`. Back to the [README](../README.md).

| Endpoint | Returns |
|---|---|
| `GET /health` | `status`, `uptime`, `cachedWindows` and `timestamp` |
| `GET /api/ward-stats?time=7d` | `updatedAt`, `totalComplaints` and `wards`, one entry per ward |
| `GET /api/ward-stats?time=7d&category=Electrical` | The same, for one complaint category |
| `GET /api/city-stats?time=7d` | `mostFrustrated`, `fastestResolution`, `suddenSpike`, `mostImproved` and `cityAvgResolutionRate`, plus `updatedAt` |

`time` is one of `live`, `24h`, `7d`, `30d` and `seasonal`. It defaults to `7d`. Each ward entry holds at most 20 recent complaints.

`CLIENT_ORIGIN` sets the allowed origin for CORS. It defaults to `http://localhost:5173`.
