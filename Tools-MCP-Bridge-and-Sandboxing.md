# Tools, MCP Bridge & Sandboxing

`src/tools/` unifies A.Y.U.'s **38 builtin tools**, **registry & security dispatcher**, and **Universal MCP Bridge** with Windows Job-Object process reaping.

---

## Builtin Tools (`src/tools/builtins/`)

38 tools across 9 modules (verified via `uv run python scripts/check_tool_discovery.py`):

| Module | Domain |
|---|---|
| `clarify_tool.py` | Interactive user clarification / doubt-clarifier prompts |
| `env_config_tool.py` | Runtime `.env` & provider key configuration (`configure_env`) |
| `exec_tools.py` | Shell & script execution |
| `file_tools.py` | Workspace file read/write/search operations |
| `globe_tools.py` | 3D Globe & satellite tracking queries |
| `memory_tools.py` | Memory recall and vault persistence tools |
| `social_tools.py` | Messaging & social integration tools |
| `system_tools.py` | Windows OS inspection, process, and hardware tools |
| `web_tools.py` | Web search and page extraction |

---

## Tool Registry & Dispatcher (`src/tools/registry/`)

- `tooldef.py`: Declarative tool schema definitions exported to Gemini, OpenAI, and Anthropic formats.
- `dispatcher.py`: `dispatch_tool()`, `register_tool_handler()`, `unregister_tool_handler()` — enforces Stage 1.2 `ActionGate` provenance/taint checks and irreversible-action confirmation tokens before execution.

---

## Universal MCP Bridge & Sandboxing (`src/tools/mcp/`)

| Component | Role |
|---|---|
| `mcp_config.json` | Central JSON defining MCP servers, launch commands, environments, and tool prefixes |
| `mcp_manager.py` | Singleton facade injecting MCP tools (`<server>__<tool>`) into `tools.registry.tooldef` and caching `cached_declarations.json` |
| `bridge/` | `GenericMCPBridge` (official MCP Python SDK stdio client), `MCPBridgeManager` (multi-provider schema normalization), and `process_reaper.py` (Win32 Job Objects ensuring child MCP processes cannot orphan on crash/exit) |
| `code_sandbox.py` | Sandboxed `bash__run_script` and `python__run_script` execution capturing stdout/stderr/logs |
| `windows-mcp/` | Windows desktop UI automation MCP server (21 tools) |
| `whatsapp-mcp/` | Go WhatsApp Web bridge + Python MCP server |
