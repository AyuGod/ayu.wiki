# CLI & Daemon Management

A.Y.U. exposes unified entrypoints via `pyproject.toml` console scripts (`ayu`, `mgc`) and root-level Python launchers (`run_dts.py`, `run_mgc.py`, `run_cognitive_tui.py`).

---

## `ayu` CLI (`src/.launcher/cli/`)

Defined in [`pyproject.toml`](https://github.com/AyuGod/ayu/blob/master/pyproject.toml) (`ayu = "ayu_launcher.cli.cli:main"`), forwarding to `src/.launcher/cli/main.py`. Running `ayu` with no arguments defaults to `ayu launch`.

### All 12 Subcommands

| Subcommand | Description |
|---|---|
| `launch` | Boot the Holo-Orb TypeScript Studio (`run_dts.py`) and Windows Terminal daemon tabs |
| `doctor` | Run environment, `.venv`, API key, model, and audio/port diagnostics (`src/.launcher/doctor.py`) |
| `setup` | Interactive first-time setup wizard (`.env` and `config.yaml`) |
| `models` | Download and verify local ONNX / embedding models under `.config/models/` |
| `status` | Display running status of all managed background daemons |
| `install-global` | Install a global `ayu` shim (`src/.launcher/global_shim.py`) onto Windows PATH |
| `help` | Print CLI usage and subcommand reference |
| `logs` | View or inspect daemon log files under `.logs/.ayu/logs/<name>.log` |
| `tail` | Stream live log output from a daemon |
| `start` | Start a specific background service by name or tab index |
| `stop` | Stop a specific background service or all managed daemons |
| `restart` | Restart a managed background service |

### Windows Terminal Tab Indices (`src/.launcher/wt_tabs.py`)

When launched with Windows Terminal tab orchestration, services map to tab indices:

| Tab Index | Service |
|---|---|
| `0` | `cognitive` (Cognitive Engine daemon) |
| `1` | `whatsapp` (WhatsApp MCP bridge) |
| `2` | `mgc` (Message Gateway Core server) |
| `3` | `instagram` (Instagram connector) |
| `4` | `pc-monitor` (System telemetry & awareness) |

---

## `run_dts.py` Flags

`run_dts.py` is the canonical Holo-Orb Studio launcher (`src/dashboard.ts/window.py` → `launch_dash`):

| Flag | Behavior |
|---|---|
| `--no-tabs` / `--no-services` | Launch the GUI window without spawning Windows Terminal background tabs |
| `--in-wt` | Internal flag indicating execution is already inside the orchestrated WT session |
| `--doctor` | Run `doctor` diagnostics without booting the GUI |
| `--status` | Print daemon status without booting the GUI |
| `--logs [args...]` | Inspect daemon logs without booting the GUI |

On startup, `run_dts.py` also verifies that compiled TypeScript assets exist at `src/dashboard.ts/compiled/web/orb.js` (running `npx -p typescript tsc -p src/dashboard.ts` if missing) and installs `WindowsCrashTrap` from `src/dashboard.ts/.overseer/crash_analyzer.py`.

---

## Daemon Manager (`src/core/daemon_manager.py`)

- `DaemonSpec`: Declarative specification for a managed background process (command, working directory, log path, health check).
- `ProcessManager`: Manages process lifecycle, PID lockfiles, graceful shutdown, and log rotation to `.logs/.ayu/logs/<name>.log`.

---

## Other Entrypoints

- **`mgc` CLI (`src/mgc/cli.py`)**: Installed as `mgc = "mgc.cli:main"` for Message Gateway Core operations, scanning, and quarantine inspection.
- **`run_mgc.py`**: Starts the standalone MGC Gateway HTTP & Webhook server (`src/mgc/server.py`).
- **`run_cognitive_tui.py`**: Launches the interactive terminal UI (`CognitiveTUI` in `src/brain/cognitive/tui.py`) for inspecting cognitive state, memory, and rules.
