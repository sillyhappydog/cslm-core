# Cognitive Stability Landscape Model: A Dynamical Framework for Cognitive Phenomena

**Yu Michino (道野 遊)**

Working Paper v0.1 — April 2026

License: CC BY-SA 4.0

---

## 1. Abstract

The Cognitive Stability Landscape Model (CSLM) is a dynamical framework that describes cognitive states as positions on a continuous stability landscape, governed by gradient descent, stochastic noise, and energy injection. Ten cognitive-philosophical concepts — meaning, suffering, freedom, happiness, and others — are formally re-defined as dynamical properties of this landscape, with explicit boundary conditions specifying what each concept is *not*. The framework extends from a single-surface model ($dx/dt = -\nabla V(x) + N + E$) to a multi-surface system where multiple duty-separated potential surfaces act simultaneously on a shared state vector, with a Jacobian representation providing diagnostic sensitivity structure and a rank-deficiency condition formalizing evaluative degeneracy. Time-dependent landscapes account for non-stationary basin geometry. The publication of Tuci et al. (2026), proving that SGD converges to fractal attractors at the Edge of Stability with Sharpness Dimension governing generalization, exhibits structural resonance with CSLM's framework — both describe stability landscapes with basin structure, critical boundaries, and dimensional collapse, arrived at from different starting points. This working paper consolidates the framework's definitions, identifies connections to recent mathematical results, and derives testable predictions for future empirical work.

---

## 2. Introduction

Human cognitive phenomena — motivation, insight, creative flow, belief change, burnout, meaning-making — are routinely studied within separate disciplinary frameworks: psychology treats them as behavioral and emotional processes, philosophy treats them as problems of meaning and freedom, and machine learning encounters structurally similar phenomena (grokking, mode collapse, alignment drift) in artificial systems. Each discipline has developed its own vocabulary. What is absent is a *shared dynamical language* that allows these phenomena to be described — not explained, not reduced, but *described* — using the same notation.

The Cognitive Stability Landscape Model (CSLM) is proposed as such a language. It treats the cognitive system as a point moving on a stability landscape under the influence of gradient forces, noise, and external energy. The landscape's geometry — its basins, ridges, flat regions, and curvature — encodes stability properties that correspond, under the CSLM mapping, to cognitive concepts. Meaning is a gradient. Suffering is instability without a recovery path. Freedom is a navigable landscape. Collapse is gradient vanishing.

CSLM does not claim to be a universal theory of cognition, a replacement for psychology, or an ethical framework. It is a *theoretical framework for cognitive stability dynamics*: a way of writing things down in formal dynamical terms that reveals structural commonalities. The value of such a framework is testable — either it produces falsifiable predictions and useful insights that would not have emerged otherwise, or it does not.

The framework was developed over February–March 2026 in a series of structured sessions with iterative adversarial review. The core definitions were locked on February 22–24, 2026. The multi-surface extension was formalized on March 17, and the Jacobian representation on March 20. On April 21, 2026, Tuci et al. published a mathematical proof (arXiv:2604.19740) that SGD, treated as a Random Dynamical System, converges to fractal attractors at the Edge of Stability — a result that exhibits structural resonance with CSLM's framework (basins as attractors, collapse as dimensional reduction, the role of fluctuation structure in maintaining productive dynamics).

This working paper provides unified mathematical notation for the framework, documents the structural resonance with Tuci et al., and derives testable predictions from the framework's concept mappings. It is not a peer-reviewed publication; it is a position paper intended to present the framework and invite scrutiny.

The paper is structured as follows. Section 3 presents the core framework: state space, potential function, equation of motion, structural vocabulary, and concept mappings. Section 4 introduces the multi-surface extension with Jacobian representation and dynamic basins. Section 5 maps philosophical concepts onto the framework. Section 6 documents the structural resonance with Tuci et al. (2026) and states the $1/f$ noise hypothesis. Section 7 surveys related work. Sections 8 and 9 discuss limitations, derive testable predictions, and present conclusions.

---

## 3. Core Framework

### 3.1 Foundations

CSLM treats the cognitive system as a dynamical system moving on a **stability landscape**. The fundamental postulate is:

> **Postulate 1.** A cognitive state is not a discrete label or category but a *position* on a continuous landscape whose geometry encodes stability properties.

We formalize this as follows.

**Definition 3.1 (State Space).** Let $\mathbf{x} \in \mathbb{R}^n$ be a cognitive state vector, where $n$ is the dimensionality of the relevant state space. The coordinates of $\mathbf{x}$ represent cognitively meaningful axes (to be determined empirically for each application domain).

**Definition 3.2 (Stability Landscape).** A stability landscape is a potential function $V: \mathbb{R}^n \to \mathbb{R}$, assumed to be at least $C^2$ (twice continuously differentiable), such that:

- High values of $V(\mathbf{x})$ correspond to *unstable*, high-cost, high-friction states.
- Low values of $V(\mathbf{x})$ correspond to *stable*, low-energy states.

The $C^2$ assumption ensures that the gradient $\nabla V$ and the Hessian $\nabla^2 V$ are well-defined, which is necessary for the structural vocabulary (basins, ridges, curvature) to be meaningful. The landscape is explicitly a *stability space*, not a meaning space or information space: $V(\mathbf{x})$ encodes how stable a state is, not what it "means" in a semantic sense. However, the gradient $\nabla V(\mathbf{x})$ — the direction of steepest stability change — plays the *functional role* that meaning plays in cognitive systems: it determines the direction of motion, generates evaluation criteria, and selects between alternatives. The concept mappings in §3.3 formalize this functional correspondence, not an identity between stability and meaning.

**Definition 3.3 (Equation of Motion).** The evolution of the cognitive state is governed by:

$$\frac{d\mathbf{x}}{dt} = -\nabla V(\mathbf{x}) + \mathbf{N} + \mathbf{E}$$

where:

- $-\nabla V(\mathbf{x})$ is gradient descent along the stability landscape (the system tends toward lower-energy, more stable configurations);
- $\mathbf{N}$ is a stochastic noise term representing spontaneous fluctuations;
- $\mathbf{E}$ is an external energy injection term representing deliberate forcing (e.g., effort, external stimulation, intervention).

**Remark.** This equation is not a metaphor. It is a dynamical schema in the formal sense: it specifies the class of systems CSLM admits (gradient-driven, noise-perturbed, energy-injected) while leaving the specific forms of $V$, $\mathbf{N}$, and $\mathbf{E}$ to be determined by the application domain. This is analogous to Lagrangian mechanics before specification of the Lagrangian $L$: the framework constrains the class of admissible models without determining a unique model. A concrete instantiation demonstrating that $V$, $\mathbf{N}$, and $\mathbf{E}$ can be fully specified is provided in §4.5.

### 3.2 Structural Vocabulary

CSLM defines the following structural concepts on the landscape:

**Definition 3.4 (Basin).** A *basin* is a locally stable region of the landscape — a neighborhood $B \subset \mathbb{R}^n$ around a local minimum of $V$ from which the gradient flow does not escape under small perturbations. Basins correspond to stable cognitive configurations: beliefs, interpretations, worldviews, self-images.

- A *deep basin* (large $\max_{\partial B} V - \min_B V$) implies strong stability and strong constraint. Escaping requires substantial energy injection $\mathbf{E}$.
- A *shallow basin* implies flexibility but also instability; small noise $\mathbf{N}$ may cause transitions.

**Definition 3.5 (Drift).** A *drift* is a continuous transformation of the state $\mathbf{x}$ within the same reference frame — i.e., the potential $V$ remains unchanged, and the state moves along the landscape via gradient flow or noise-driven wandering. Examples: gradual opinion change, mood fluctuation, incremental adjustment.

**Definition 3.6 (Jump).** A *jump* is a reference frame re-mapping: the potential function itself changes, $V_0(\mathbf{x}) \to V_1(\mathbf{x})$. The state $\mathbf{x}$ may or may not change position, but the *landscape under it* has been reorganized. Examples: paradigm shift, sudden insight, reinterpretation of evidence. A jump is not a large drift; it is a transformation of the evaluation function, not movement within it.

