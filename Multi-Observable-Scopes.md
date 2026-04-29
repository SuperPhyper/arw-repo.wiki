# Multi-Observable Scopes

When a scope includes multiple observables Π = {π₁, π₂, ..., π_k}, the regime analysis must be consistent across all of them. This page describes the multi-observable ε framework, the agreement diagnostic, and the formal structure of the admissible resolution region in ℝᵏ.

---

## Why Multiple Observables?

A single observable projects the system's full state space onto one dimension. Different observables are sensitive to different aspects of system behavior. Using multiple observables within a single scope:

- **Corroborates** partition boundaries: if two independent observables find θ* at the same BC value, the boundary is more robustly established
- **Separates** failure modes: an observable that fails F0 in a region can be replaced while the scope remains intact
- **Detects** observable-dependent artifacts: if two observables find different N*, one of them is likely reflecting an observable-level feature rather than a system-level regime

A scope is only as strong as its weakest observable. An insufficient observable (F1) does not falsify the scope — it is replaced. A collectively failing scope (F3 — no plateau for any observable) does indicate a fundamental problem with the scope definition.

---

## Per-Observable Sufficiency

Each observable π_i in Π is independently assessed for sufficiency:

1. **Substrate check (A0–A6):** Does π_i have a valid substrate across X_B? Determines R(π_i) and Z(π_i).
2. **Cover stability:** Is the admissible resolution regime I_εᵢ non-empty? Does the stability mask show manageable Z_cover(π_i, ε)?
3. **ε-sweep:** Does the N_i(ε) curve have a stable plateau? What is N*_i and I_εᵢ?

Observables are marked `sufficient` or `insufficient` in the ScopeSpec `observable_sufficiency` block.

---

## The ε-Agreement Problem

Different observables may have different admissible resolution regimes I_ε₁, I_ε₂, ... that do not fully overlap. A single shared ε may not lie in all of them simultaneously.

**Empirical finding (CASE-0002/0003):** var_rel and lambda_proxy agree on the regime count N* for only ~30% of ε values in the sweep range. lambda_proxy is F0 by substrate (structurally insufficient), which explains the disagreement. After excluding lambda_proxy, var_rel and any other sufficient observable agree well.

**Multi-observable agreement rate:** The fraction of ε values in the union of all I_εᵢ where all sufficient observables agree on N*. A high agreement rate confirms the partition is observable-independent within the scope.

---

## The Admissible ε-Region in ℝᵏ

For k observables with individual admissible intervals I_ε₁, ..., I_εₖ, the joint admissible region is the set of resolution vectors (ε₁, ..., εₖ) ∈ ℝᵏ for which *all* covers are simultaneously non-trivial and Δ-stable.

**Decoupled case (current ARW practice):** If each observable's admissible interval is independent of the others, the joint admissible region is a box:

$$\mathcal{R}_\varepsilon = I_{\varepsilon_1} \times I_{\varepsilon_2} \times \cdots \times I_{\varepsilon_k}$$

The box is the correct structure when the observables' sensitivities to perturbations are independent.

**Correlated case (general):** When increasing ε₁ requires decreasing ε₂ to maintain joint cover stability (e.g., because the observables have correlated sensitivity profiles), the admissible region is a non-box shape in ℝᵏ. The boundary of this region defines cross-observable ε constraints.

**Current practice:** ARW currently uses the box approximation. Cross-observable ε constraints are an open research question (see Q-NEW-COVER-2 in `docs/notes/open_questions.md`).

---

## Choosing a Shared Working ε

When running the multi-observable pipeline, the working ε should lie in the intersection of all sufficient observables' plateaus:

$$\varepsilon_{\text{working}} \in \bigcap_{i : \pi_i \text{ sufficient}} I_{\varepsilon_i}$$

If the intersection is empty (no single ε satisfies all sufficient observables simultaneously), the scope's Δ or B must be reconsidered.

In practice, the pipeline module `epsilon_multi_observable.py` computes the agreement rate across all observables and identifies the consensus ε-interval.

---

## ScopeSpec for Multi-Observable Cases

```yaml
Pi:
  - observable_key: r_ss
    primary: true
    sufficiency: sufficient
    epsilon_plateau: [0.06, 0.12]
    
  - observable_key: lambda_proxy
    primary: false
    sufficiency: insufficient
    epsilon_plateau: null
    
  - observable_key: var_rel
    primary: false
    sufficiency: sufficient
    epsilon_plateau: [0.08, 0.15]

epsilon: 0.09
epsilon_choice_note: "In intersection of r_ss [0.06, 0.12] and var_rel [0.08, 0.15] plateaus."

observable_sufficiency:
  r_ss: sufficient
  lambda_proxy: insufficient
  var_rel: sufficient
```

---

## Further Reading

- [Observable Information](Observable-Information) — formal precondition for each observable
- [Falsification Schema](Falsification-Schema) — F1 (insufficient observable), F3 (collective failure)
- [Regime Partition](Regime-Partition) — multi-observable partition protocol
