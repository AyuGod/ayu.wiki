# Actions, Connections & Dronzer Server

## Domain Actions (`src/actions/`)

| Module | Capability |
|---|---|
| `src/actions/study_guard.py` | Focus & study session enforcement, distraction monitoring, and break scheduling |
| `src/actions/call_assistant.py` | Live call assistance, transcription hooks, and post-call wrap-up triggers |
| `src/actions/globe.py` | Interactive 3D Globe launcher and camera/location controller (`assets/globe/`) |
| `src/actions/globe_satellites.py` | Real-time satellite orbital tracking & imagery (`NASA_API_KEY`, `MAPBOX_API_KEY`) |
| `src/actions/map.py` | Geospatial lookup and map rendering utilities |
| `src/actions/system/` | Windows OS system actions (window control, volume, power, clipboard) |

---

## External Connections (`src/connections/`)

- **`src/connections/instagram/`**: Instagram automation & messaging connector using `BROWSER_IG` (`chromium`, `chrome`, `brave`, `firefox`) and `instagrapi`, managed as a Windows Terminal tab (`tab 3`) by the `ayu` launcher.

---

## Dronzer Server (`src/server/dronzer/` & `src/routers/dronzer.py`)

Dronzer provides a remote/VPS companion backend for A.Y.U.:
- **Server (`src/server/dronzer/`)**: Designed to run on a Linux VPS behind a Cloudflare Tunnel (`DRONZER_CF_TOKEN`) and connect from Windows via `dronzer.bat` / `.env` (`DRONZER_SERVER_URL`, `DRONZER_API_KEY`, `DRONZER_SSH_TARGET`).
- **Router (`src/routers/dronzer.py`)**: Routes client requests between the local A.Y.U. studio and the Dronzer server endpoint.
- **Local API (`src/server/api/`)**: Local REST API endpoints for studio and service health.
