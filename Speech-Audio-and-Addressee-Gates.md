# Speech, Audio & Addressee Gates

`src/speech/` implements A.Y.U.'s full-duplex voice pipeline, Gemini Live WebSocket client, acoustic echo discrimination, and multi-stage addressee/intent filtering.

---

## Core Voice & Gemini Live Pipeline

| Module | Key Symbols & Responsibilities |
|---|---|
| `src/speech/frontend_engine.py` | `LiveSessionEngine` — end-to-end Gemini Live WebSocket lifecycle, `LiveConnectConfig` (`response_modalities=["AUDIO"]`), `AutomaticActivityDetection`, `SlidingWindow` compression, `SessionResumptionConfig`, `16 kHz` mic ingest / `24 kHz` audio egress |
| `src/speech/gemini.py` | Model gateway & live failovers (`FAST`, `SMART`, `SEARCH` tiers); transient `_live_turn` via `aio.live.connect`; `429`/`503`/`504` exponential backoff; `_LIVE_SLOTS = 3` concurrency semaphore |
| `src/speech/audio_devices.py` | Hardware endpoint discovery, host API deduplication (WASAPI, DirectSound, MME, Core Audio, PulseAudio), transport health checks |
| `src/speech/audio_formats.py` | Sample-rate normalization (`16,000 Hz` capture ↔ `24,000 Hz` playback), float32/int16 PCM quantization, channel downmixing |
| `src/speech/echo.py` | `EchoGuard` — spectral sub-band subtraction discriminating near-end speech from speaker playback tails |
| `src/speech/vad.py` | Silero VAD (`.config/models/silero_vad.onnx`) speech boundary detection |
| `src/speech/wake_word.py` | Wake-word detection and activation gating |
| `src/speech/prompt.txt` | System prompt protocol, persona rules, `<<<UNTRUSTED>>>` isolation markers, and `[TOOL_STARTING]` / `[CONFIRMATION_PENDING]` / `[SYSTEM_ALERT]` tags |

---

## Addressee, Speaker & Intent Gates (`src/speech/filters/`)

| Module | Role |
|---|---|
| `speaker_verifier.py` | `CAM++` speaker verification using `.config/models/voxceleb_CAM2B_LM.onnx` |
| `enroll_cli.py` / `enroll_gui.py` | CLI and GUI voice enrollment and auto-calibration telemetry |
| `intent_classifier.py` | Fast acoustic/lexical addressee intent classification |
| `semantic_intent.py` | Semantic addressee verification (distinguishing user-to-A.Y.U. speech from background conversation) |
| `soft_cues.py` | Prosodic and contextual soft-cue scoring |
| `confirmation_arbiter.py` | Voice-driven confirmation handling for `ActionGate` L2 modals |
| `dynamic_model.py` | Adaptive threshold calibration |
| `input_monitor.py` | Continuous microphone input health and clipping monitor |
| `telemetry.py` | Structured filter latency and accept/reject telemetry |

---

## Tone & Prosody (`src/speech/tone/`)

`src/speech/tone/` provides prosodic and affective tone modulation synchronized with `ProactiveAdapter` and the 3D lip-sync pipeline.
