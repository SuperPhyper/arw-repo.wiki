# Scope Tuple

The scope tuple S = (B, Π, Δ, ε) is the central formal object in ARW. It defines the analytical context within which regime analysis is conducted. Every claim about regime structure — every partition, every boundary, every transfer comparison — is relative to a specific scope.

---

## Components

### B — Boundary Constraints

B specifies which states x ∈ X are *admissible* for this analysis. It selects the subdomain X_B ⊆ X that the scope covers.

In practice, B is expressed as a set of parameter constraints: e.g., κ ∈ [0, 3], σ = 1.0 (fixed). B corresponds to the sweep range and fixed parameters in a `BCManifest.yaml`.

**Why B matters:** The regime structure of a system can differ dramatically across different regions of X. B makes the domain of analysis explicit and prevents claims about one region from being misapplied to another.

---

### Π — Observable Family

Π is the set of observables used to describe system states. Each observable π ∈ Π is a function π: X_B → ℝ that maps a system state to a real-valued measurement.

An observable is not merely a measurement — it is a formal commitment to a particular description of the system. Different observables can reveal different regime structures, and not all observables are equally informative for a given scope.

**Sufficiency:** An observable π is *sufficient* for scope S if it provides stable, non-trivial information across X_B at resolution ε. Sufficiency requires:
1. The observable is within its range R(π) across X_B (see [Observable Theory](Observable-Theory))
2. The cover C_ε is non-trivial and Δ-stable (see [Cover Stability](Cover-Stability))

**Primary and secondary observables:** In a ScopeSpec, exactly one observable is designated `primary: true`. Primary observables drive the partition. Secondary observables provide corroboration or additional perspective.

---

### Δ — Admissible Perturbations

Δ is the set of perturbations δ that the scope declares admissible. Regime distinctions must hold under all δ ∈ Δ to be considered real — if a partition boundary shifts or disappears under a small perturbation in Δ, the partition is not robust.

**Formal role:** Δ enters the analysis through the perturbation spread σ_Δ(x) = sup_{δ∈Δ} |O(x+δ) − O(x)|. The cover is Δ-stable at resolution ε iff σ_Δ(x) < ε everywhere. See [Cover Stability](Cover-Stability).

**Typical perturbations:** Small changes to initial conditions, stochastic perturbations to dynamics, slight variations in fixed parameters declared within Δ.

---

### ε — Resolution Threshold

ε is the minimum observable difference that the scope treats as meaningful. Two states x, y are *ε-indistinguishable* if the connected-component structure of the ε-adjacency graph places them in the same cover element of C_ε.

**Admissible range:** Not every value of ε is valid. The admissible resolution regime requires:

$$\sup_{x \in X_B} \sigma_\Delta(x) \;\; < \;\; \varepsilon \;\; < \;\; \varepsilon^*(O, X_B)$$

- Below the lower bound: the cover is Δ-unstable — perturbations can shift states across regime boundaries.
- Above the upper bound ε*(O,X_B): the cover is trivial — all states merge into a single component, no regime structure.

The working ε is chosen within this interval, typically at the center of the empirical ε-plateau. See [Regime Partition](Regime-Partition).

---

## Scope Validity

A scope S is *valid* for observable π ∈ Π iff observable information exists for (X_B, π, Δ, ε) — that is, the cover C_ε is both non-trivial and Δ-stable at the working ε. This is the precondition that the scope is asking a well-posed question.

**Layer of analysis:** Scope validity is established after the pre-scopal substrate has been verified (see [Observable Theory](Observable-Theory)) and before the regime partition is computed (see [Regime Partition](Regime-Partition)). See [Observable Information](Observable-Information) for the formal treatment.

---

## The Scope Tuple vs. (X, O, Δ, ε)

Formal treatments of observable information (e.g., information-theoretic analyses) use the tuple (X, O, Δ, ε), where X is taken as given and O is a single observable. ARW's S = (B, Π, Δ, ε) extends this in two ways:

1. **B makes the domain explicit and modifiable.** Rather than assuming X is given, B is a design decision — the analyst chooses which region of parameter space to study. All results from single-observable analyses apply within X_B by substituting X → X_B.

2. **Π allows multiple observables.** A scope can be evaluated against several observables simultaneously, enabling consistency checks and multi-observable regime detection. See [Multi-Observable Scopes](Multi-Observable-Scopes).

---

## ScopeSpec.yaml

Every case in the repository defines its scope formally in a `ScopeSpec.yaml`:

```yaml
B:
  kappa: [0.0, 3.0]
  sigma: 1.0   # fixed

Pi:
  - observable_key: r_ss
    primary: true
  - observable_key: lambda_proxy
    primary: false

Delta:
  type: initial_condition
  norm_bound: 0.05   # perturbation radius r

epsilon: 0.09
epsilon_choice_note: "Center of stable plateau [0.06, 0.12] in N(ε) curve."

observable_sufficiency:
  r_ss: sufficient
  lambda_proxy: insufficient

falsification:
  - id: F0
    location: "kappa ≈ 1.475"
    severity: observable_replacement
    note: "r_ss violates A2, A4, A5 at the phase transition. Z(r_ss) = {kappa ≈ kappa_c}."
```

See [Case Anatomy](Case-Anatomy) for the full ScopeSpec schema.