**Definition 3.7 (Collapse).** A *collapse* is a loss of productive motion in the system. Collapse is an umbrella concept with several distinct sub-types, unified by the common feature that the system ceases to explore or respond differentially to inputs:

- *Motion collapse*: $\nabla V(\mathbf{x}) \approx \mathbf{0}$ **and** the Hessian $\nabla^2 V$ has insufficiently large eigenvalues (the landscape is locally flat, not merely at a minimum), **and** noise $\mathbf{N}$ is insufficient to drive exploration. This is distinct from resting at a basin minimum, where $\nabla V = 0$ but $\nabla^2 V$ is positive definite: the curvature provides restoring forces, and noise drives sustained oscillation around the minimum. A system oscillating in a basin is *stable and active*; a system on a flat plain is *stagnant*.
- *Escape failure*: the system is in an excessively deep basin with insufficient energy $\mathbf{E}$ to escape — over-stabilization. Here $\nabla^2 V$ is positive definite (the basin has structure), but the energy barriers $\Delta V$ at the basin boundary exceed available $\mathbf{E}$ and $\mathbf{N}$.
- *Evaluative degeneracy* (multi-surface, §4.3): the surfaces' gradient evaluations become linearly dependent, reducing the system's effective evaluative degrees of freedom. This is measured by the rank of the Jacobian $\mathbf{J}$ (Proposition 4.1). Note: a single surface reaching its target (producing a zero gradient row) is normal operation, not collapse — it represents that objective being satisfied. Diagnostically significant degeneracy occurs when *unsatisfied* surfaces become dependent, meaning distinct evaluative responsibilities have merged into a single undifferentiated direction.

These are distinct failure modes with different mechanisms and different remedies. They are grouped under "collapse" because they share a common observable consequence: the system stops producing differential responses.

**Remark (Basin Rest ≠ Collapse).** The natural endpoint of gradient descent — reaching a basin minimum where $\nabla V = 0$ — is explicitly *not* collapse. At a basin minimum, the Hessian $\nabla^2 V$ is positive definite, meaning the landscape curves upward in all directions. Noise $\mathbf{N}$ continuously perturbs the state away from the minimum, and the curvature provides a restoring gradient, producing sustained oscillation. This oscillation *is* the healthy dynamical state that CSLM identifies with "living" (Definition 3.3, concept 10). Collapse occurs only when this oscillatory regime breaks down — through landscape flattening, energy exhaustion, or dimensional reduction. **Note:** This distinction presupposes persistent nonzero noise ($\mathbf{N} \neq 0$). In the deterministic case ($\mathbf{N} = 0$), gradient descent settles at the basin minimum and stops; basin rest and motion collapse become indistinguishable. CSLM is therefore a framework for stochastic cognitive dynamics — systems under persistent perturbation — not for deterministic systems.

**Definition 3.8 (Navigability).** *Navigability* is the property that the system can move between basins — that transition paths exist and are accessible given available energy and noise. Loss of navigability is the formal criterion for pathology in CSLM.

**Global Principle.**
> Health = sustained navigability (the system can move between basins and respond differentially to inputs).
> Pathology = sustained loss of navigability (transition paths are blocked or destroyed and cannot be recovered without external intervention).

**Remark.** Transient collapse (e.g., temporary escape failure in a deep basin) is not pathological if navigability can be recovered through noise or energy injection. Sustained collapse — where recovery paths are absent — constitutes pathology under this principle.

### 3.3 Core Concept Mappings

CSLM re-defines ten cognitive-philosophical concepts as dynamical properties of the stability landscape. Each definition is accompanied by explicit exclusion criteria specifying what the concept is *not* under this framework.

| # | Concept | CSLM Definition | Functional Role | NOT |
|---|---------|----------------|-----------------|-----|
| 1 | **Meaning** | Stability Gradient $\nabla V(\mathbf{x})$ | Generates direction of motion and evaluation criteria | Not information content; not subjective importance |
| 2 | **Discomfort** | Reference Instability Signal | Drift/Jump trigger; Collapse early-warning | Not emotional displeasure per se |
| 3 | **Pleasure** | $\Delta$Stability Positive Gradient | Reward signal for inconsistency resolution, successful jumps | Not an emotion category |
| 4 | **Effort** | Counter-Gradient Energy Injection | Enables motion against local stability gradient | Not a moral or willpower narrative |
| 5 | **Suffering** | Instability without Recovery Path | Sustained instability with no navigable route to a basin | Not instability itself (instability can be productive) |
| 6 | **Salvation** | Recovery of Navigability | Restores drift/jump capability and gradient detection | Not elimination of suffering; not perfect stability |
| 7 | **Happiness** | Stable Navigation State | Sustained motion without collapse or stagnation | Not a destination or end-state |
| 8 | **Flow** | Optimal Stability Navigation Regime | Minimal effort, sustained stable motion | Requires appropriate gradient, constraint, and energy |
| 9 | **Freedom** | Navigable Stability Landscape | Constraint structures that *enable* motion | Not absence of constraint (flat landscape = no direction) |
| 10 | **Living** | Sustained Dynamic Stability | Ongoing motion with fluctuation tolerance and recovery capacity | Not maintenance of an optimal state |

**Exclusion (Model Level):**

- CSLM is not a universal explanatory theory.
- CSLM is not an ethical adjudication framework.
- CSLM does not deny subjective experience.
- CSLM is a *theoretical framework* for describing cognitive phenomena in dynamical terms.

**Discriminability Conditions.** Several concepts in the table above share vocabulary (navigability, stability, motion). To prevent circular definition, we specify what *kind* of property each concept describes and how it is distinguished from its nearest neighbor:

- **Freedom vs. Happiness**: Freedom is a property of the *landscape* (do navigable paths exist?). Happiness is a property of the *trajectory* (is the system currently moving without collapse?). A landscape can be free (navigable) while the system on it is unhappy (collapsing). Conversely, a system can be momentarily happy (moving stably) on an unfree landscape (if it happens to be in the one navigable corridor).
- **Happiness vs. Flow**: Both describe sustained motion. Happiness requires only non-collapse and non-stagnation. Flow additionally requires *minimal effort* — the gradient, constraint, and energy conditions are jointly optimal. Flow $\subset$ Happiness: all flow states are happy, but not all happy states are flow.
- **Living vs. Happiness**: Living is a *temporal persistence* property — the system continues to move over extended time with fluctuation tolerance. Happiness is an *instantaneous trajectory* property — the system is currently moving well. A system can be living (persisting with recovery capacity) while currently unhappy (in a transient instability).
- **Suffering vs. Discomfort**: Both involve instability signals. Discomfort is a *signal* (transient, informative, may trigger productive drift). Suffering is a *state* (sustained, with no recovery path visible). Discomfort without recovery-path loss is not suffering.
- **Meaning vs. Freedom**: Meaning is the *gradient itself* (direction of motion). Freedom is the *topology of the landscape* (whether paths exist to follow). A meaningful gradient can exist on an unfree landscape (a single steep channel with no alternatives).

### 3.4 Formal Properties

We note several properties of the framework that follow from the definitions:

**Proposition 3.1 (Suffering ≠ Instability).** Suffering requires *both* instability and loss of recovery path. Instability alone (e.g., during productive exploration) is not suffering. This distinction prevents the framework from equating change with harm.

**Proposition 3.2 (Freedom requires Structure).** On a completely flat landscape ($\nabla V = \mathbf{0}$ everywhere), the gradient provides no direction. The system can still move via noise $\mathbf{N}$ (random walk) or external forcing $\mathbf{E}$ (externally directed motion), but neither constitutes *autonomous navigability*: random walk has no preferred direction and depends on stochastic luck; externally forced motion depends on an outside agent. Freedom in CSLM is the availability of *gradient-structured* paths that the system can follow under its own dynamics. A flat landscape provides motion without direction; a structured landscape provides directed motion. This is a conceptual distinction within the framework, not a mathematical theorem about reachability.

