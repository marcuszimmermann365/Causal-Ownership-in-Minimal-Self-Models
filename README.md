Here is the English README version:

# Joscha Bach Minimal Consciousness Core — V14.7 Developmental Nursery

## Overview

This project is an experimental simulation core for studying minimal, recursive, truth-bound self-modeling in an artificial agent population.

The code does not claim to implement “consciousness” in the strong sense. It is a research prototype designed to test which functional building blocks may be necessary for self-modeling, causal ownership, agency detection, world-binding, action control, and autobiographical coherence.

At its center is an ensemble of recurrent predictive agents acting in a simulated world. The system measures prediction errors, binds internal coherence to world accuracy, and uses a Core Self Model layer to produce global modulation, valence, ownership signals, and structured reports.

The current V14.7 development stage adds a “developmental nursery”: a protected calibration phase in which the system trains its efference and null-dynamics models under simplified contact conditions before being released into the full world with contact dynamics, scarcity, and judicial scramble probes.

## Purpose

The code investigates the following questions:

1. Can an agent system distinguish mere internal agreement from truth-bound coherence?
2. Can a Core Self Model measure causal control over its own modulation, actions, learning rates, attention, and selection?
3. Can a system functionally detect when its own “hands” are actually affecting the world?
4. What roles are played by world structure, sensorium, planning, learned dynamics, amortized policy, and self-identification?
5. Can a protected developmental phase create better foundations for agency detection?

The project is intentionally falsification-oriented. Mechanisms are not merely asserted as successes; they are tested through control arms, scramble probes, ablations, and pre-registered criteria.

## Core Concepts

### Truth-bound coherence

The system distinguishes between raw coherence and grounded coherence.

Raw coherence means that agents agree with each other.

Grounded coherence means that agents agree with each other and are also close to the world. This prevents the system from mistaking collective hallucination for genuine stability.

### Recursive Process Awareness

Agents do not only model the world. They also model their own predictive quality. Recursive process awareness asks how reliable this self-assessment itself is.

### Conductor

The Conductor is a global modulator. It reacts to coherence, conflict, recursive uncertainty, and meta-instability. It influences planning horizon, coherence weighting, exploration, and learning rate.

### Core Self Model

The Core Self Model sits above the agent ensemble. It observes global metrics, models its own interventions, produces valence, attention, ownership signals, and reports. It is not a decorative label; it is part of the feedback loop.

### Sensorium and task world

From V13.3/V14.1 onward, the world becomes more structured. The system receives a more explicit sensorium, energy/contact variables, goal information, resource dynamics, and task structure. This is meant to test whether competence can become measurable only once the world creates meaningful differences between good and bad actions.

### Self-identification and agency detection

From V14.4 onward, the system tests whether it can functionally distinguish whether an observed state change was caused by its own action or by a scramble control. It uses efference copies, self-slots, signature probes, autobiographical binding, and agency belief.

### Developmental nursery

V14.7 introduces a protected developmental phase. During this phase, contact reflections are disabled, resources are held at maximum, and goal/signature movement remains active. The goal is to calibrate efference and null-dynamics models under cleaner conditions before entering the full, harder world.

## Installation

Requirements:

* Python 3.10 or newer recommended
* NumPy
* Matplotlib

Install in a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib
```

On Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install numpy matplotlib
```

## Quick Start

Simple run without plotting:

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --steps 300 --quiet --no-plot
```

Run the V14.7 bundle with developmental nursery:

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-7-bundle --steps 1400
```

Run the V14.7 bundle without plotting:

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-7-bundle --steps 1400 --no-plot
```

Print the Core report at the end:

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-7-bundle --steps 1400 --print-core-report
```

## Important Modes

### Baseline

```bash
python joscha_bach_v14_7_developmental_nursery_core.py
```

Starts the default core with default values.

### V14.1 task world

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-1-bundle
```

Activates the task-structured world with goals, resources, controllability, and task metrics.

### V14.2 learned dynamics

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-2-bundle
```

Activates trainable recurrent dynamics with spectral constraints and multi-step rollout measurement.

### V14.3 amortized policy

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-3-bundle
```

Activates a policy head that distills externally audited successful actions.

### V14.4 self-identification

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-4-bundle
```

Activates the agency comparator, self-slot, signature probes, and autobiographical binding.

### V14.5 self-effect model

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-5-bundle
```

Adds a specialized efference effect model.

### V14.6 decomposed self/world dynamics

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-6-bundle
```

Adds a NullDynamicsHead and separates action-free world change from the system’s own action effect.

### V14.7 developmental nursery

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --v14-7-bundle
```

Activates V14.6 plus the protected calibration phase.

## Tests and Experiments

### Gradient verification

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --verify-dynamics-gradients
```

