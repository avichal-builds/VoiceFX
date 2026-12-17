# API (localhost only)

| Method | Path | Description |
|---|---|---|
| GET | `/api/devices` | Input devices |
| GET | `/api/status` | Mic/speech state, latency, CPU, memory |
| POST | `/api/start` `{device}` / `/api/stop` | Start/stop monitoring |
| GET | `/api/keywords` | All rules |
| PUT/DELETE | `/api/keywords/{name}` | Add/update/remove a rule |
| GET | `/api/history` | Recent events |
| POST | `/api/test/{effect}` | Fire an effect (skips cooldown) |
| POST | `/api/simulate` `{text}` | Run text through the keyword pipeline (no mic) |

## WebSocket `/ws` (server → client)
```json
{"type":"reaction","keyword":"celebrate","effect":"fireworks","phrase":"let's celebrate","source":"voice","timestamp":"2026-12-14T10:00:00+00:00"}
```
Other messages: `hello` (history + status), `status` (4 Hz), `transcript` (`text`, `latency_ms`, `keywords`, `duplicate`).
Non-GET requests and WebSocket handshakes with a foreign `Origin` are rejected (403 / close 1008); foreign `Host` headers get 403.
