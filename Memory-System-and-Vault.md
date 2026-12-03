# Memory System & Vault

A.Y.U. combines a **7-subsystem cognitive memory architecture (M1–M7)** in `src/brain/cognitive/memory/` with a **WAL-safe SQLite + Markdown Vault** in `src/brain/memory/`.

---

## M1–M7 Cognitive Memory Subsystems (`src/brain/cognitive/memory/`)

| Subsystem | Module | Responsibility |
|---|---|---|
| **M1 — Focus** | `focus.py` | Working-memory attention buffer for active turn context |
| **M2 — Episodic** | `episodic.py` | Time-stamped interaction episodes and session summaries |
| **M3 — Semantic** | `semantic.py` | Distilled factual knowledge and entity attributes |
| **M4 — Epistemic Graph** | `epistemic_graph.py` | Graph-structured beliefs, provenance, and confidence edges |
| **M5 — Prospective** | `prospective.py` | Future-oriented reminders, intentions, and trigger conditions |
| **M6 — Commitments** | `commitment_engine.py` | Tracks `SELF_PROMISE` and external commitments (closed via MGC outgoing sync) |
| **M7 — Theory of Mind** | `tom.py` | Models user/contact preferences, goals, and mental states |

### Hybrid Associative Retrieval (`hybrid_retrieval.py`)

`hybrid_retrieval.py` fuses three complementary ranking signals:
1. **BM25** lexical relevance
2. **Personalized PageRank (PPR)** over the epistemic/associative graph
3. **Maximal Marginal Relevance (MMR)** for diverse, non-redundant context selection

Embeddings are computed locally using `.config/models/multilingual-e5-small/` (`embedder.py`).

---

## Persistent Vault & Routine (`src/brain/memory/`)

| Component | Role |
|---|---|
| `database_manager.py` | WAL-safe SQLite connection and transaction management (`src/core/sqlite_safe.py`) |
| `memory_manager.py` | `MemoryManager` — `recall_memory()`, ingestion, and cross-subsystem queries |
| `vault_manager.py` | `VaultManager` — synchronizes structured DB records with human-readable Markdown files |
| `migrations.py` | Forward-only SQLite schema migrations for `vault/memory.db` |
| `vault/memory.db` | Primary persistent SQLite database |
| `vault/raw/SOUL.md` | Core persona and behavioral invariants |
| `vault/raw/USER.md` | Long-term user profile and preferences |
| `vault/raw/MEMORIES.md` | Curated episodic/semantic memory log |
| `routine/daily_routine.py` | Daily routine extraction and habit tracking |