Checks the hand-derived learned-dynamics gradients against finite differences.

### Task discrimination test

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --task-discrimination-test
```

Compares the policy arm against a scrambled-action control. The goal is to test whether the world discriminates action content clearly above seed noise.

### Amortization gap test

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --amortization-gap-test
```

Compares the full planner-plus-policy configuration against a policy-only lesion.

### Agency detection test

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --agency-detection-test
```

Functional mirror test: checks whether the system can detect scramble episodes using its agency belief.

### Ablation suite

```bash
python joscha_bach_v14_7_developmental_nursery_core.py --ablation-suite --ablation-seeds 8 --ablation-steps 700
```

Runs multi-seed ablations over central switches and writes raw results by default to:

```bash
artifacts/ablation_raw.csv
```

## Outputs

During a run, the code prints console metrics such as coherence, world error, conflict, integration score, core focus, and core valence.

If plotting is enabled, a metrics plot is saved in the `artifacts/` directory.

Important metrics include:

* `grounded_coherence`: truth-bound coherence
* `truth_gap`: gap between raw and grounded coherence
* `world_error`: world-model error
* `recursive_miscalibration`: miscalibration of recursive self-perception
* `core_valence`: Core valence
* `core_control_efficacy`: estimated control efficacy
* `core_causal_own_ratio_*`: causally audited ownership channels
* `task_value`: externally audited task value
* `agency_belief`: belief-based attribution of self-effect
* `self_binding_coherence`: coherence of the self-slot
* `effect_head_error`: error of the efference effect model
* `null_head_error`: error of the action-free dynamics model
* `nursery_active`: indicator of active developmental nursery phase

## Architecture Overview

The most important classes and modules include:

* `WorldDynamics`: simple legacy world dynamics
* `StructuredWorldDynamics`: structured spring-mass world
* `TaskStructuredWorldDynamics`: goal, resource, and controllability world
* `Sensorium`: sensory interface to the world
* `RecurrentPredictiveAgent`: recurrent predictive individual agent
* `CoherenceConductor`: global modulator
* `MetaPerceptionMonitor`: monitors instability, errors, and surprise
* `NeedSystem`: motivational tank model
* `EmergentValueAdapter`: derives concrete salience under truth-binding
* `CoreSelfModel`: higher-level self-model
* `SensorimotorPolicyLearner`: sensorimotor policy
* `CounterfactualPlanner`: model-predictive counterfactual planner
* `EmbodiedAgentPlanner`: local agent planner
* `AmortizedPolicyHead`: policy distilled from audited success
* `EfferenceEffectHead`: model of the system’s own action effects
* `NullDynamicsHead`: model of action-free world change
* `SelfIdentificationSystem`: agency and self-identification logic
* `ActuatorProbeChannel`: causal audit channel for individual actuators

## Design Principles

This project follows several deliberately strict principles:

1. No mere internal coherence without world-binding.
2. No private reward replacing the external audit.
3. No unmeasured claim of ownership.
4. Control arms and scramble probes take priority over interpretive plausibility.
5. Developmental phases are transitional rules, not permanent privileges.
6. Value violations should not be averaged away by good side metrics.
7. Hard falsification is a valid result.

## Known Limitations

* The code is a large single-file research prototype, not a packaged library.
* The internal file header still names V14.1.0, although the file content has been extended through V14.7.0. The version label should be consolidated.
* Many constants are explicitly documented but still hand-set.
* Results are simulation- and seed-dependent.
* The code does not prove consciousness. It tests functional prerequisites and counter-hypotheses.
* Some experimental modes can be computationally intensive.
* A formal test structure outside the integrated CLI tests is missing.
* No license information is visible in the file and should be added before publication.

## Recommended Workflow

For development and evaluation, the following order is recommended:

```bash
# 1. Short smoke test
python joscha_bach_v14_7_developmental_nursery_core.py --steps 100 --quiet --no-plot

# 2. Gradient verification
python joscha_bach_v14_7_developmental_nursery_core.py --verify-dynamics-gradients

# 3. Full V14.7 run
python joscha_bach_v14_7_developmental_nursery_core.py --v14-7-bundle --steps 1400 --print-core-report

# 4. Agency test
python joscha_bach_v14_7_developmental_nursery_core.py --agency-detection-test

# 5. Multi-seed ablation
python joscha_bach_v14_7_developmental_nursery_core.py --ablation-suite --ablation-seeds 8 --ablation-steps 700
```

## Project Status

Status: experimental research prototype.

The code is best understood as a testable simulation environment. It does not produce a production AI system; it runs a sequence of controlled experiments on world-binding, self-modeling, agency detection, and developmental conditions in artificial agent systems.