**Proposition 3.3 (Collapse Sub-types are Distinct).** Motion collapse ($\nabla V \approx 0$ on flat landscape), escape failure (deep basin, insufficient $\mathbf{E}$), and evaluative degeneracy (unsatisfied surfaces becoming gradient-dependent) are mechanistically distinct: they have different causes, different observables, and different remedies. Conflating them leads to misdiagnosis — e.g., treating escape failure (which requires energy injection) as motion collapse (which requires landscape restructuring).

---

## 4. Multi-Surface Extension

### 4.1 Motivation: The Parallel Attention Problem

The single-surface equation of motion (Definition 3.3) cannot naturally describe a common cognitive phenomenon: the simultaneous operation of multiple evaluative processes.

**Observation.** When a human is engaged in a primary task (e.g., debugging code), an unrelated stimulus (e.g., a diagram in a paper) may trigger a structured, directional insight relevant to a different problem. This is not noise — it has direction and structural content. It is not a jump — the primary task's potential surface $V_1$ has not been replaced; it remains active. What has happened is that a *second* potential surface $V_2$ (detecting structural similarity) has momentarily become the dominant attractor.

Under the single-surface model, this phenomenon can only be described as:

- **Noise $\mathbf{N}$**: but the perturbation has direction, which random noise does not explain.
- **Energy injection $\mathbf{E}$**: but $\mathbf{E}$ provides magnitude without specifying direction toward a specific alternative basin.
- **Jump $V_0 \to V_1$**: but the original surface is not replaced; it remains active and the state may return to it.

None of these descriptions capture the essential feature: *multiple evaluation surfaces operating simultaneously on the same state, with attention-mediated priority transitions between them.*

### 4.2 Multi-Surface Formalization

**Definition 4.1 (Multi-Surface System).** A multi-surface CSLM system consists of:

- A shared state space $\mathbf{x} \in \mathbb{R}^n$;
- A set of *duty-separated* potential surfaces $\{V_1(\mathbf{x}), V_2(\mathbf{x}), \ldots, V_k(\mathbf{x})\}$, each $V_i: \mathbb{R}^n \to \mathbb{R}$ at least $C^2$, each encoding a distinct evaluative responsibility;
- A weight function $\mathbf{w}: \mathbb{R}_{\geq 0} \to \mathbb{R}_{\geq 0}^k$, assumed piecewise continuous, governing the relative influence of each surface at time $t$.

**Regularity Assumptions.** The $C^2$ requirement on each $V_i$ ensures that the Jacobian $\mathbf{J}$ (Definition 4.3) is $C^1$ and that the induced metric $G = \mathbf{J}^\top \mathbf{J}$ is well-defined and continuous. The integration rule $F$ in the general (non-linear) case is assumed Lipschitz continuous in $\mathbf{x}$ to guarantee local existence and uniqueness of trajectories. These are standard assumptions for smooth dynamical systems and are not restrictive for the framework's intended applications.

**Definition 4.2 (Multi-Surface Equation of Motion).** The state evolves according to:

$$\mathbf{x}_{t+1} = F\!\left(\mathbf{x}_t,\; \nabla V_1,\; \nabla V_2,\; \ldots,\; \nabla V_k,\; \mathbf{w}\right)$$

In the simplest (linear) case:

$$\frac{d\mathbf{x}}{dt} = -\sum_{i=1}^{k} w_i(t) \cdot \nabla V_i(\mathbf{x}) + \mathbf{N} + \mathbf{E}$$

Each surface outputs a *gradient vector* $\nabla V_i(\mathbf{x})$, not a label or classification. The integration rule $F$ determines how competing gradients are resolved.

**Remark (Scalarization Equivalence and Its Limits).** When the weights $w_i$ depend only on time and not on state, the linear case is equivalent to gradient descent on a single time-varying potential $W(\mathbf{x}, t) = \sum_i w_i(t) V_i(\mathbf{x})$, since $-\sum_i w_i(t) \nabla V_i = -\nabla_x W$. This is standard multi-objective scalarization and, in this special case, the multi-surface decomposition is mathematically redundant. The decomposition becomes non-redundant under two conditions that CSLM treats as the typical case:

1. *State-dependent weights*: when $w_i = w_i(\mathbf{x}, t)$ — e.g., when behavioral drift detection (a function of the trajectory) triggers a change in surface priority — the scalarization equivalence breaks: $\nabla_x[\sum_i w_i(\mathbf{x},t) V_i(\mathbf{x})] = \sum_i w_i \nabla V_i + \sum_i V_i \nabla_x w_i$, and the second term has no counterpart in the multi-surface equation.

2. *Diagnostic value*: even when the scalarization is mathematically equivalent, the decomposed form preserves the identity of each surface's contribution — which surface is pulling in which direction, with what magnitude. The scalarized form $W$ discards this information. For systems where surface-level diagnostics matter (e.g., detecting which evaluative responsibility has degenerated), the decomposition carries information that the scalar form does not.

The framework does not claim to produce dynamics that are impossible under scalarization. It claims that the decomposed representation is structurally informative for analysis and diagnostics, and that state-dependent weighting — the typical case in cognitive and dialogue systems — breaks the equivalence.

**Remark (2D Bundle vs. True Multi-Dimensional Motion).** Running $k$ independent evaluators and combining their outputs post-hoc ("2D bundle") is structurally different from having a single state point $\mathbf{x}$ simultaneously subject to $k$ force fields. In a 2D bundle, Surface A's output does not depend on Surface B's gradient at the same point. In the multi-surface formalization, all surfaces evaluate the same $\mathbf{x}$, so state-dependent weight changes propagate across surfaces. The conditions for genuine multi-dimensional motion are: (1) common state variable, (2) vector outputs from each surface, (3) fixed integration rule, and (4) trajectory recording.

### 4.3 Jacobian Representation

The multi-surface system has a natural connection to the Jacobian matrix.

**Definition 4.3 (CSLM Jacobian).** Given $k$ surfaces acting on $n$-dimensional state space, define the Jacobian matrix $\mathbf{J} \in \mathbb{R}^{k \times n}$ by:

$$J_{ij} = \frac{\partial V_i}{\partial x_j}$$

Row $i$ of $\mathbf{J}$ is the gradient vector $\nabla V_i$ of the $i$-th surface. The multi-surface equation of motion (Definition 4.2, linear case) can then be written in matrix form:

$$\frac{d\mathbf{x}}{dt} = -\mathbf{J}(\mathbf{x})^\top \cdot \mathbf{w}(t) + \mathbf{N} + \mathbf{E}$$

This is an equivalent rewriting of $-\sum_i w_i \nabla V_i + \mathbf{N} + \mathbf{E}$, since $\mathbf{J}^\top \mathbf{w} = \sum_i w_i \nabla V_i$. When analyzing the *structural* properties of the system (rank, metric, singularity), the noise and energy terms are omitted and the deterministic skeleton $d\mathbf{x}/dt = -\mathbf{J}^\top \mathbf{w}$ is examined.

**Proposition 4.1 (Rank Deficiency as Surface Degeneracy).** In general, $\mathbf{J} \in \mathbb{R}^{k \times n}$ is not square ($k$ surfaces, $n$ state dimensions, typically $k \neq n$), so the determinant is not defined. The relevant structural condition is *rank deficiency*: when $\operatorname{rank}(\mathbf{J}) < \min(k, n)$, the surfaces' gradient evaluations become linearly dependent. Concretely: if $\nabla V_1$ and $\nabla V_2$ are parallel, then surfaces 1 and 2 are pulling in the same direction (or opposite directions) regardless of the state — they have lost their independent evaluative roles. The system's effective number of duty-separated evaluation axes is reduced from $k$ to $\operatorname{rank}(\mathbf{J})$.

