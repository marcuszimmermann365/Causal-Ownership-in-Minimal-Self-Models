# Causal-Ownership-in-Minimal-Self-Models
A testable implementation of Joscha Bach’s P1–P6 minimal consciousness architecture with causal ownership tracking, grounded coherence (truth-binding), and the “Hände-Plan” (V13.0.0). Includes multi-seed ablation studies and honest falsification of hypotheses.
# Joscha Bach Minimal Consciousness Core – V13.0.0

**A testable, recurrent agent-based model of minimal consciousness**  
inspired by Joscha Bach’s work on self-models, recursive perception, ownership, and motivational architectures.

This project implements a complete P1–P6 self-model architecture featuring explicit **ownership**, **binding**, **valence**, and structured autobiographical reports. It also includes the **“Hände-Plan”** (Phases A–D) — a systematic attempt to incrementally increase the causal control of the CoreSelfModel over an ensemble of agents and measure the effects empirically.

## Key Features

- **Recurrent Predictive Agents** with echo-state reservoirs and local learning (only input projections and readouts are trained)
- **Grounded Coherence** (Agreement × World-Accuracy) to prevent collective hallucinations
- **Two-level self-model** (PA + RPA) with calibrated sigmoid heads
- **CoreSelfModel (P6)** including:
  - Causal ownership tracking (both observational and probe-based causal estimates)
  - Meta-perception and regime surprise detection
  - NeedSystem (MicroPsi/Doerner style) with valence derived from need dynamics
  - Structured autobiographical reporting
- **“Hände-Plan” (V13.0.0)** — Four phases testing increasing sovereignty of the core:
  - **Hand A**: Trust-weighted collective action
  - **Hand B**: Zero-sum per-agent learning rate allocation
  - **Hand C**: Selective observation (attention as a resource)
  - **Hand D**: Selection sovereignty (with judicial control arm)
- **Methodological rigor**:
  - Randomized do-interventions (probes) with a dedicated judicial RNG stream
  - Multi-seed paired ablation suite (14 conditions)
  - Pre-registered success/abort criteria
  - Honest falsification of architectural hypotheses

## Major Findings (V13.0.0)

- Causal ownership remains **low** across all channels (≈ 0.04–0.095), even after adding all four hands.
- The **sensorimotor hypothesis** (Hand C) was **falsified**.
- **Hand D** was **aborted** due to a policy error in the timing grip.
- **NOT-P stands**: Adding deeper actuators did not produce substantial causal ownership. The four registered architectural candidates are now the central research agenda:
  1. World too noise-dominated / too observable
  2. Linear effect model too weak
  3. Wrong “self-as-top-layer” topology
  4. Wrong assumption about where ownership should emerge

## Installation & Usage

```bash
git clone https://github.com/your-username/joscha-bach-minimal-consciousness-core.git
cd joscha-bach-minimal-consciousness-core

# Basic run (1400 steps)
python joscha_bach_v13_0_0_core_self_model.py --steps 1400 --seed 137

# Non-stationary world
python joscha_bach_v13_0_0_core_self_model.py --nonstationary --regime-period 80

# Full ablation suite (multi-seed paired comparison)
python joscha_bach_v13_0_0_core_self_model.py --ablation-suite --ablation-seeds 8 --ablation-steps 700
