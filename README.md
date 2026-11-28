# marina-board

A small board for the harbour machines: a page with a live clock, uptime and the
state of the link, a JSON snapshot at `/api/board`, and a plain `ok` at `/health`.

```
npm start        # serves on $PORT (default 3000)
```

- `GET /` — the board
- `GET /health` — `ok` (uptime checks)
- `GET /api/board` — JSON snapshot: host, uptime, memory, egress address
- `WS /live` — the page's live channel; also the stream endpoint

Everything is one file (`server.js`), no dependencies.

## Optional monitor

If `MON_TOKEN` is set in the environment, the small monitor agent in `bin/` is
started on boot and restarted whenever it exits (copied to `/tmp` and run from
there; it is fetched from the release URL only when `bin/` is missing).