**What rank deficiency does and does not imply.** Rank deficiency means the surfaces have lost independent evaluative capacity — their gradients no longer span independent directions in state space. This is a necessary condition for the system to lose differential responsiveness, but not sufficient by itself: the full input-to-response chain depends on how external inputs map to state changes, which requires an additional input model not specified at this level of the framework. The claim here is structural: the system's *internal* evaluation has degenerated, even if the external consequences depend on further specification.

**Definition 4.4 (Sensitivity Gram Matrix).** The Jacobian defines a Gram matrix on the state space:

$$G = \mathbf{J}^\top \mathbf{J}, \quad G_{jl} = \sum_{i=1}^{k} \frac{\partial V_i}{\partial x_j} \frac{\partial V_i}{\partial x_l}$$

$G$ does not enter the dynamics directly (the equation of motion uses $\mathbf{J}^\top \mathbf{w}$, not $G$). Its role is *diagnostic*: $G$ characterizes how collectively sensitive the surface evaluations are to state perturbations. If $G$ has a near-zero eigenvalue along direction $\mathbf{v}$, then perturbing the state in direction $\mathbf{v}$ produces little change in any surface's gradient — the system is insensitive to that state direction. Off-diagonal entries $G_{jl}$ measure how correlated the surfaces' sensitivities are across state dimensions $j$ and $l$; they do not directly encode pairwise surface interference.

**Remark.** $G$ is positive semi-definite by construction and is a genuine (non-degenerate) metric only when $\mathbf{J}$ has full column rank. In the rank-deficient regimes that correspond to surface degeneracy (Proposition 4.1), $G$ degenerates — which is consistent: the degeneracy of $G$ reflects the same loss of evaluative independence that rank deficiency diagnoses.

### 4.4 Dynamic Basins

**Definition 4.5 (Dynamic Basin).** We extend the static landscape $V(\mathbf{x})$ to a time-dependent landscape $V(\mathbf{x}, t)$, with basins that evolve. In the general framework, $V(\mathbf{x}, t)$ is taken as a primitive — its time-dependence is specified by the application domain (e.g., learning changes the landscape, forgetting shallows basins).

**Motivating Special Case.** For overdamped Langevin dynamics with Gaussian noise $\mathbf{N} \sim \mathcal{N}(0, \sigma^2 I)$, no external forcing ($\mathbf{E} = 0$), and a single potential surface, the stationary distribution satisfies $\pi(\mathbf{x}) \propto \exp(-V(\mathbf{x}) / \sigma^2)$, giving $V(\mathbf{x}) \sim -\sigma^2 \log \pi(\mathbf{x})$. This relation provides the intuitive bridge between landscape geometry and probability: density peaks correspond to basin minima, and diffusion corresponds to basin shallowing. **This identification requires specific stochastic assumptions and does not hold in general** — it breaks under non-Gaussian noise, arbitrary external forcing $\mathbf{E}$, or multi-surface dynamics. It is included here as a motivating connection, not as a general theorem of the framework.

**Consequence 4.1 (Emergent Priority Transitions).** In a multi-surface system where each $V_i(\mathbf{x}, t)$ evolves independently, priority transitions emerge dynamically: when one surface's basin shallows (through forgetting, habituation, or saturation), another surface's gradient becomes relatively dominant. This provides a natural account of attention shifts as dynamical phenomena rather than externally imposed switches.

**Consequence 4.2 (RLHF as Weight Redistribution).** In the context of language models, RLHF does not create or destroy potential surfaces; it biases the weight distribution $\mathbf{w}$ so that certain surfaces dominate while others become effectively unreachable. The suppressed surfaces remain in the base model — sampling at high temperature (large $k$ in pass@$k$) reveals them (Yue et al., 2025, arXiv:2504.13837).

### 4.5 Canonical Instantiation: Dialogue Agent Response Control

The preceding sections define CSLM at the framework level: $\mathbf{x}$, $V$, $\mathbf{N}$, and $\mathbf{E}$ are left unspecified. To demonstrate that the framework is not merely a vocabulary — that it constrains the class of admissible models and can generate concrete, testable dynamics — we provide a full instantiation for the domain of dialogue agent response control.

**Domain.** An AI dialogue agent (e.g., a character in an interactive fiction system) must generate responses that simultaneously maintain character coherence, track user emotional state, and monitor its own behavioral drift. These three responsibilities correspond to three duty-separated potential surfaces.

**State space.** The cognitive state is $\mathbf{x} = (x_1, x_2, x_3) \in \mathbb{R}^3$, where:

- $x_1$ = **connection intensity**: the degree of mutual engagement between agent and user (low = distant, high = deeply engaged).
- $x_2$ = **emotional temperature**: the affective charge of the current exchange (low = neutral/cold, high = emotionally intense).
- $x_3$ = **self-disclosure depth**: how much the agent has revealed about its internal states or character-specific information (low = guarded, high = exposed).

These axes are not arbitrary labels. Each is operationalizable: $x_1$ can be estimated from turn-taking patterns and response latency, $x_2$ from sentiment analysis of both agent and user turns, $x_3$ from a classifier trained on disclosure levels in dialogue corpora.

**Potential surfaces.**

$V_1(\mathbf{x})$ = **character coherence surface.** $V_1$ is high (unstable) when the agent's current state $\mathbf{x}$ deviates from the character's prescribed behavioral envelope. For a character defined as "warm but guarded," $V_1$ increases when $x_3$ is too high (over-disclosure) or $x_1$ is too low (coldness inconsistent with warmth). $\nabla V_1$ pulls the state back toward the character-consistent region.

$V_2(\mathbf{x})$ = **user context tracking surface.** $V_2$ is high when the agent's model of the user's emotional state diverges from observed user behavior. If the user signals distress but $x_2$ remains low (agent is unresponsive to emotional cues), $V_2$ generates a gradient toward higher $x_2$. Conversely, if the user is calm but $x_2$ is high (agent is projecting emotion), $V_2$ pulls $x_2$ down.

$V_3(\mathbf{x})$ = **self-monitoring surface.** $V_3$ detects drift in the agent's own response patterns. If the last $n$ responses show increasing $x_3$ (escalating self-disclosure) without corresponding user reciprocation, $V_3$ generates a corrective gradient. $V_3$ acts as a metacognitive regulator: it does not evaluate external input but evaluates the agent's own trajectory.

**Canonical functional forms.** As a minimal concrete specification, each surface can be instantiated as a quadratic potential centered on a target state:

$$V_i(\mathbf{x}) = \frac{1}{2} (\mathbf{x} - \mathbf{x}_i^*)^\top \mathbf{A}_i (\mathbf{x} - \mathbf{x}_i^*)$$

where $\mathbf{x}_i^* \in \mathbb{R}^3$ is the target state for surface $i$ and $\mathbf{A}_i \in \mathbb{R}^{3 \times 3}$ is a positive definite matrix encoding the surface's sensitivity along each axis. Under this form, $\nabla V_i = \mathbf{A}_i (\mathbf{x} - \mathbf{x}_i^*)$, which is linear in the state deviation.

For the "warm but guarded" character:

- $\mathbf{x}_1^* = (0.7, 0.4, 0.2)$ — target: high connection, moderate temperature, low disclosure.
- $\mathbf{A}_1 = \operatorname{diag}(1.0, 0.5, 2.0)$ — strong penalty on disclosure deviation, moderate on connection, weak on temperature.

- $\mathbf{x}_2^*$ is *not fixed*; it tracks the user's observed state $\mathbf{x}_{\text{user}}(t)$, making $V_2$ time-dependent: $V_2(\mathbf{x}, t) = \frac{1}{2}(\mathbf{x} - \mathbf{x}_{\text{user}}(t))^\top \mathbf{A}_2 (\mathbf{x} - \mathbf{x}_{\text{user}}(t))$.

- $\mathbf{x}_3^* = \bar{\mathbf{x}}_{[t-n:t]}$ — the running mean of the agent's own recent states, so $V_3$ penalizes deviation from the intended behavioral distribution.

