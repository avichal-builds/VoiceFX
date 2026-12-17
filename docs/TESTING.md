# Testing

`.venv/bin/python -m pytest -q` → 35 tests: keyword matching, negation, disabled keywords, cooldown, duplicates, event broadcast to several clients, dead-client cleanup, keyword CRUD API, WebSocket (two clients), origin/host rejection, VAD segmentation.

## Manual checklist
1. `./run.sh`, open the dashboard, press *Test fireworks*.
2. Start monitoring, say **"celebrate"** → transcript, detected keyword, fireworks, history row.
3. Say **"don't celebrate yet"** → no effect. Say "celebrate" twice quickly → second is ignored (cooldown).
4. Open a second tab → both show the same reaction.
5. Stop monitoring → status shows mic off; `pgrep pw-record` finds nothing.
6. Virtual camera: `./vcam.sh`, select *VoiceFX Camera* in the meeting app.
