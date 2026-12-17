<div align="center">

# ◈ VoiceFX

**Say a word in your meeting — fireworks, confetti, hearts or applause appear on your video.**
Local, offline, free. No cloud speech, no paid APIs.

`Microphone → faster-whisper (CPU) → keyword rules → WebSocket → effects (browser / virtual camera)`

</div>

---

## Demo
![VoiceFX in a video call](docs/call-demo.gif)

*Simulated demo: a still portrait with the real VoiceFX effects engine inside a mock meeting layout; the other participants are placeholders. Effects are drawn on the presenter's video, so everyone in the call sees them.*

## Effects preview
![Effects](docs/effects.jpg)

## Features
- 🎙️ **Fully local speech recognition** — [faster-whisper](https://github.com/SYSTRAN/faster-whisper) `tiny.en` (int8, CPU). Audio stays in memory and is never saved or uploaded.
- 🧠 **Smart keyword matching** — whole-word phrases, longest-match wins, cooldowns, duplicate suppression and basic negation (*"don't celebrate yet"* does **not** fire).
- ✨ **6 effects** — fireworks, confetti, hearts, applause, welcome, wave.
- 📹 **Virtual camera** — effects drawn on top of your webcam feed, so *everyone* in a Teams/Zoom/Meet call sees them without screen sharing.
- 🖥️ **Dashboard** — mic selector, live transcript, keyword editor (add/remove without touching code), event history, latency/CPU monitor, effect test buttons.
- 🔒 **Privacy-first** — binds to `127.0.0.1`, Host/Origin checks on REST and WebSocket, only your selected mic is opened.
- 🧩 Multiple clients get the same event over WebSocket (dashboard, overlay, virtual camera).

## Source code
This repository is a **showcase** of the project: overview, architecture and documentation. The source code is not published. Interested in using or collaborating? Open an issue.

## Use it in a Teams / Zoom / Meet call (virtual camera)
```bash
# once per boot (needs sudo)
sudo modprobe v4l2loopback devices=1 video_nr=10 card_label="VoiceFX Camera" exclusive_caps=1

./run.sh      # terminal 1 → Start monitoring in the dashboard
./vcam.sh     # terminal 2 → starts "VoiceFX Camera"
```
In your meeting app choose **VoiceFX Camera** as the camera and turn the camera on. Keywords you speak now trigger effects on your video for all participants.

> Choose *VoiceFX Camera*, not the physical webcam — `vcam.sh` holds the real webcam, so selecting it directly gives "camera in use by another app".

Other options: share the browser window showing the dashboard, or open `http://127.0.0.1:8000/?overlay=1` (transparent effects-only page). See [docs/DISPLAY_MODES.md](docs/DISPLAY_MODES.md).

## Default keywords
| Say | Effect |
|---|---|
| celebrate / let's celebrate | 🎆 fireworks |
| congratulations / congrats | 🎊 confetti |
| amazing / that's amazing | 👏 applause |
| thank you / thanks a lot | ❤️ hearts |
| welcome / you're welcome | Welcome! banner |
| goodbye / see you | 👋 wave |

Edit in the dashboard or a JSON file — see [docs/KEYWORDS.md](docs/KEYWORDS.md).

## Documentation
| Doc | Contents |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, data flow, threading, design decisions |
| [docs/KEYWORDS.md](docs/KEYWORDS.md) | Keyword file format, matching and negation rules, limits |
| [docs/DISPLAY_MODES.md](docs/DISPLAY_MODES.md) | Virtual camera, window share, overlay, native Teams app |
| [docs/API.md](docs/API.md) | REST + WebSocket reference |
| [docs/TESTING.md](docs/TESTING.md) | Automated and manual tests |
| [docs/SECURITY.md](docs/SECURITY.md) | Privacy and threat model |

## Configuration
Main knobs: `VOICEFX_MODEL` (`tiny.en`/`base.en`), `VOICEFX_VAD_THRESHOLD`, `VOICEFX_SILENCE_MS`, `VOICEFX_MIC`, `VOICEFX_PORT`.

## Status & known limitations
Verified on Ubuntu 26.04 (Dell Latitude 5420, i5-1145G7, no GPU):
- ✅ Spoken keyword → fireworks in the dashboard; effects read back from the virtual camera; working in a Teams call via *VoiceFX Camera*.
- ✅ 35 automated tests pass (matching, negation, cooldowns, dedupe, broadcast, WebSocket, origin checks, VAD segmentation).
- ⚠️ Reactions fire after you finish the phrase (~0.5 s of silence, then decode) — recognition is per utterance, not streaming.
- ⚠️ The virtual camera only shows effects while your camera is on, and needs `v4l2loopback` (Linux).
- ⚠️ Fixed energy VAD threshold; noisy rooms may need tuning.
- ⚠️ `desktop/overlay.py` and the native Teams app are experimental / not verified in a live meeting.
- Negation is heuristic (see [docs/KEYWORDS.md](docs/KEYWORDS.md)).

Measured: idle ≈ 2–6 % of one core, ~220 MB RAM (≈285 MB while transcribing); model load ≈ 9 s.

## About
VoiceFX is a personal project by **Avichal Tiwari** — built to make remote meetings more fun without any cloud service: all speech recognition runs on the laptop, the matching is rule-based, and the effects ship as a virtual camera that works in any video-call app.

## Roadmap
- Streaming partial recognition for lower latency
- macOS/Windows capture backends and virtual-camera support
- Per-keyword custom animations / user-supplied images
- Packaged desktop app with tray controls

## License
© Avichal Tiwari. **All rights reserved.** The documentation and images in this repository may be viewed but not copied or redistributed without permission.