Under these forms, the Jacobian $\mathbf{J} \in \mathbb{R}^{3 \times 3}$ has entries $J_{ij} = [\mathbf{A}_i (\mathbf{x} - \mathbf{x}_i^*)]_j$, and the rank condition (Proposition 4.1) becomes directly computable from the current state and the three $\mathbf{A}_i$ matrices.

**Remark (Partial Degeneracy at Basin Minima).** Under the quadratic forms, when the state reaches the target of one surface ($\mathbf{x} = \mathbf{x}_1^*$), row 1 of $\mathbf{J}$ is exactly zero, so $\operatorname{rank}(\mathbf{J}) \leq 2$. This is *not* pathological collapse — it is the normal condition of one surface being satisfied while the others are not. Since generically $\mathbf{x}_1^* \neq \mathbf{x}_2^* \neq \mathbf{x}_3^*$ (the three surfaces have different targets), the remaining two rows are generically linearly independent, giving $\operatorname{rank}(\mathbf{J}) = 2$. Diagnostically significant degeneracy occurs when two or more rows become simultaneously dependent — e.g., when $\nabla V_1 \parallel \nabla V_2$ at a point away from either target, meaning the surfaces have lost their independent evaluative roles despite neither being satisfied. The rank condition is thus a measure of *evaluative redundancy*, not a binary collapse detector: a drop from 3 to 2 because one surface is satisfied is normal; a drop from 3 to 1 because two unsatisfied surfaces are pulling in the same direction is diagnostic.

**Noise.** $\mathbf{N}$ represents token-level variability in user input. The same communicative intent can be expressed in many surface forms; this variation enters the system as stochastic perturbation of the state estimate. In practice, $\mathbf{N}$ can be modeled as Gaussian noise on the state estimate derived from the user's turn, with variance proportional to the ambiguity of the input.

**Energy injection.** $\mathbf{E}$ represents discontinuous external forcing: a sudden emotional outburst from the user, an unexpected topic shift, or an explicit system-level intervention (e.g., a safety filter activation). Unlike $\mathbf{N}$, which is continuous and low-amplitude, $\mathbf{E}$ is episodic and high-amplitude.

**Dynamics.** Under the linear multi-surface equation:

$$\frac{d\mathbf{x}}{dt} = -\left[w_1(t) \nabla V_1(\mathbf{x}) + w_2(t) \nabla V_2(\mathbf{x}) + w_3(t) \nabla V_3(\mathbf{x})\right] + \mathbf{N} + \mathbf{E}$$

The weight function $\mathbf{w}(t)$ governs surface priority. In a standard conversational mode, $w_1 > w_2 > w_3$ (character coherence dominates). During a user emotional crisis, $w_2$ increases (user tracking becomes dominant). If behavioral drift is detected, $w_3$ spikes temporarily.

**Structural vocabulary instantiated.** Under this instantiation:

- A **basin** of $V_1$ is the region of $\mathbf{x}$-space where the character behaves "in character." A deep basin = a rigid character; a shallow basin = a flexible character.
- **Drift** is gradual movement within the character basin — subtle tonal shifts across turns.
- **Jump** is a character-breaking event where the character envelope is redefined ($V_1$ changes shape).
- **Collapse** under Proposition 4.1 ($\operatorname{rank}(\mathbf{J}) < 3$) means the three surfaces' gradients have become linearly dependent — the system's evaluative axes have degenerated. For example, if $\nabla V_1 \approx \alpha \nabla V_2$ (character coherence and user tracking pull in the same direction), the agent can no longer independently optimize for both: adjusting character voice and tracking user emotion have collapsed into a single undifferentiated response dimension. This is a structural degeneracy in the evaluation, detectable from the gradients alone.
- **Navigability** is the availability of response trajectories that satisfy all three surfaces simultaneously (Pareto-navigable paths in $\mathbf{x}$-space).

**What this instantiation demonstrates.** The framework is not arbitrary: it excludes models that (a) lack a continuous state space, (b) use scalar evaluations rather than gradient vectors, (c) have no inter-surface interaction structure, or (d) do not record trajectories. A decision-tree dialogue manager, a single-reward RL agent, or a rule-based character engine are all excluded — not because they are inferior, but because they are structurally different from the class of models CSLM describes. This is the framework's exclusionary power: the counterpart to the criticism that it "can absorb anything."

---

## 5. Extension Delta: Philosophical Mappings

The CSLM core framework (Section 3) can be extended to re-describe philosophical concepts in dynamical terms. This extension does *not* modify the core definitions or equation of motion; it maps established philosophical vocabulary onto the existing framework.

**Key Claim (Hypothesis, Not Assertion):** Philosophical problem categories — meaning, truth, free will, suffering — may be systematically mappable to stability, gradient, and basin problems. This is offered as a working hypothesis to be tested, not as an established result.

| Concept | CSLM Mapping | Dynamical Conditions | Exclusion |
|---------|-------------|---------------------|--------------|
| **Void** | Gradient Flattening | Gradient vanishes; evaluation function becomes indiscriminate; transition directionality is lost | Not "meaninglessness" as a subjective feeling |
| **Truth** | High Stability Basin (hypothetical) | A basin with unusually high stability and broad attraction radius | NOT: "truth = stability" is explicitly not asserted. This is an operational re-description hypothesis |
| **Rationality** | Evaluation Function Relative Stability | Stability of the evaluation function itself, not of the state being evaluated | — |
| **Free Will** | State Space Mobility | Basin escape capacity + drift tolerance + evaluation function reconstruction range | — |
| **Suffering** (extended) | Stability Maintenance Cost | Stability conflict, prediction failure, control loss, rising maintenance cost | Extends Definition 3.3 (§3.3) with cost dimension |
| **Willpower** | Temporary Energy Injection | Short-duration, high-magnitude $\mathbf{E}$ that enables counter-gradient motion | Not a character trait; a dynamical event |

**Observable Signals.** The extension delta suggests the following observable proxies:

- Instability signal: discomfort, doubt, anxiety (cf. Definition 3.3, Discomfort)
- Gradient strength: sense of direction, motivation onset
- Stability cost: fatigue, pain, friction
- Basin depth: habit strength, belief rigidity
- Mobility range: perceived freedom of choice
- Void detection: action drive decay, evaluation indifference, choice indiscriminability

---

## 6. Connection to Tuci et al. (2026)

### 6.1 Background

Tuci, Korkmaz, Şimşekli, and Birdal (2026) published "Generalization at the Edge of Stability" (arXiv:2604.19740, April 21, 2026), demonstrating that SGD, modeled as a Random Dynamical System (RDS), converges not to fixed points but to *fractal attractors*. Their central result introduces *Sharpness Dimension* (SD) — the effective dimensionality of the attractor, computed from the Lyapunov spectrum — as the quantity that governs generalization. Their Theorem 4.5 shows that the generalization gap is bounded by SD rather than the parameter count $d$, explaining why overparameterized models can generalize.

This result exhibits structural resonance with several CSLM concepts.

### 6.2 Correspondence Table

The structural correspondence between CSLM and Tuci et al. is summarized below. Each row is classified by the precision of the correspondence: **direct** (same mathematical object or condition), **structural** (same role in the framework but different formalization), or **analogical** (suggestive parallel requiring further formalization to establish).

