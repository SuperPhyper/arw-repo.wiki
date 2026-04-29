# BC Taxonomy

The BC (Boundary Condition) taxonomy classifies the structural role that BC parameters play in a system's dynamics. The classification is based on the *operator signatures* present in the system's governing equations — not on the parameter values or the observable chosen.

---

## Why Classify BCs?

Not all parameters that vary across a BC sweep play the same structural role. A coupling strength, a forcing frequency, and a dissipation coefficient all affect a system's behavior, but they do so through fundamentally different dynamical mechanisms. The BC taxonomy makes these structural differences explicit, enabling:

- Principled observable selection (different BC classes call for different observable types)
- Prediction of partition structures before simulation (*signature-first* approach)
- Systematic comparison of regime structures across different systems (transfer analysis)

---

## The Six BC Classes

| Class | Symbol | Core mechanism | Typical parameter types |
|---|---|---|---|
| **Coupling** | C | Interaction strength between system components | κ (Kuramoto), K (Stuart-Landau), coupling constant |
| **Restriction** | R | Constraint on accessible state space or energy | E (pendulum energy), amplitude limits |
| **Dissipation** | D | Energy loss from the system | γ (damping), viscosity, friction |
| **Forcing** | F | External energy input or driving | Ω (forcing frequency), forcing amplitude |
| **Aggregation** | A | Statistical aggregation of individual behaviors | σ (frequency spread in Kuramoto), population variance |
| **Symmetry Breaking** | S | Breaking of a structural symmetry | μ (pitchfork bifurcation parameter) |

---

## Operator Signatures

Each BC class is associated with a characteristic operator pattern in the system's governing equations. Identifying these patterns is the basis of the *signature-first* approach to case analysis.

| Class | Primitive operators present |
|---|---|
| Coupling | ∘ (composition), ⊗ (tensor product of state spaces) |
| Restriction | π (projection onto subspace) |
| Dissipation | × (contraction / negative definite operator) |
| Forcing | E[·|G] (conditional expectation / external input) |
| Aggregation | E[·|G] applied over a population |
| Symmetry Breaking | Symmetry-breaking perturbation of an otherwise equivariant operator |

The *BC structure* of an observable (see [Observable Theory](Observable-Theory)) is the pattern of operators that appear in the observable's functional form, which may differ from the system's BC class.

---

## Signature-First Approach

In the signature-first approach, BC class inference precedes simulation. The workflow:

1. **Identify state spaces** — what are the system's degrees of freedom?
2. **Identify primitive operators** — which of ∘, ×, π, ⊗, E[·|G] appear in the governing equations?
3. **Derive BC signatures** — which operators are parameterized by the sweep parameter?
4. **Assign BC class** — which class best describes the structural role of the parameter?
5. **Predict expected partition** — based on the BC class, what regime structure is expected?
6. **Select observables** — which observable types are appropriate for this BC class?

This analysis is documented in a `ScopeSpec_signature_first.md` file before the pipeline is run. It serves as a pre-registered prediction that can be compared against simulation results.

---

## Observable Selection by BC Class

Different BC classes tend to produce different observable requirements:

| BC class | Observable properties to look for |
|---|---|
| Coupling | Synchronization indices, order parameters (e.g., r_ss); sensitive to collective behavior onset |
| Restriction | Energy-based observables, frequency content; Z(π) typically at the energy constraint boundary |
| Dissipation | Amplitude decay observables, variance measures; sensitive to amplitude collapse |
| Forcing | Phase-locking measures, resonance observables |
| Aggregation | Population statistics, variance measures (e.g., var_rel) |
| Symmetry Breaking | Order parameters sensitive to symmetry (e.g., PLV for phase-locking asymmetry) |

---

## Active Case Coverage

| Case | System | BC class | Sweep parameter |
|---|---|---|---|
| CASE-0001 | Kuramoto | Coupling | κ ∈ [0, 3] |
| CASE-0002 | Multi-Link Pendulum | Coupling | κ ∈ [0, 10] |
| CASE-0003 | Double Pendulum | Restriction | E ∈ [0.5, 30 J] |
| CASE-0004 | Coupled Stuart-Landau | Coupling | K ∈ [0.01, 0.12] |
| CASE-0005 | Multi-Pendulum + damping | Dissipation | γ (pending) |
| CASE-0006 | Multi-Pendulum + forcing | Forcing | Ω (pending) |
| CASE-0007 | SIR epidemic model | Aggregation | β (pending) |
| CASE-0008 | Pitchfork normal form | Symmetry Breaking | μ (pending) |
| CASE-0009 | Stochastic Kuramoto | Coupling + Noise | σ (pending) |
| CASE-0010 | German School System | Coupling + Restriction + Forcing + Dissipation | multiple (pending) |

All six BC classes have at least one planned case. CASE-0010 is the first multi-BC-class case.

---

## Further Reading

- [Transfer Analysis](Transfer-Analysis) — how BC class affects transfer admissibility
- [Active Cases](Active-Cases) — full case status table
- `docs/bc_taxonomy/boundary_condition_classes.md` — formal BC class definitions
- `docs/bc_taxonomy/transfer_distortion_metrics.md` — Φ and transfer metrics
