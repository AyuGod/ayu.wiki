# Multi-Provider LLM Gateway

A.Y.U. decouples backend reasoning and DevAgent workloads from any single LLM vendor via `src/routers/llm_router.py` and `src/providers/`.

---

## Priority Cascade Router (`src/routers/llm_router.py`)

- **`dispatch_llm_completion(...)`**: Routes chat completion and tool-calling requests across configured providers in priority order (`LLM_PROVIDER_ORDER`, or default cascade: `groq`, `openrouter`, `gemini`, `cloudflare`, `openai`, `deepseek`, `edenai`, `anthropic`, `mistral`, `together`, `xai`, `perplexity`, `cohere`, `ollama`).
- Returns `NormalizedLLMResponse` (`src/providers/base.py`) with unified `content`, `tool_calls`, and usage metadata.

---

## All 14 Provider Adapters (`src/providers/catalog/`)

| Adapter | Provider |
|---|---|
| `anthropic.py` | Anthropic Messages SDK (Claude) |
| `cloudflare.py` | Cloudflare AI Gateway / Workers AI |
| `cohere.py` | Cohere Command V2 Chat API |
| `deepseek.py` | DeepSeek API (`deepseek-chat`, `reasoner`) |
| `edenai.py` | Eden AI V3 Multi-Model Aggregator |
| `gemini.py` | Google GenAI SDK (isolated from `GEMINI_API_KEY_MAIN`) |
| `groq.py` | Groq LPU Inference |
| `mistral.py` | Mistral AI API (`mistral-large`, `codestral`) |
| `ollama.py` | Local Inference (`OLLAMA_BASE_URL` — Ollama, vLLM, LM Studio) |
| `openai.py` | OpenAI API (`GPT-4o`, `o3-mini`) |
| `openrouter.py` | OpenRouter Multi-Model Aggregator |
| `perplexity.py` | Perplexity Sonar Search |
| `together.py` | Together AI Open-Source Cloud |
| `xai.py` | xAI Grok API |

---

## Fault Isolation & Caching (`src/providers/`)

- **`circuit_breaker.py`**: 0 ms in-memory availability checks:
  - `401` (Invalid Key) / `402` (Credits Exhausted): Disables provider for the active session and cascades immediately.
  - `429` (Rate Limit): 60-second cooldown window.
  - `5xx` (Server Error): 30-second cooldown after 3 consecutive failures.
- **`health_monitor.py`**: Async parallel provider pings, diagnostics, and latency measurement.
- **`prompt_caching.py`**: Provider-aware prompt prefix caching helpers.
