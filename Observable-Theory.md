# Observable Theory

An observable is not simply a measurement — it is a formal commitment to a description of system states. Before an observable can be used in a scope, it must satisfy a hierarchy of structural preconditions. This page defines those preconditions, the regions where they hold and where they fail, and the diagnostic tools for assessing observable validity.

---

## The Pre-Scopal Substrate

The *pre-scopal substrate* is the ordered set of structural assumptions A0–A6 that must hold for an observable π to be computable, convergent, and interpretable. These conditions are logically prior to the scope tuple — they must be satisfied before ε, Δ, and B are even considered.

| Level | Assumption | What it requires |
|---|---|---|
| A0 | State space and dynamics | X is well-defined; the system's governing equations are integrable |
| A1 | Computability | π is computable from system states x ∈ X |
| A2 | Convergence | π converges: limits (time averages, ensemble averages) are finite and exist |
| A3 | Well-definedness | π(x) is finite and well-defined everywhere in X_B — no divergences or discontinuities |
| A4 | Finite variance | π has finite measurement variance in X_B |
| A5 | Stationarity | The system reaches a reproducible stationary regime from which π is computed |
| A6 | Observable-specific conditions | Conditions particular to the observable's functional form (e.g., finite integration time for time-average observables, small initial perturbation for Lyapunov-type observables) |

A failure at any level in a region of X_B is called an **F0 failure**. It means the observable is not usable in that region — not because of a poor ε choice, but because the observable's own mathematical foundations break down.

**Substrate analysis** is the process of checking A0–A6 for a candidate observable before committing it to a scope. This analysis determines the observable range and exclusion zone.

---

## Observable Range R(π)

**R(π)** is the region of X_B where all substrate assumptions A0–A6 are satisfied. Within R(π), the observable produces structurally valid values that can be used for regime analysis.

R(π) is determined by the observable's functional form and the system's dynamics. It is a property of the (system, observable) pair, independent of ε or Δ.

**Example — r_ss (Kuramoto order parameter):** R(r_ss) covers the incoherent and synchronized regimes. It excludes the neighborhood of the phase transition κ ≈ κ_c, where convergence (A2), finite variance (A4), and stationarity (A5) all fail due to critical fluctuations.

**Example — var_rel (relative variance):** R(var_rel) is broad — relative variance converges well across most parameter regimes. Its exclusion zone is narrower than r_ss for the double pendulum, confined to the immediate neighborhood of the separatrix.

---

## Exclusion Zone Z(π)

**Z(π)** is the complement of R(π) within X_B: the region where at least one substrate assumption fails. Observable values computed in Z(π) are structurally unreliable and must not be used for regime assignment.

$$Z(\pi) = X_B \setminus R(\pi)$$

Z(π) is not a "bad measurement" region — it is a region where the observable's formal preconditions are violated. No ε choice, no Δ restriction, and no post-processing can recover valid information from Z(π).

**Key consequence for partition analysis:** Partition boundaries that fall within Z(π) are artifacts of the observable's failure, not reflections of the system's regime structure. The partition threshold θ* must be checked against Z(π) before being interpreted physically.

**Example — CASE-0001:** The partition threshold θ* ≈ 1.475 lies within Z(r_ss) at the Kuramoto transition. This is a *scope transition* — a feature of the observable's collapse — not a physical regime boundary. See [Active Cases](Active-Cases).

---

## Z_shared — The Universal Exclusion Zone

Some exclusion conditions apply to *all* class-E observables (observables based on time averages or ensemble statistics) simultaneously, regardless of which one is chosen. These conditions define Z_shared:

- **Ergodicity failure:** the system does not explore all of phase space within the measurement time
- **Non-unique stationary distribution μ_stat:** multiple stable states coexist
- **Critical slowing down:** relaxation time diverges, making finite-time averages unreliable

Z_shared is a property of the *system*, not of a specific observable. It cannot be resolved by choosing a different class-E observable. Using a non-class-E observable (e.g., a Lyapunov exponent, a topological invariant) is the only option for characterizing behavior in Z_shared.

For any class-E observable π: Z(π) ⊆ Z_shared.

---

## Perturbation Spread σ_Δ(x) and Its Relationship to Z(π)

The perturbation spread σ_Δ(x) = sup_{δ∈Δ} |O(x+δ) − O(x)| (see [Cover Stability](Cover-Stability)) is the empirical counterpart of the substrate analysis:

- **Within R(π):** σ_Δ(x) reflects the local observable sensitivity to perturbations. In stable regime interiors, σ_Δ is small relative to ε. Near Z(π), σ_Δ grows.
- **Within Z(π):** σ_Δ(x) is large for any ε ∈ I_ε — the substrate failure causes the observable to shift dramatically under any admissible perturbation.

The substrate analysis explains the *mechanism* of failure; σ_Δ quantifies its *severity*. Both are needed for a complete picture:

| | Substrate analysis | σ_Δ analysis |
|---|---|---|
| Question | Which A0–A6 assumption fails? | How large is the observable shift under Δ? |
| Nature | Causal (structural) | Empirical (quantitative) |
| Scope | Observable-specific | Universal (applies to any observable) |
| Tool | Observable decomposition (A0–A6 inventory) | `stability_mask.py` |

---

## Observable BC Structure

Every observable has a characteristic *BC structure* — the pattern of boundary condition classes (see [BC Taxonomy](BC-Taxonomy)) whose operators are present in the observable's functional form.

The BC structure of an observable is independent of the system it is applied to. It determines:
- Which physical mechanisms the observable is sensitive to
- Which BC classes produce informative regime distinctions in this observable
- How the observable's Z(π) relates to BC-class transitions

**Notation:** The BC structure of an observable is written as a signature over the six BC operators. For example, r_ss has BC structure R³·A·D (dominated by Restriction, mediated by Aggregation and Dissipation).

**Important:** The observable's BC structure ≠ the system's BC class. r_ss is Restriction-dominated regardless of which system it is applied to. This distinction matters for transfer analysis — Φ measures observable transfer, not system transfer.

---

## Further Reading

- [Cover Stability](Cover-Stability) — σ_Δ, stability mask, and the formal criterion for cover stability
- [Falsification Schema](Falsification-Schema) — F0 and F-gradient: two distinct failure modes, both visible in the stability mask
- [Active Cases](Active-Cases) — worked examples of substrate analysis for r_ss, var_rel, lambda_proxy, PLV
