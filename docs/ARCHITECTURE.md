# Architecture

```
 mic ──► AudioCapture ──queue──► SpeechEngine ──► Runtime.handle_transcript
        (pw-record/arecord)      (VAD + Whisper)        │
                                                        ▼
                                   KeywordEngine (phrases + negation) + Deduper
                                                        │
                                                        ▼
                                   EventManager (enabled? cooldown? history)
                                                        │ WebSocket /ws
                          ┌─────────────────────────────┼──────────────────────┐
                          ▼                             ▼                      ▼
                   Dashboard (canvas)           ?overlay=1 page        vcam (OpenCV → /dev/video10)
```

## Components (`backend/`)
| Module | Role |
|---|---|
| `audio_capture.py` | Runs `pw-record` (or `arecord`) as a subprocess and cuts its raw 16 kHz mono PCM into 30 ms chunks in a bounded queue (oldest dropped if the consumer lags). Exposes level + status; detects device loss. |
| `speech_engine.py` | `Segmenter` (energy VAD, pre-roll, min speech, max utterance) feeds complete utterances to faster-whisper (`beam_size=1`, `vad_filter`, `condition_on_previous_text=False`). Measures latency; filters known Whisper hallucinations on silence. |
| `keyword_engine.py` | Tokenises text, matches configured phrases (longest first), applies negation window, returns ≤1 match per keyword. `Deduper` drops the same transcript within a short window. |
| `event_manager.py` | Checks enabled/cooldown, builds `ReactionEvent`, stores history, broadcasts to all WebSocket clients, drops dead clients. |
| `config.py` / `models.py` | Env settings, keyword file store (atomic write), pydantic models and effect validation. |
| `main.py` | FastAPI app: REST, `/ws`, static frontend, Host/Origin guard, status ticker (4 Hz). |

## Threading
Audio capture and Whisper run on their own threads; results are handed to the asyncio loop with `run_coroutine_threadsafe`, so the UI/WebSocket never blocks on inference.

## Why these choices
- **Subprocess capture instead of PortAudio** — works without system packages or sudo; `sounddevice` can be added as another backend.
- **Utterance-based recognition** — much cheaper than continuous streaming on CPU and gives full phrases for matching/negation; the trade-off is latency after you stop talking.
- **Rules, not an LLM** — deterministic, instant, tiny CPU cost.
- **Effects in two renderers** — JS canvas for browsers, OpenCV/Pillow for the virtual camera; both consume the same event.
