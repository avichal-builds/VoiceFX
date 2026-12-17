# Security & privacy
- Only the selected microphone is opened; audio is processed in memory and never written to disk or sent anywhere. After the one-time model download no network access is needed.
- Server binds `127.0.0.1`; Host header allow-list (anti DNS-rebinding); Origin check on state-changing requests and WebSocket (anti-CSRF). Add extra origins explicitly via `VOICEFX_ALLOWED_ORIGINS`.
- Monitoring state is always visible in the dashboard; Stop ends the capture process.
- The tool hears **your** microphone only — not other participants' audio.
- The virtual camera reads your webcam locally; frames are never stored.
- No credentials or keys are required or stored. `.env` is git-ignored.
