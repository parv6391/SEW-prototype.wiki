# Simulation Engine

## 1. Overview

The Simulation Engine is the computational component of SEW responsible for processing simulation inputs, applying the project's scientific framework, and producing results for evaluation.

It forms the connection between the theoretical models and their computational implementation.

The current repository contains a prototype. The architecture and capabilities described in this page must be distinguished from functionality that has not yet been implemented or verified.

## 2. Core Responsibilities

The Simulation Engine is intended to handle:

- Processing simulation inputs and configuration parameters.
- Applying established scientific models and equations.
- Evaluating simulated astronomical environments.
- Calculating relevant indicators and evaluation values.
- Producing results for comparison and classification.
- Maintaining consistency between simulation inputs and outputs.

## 3. Simulation Environment

SEW is intended to explore technological civilizations within simulated astronomical environments.

The broader project includes:

- Milky Way-like galactic environments.
- Planetary systems and individual celestial bodies.
- Different technological civilization scenarios.
- Chemical and astronomical conditions relevant to technosignature evaluation.

The simulation environment is intended to support comparisons across planets, planetary systems, dwarf planets, and moons.

## 4. Simulation Inputs

Simulation inputs define the initial conditions and parameters used during a run.

They may include:

- Simulation seed.
- Environmental parameters.
- Astronomical properties.
- Chemical characteristics.
- Technological civilization parameters.
- Evaluation settings.

The exact input structure must follow the implementation and the relevant scientific model.

### 4.1 Seeds

A seed provides an identifiable starting point for a simulation configuration.

SEW treats established seed values as immutable identifiers. A classification or descriptive label may be revised where permitted, but the seed's underlying value must not be silently changed.

See [[Seeds and Classifications]].

## 5. Processing and Evaluation

The engine applies the relevant models to the supplied simulation conditions.

The intended evaluation framework considers multiple dimensions, including:

- Habitability.
- Chemical characteristics.
- Technological advancement.
- Reach.
- Time.
- Return on investment (ROI).

These dimensions should be evaluated according to their defined scientific and computational rules.

No single indicator should be treated as a universal measure of technological development unless the relevant model explicitly establishes that role.

## 6. Scenario Categories

The project explores different civilization and technological scenarios.

The conceptual categories currently include:

| Category | Description |
|---|---|
| Real | Scenarios grounded in the project's defined assumptions and constraints |
| Ideal | Scenarios evaluated under favourable or idealised conditions |
| Rogue | Scenarios involving unconventional or independently defined conditions |
| Impossible-but-Works | Exploratory scenarios that intentionally test conditions outside ordinary assumptions |

These categories describe the project's scenario framework. Their precise computational definitions must be maintained in the relevant implementation documentation.

## 7. Results and Comparison

Simulation results are intended to support comparison across different astronomical objects and systems.

The planned comparison structure includes:

- Planet-level comparisons.
- Planetary-system comparisons.
- Dwarf-planet comparisons.
- Moon-level comparisons.

Results should retain their relationship to the original inputs, seed, configuration, and applicable model version.

This is necessary for reproducibility and meaningful comparison.

## 8. Consistency Requirements

The following requirements apply to the Simulation Engine:

1. Established equations must remain traceable to their scientific sources.
2. Existing parameters must not be silently removed or replaced.
3. New parameters must have documented purposes and definitions.
4. Inputs and outputs must remain consistent with the applicable model.
5. Simulation seeds must retain their original values.
6. Changes to calculations must be documented and reviewed.
7. Results must remain distinguishable from hypothetical or illustrative data.

## 9. Current Development Status

**Status: Prototype**

The current repository contains an early browser-based implementation.

The complete simulation architecture described in this page represents the broader project direction. Features must be individually verified before being classified as implemented.

## 10. Related Documentation

- [[Project Architecture]]
- [[Scientific Framework]]
- [[Data Architecture]]
- [[Seeds and Classifications]]
- [[Development Log]]
- [[Roadmap]]