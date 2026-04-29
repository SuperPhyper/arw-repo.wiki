# Cover Stability

Cover stability is the formal criterion for when an observable provides valid descriptive information at a given resolution. It is the mathematical foundation underlying the ARW ε-sweep and regime partition. This page defines the core objects and results.

---

## The ε-Adjacency Graph G_ε(O)

Given parameter space X, observable O: X → ℝ, and resolution ε > 0, the *ε-adjacency graph* G_ε(O) is the graph with:

- **Nodes:** all points x ∈ X
- **Edges:** (x, y) ∈ G_ε(O) iff |O(x) − O(y)| ≤ ε

Two points are adjacent iff their observable values are within ε of each other.

---

## The Observable Cover C_ε

The *observable cover* C_ε is the set of **connected components** of G_ε(O).

Two points x, y belong to the same cover element C ∈ C_ε iff they are *path-connected* in G_ε(O): there exists a chain x = z₀, z₁, ..., z_n = y with |O(z_i) − O(z_{i+1})| ≤ ε for every step.

**Properties:**
- C_ε partitions X into disjoint, exhaustive components
- Component membership is transitive by construction
- Each component is a maximal set of mutually path-connected points

**Non-triviality:** C_ε is *non-trivial* if |C_ε| > 1. A trivial cover (single component) means all points are mutually reachable at resolution ε — no regime structure exists at this resolution.

**Relationship to the ARW regime partition:** The connected components of C_ε are the regime candidates. When the ε-sweep finds N* regimes in the stable plateau, C_ε has exactly N* components at the working ε.

---

## Perturbation Spread σ_Δ(x)

The *perturbation spread* at point x is:

$$\sigma_\Delta(x) := \sup_{\delta \in \Delta} |O(x + \delta) - O(x)|$$

This is the worst-case shift in observable value at x under any admissible perturbation δ ∈ Δ.

**Roles:**

1. **Pointwise stability:** The description at x is stable iff σ_Δ(x) < ε. If σ_Δ(x) ≥ ε, a perturbation can shift the observable far enough to cross a regime boundary.

2. **Cover-element stability:** A cover element C ∈ C_ε is *Δ-stable* iff sup_{x∈C} σ_Δ(x) < ε. Every member of C stays within the same ε-band under all admissible perturbations.

3. **Binary stability mask:** The set {x ∈ X_B : σ_Δ(x) < ε} is the stable region. Its complement is the instability region — where descriptions cannot be trusted at resolution ε.

4. **Lower bound on ε:** The cover is globally stable only when ε > sup_x σ_Δ(x).

**Computation:** σ_Δ(x) requires evaluating O at finitely perturbed states x + δ for each δ in a finite sample from Δ. The pipeline module `stability_mask.py` computes σ_Δ and the binary mask. The gradient proxy |∂O/∂κ|·r (computed by `epsilon_kappa_map.py`) is the leading-order Lipschitz upper bound on σ_Δ — see Corollary 1 below.

---

## The Admissible Resolution Regime

The *admissible resolution regime* for (X, O, Δ) is the open interval:

$$\sup_{x \in X} \sigma_\Delta(x) \;\;<\;\; \varepsilon \;\;<\;\; \varepsilon^*(O, X)$$

**Lower bound — sup_x σ_Δ(x):** ε must exceed the worst-case perturbation spread globally, otherwise at least one point is destabilized by Δ.

**Upper bound — ε*(O,X):** ε must remain below the *cover-collapse threshold*, the smallest ε at which C_ε becomes trivial (all points merge into a single component). ε*(O,X) is topology-dependent: for connected-interval O(X), ε*(O,X) = ½·span(O); for fragmented or multi-modal O(X), ε*(O,X) equals the largest gap in O(X).

**Non-emptiness condition:** The admissible regime is non-empty iff sup_x σ_Δ(x) < ε*(O,X). If this fails, no ε exists for which the cover is simultaneously non-trivial and Δ-stable — the observable cannot support a valid scope at this (X, Δ) combination.

**Relationship to I_ε:** The ARW admissible ε-interval I_ε is exactly the admissible resolution regime. The stable plateau in the N(ε) curve is the empirical signature of this interval.

---

## Corollary 1: The Lipschitz Bound

