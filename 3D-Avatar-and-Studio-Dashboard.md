# 3D Avatar & Studio Dashboard

A.Y.U.'s visual embodiment pairs a **3D WebGL avatar & 50 Hz lip-sync engine** (`src/face/`) with a **PySide6 + pywebview TypeScript Desktop Studio** (`src/dashboard.ts/`).

---

## 3D Avatar & Lip-Sync (`src/face/`)

### Model & Morph Targets (`src/face/model.glb`)
- **Mesh Nodes**: `Face_Node` (`Face_MediaPipe`), `Hood_Node` (`Hood_Cloak`), `Eyes_Node` (`Eyeballs`).
- **8 Morph Targets**: `jawOpen`, `viseme_aa`, `viseme_I`, `viseme_O`, `browLift`, `eyeBlink`, `eyeBlinkLeft`, `eyeBlinkRight`.
- **Textures**: `robotic_face_texture.jpg`, `robotic_conduits_mask.png`, `cyber_eye_green.png`, `cyber_eye_red.png`.

### Key Classes
- `ModelLipSync`: Core lip-sync engine with asymmetric exponential smoothing (`_TAU_OPEN = 0.022 s`, `_TAU_SHUT = 0.012 s`, `_TAU_REST = 0.055 s`, `_TAU_SHAPE = 0.018 s`, `_TAU_WIDE = 0.030 s`).
- `VisemeStream`: Multimodal text phoneme + **50 Hz** spectral formant (`F1`/`F2`, 20 ms Hanning window, 480-sample hop at 24 kHz) viseme stream (`src/face/lypsyn/viseme.py`).
- `Face3DWidget`: PySide6 WebGL widget hosting the 3D avatar.
- `FaceServer`: Lightweight local HTTP server serving `model.glb` and textures without CORS/file-protocol issues.

---

## TypeScript Holo-Orb Studio (`src/dashboard.ts/`)

`src/dashboard.ts/` is the sole canonical dashboard (launched via `run_dts.py` or `ayu launch`).

| Component | Role |
|---|---|
| `window.py` | `DashWindow` (pywebview / Edge WebView2) and `EmbeddedServer` serving compiled TypeScript assets |
| `cyber_titlebar.py` | Custom frameless cybernetic window chrome |
| `speech_worker.py` | `LiveSessionWorker` & `DashboardSessionUI` — bridges `LiveSessionEngine` to the WebGL UI via non-blocking dispatch |
| `web/orb.ts` & `web/script.ts` | WebGL 2 Holo-Orb shader and main studio frontend controller |
| `chat/` | `chat.ts`, `chat_manager.ts`, `chat_manager.py` — Neural Chat Panel with inline tool execution lines and Doubt Clarifier cards |
| `compiled/` | Output directory for `npx -p typescript tsc -p src/dashboard.ts` (`npm run build:dash`) |
| `.overseer/` | `supervisor.py`, `crash_analyzer.py` (`WindowsCrashTrap`), `diagnostic_tool.py`, `webgl_sentinel.ts` |
