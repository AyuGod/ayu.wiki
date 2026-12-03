# Proactive Awareness & Affect

`src/brain/awareness/proactive/` governs when, how, and whether A.Y.U. should proactively speak, whisper on the HUD, or stay silent based on user flow state, affective homeostasis, circadian phase, and multi-attribute utility.

---

## Core Orchestration

| Module | Key Symbols & Role |
|---|---|
| `src/brain/awareness/proactive/adapter.py` | `ProactiveAdapter` — host-facing facade connecting `CognitiveBridge`, `LiveSessionEngine`, and `DashboardSessionUI` |
| `src/brain/awareness/proactive/coordinator.py` | Central evaluation loop ingesting signals, updating affect/drives, and invoking social policy |
| `src/brain/awareness/proactive/contracts.py` | `SituationSnapshot`, `ProactiveEvent`, `ModalityTier`, `ProactivePOV`, `UserFlowState` |
| `src/brain/awareness/proactive/reasoning.py` | Contextual event synthesis and reasoning |
| `src/brain/awareness/proactive/situation.py` | `SituationEngine` — fuses window focus, idle time, VAD, and visual breakpoints (`SharedHwState`) |

---

## PAD Affect, Motivational Drives & Circadian Phases

Implemented in `src/brain/awareness/proactive/emotion.py`:
- **PAD Affect Model**: Continuous 3D state — **Pleasure**, **Arousal**, **Dominance** — with homeostatic exponential decay ($t_{1/2} = 12\text{ min}$).
- **6 Motivational Drives**: Homeostatic drives decaying toward baseline with $t_{1/2} = 30\text{ min}$.
- **6 Circadian Phases**: Time-of-day modulation (using `COGNITIVE_TZ`) adjusting intervention thresholds and tone.

---

## Social Policy & Modality Routing

- `src/brain/awareness/proactive/social_policy.py` (`SocialPolicyEngine`): Computes **MAUA** (Multi-Attribute Utility Analysis) utility over urgency, confidence, user flow state, and interruption cost.
- `src/brain/awareness/proactive/delivery/companion_phrasing.py`: Formats interventions for the selected modality tier:
  - `VOICE` (urgent or soft voice nudge)
  - `SHADOW` (background silent draft / preparation)
  - `HUD` (non-intrusive desktop whisper)
  - `AURA` (ambient Holo-Orb visual cue)
  - `SUPPRESS` (deferred or dropped)

---

## Signal Producers & Hooks

| Subdirectory | Signals & Responsibilities |
|---|---|
| `communication/` | `social_signals.py` (`CommunicationSocialSignals`) — call start/end wrap-ups and `from_cognitive_delivery()` surfacing `[CATEGORY]` + 1-line `summary` from `InformativeMessageDetector` |
| `environmental/` | Ambient/hardware context signals |
| `sensory/` | Microphone/camera/screen activity |
| `system/` | `runtime_signals.py` (`SystemRuntimeSignals`) — RAM/CPU/Battery/Disk thresholds via `psutil`, `ActionGate.register_default_security_alert_callback(emit_security_alert_signal)`, and async job completion notices |
| `temporal/` | Schedule, deadline, and time-of-day triggers |
| `memory/` | Prospective memory & overdue expectation triggers |
| `hooks/` | `cognitive_hooks.py` (`HwSnapshot`, `SharedHwState` lock-free seqlock state) |