If O is Lipschitz continuous with constant L > 0, and Δ is norm-bounded by r (‖δ‖ ≤ r for all δ ∈ Δ), then:

$$\sigma_\Delta(x) \leq L \cdot r \qquad \text{for all } x \in X$$

**Sufficient condition for global stability:** L·r < ε guarantees the cover is globally Δ-stable.

**For locally Lipschitz O:** The local Lipschitz constant equals the local gradient magnitude: L(x) = |∇O(x)|. Therefore:

$$\sigma_\Delta(x) \;\leq\; |\nabla O(x)| \cdot r$$

This is the leading-order upper bound. The gradient proxy computed by `epsilon_kappa_map.py` is precisely this bound applied pointwise.

**Why stability fails at dynamical transitions:** The Lipschitz constant L diverges at phase transitions (e.g., the Kuramoto synchronization threshold κ_c, the pendulum separatrix E_sep = 2ω₀²). For any finite r > 0, L·r eventually exceeds ε near the transition. This is the first-principles explanation for Z(π) and Z_shared: no finite perturbation class Δ can stabilize the cover at a dynamical transition.

**Bound tightness:** Corollary 1 is an upper bound. For observables with high local curvature, or for perturbations not aligned with the gradient direction, the actual σ_Δ(x) may be much smaller than L·r. The `stability_mask.py` module computes both σ_Δ (exact) and L·r (bound) and reports the tightness ratio.

---

## Descriptive Crossover

A *descriptive crossover* is a region of X_B where:
- O is within R(π): all pre-scopal substrate assumptions A0–A6 hold
- σ_Δ(x) ≥ ε: the cover is unstable due to high |∇O|·r

This is a failure mode distinct from both F0 (substrate failure) and Z_shared (ergodicity failure). The observable is structurally correct everywhere, but locally too sensitive to perturbations to support a stable description at resolution ε.

**Formal definition:** Z_cover(π, ε) := {x ∈ X_B : σ_Δ(x) ≥ ε} ∩ R(π). A descriptive crossover occurs wherever Z_cover is non-empty.

**ε-dependence:** Z_cover is ε-dependent. Increasing ε shrinks Z_cover (at the cost of a coarser partition). Z(π) is not ε-dependent — it cannot be resolved by any ε choice.

**Canonical example:** The conservative pendulum with observable ω(E,ω₀) shows a secondary instability ridge at E ≈ ω₀² (anharmonic crossover). At this energy, ω is well-defined and within R(ω), but ∂ω/∂E is large enough that σ_Δ ≈ 0.36 >> ε = 0.05. This is a descriptive crossover. The primary separatrix ridge at E_sep = 2ω₀² is a Z(ω)/F0 failure — ω is undefined there.

**Diagnostic:** Both Z(π) and Z_cover produce an unstable stability mask. Distinguishing them requires substrate analysis: if all A0–A6 assumptions hold, it is a descriptive crossover; if any fail, it is F0.

For the full classification workflow, see [Falsification Schema](Falsification-Schema).

---

## Stability Mask in Practice

The pipeline module `stability_mask.py` computes the stability mask for a given (observable, ε, Δ):

```
Input:  BC grid, observable function, perturbation class Δ, ε
Output: σ_Δ field, binary mask, unstable fraction, Lipschitz bound comparison
```

The mask should be computed after `epsilon_sweep.py` and before `extract_partition.py`. Grid points in the instability region should be flagged and excluded from the partition computation to prevent stability failures from contaminating the partition result.

---

## Summary

| Object | Definition | Role |
|---|---|---|
| G_ε(O) | ε-adjacency graph | Encodes which states are ε-close in observable space |
| C_ε | Connected components of G_ε(O) | The observable cover — regime candidates |
| σ_Δ(x) | sup_{δ∈Δ} \|O(x+δ)−O(x)\| | Worst-case perturbation shift — stability diagnostic |
| ε*(O,X) | Smallest ε at which \|C_ε\| = 1 | Upper bound on admissible ε |
| Admissible regime | sup σ_Δ < ε < ε* | The interval where observable information exists |
| Corollary 1 | σ_Δ(x) ≤ L·r | Lipschitz upper bound; justifies gradient proxy |
| Z_cover(π,ε) | {x : σ_Δ(x) ≥ ε} ∩ R(π) | Descriptive crossover region |
