# Message Gateway Core (MGC)

**MGC** (`src/mgc/`) is A.Y.U.'s security-first message ingestion, quarantine, and routing layer. It sits between external messaging channels (WhatsApp, Instagram, webhooks, MCP) and the Cognitive Engine.

---

## Core Architecture (`src/mgc/`)

| Module | Key Symbols & Responsibilities |
|---|---|
| `core.py` | `Gateway`, `Quarantine`, `Registry` — ingests external payloads, tags provenance (`Prov.EXTERNAL_UNTRUSTED`), quarantines suspicious/tainted content, and runs handler chains (`Gateway.run_chain`) |
| `mgcfile.py` | Declarative `Mgcfile` configuration loader |
| `server.py` | FastAPI/HTTP webhook & gateway server (`run_mgc.py`) with HMAC `x-mgc-token` authentication |
| `messages_db.py` | Persistent SQLite message & quarantine store |
| `bandit.py` | Contextual bandit routing/prioritization |
| `adapters/cognitive_adapter.py` | `MgcAdapter` — bridges MGC ingestion and outgoing sync (`SELF_PROMISE` commitment closure) into `CognitiveAdapter` |
| `providers/` | Channel-specific message providers |

---

## Taps & Permission Hooks (`src/mgc/hooks/`)

- `asgi_tap.py`: ASGI middleware tap capturing inbound/outbound HTTP traffic.
- `http_tap.py`: HTTP client/server tap for outbound request inspection.
- `permission_gate.py`: Enforces `ActionGate` / provenance rules at gateway boundaries.

---

## Route & Outbound Scanner (`src/mgc/scan/`)

- `detectors.py`: `discover_routes_and_outbound()` — AST & signature scanner discovering webhook routes and outbound send callables across Python/JS/TS/Go files (skipping `tests`, `.venv`, `node_modules`, `packages`, `whatsapp-mcp`, `windows-mcp`, `.config`, `.logs`).
- `detectors.toml`: Configurable platform SDK call hints, recipient/message parameter heuristics, and exclusion rules.
- `mgc_scanner.py`: High-level scanner orchestrator invoked via `mgc` CLI (`src/mgc/cli.py`).
