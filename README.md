# CSLM — Cognitive Stability Landscape Model

[![DOI](https://zenodo.org/badge/1218711558.svg)](https://doi.org/10.5281/zenodo.19806580)

A dynamical framework that describes cognitive states as positions on a stability landscape, governed by gradient descent, stochastic noise, and energy injection.

## Overview

CSLM treats cognitive phenomena — meaning, suffering, freedom, happiness, and others — as dynamical properties of a stability landscape. The framework extends from a single-surface model to a multi-surface system where multiple duty-separated potential surfaces act simultaneously on a shared state vector.

**Equation of motion:**

```
dx/dt = -[w₁∇V₁ + w₂∇V₂ + ... + wₖ∇Vₖ] + N + E
```

Where:
- **x** — cognitive state vector
- **Vᵢ** — potential surfaces (duty-separated evaluation criteria)
- **wᵢ** — surface weights (state-dependent priority allocation)
- **N** — stochastic noise (everyday fluctuation)
- **E** — energy injection (insight, shock, external intervention)

## Working Paper

📄 **[cslm-working-paper.md](cslm-working-paper.md)** — Full working paper (v0.3)

**Author:** Yu Michino (道野 遊)

## Key Concepts

- **Basin** — a stable cognitive state (belief, habit, personality pattern)
- **Gradient** — evaluative force that pulls the state toward stability
- **Navigability** — the ability to transition between basins
- **Collapse** — loss of gradient structure, leading to directionless drift
- **Multi-Surface Extension** — multiple evaluation criteria acting on a shared state simultaneously

## Status

This is a working paper presenting a theoretical framework with derived but untested predictions. The central open challenge is operationalization — building measurement models for the framework's latent quantities. See §8.3 of the paper for the planned experimental protocol.

## License

This work is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Citation

If you reference this work, please cite:

```
Michino, Y. (2026). Cognitive Stability Landscape Model: A Dynamical Framework
for Cognitive Stability, Collapse, and Navigability. Working Paper.
https://github.com/sillyhappydog/cslm-core
https://doi.org/10.5281/zenodo.19806580
```