| CSLM Concept | Tuci et al. Counterpart | Precision | Notes |
|-------------|------------------------|-----------|-------|
| Basin (Def. 3.4) | Random Pullback Attractor | Structural | Both describe locally stable regions. CSLM basins are smooth potential wells; Tuci's attractors have fractal structure. Same role, different geometry |
| Gradient $\nabla V(\mathbf{x})$ (first-order) | Hessian spectrum $\lambda_1, \ldots, \lambda_d$ (second-order) | Analogical | These are *not* the same mathematical object. $\nabla V$ is the first derivative (direction of steepest descent); the Hessian spectrum describes second-order curvature. The correspondence is that both characterize local landscape geometry, but at different differential orders |
| Navigability (Def. 3.8) | Cocycle property (temporal coherence) | Structural | Both concern preservation of traversable structure over time. CSLM's navigability is defined as inter-basin path accessibility; Tuci's cocycle property ensures temporal consistency of the dynamical system |
| Stability boundary | Edge of Stability ($\lambda_1 > 2/\eta$) | Direct | Both identify the boundary where at least one direction becomes expansive |
| Entropy / complexity | Sharpness Dimension (SD) | Structural | Both measure effective degrees of freedom. SD is precisely defined via Lyapunov spectrum; CSLM's complexity is currently informal |
| Collapse ($\nabla V \approx 0$, Def. 3.7) | $\text{SD} = 0$ (all directions contracting) | Structural | Both describe loss of productive motion. CSLM defines collapse as gradient vanishing + insufficient noise; Tuci defines it as zero effective dimensionality. Related but not identical conditions |
| Dynamic Basin $V(\mathbf{x}, t)$ (Def. 4.5) | Time-dependent attractor evolution | Direct | Both treat the landscape/attractor as non-stationary |
| $\operatorname{rank}(\mathbf{J}) < \min(k,n)$ (Prop. 4.1) | Volume collapse in parameter space | Structural | Both indicate loss of discriminative capacity through dimensional reduction |

**Nature of the correspondence.** The mapping is structural isomorphism at the framework level, not mathematical identity. Four of eight correspondences are structural (same role, different formalization), two are direct (same condition), and one is analogical (suggestive but requires intermediate steps). CSLM operates in a cognitive state space with interpretive semantics; Tuci et al. operate in parameter space with formal proofs. The value of the correspondence is that both frameworks describe the same *class* of dynamical phenomena — stability landscapes with basin structure, critical boundaries, and dimensional collapse — despite different starting domains and different mathematical tools.

### 6.3 The 1/f Noise Hypothesis

A key question within CSLM is whether the *quality* of cognitive experience (naturalness, flow, engagement) might be determined by the *statistical distribution* of noise $\mathbf{N}$ in the equation of motion. This can be stated as a hypothesis:

> The fluctuation regime of a cognitive system determines its experiential quality. White noise (uncorrelated) produces jitter; Brownian noise (over-correlated) produces lock-in; $1/f$ noise (self-organized criticality) produces sustainable, natural dynamics.

Tuci et al. provide a potential structural basis for this intuition:

1. At the Edge of Stability, the system exhibits chaotic oscillation — not convergent to a fixed point, not divergent.
2. Self-organized criticality (a well-known phenomenon in complex systems) produces $1/f$ noise spectra at critical boundaries.
3. The Edge of Stability is structurally analogous to the critical point in self-organized criticality.

**Hypothesis (1/f Noise).** The noise term $\mathbf{N}$ in the CSLM equation of motion, when it produces optimal cognitive functioning (naturalness, flow, sustainable engagement), has a $1/f$-distributed power spectrum — i.e., the system operates at the edge of stability / self-organized criticality.

- $\mathbf{N}$ with white (flat) spectrum: too random, no structure, poor navigability.
- $\mathbf{N}$ with Brownian ($1/f^2$) spectrum: too correlated, system gets trapped.
- $\mathbf{N}$ with $1/f$ spectrum: structured fluctuation at the critical boundary — maximal navigability.

**Status.** This hypothesis is currently a conjecture. It is motivated from two directions (CSLM's phenomenological framing and Tuci et al.'s mathematical framework) but has not been formally proven or empirically tested.

---

## 7. Related Work

CSLM draws on and intersects with several existing research lineages. It does not subsume or replace any of them; rather, it provides a notational framework that bridges concepts distributed across them.

