# Getting Started & Installation

## Prerequisites

- **OS**: Windows 11 (`x86_64`) — Win32 APIs (`pywin32`, `comtypes`, `pycaw`, `wmi`, `pywinauto`, `pywinpty`) are core dependencies in [`pyproject.toml`](https://github.com/AyuGod/ayu/blob/master/pyproject.toml).
- **Python**: `3.10`, `3.11`, or `3.12` (`requires-python = ">=3.10,<3.13"`).
- **Package Manager**: [`uv`](https://docs.astral.sh/uv/) (recommended; `uv.lock` pins 238 packages).
- **Optional**:
  - **Node.js / `npx`** for recompiling TypeScript assets in `src/dashboard.ts/` (`npm run build:dash`).
  - **Windows Terminal (`wt.exe`)** for multi-tab daemon orchestration via `ayu launch` / `run_dts.py`.

---

## Quick Start

### Option A: One-Command Windows Bootstrap

```powershell
.\src\.launcher\ayu.bat
```

`ayu.bat` creates/syncs the `.venv` with `uv`, runs first-time setup if needed, and launches the Holo-Orb Studio.

### Option B: Manual `uv` Setup

```powershell
# 1. Clone the repository
git clone https://github.com/AyuGod/ayu.git
cd ayu

# 2. Install all pinned dependencies (238 packages)
uv sync

# 3. Run interactive setup wizard (creates .env and config.yaml)
uv run ayu setup

# 4. Download required local ONNX / embedding models
uv run ayu models

# 5. (Optional) Register global `ayu` command on Windows PATH
uv run ayu install-global
```

---

## Environment Configuration (`.env`)

Copy `.env.example` to `.env` (or let `uv run ayu setup` generate it). Key variables from [`.env.example`](https://github.com/AyuGod/ayu/blob/master/.env.example):

### 1. Required Frontend Live Key
- `GEMINI_API_KEY_MAIN`: Dedicated Gemini Live API key for voice, vision, and the Holo-Orb frontend (isolated from backend DevAgent keys).

### 2. Backend & Multi-Provider LLM Keys
Set at least one provider key for DevAgent and background cognitive tasks:
- `GEMINI_API_KEY`
- `CLOUDFLARE_API_KEY`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_GATEWAY_ID` (defaults to `default`), `CLOUDFLARE_AI_GATEWAY_TOKEN`, `CLOUDFLARE_AI_GATEWAY_URL`, `CLOUDFLARE_AI_GATEWAY_MODEL`
- `OPENROUTER_API_KEY`, `OPENROUTER_MODEL`
- `GROQ_API_KEY`, `OPENAI_API_KEY`, `DEEPSEEK_API_KEY`, `ANTHROPIC_API_KEY`, `EDENAI_API_KEY`, `MISTRAL_API_KEY`, `TOGETHER_API_KEY`, `XAI_API_KEY`, `PERPLEXITY_API_KEY`, `COHERE_API_KEY`
- `OLLAMA_BASE_URL` (local inference, e.g. `http://localhost:11434/v1`)
- `LLM_PROVIDER_ORDER`: Optional comma-separated cascade override.
- `PRIMARY_LLM_PROVIDER`, `PRIMARY_LLM_MODEL`: Optional explicit overrides.

### 3. Gemini Live, Cognitive & Optional Integrations
- **Live Audio**: `GEMINI_LIVE_MODEL` (`gemini-3.8-live`), `GEMINI_LIVE_API_VERSION` (`v1beta`), `LIVE_LOG_LEVEL`, `LIVE_ASSUME_HEADPHONES` (`auto`/`true`/`false`), `LIVE_SESSION_SUMMARY_PATH`.
- **Cognitive Engine**: `AYU_ENABLE_COGNITIVE` (`1`), `AYU_ENABLE_COGNITIVE_AUTO_TAP`, `COGNITIVE_TZ` (e.g. `Asia/Kolkata`), `COGNITIVE_EMBED_MODEL_DIR` (`.config/models/multilingual-e5-small`).
- **Integrations**: `DISCORD_TOKEN`, `CHANNEL_ID`, `WEBHOOK_URL`, `USER_TOKEN`, `BROWSER_IG`, `MAPBOX_API_KEY`, `NASA_API_KEY`.
- **IP Camera / Dronzer**: `CP_CAMERA_IP`, `CP_RTSP_PORT`, `DRONZER_SERVER_URL`, `DRONZER_API_KEY`, `DRONZER_SSH_TARGET`.

---

## Local Models & Config Directories

`uv run ayu models` and runtime subsystems store local assets under `.config/models/` (gitignored):
- `.config/models/silero_vad.onnx` — Silero Voice Activity Detection
- `.config/models/voxceleb_CAM2B_LM.onnx` — `CAM++` speaker verification embedding model
- `.config/models/multilingual-e5-small/` — Local cognitive text embeddings
- `.config/models/mediapipe/` — MediaPipe face/gesture models

Runtime logs and daemon PIDs are stored in `.logs/.ayu/logs/`.

---

## Next Steps

- [[CLI & Daemon Management|CLI-and-Daemon-Management]]
- [[Architecture Overview|Architecture-Overview]]
