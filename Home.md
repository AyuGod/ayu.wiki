# A.Y.U. | Shadow — Official Documentation Wiki

**A.Y.U.** (*Autonomous Yielding Unit*, codename **Shadow**) is a Windows-native, full-duplex multimodal AI desktop studio, proactive companion, and autonomous neural agent.

- **Target Platform**: Windows 11 (`x86_64`), Python `3.10–3.12` (`>=3.10,<3.13` in [`pyproject.toml`](https://github.com/AyuGod/ayu/blob/master/pyproject.toml)), managed with [`uv`](https://docs.astral.sh/uv/).
- **Primary Entrypoints**: `.\src\.launcher\ayu.bat`, `uv run ayu`, and `uv run python run_dts.py`.
- **Mathematical Foundation**: Every equation governing PAD affect decay, MAUA utility, Platt-calibrated salience, LinUCB/Thompson bandits, and Hybrid Associative Memory (PPR + MMR) is documented in [`docs/AYU_COGNITIVE_PAPER.md`](https://github.com/AyuGod/ayu/blob/master/docs/AYU_COGNITIVE_PAPER.md).

---

## Six-Stage System Architecture

```mermaid
flowchart LR
    S["1. Sensory & DSP<br/>(Mic / Webcam / Screen / OS Signals)"] --> G["2. Addressee & Echo Gates<br/>(Silero VAD · CAM++ · EchoGuard)"]
    G --> C["3. 7-Layer Cognitive Engine<br/>(Hawkes · Salience · LinUCB · Conformal)"]
    C --> P["4. Proactive Awareness & Affect<br/>(PAD · Drives · MAUA Social Policy)"]
    P --> E["5. Execution, MGC & Tools<br/>(ActionGate · 38 Tools · MCP · Sandbox)"]
    E --> U["6. Embodied Output<br/>(Gemini Live Audio · 3D WebGL Face · Studio)"]
```

---

## How A.Y.U. Differs from Text-First Assistants

| Dimension | Typical Text-First Assistant | A.Y.U. \| Shadow |
|---|---|---|
| **Interaction Loop** | Request-response chat turns | Full-duplex Gemini Live WebSocket (`16 kHz` mic in / `24 kHz` audio out) with barge-in and EchoGuard DSP |
| **Addressee Detection** | Always-on hotword or push-to-talk | Multi-gate pipeline: Silero VAD, VoxCeleb `CAM++` speaker verification, and semantic intent gating |
| **Proactivity** | None or naive cron reminders | PAD homeostatic affect, 6 circadian-modulated drives, Hawkes absence detection, and MAUA modality routing |
| **Memory** | Flat vector RAG | 7 subsystems (M1–M7): Focus, Episodic, Semantic, Epistemic Graph, Prospective, Commitments, and ToM with BM25 + PPR + MMR |
| **Action Safety** | Unbounded tool execution | Dual-provenance `ActionGate` (L0–L3), HMAC-SHA256 `ConfirmationAuthority`, and MGC quarantine/taint propagation |
| **Embodiment** | Static avatar or text box | PySide6 + pywebview TypeScript Studio (`src/dashboard.ts/`) with Three.js/WebGL `model.glb` lip-synced at 50 Hz |

---

## Wiki Index

| Section | Page | Summary |
|---|---|---|
| **Overview** | [[Getting Started & Installation\|Getting-Started-and-Installation]] | Prerequisites, `uv sync`, `ayu setup`, `ayu models`, `.env`, and `config.yaml` |
| **Overview** | [[CLI & Daemon Management\|CLI-and-Daemon-Management]] | `ayu` (12 subcommands), `run_dts.py`, `mgc`, and `src/core/daemon_manager.py` |
| **Overview** | [[Architecture Overview\|Architecture-Overview]] | Annotated `src/` layout, `src/core/`, and `src/helpers/` agent runtime |
| **Cognitive Core** | [[Cognitive Engine\|Cognitive-Engine]] | 7-layer cognitive cascade across 11 `src/brain/cognitive/` subpackages |
| **Cognitive Core** | [[Proactive Awareness & Affect\|Proactive-Awareness-and-Affect]] | `ProactiveAdapter`, PAD affect, 6 drives, MAUA social policy, and signal producers |
| **Cognitive Core** | [[Human Intrinsics & Roadmap\|Human-Intrinsics-and-Roadmap]] | Current (`C-INTRINSICS.md`) & upcoming (`F-INTRINSICS.md`) human intrinsics, common sense, and PR roadmap |
| **Cognitive Core** | [[Memory System & Vault\|Memory-System-and-Vault]] | M1–M7 memory subsystems, `VaultManager`, `memory.db`, and `vault/raw/` |
| **Sensory Core** | [[Speech, Audio & Addressee Gates\|Speech-Audio-and-Addressee-Gates]] | `LiveSessionEngine`, `gemini.py`, `EchoGuard`, VAD, speaker verification, and tone |
| **UI & Embodiment** | [[3D Avatar & Studio Dashboard\|3D-Avatar-and-Studio-Dashboard]] | `src/face/` (`model.glb`, `VisemeStream`) and `src/dashboard.ts/` (`DashWindow`) |
| **Gateways** | [[Multi-Provider LLM Gateway\|Multi-Provider-LLM-Gateway]] | `dispatch_llm_completion()`, 14 provider adapters, circuit breakers, and health monitor |
| **Gateways** | [[Tools, MCP Bridge & Sandboxing\|Tools-MCP-Bridge-and-Sandboxing]] | 38 builtin tools, Universal MCP Bridge, and Win32 Job Object `process_reaper.py` |
| **Gateways** | [[Message Gateway Core (MGC)\|Message-Gateway-Core]] | `Gateway`, `Quarantine`, `mgcfile.py`, ASGI/HTTP taps, and `src/mgc/scan/` |
| **Integrations** | [[Actions, Connections & Dronzer Server\|Actions-Connections-and-Dronzer-Server]] | Study Guard, Call Assistant, Globe/Satellites, Instagram, and Dronzer VPS server |
| **Development** | [[Contributing, Testing & CI\|Contributing-Testing-and-CI]] | `LICENSE.md`, `pytest`, `ruff`, `pyright`, `pyrefly`, and `.github/workflows/` |
