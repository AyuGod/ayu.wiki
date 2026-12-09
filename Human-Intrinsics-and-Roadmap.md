# Human Intrinsics & Companion Roadmap

A.Y.U. maintains two living root documents tracking its human-like companion intrinsics and cognitive intelligence roadmap:

- **[`C-INTRINSICS.md`](https://github.com/AyuGod/ayu/blob/master/C-INTRINSICS.md)** — Authoritative catalog of **currently implemented** human intrinsics, modules, symbols, and configuration knobs.
- **[`F-INTRINSICS.md`](https://github.com/AyuGod/ayu/blob/master/F-INTRINSICS.md)** — PR-ready roadmap of **upcoming / yet-to-implement** intrinsics, common-sense synthesis, intelligent harness features, and bounded spontaneous events.

> **Manual Promotion Rule:** Whenever a PR implements an item from `F-INTRINSICS.md`, the contributor manually moves its entry from `F-INTRINSICS.md` into `C-INTRINSICS.md` in the same PR, documenting the implemented module paths, symbols, knobs, and tests.

---

## Currently Implemented (`C-INTRINSICS.md`)

1. **Affective State & Emotional Inertia**
   - `AffectiveStateEngine` & `CareStance` (`src/brain/awareness/proactive/emotion.py`, `tau_inertia_s = 300.0`)
   - PAD affect homeostasis ($t_{1/2} = 12\text{ min}$) & 6 motivational drives ($t_{1/2} = 30\text{ min}$) (`src/brain/cognitive/core/state.py`)
2. **Multi-Signal User Mood & Frustration Sensing**
   - `UserMoodEngine` (`src/brain/awareness/proactive/sensory/user_mood.py`) — 6 weighted signals (`error_loop`, `ping_pong`, `vocal_stress`, `input_agitation`, `negative_text`, `fatigue_strain`)
   - `SituationEngine` & `SensoryPresenceSignals` — `UserFlowState`, screen-sharing/call vetoes
3. **Social Etiquette, Pre-Speech Reasoning & Tone**
   - `PreSpeechReasoner` (`src/brain/awareness/proactive/reasoning.py`) — 3-question inner check before speaking
   - `CompanionPhrasing` (`src/brain/awareness/proactive/delivery/companion_phrasing.py`)
   - `SocialPolicyEngine` (`src/brain/awareness/proactive/social_policy.py`) & `EscalationManager` — staging buffer, coalescing, exponential anti-nagging backoff
   - `ToneEngine` (`src/speech/tone/engine.py`) — PAD-driven tone with `hold_window_s = 45.0` & sarcasm safety bypass
   - `ContentIntentClassifier` / `AdaptiveIntentClassifier` (`src/speech/filters/intent_classifier.py`) — AI-directed vs. peer-chatter gate
   - `CommunicationSocialSignals` & `InformativeMessageDetector`
4. **Temporal, Circadian & Continuity Intrinsics**
   - `TemporalRhythmSignals` & `StartupGreeter`
5. **Cognitive Memory, Theory of Mind & Attention**
   - `ExposureTracker` (`tom.py`), `ProspectiveMemoryManager` (`prospective.py`), `EpistemicKnowledgeGraph` (`epistemic_graph.py`), `CommitmentLedger` (`commitment_engine.py`), `EpisodicMemoryManager` (`episodic.py`), `WorkingFocusManager` (`focus.py`), `SessionBaseline` (`session_baseline.py`), `SalienceEngine`, `SituationStore`, `ExpectationMonitor`, `ResolutionEngine`
6. **Adaptive Learning, Weights & Guardrails**
   - `PreferenceAutoTuner` & `src/brain/cognitive/learning/` (`bandit.py`, `dual_ascent.py`, `feedback_router.py`, `propensity_log.py`, `shadow_mode.py`, `uplift_review.py`)
   - `src/core/guardrails.py`, `src/core/thresholds.py`, `src/core/weights.py`, and `SOUL.md`

---

## Upcoming Roadmap (`F-INTRINSICS.md`)

| Track | Scope | IDs |
| :--- | :--- | :--- |
| **Track A — Human Intrinsics** | Curiosity/open-loop drive, `speech_budget`, long-term rapport & repair instinct, $t+30\text{ min}$ lookahead, sleep/consolidation cycle, proprioceptive self-awareness, counterfactual regret, analogical transfer, epistemic humility, shared attention, cognitive chunking, XY-problem goal tree, asymmetric grounding, background incubation | `F-INT-01` .. `F-INT-14` |
| **Track B — Common-Sense Synthesis** | Numeric-to-causal rule distiller, cross-domain context fusion, counterfactual guardrails, inspectable common-sense view | `F-CS-01` .. `F-CS-04` |
| **Track C — Intelligent Harness** | Post-turn self-critic, confidence-calibrated doubt, habit/workflow synthesis, memory provenance & staleness tagging, cross-modal working-memory scratchpad | `F-HAR-01` .. `F-HAR-05` |
| **Track D — Bounded Spontaneous Events** | Context-gated associative callbacks, quiet away-check surprises, varied micro-care/win celebrations, circadian personality shifts, low-stakes curiosity prompts | `F-RND-01` .. `F-RND-05` |

See [`F-INTRINSICS.md`](https://github.com/AyuGod/ayu/blob/master/F-INTRINSICS.md) for full PR specifications, target modules, guardrails, and acceptance criteria.