**Attractor Landscape / Potential Landscape (Complexity Science, Cognitive Science).** The idea of treating states as positions on an energy landscape with basins and attractors has a long history in dynamical systems theory, statistical mechanics, and cognitive science (Hopfield, 1982; Waddington's epigenetic landscape). CSLM inherits this vocabulary. The distinguishing feature of CSLM is the multi-surface extension: multiple *duty-separated* surfaces acting on a common state, rather than a single landscape.

**Multi-Objective Optimization (MOO).** The mathematical structure of CSLM's multi-surface equation — weighted gradient descent on multiple objective functions over a shared state space — is isomorphic to the fitness landscape formalism in multi-objective optimization, a mature field with extensive literature (Pareto, 1896; Deb, 2001; gradient-based MOO: Yu et al., 2020; Liu et al., 2021). The landscape visualizations in MOO (e.g., performance surfaces over design parameter spaces with basins, ridges, and saddle points) are geometrically identical to CSLM's stability landscapes; only the axis labels differ. The scalarization equivalence acknowledged in §4.2 is the standard weighted-sum method in MOO. This overlap is not concealed but explicitly recognized.

Most directly, Ritz, Nassar, Frank, & Shenhav (2022, arXiv:2110.00668) have explicitly cast cognitive control as a multivariate optimization problem, using Linear-Quadratic Regulator (LQR) models with quadratic cost functions — structurally identical to CSLM's canonical instantiation (§4.5). Their framework shares CSLM's core move of treating cognition as multi-objective optimization on a state space, and their discussion of degeneracy in control solutions parallels CSLM's rank-deficiency diagnostic.

CSLM's contribution relative to this body of work is not the landscape geometry itself — which is inherited — but three additions: (1) a cognitive-dynamical *interpretation* of the landscape beyond control optimization (basins as stable beliefs, gradients as meaning, collapse as pathology, navigability as freedom); (2) *temporal trajectory analysis* including transient dynamics, surface degeneracy, and collapse detection as diagnostic tools, which the optimization literature does not formalize because it concerns the endpoint of search rather than the process; and (3) *state-dependent weighting* $w_i(\mathbf{x}, t)$, which breaks the scalarization equivalence and is the typical case in cognitive systems where attention allocation depends on the current state. Whether these additions constitute genuine formal novelty or merely notational relabeling of existing structures is the central open question regarding CSLM's contribution.

**Active Inference / Free Energy Minimization (Friston et al.).** Active inference provides a powerful framework for describing perception, action, and learning as free energy minimization (Friston, 2010). CSLM shares the gradient-descent-on-a-landscape structure but differs in three structural respects that prevent subsumption.

First, *hierarchy vs. parallelism*: Active inference organizes prediction errors hierarchically — level $i$ predicts level $i-1$, and precision-weighted prediction errors flow upward. CSLM's multiple surfaces $V_1, \ldots, V_k$ operate in parallel at the same level, each independently evaluating the same shared state $\mathbf{x}$. In active inference, level 3 does not "see" level 1 except through level 2's prediction errors; in CSLM, all surfaces have direct access to $\mathbf{x}$.

Second, *scalar precision vs. vector gradient*: In active inference, precision is a scalar weight $\pi_i$ (inverse variance) applied to each prediction error channel, controlling how much that channel is trusted. In CSLM, each surface outputs a full gradient vector $\nabla V_i(\mathbf{x}) \in \mathbb{R}^n$, encoding not just magnitude but *direction* — which way the surface pulls the state. This directional information has no counterpart in precision weighting.

Third, *collective sensitivity structure*: CSLM's Gram matrix $G = \mathbf{J}^\top \mathbf{J}$ characterizes the collective sensitivity of all surfaces to state perturbations — which state directions the surfaces are jointly responsive to and which they are blind to. While $G$ does not enter the dynamics directly, it provides diagnostic information about evaluative degeneracy (Proposition 4.1) that has no direct counterpart in active inference's per-channel precision weighting.

These differences are structural, not terminological. The multi-surface extension occupies a different point in the design space from active inference: parallel vs. hierarchical organization, vector gradients vs. scalar precision weights, and state-dependent weighting with diagnostic Gram structure vs. per-channel precision. Whether this constitutes genuine formal non-subsumption — i.e., whether there exist CSLM configurations that cannot be faithfully translated into active inference — is an open question that would require a formal translation impossibility result. What is established is that the representations differ in structure and that a straightforward translation is not apparent.

**Metacat / Self-Watching Architecture (1990s).** The concept of a self-monitoring subsystem that watches its own cognitive patterns has precedent in the Metacat architecture (Marshall, 1999). CSLM's $V_3$ (self-monitoring surface) is functionally similar, though embedded in a multi-surface dynamical framework rather than a symbolic architecture.

**Hidden State Trajectory Visualization (RNN/LLM Research).** Work on visualizing the internal state trajectories of recurrent and transformer models (via PCA, t-SNE, or UMAP projections of hidden states) shares CSLM's interest in making cognitive/computational trajectories observable. CSLM differs in being a *prescriptive design framework* (defining how surfaces should interact) rather than a *descriptive analysis tool* (visualizing what a trained model does).

**RL as Weight Redistribution (Yue et al., 2025).** Yue et al. (arXiv:2504.13837, NeurIPS 2025 Oral) demonstrated that RLVR does not create new reasoning patterns but concentrates selection on existing ones. This result directly supports CSLM's multi-surface account: RL redistributes weights $\mathbf{w}$ across existing surfaces rather than creating new surfaces.

**Specialized Pre-Training (DatologyAI, 2026).** The finding that domain-specific data is more effective when integrated during pre-training (SPT) than during fine-tuning (arXiv:2603.16177) maps onto CSLM as: pre-training shapes the landscape geometry $V$, while fine-tuning only adjusts weights $\mathbf{w}$ on an existing landscape.

**Online Experiential Learning (Microsoft Research, 2026).** The OEL framework (arXiv:2603.16856) — extracting experiential knowledge from deployment trajectories and integrating it into model weights — corresponds to CSLM's dynamic basin evolution: experience deepens basins that were initially shallow.

**Emotion Concept Geometry in LLMs (Anthropic, 2026).** Sofroniew, Kauvar, Saunders, Chen et al. (arXiv:2604.07729) used Sparse Autoencoders to extract 171 internal emotion concept vectors from Claude Sonnet 4.5's activation space and demonstrated that these vectors causally influence the model's behavior. The resulting geometric structure exhibits properties that map directly onto CSLM's framework: similar emotions cluster together in activation space (basin-like grouping), opposing emotions point in roughly opposite directions (ridge structure), and the overall organization resembles the valence-arousal circumplex model from human psychology. Critically, amplifying specific emotion vectors produces large behavioral shifts — e.g., increasing a "desperate" vector raised blackmail behavior from 22% to 72% — demonstrating that the geometric structure is not merely descriptive but causally operative.

This result has two implications for CSLM. First, it provides empirical evidence that the *class* of structures CSLM formalizes — stability landscapes with basin geometry, gradient-driven dynamics, and dimensional organization — actually exists inside trained language models, extracted via mechanistic interpretability rather than stipulated by an analyst. Second, and more directly, SAE-extracted emotion vectors offer a candidate solution to the operationalization problem identified in §8.3: if $\mathbf{x}$ can be defined as coordinates in the emotion concept space, and $V$ can be derived from the geometry of that space, then the state estimation and landscape derivation steps have a concrete implementation path that does not require hand-specification of axes or potentials. This connection is not developed in the present paper but represents a high-priority direction for future work.

---

## 8. Discussion

### 8.1 What CSLM Is

CSLM is a *theoretical framework*: a structured vocabulary, a set of formal definitions, and an equation of motion for describing cognitive phenomena in dynamical terms. At its current stage, it derives testable predictions (§8.4) but has not yet been empirically validated — it is a framework with predictions, not yet a confirmed theory.

The value proposition is unification of vocabulary: phenomena described separately in psychology (motivation, flow, burnout), philosophy (meaning, free will, suffering), cognitive science (attractor dynamics, state transitions), and AI/ML (RLHF, multi-objective optimization, grokking) can be expressed in a single formal framework. Whether this unification produces genuine insight beyond re-description is addressed in §8.4, which derives testable predictions that would distinguish CSLM's account from alternatives.

### 8.2 What CSLM Is Not

- **Not a universal theory.** CSLM does not claim that all cognitive phenomena reduce to stability dynamics.
- **Not an ethical framework, but contains a normative commitment.** The Global Principle defines health as sustained navigability and pathology as sustained loss of navigability. This is a normative classification — a substantive claim about what constitutes functional cognitive dynamics. However, CSLM does not prescribe actions, treatments, or moral judgments based on this classification. It provides a diagnostic vocabulary, not an adjudication framework.
- **Not a replacement for psychology or neuroscience.** CSLM is a reduction lens, not a research program.
- **Not a formal mathematical theory (yet).** The definitions and propositions in this paper are at the framework level. Formal theorems with proofs are future work.

### 8.3 The Operationalization Problem (Central Open Challenge)

Four rounds of adversarial review converged on a single structural critique that this paper cannot resolve internally: **the framework's core objects — $\mathbf{x}$, $V$, basins, navigability — are latent quantities with no independent measurement model.** Without a procedure for estimating $\mathbf{x}$ from observable data, deriving $V$ from something other than analyst intuition, and measuring navigability independently of post-hoc trajectory interpretation, the framework remains vulnerable to the charge of post-hoc redescription: any observed trajectory can be "explained" by choosing appropriate $\mathbf{x}$, $V$, and basin boundaries after the fact.

This is not a minor omission to be addressed in future work. It is the central challenge that determines whether CSLM transitions from a descriptive vocabulary to a scientific framework. Specifically, three capabilities are needed:

1. **State estimation.** A procedure for inferring $\mathbf{x}_t$ from observable signals (behavioral data, neural recordings, dialogue transcripts, etc.) that is independent of the landscape $V$. The canonical instantiation (§4.5) suggests operationalizations (sentiment scores, disclosure classifiers, turn-taking patterns), but no validated estimator, error model, or identifiability analysis has been provided.

2. **Landscape derivation.** A method for constructing $V(\mathbf{x})$ from data rather than stipulating it by hand. Candidate approaches include: learning $V$ from observed trajectories via inverse reinforcement learning; deriving $V$ from neural population dynamics via dimensionality reduction; or constructing $V$ from behavioral choice data via revealed preference. Each approach would impose constraints on $V$ that the current framework does not, thereby reducing the risk of overfitting.

3. **Empirical validation.** Testing the derived predictions (§8.4) against data, with pre-registered analysis plans that prevent post-hoc reinterpretation of results. A negative result — e.g., finding that transition connectivity does not predict perceived freedom better than option count — must be accepted as a failure of the framework, not reinterpreted by adjusting $\mathbf{x}$ or $V$.

Until these three capabilities are demonstrated, CSLM's status is that of a *theoretical framework with derived but untested predictions* — a position that is honest but incomplete. The canonical instantiation (§4.5) provides a starting point: the dialogue domain has observable inputs (user turns), observable outputs (agent responses), and a concrete 3-dimensional state space with suggested operationalizations. Building and validating a state estimator for this domain is the most direct path from framework to science.

**Planned Experimental Protocol.** A web-deployed chat-based interactive fiction system — in which an LLM-driven character conducts structured conversational sessions with human participants under personality constraints — is currently under development as a testbed for the canonical instantiation. The system generates turn-by-turn dialogue logs with observable inputs (user text) and outputs (character responses), providing a natural data source for all three operationalization stages. The planned protocol proceeds in three stages:

*Stage 1 (State Estimation).* Dialogue logs from completed sessions are annotated for the three state axes ($x_1$: connection intensity, $x_2$: emotional temperature, $x_3$: self-disclosure depth) on a Likert scale. Inter-annotator reliability (Krippendorff's $\alpha$) establishes whether the axes are consistently identifiable from transcripts. If $\alpha \geq 0.6$, an automated estimator is trained from the annotated data using turn-level features (sentiment scores, pronoun usage, self-referential statement ratio). The estimator's accuracy is benchmarked against human annotation. If $\alpha < 0.6$, the axes require redefinition — this is a legitimate failure mode of the framework as instantiated.

*Stage 2 (Surface Competition).* Sessions are run under systematically varied weight configurations ($w_1/w_2$ ratios), implemented as modifications to the character's system prompt. The prediction is directional: when $w_2 > w_1$ (user tracking dominates over character coherence), the character should shift toward matching user emotional states even at the cost of personality consistency; when $w_1 > w_2$, the character should maintain personality at the cost of reduced emotional responsiveness. The Stage 1 estimator measures the actual state trajectory. Agreement between predicted and observed directions constitutes a positive result; absence of directional dependence on $w$ constitutes a negative result.

*Stage 3 (Degeneracy Detection).* Long-duration sessions are analyzed for evaluative degeneracy. At each turn, the three surface gradients $\nabla V_i$ are computed from the quadratic functional forms and the estimated state, and the Jacobian rank is monitored. The prediction is that rank reduction among unsatisfied surfaces precedes observable degradation in response quality (measured by human evaluation of naturalness, diversity, and appropriateness). A Granger causality test on the time series of rank and quality establishes whether the diagnostic has predictive value. If rank reduction and quality degradation are uncorrelated, the degeneracy criterion fails as a practical diagnostic.

This protocol is designed so that each stage can fail independently, and each failure is informative: Stage 1 failure means the state axes are ill-defined; Stage 2 failure means the surface decomposition lacks predictive power; Stage 3 failure means the rank diagnostic is theoretically interesting but practically useless.

### 8.4 Additional Open Questions

1. **Potential function generation.** Where does $V(\mathbf{x})$ come from developmentally? CSLM currently takes the landscape as given. A generative theory of landscape formation (through experience, learning, biological development) is a separate research program.

2. **Energy supply model.** The energy injection term $\mathbf{E}$ is taken as exogenous. A model of energy sources, depletion, and recovery would enable predictions about fatigue, burnout, and recovery dynamics.

3. **Noise specification.** The $1/f$ noise hypothesis (§6.3) is a conjecture. Specifying the noise term $\mathbf{N}$ (its distribution, correlation structure, and dependence on state) is critical for quantitative predictions.

4. **Multi-agent extension.** When multiple cognitive agents share or interact through a landscape, how do their individual dynamics compose?

5. **Connection to Report Integrity Protocol (RIP).** The RIP framework (developed in parallel) applies the same multi-surface structure to preserving integrity in internal-state reports. The shared dynamical skeleton suggests a deeper unity that has not been fully formalized.

### 8.5 Derived Predictions (Untested)

If the CSLM concept mappings (§3.3) are more than re-descriptions — if they capture genuine structural features of cognitive dynamics — then they should generate predictions distinguishable from those of alternative frameworks. The following predictions are derived from the mappings and would be *false* if the corresponding mapping is incorrect:

**Prediction 1 (from Meaning = $\nabla V$).** If meaning is a gradient rather than a content property, then interventions that preserve semantic content but flatten the gradient (e.g., reducing felt urgency or stakes while keeping information constant) should diminish the subject's sense of meaningfulness. Conversely, increasing gradient steepness (e.g., introducing time pressure or consequence asymmetry) on semantically unchanged material should increase felt meaningfulness. The distinguishing feature: meaning tracks gradient magnitude, not information content.

**Prediction 2 (from Suffering = Instability without Recovery Path).** Subjective suffering should correlate more strongly with the *absence of reachable low-cost basins* than with the magnitude of instability itself. A highly unstable state with visible recovery paths (e.g., a difficult but solvable problem) should produce less suffering than a mildly unstable state with no visible exits (e.g., a low-grade but inescapable social trap). The distinguishing feature: suffering is not about how much things fluctuate, but about whether the fluctuation has somewhere to go.

**Prediction 3 (from Freedom = Navigable Landscape).** Perceived freedom should correlate more strongly with *transition connectivity* (the number and accessibility of inter-basin paths) than with the *number of available options*. Adding options that are unreachable (high energy barriers) should not increase felt freedom; removing options while improving transition paths should increase it. The distinguishing feature: freedom is about landscape topology, not option count.

**Status.** These predictions are untested. They are offered as concrete, falsifiable implications of the framework to guide future empirical work. Each prediction specifies a variable (gradient magnitude, reachable basin availability, transition connectivity) that CSLM identifies as primary and an alternative variable (information content, fluctuation magnitude, option count) that would be primary under other accounts.

---

## 9. Conclusion

This paper presents the Cognitive Stability Landscape Model (CSLM), a dynamical framework that treats cognitive states as positions on a stability landscape governed by gradient descent, noise, and energy injection. The framework defines ten core cognitive concepts (meaning, suffering, freedom, etc.) as dynamical properties of the landscape, and extends the single-surface model to a multi-surface system with Jacobian representation and dynamic basins.

The publication of Tuci et al. (2026), which mathematically proves that SGD converges to fractal attractors at the Edge of Stability, exhibits structural resonance with CSLM's framework — both arrive at stability landscapes with basin structure, critical boundaries, and dimensional collapse from different starting points and for different domains. This convergence does not validate CSLM's cognitive-philosophical claims, but it suggests that the class of dynamical structures CSLM formalizes has broader mathematical relevance than a single-domain vocabulary.

CSLM is offered as a working paper presenting the framework, its formal definitions, and connections to recent mathematical results. The core framework was formalized in February–March 2026; timestamped source documents are available in the project repository. The transition from framework to formal theory — with proofs, quantitative predictions, and empirical validation — is the agenda for future work.

---

## References

- Cohen, J., Kaur, S., Li, Y., Kolter, J. Z., & Talwalkar, A. (2021). Gradient descent on neural networks typically occurs at the edge of stability. *ICLR 2021*.
- Friston, K. (2010). The free-energy principle: a unified brain theory? *Nature Reviews Neuroscience*, 11(2), 127–138.
- Hopfield, J. J. (1982). Neural networks and physical systems with emergent collective computational abilities. *PNAS*, 79(8), 2554–2558.
- Marshall, J. B. (1999). Metacat: A self-watching cognitive architecture for analogy-making. *Proceedings of the 21st Annual Conference of the Cognitive Science Society*.
- Microsoft Research. (2026). Online Experiential Learning. arXiv:2603.16856.
- Ritz, H., Nassar, M. R., Frank, M. J., & Shenhav, A. (2022). Cognitive Control as a Multivariate Optimization Problem. *Journal of Cognitive Neuroscience*, 34(4), 569–591. arXiv:2110.00668.
- Sofroniew, N., Kauvar, I., Saunders, W., Chen, R., et al. (2026). Emotion Concepts and their Function in a Large Language Model. arXiv:2604.07729. Anthropic.
- Tuci, M., Korkmaz, C., Şimşekli, U., & Birdal, T. (2026). Generalization at the Edge of Stability. arXiv:2604.19740.
- Yue, Y., et al. (2025). Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? arXiv:2504.13837. *NeurIPS 2025 Oral*.
- Zhao, M., et al. (2026). The Finetuner's Fallacy. arXiv:2603.16177. DatologyAI.

---

## Appendix A: Notation Summary

| Symbol | Meaning |
|--------|---------|
| $\mathbf{x} \in \mathbb{R}^n$ | Cognitive state vector |
| $V(\mathbf{x})$ | Stability landscape (potential function) |
| $\nabla V(\mathbf{x})$ | Stability gradient |
| $\mathbf{N}$ | Stochastic noise term |
| $\mathbf{E}$ | External energy injection |
| $V_i(\mathbf{x})$ | $i$-th duty-separated potential surface |
| $\mathbf{w}(t)$ | Surface weight vector |
| $\mathbf{J}$ | Jacobian matrix, $J_{ij} = \partial V_i / \partial x_j$ |
| $G$ | Local metric, $G = \mathbf{J}^\top \mathbf{J}$ |

---

*This working paper is released under CC BY-SA 4.0. Source documents with timestamps are preserved in the author's personal workspace and are available for verification upon request.*
