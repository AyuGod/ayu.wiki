# Architecture Overview

## Repository Layout (`src/`)

```text
src/
├── .launcher/         # `ayu` CLI, doctor, model downloader, WT tab orchestration & global shim
├── actions/           # Domain actions (study_guard, call_assistant, globe, map, system/)
├── brain/             # Cognitive engine (cognitive/), proactive awareness (awareness/), memory/
├── connections/       # External connectors (instagram/)
├── core/              # Config, CoreSystem, CognitiveBridge, DaemonManager, WAL-safe SQLite, COM guard
├── dashboard.ts/      # PySide6 + pywebview TypeScript Holo-Orb Studio & .overseer/
├── face/              # 3D WebGL model (model.glb), VisemeStream (50 Hz), Face3DWidget, FaceServer
├── helpers/           # Autonomous ReAct runner, cycle breaker, output sentinel, subagents, learning
├── mgc/               # Message Gateway Core (Gateway, Quarantine, ASGI/HTTP taps, scanner, bandit)
├── packages/          # Local/vendored SDK packages (excluded from MGC route scanning)
├── providers/         # BaseLLMProvider, 14 catalog adapters, circuit_breaker, health_monitor
├── routers/           # llm_router.py (priority cascade) & dronzer.py
├── server/            # Local REST API (api/) & Dronzer VPS server (dronzer/)
├── speech/            # Gemini Live engine, EchoGuard, Silero VAD, CAM++ speaker verification, tone
└── tools/             # 38 builtin tools (builtins/), dispatcher (registry/), Universal MCP bridge (mcp/)
```

---

## Core Runtime (`src/core/`)

| Module | Key Symbols & Responsibilities |
|---|---|
| `src/core/config.py` | Central path resolution (`PROJECT_ROOT`, `SRC_DIR`, `DASHBOARD_DIR` → `src/dashboard.ts`, `CONFIG_DIR`, `MEMORY_DB_PATH`, etc.) |
| `src/core/system.py` | `CoreSystem` lifecycle coordinator |
| `src/core/cognitive_bridge.py` | `AyuCognitiveBridge` — wires `CognitiveEngineV3`, `ProactiveAdapter`, `MgcAdapter`, `MemoryManager`, and `LiveSessionEngine` hooks |
| `src/core/daemon_manager.py` | `DaemonSpec`, `ProcessManager` — background service lifecycle and `.logs/.ayu/logs/<name>.log` |
| `src/core/sqlite_safe.py` | WAL-mode, retry-safe SQLite connection helpers for concurrent multi-thread/multi-process access |
| `src/core/com_guard.py` | Windows COM apartment initialization guard (`CoInitializeEx` safety across worker threads) |
| `src/core/memory.py` | Core memory facade bridging vault and cognitive retrieval |
| `src/core/situation.py` | Shared hardware/window situation runtime |

---

## Agent & Execution Helpers (`src/helpers/`)

`src/helpers/` provides the autonomous ReAct execution loop and safety sentinels used by DevAgent and background tasks:

| Module | Responsibility |
|---|---|
| `src/helpers/agent/autonomous_runner.py` | Multi-step ReAct loop with tool dispatch and error recovery |
| `src/helpers/agent/cycle_breaker.py` | Cryptographic/hash-based loop detection to break repetitive tool cycles |
| `src/helpers/agent/output_sentinel.py` | Output validation and truncation/runaway guards |
| `src/helpers/agent/subagent_spawner.py` | Isolated subagent task spawning |
| `src/helpers/agent/token_window.py` | Context window budgeting and message compaction |
| `src/helpers/agent/stateful_kernel.py` | Persistent execution state across turns |
| `src/helpers/agent/git_snapshot.py` | Git checkpointing before/after autonomous edits |
| `src/helpers/agent/ast_delta_probe.py` | AST-level diff inspection for code edits |
| `src/helpers/agent/security_scanner.py` | Pre-execution security checks on generated code/commands |
| `src/helpers/ai/learning/` | Trajectory and feedback learning utilities |
