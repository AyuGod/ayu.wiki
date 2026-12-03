# Cognitive Engine

The **A.Y.U. Cognitive Engine** (`src/brain/cognitive/`) implements a 7-layer neuro-symbolic cascade backed by formal mathematical guarantees in [`docs/AYU_COGNITIVE_PAPER.md`](https://github.com/AyuGod/ayu/blob/master/docs/AYU_COGNITIVE_PAPER.md).

---

## 7-Layer Cascade

1. **Sensory & Absence Detection (`sensory/`)**:
   - `DiurnalHawkesAbsenceDetector` (`hawkes.py`): Diurnal-weekend Hawkes process with Benjamini-Hochberg FDR control for detecting anomalous user/contact absence.
2. **Attention & Salience (`attention/`)**:
   - `BoundedTrustSalienceEngine` (`salience.py`): Monotone salience scoring with Platt calibration.
   - `InformativeMessageDetector` (`informative_detector.py`): Zero-regex, globally multilingual 3-stage triage for incoming chat messages across all world languages and Romanized/code-switched scripts (Hinglish, Arabizi, Spanglish, etc.):
     - **Stage 0 (Unicode Noise Gate)**: Uses `unicodedata` categories/names and character-level Shannon entropy $H_{\text{char}}$ to drop pure emojis, micro-turns, and repetitive noise at 0 LLM tokens.
     - **Stage 1 (Behavioral + ONNX Math)**: Combines `ActiveCognitiveTap` inbound burst density, Unicode question/digit signals, token entropy richness, sender trust, and `multilingual-e5-small` cosine prototype margin ($\max(\text{pos}) - 0.85 \max(\text{neg})$), routing uncertain grey-zone messages via binary Shannon entropy $H(p_{\text{local}})$.
     - **Stage 2 (Cached, Rate-Limited Small LLM + Online Adaptation)**: Scrubs secrets (`scrub_secrets`), isolates untrusted text in `<untrusted_message>` tags, enforces `TokenBucket` DM/group RPM limits, queries `dispatch_llm_completion()` with SHA-256 disk/memory caching (`informative_cache.json`), and dynamically appends high-confidence vectors (`confidence >= 0.85`) to Stage 1 anchors.
   - `SituationTracker` (`situations.py`), `ResolutionEngine` (`resolution.py`), `ExpectationMonitor` (`expectation_monitor.py`).
3. **Arbitration & Timing (`arbitration/`)**:
   - `AttentionWorkspace` (`workspace.py`) and `TimingArbiter` (`timing.py`): Global workspace competition and dual-ascent "No Silence Collapse" timing arbitration.
4. **Execution & Explainability (`execution/`)**:
   - `ValueOfComputationRouter` & `ConformalActionGate` (`tier_router.py`), `DeliberationSelfCheck` (`self_check.py`), `DigestStore` (`digest.py`), `WhyReporter` (`why_reporter.py`).
5. **Security & Provenance (`security/`)**:
   - `ActionGate` & `ProvenanceActionGate` (`action_gate.py`): Dual-provenance autonomy cap ($P = \min(P_{\text{ctx}}, P_{\text{args}})$), HMAC-SHA256 `ConfirmationAuthority` (P-29), split-conformal singleton verification, and process-wide `register_default_security_alert_callback()`.
   - `Pseudonymizer` (`pseudonymizer.py`) and `EgressGuard` / `OutputSanitizer` (`egress_guard.py`).
6. **Online Learning (`learning/`)**:
   - Contextual LinUCB & Thompson Sampling bandits for adaptive intervention and routing policies.
7. **Cognitive Memory (`memory/`)**:
   - M1–M7 memory subsystems and hybrid retrieval (see [[Memory System & Vault|Memory-System-and-Vault]]).

---

## All 11 Subpackages & Top-Level Modules

| Path | Role |
|---|---|
| `src/brain/cognitive/core/` | `CognitiveEngineV3`, `EngineDecision`, `UserKnobs`, `ExplicitUserRules`, `CognitiveStateManager` |
| `src/brain/cognitive/config/` | Engine configuration schemas and defaults |
| `src/brain/cognitive/sensory/` | `DiurnalHawkesAbsenceDetector` and sensory adapters |
| `src/brain/cognitive/attention/` | Salience, situations, resolution, expectation monitor |
| `src/brain/cognitive/arbitration/` | `AttentionWorkspace`, `TimingArbiter` |
| `src/brain/cognitive/execution/` | `tier_router.py`, `self_check.py`, `digest.py`, `why_reporter.py` |
| `src/brain/cognitive/security/` | `action_gate.py`, `provenance.py`, `pseudonymizer.py`, `egress_guard.py` |
| `src/brain/cognitive/learning/` | Contextual bandits and online policy updates |
| `src/brain/cognitive/daemon/` | Background cognitive daemon runner & `ActiveCognitiveTap` (`chat_tap.py`) with per-sender inbound burst coalescing (`burst_debounce_sec`, `burst_max_wait_sec`, `burst_max_messages`) |
| `src/brain/cognitive/memory/` | M1–M7 subsystems (`focus`, `episodic`, `semantic`, `epistemic_graph`, `prospective`, `commitment_engine`, `tom`, `hybrid_retrieval`) |
| `src/brain/cognitive/docs/` | Internal v3/v4 cognitive design notes |
| `src/brain/cognitive/adapter.py` | `CognitiveAdapter` bridging MGC/tools to `CognitiveEngineV3` |
| `src/brain/cognitive/tui.py` | `CognitiveTUI` interactive terminal inspector (`run_cognitive_tui.py`) |
| `src/brain/cognitive/watcher.py` | `get_cognitive_watcher()` structured event telemetry |
