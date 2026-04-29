# Observable Information

Observable information is the formal precondition for regime analysis. It answers the question that ARW's scope machinery presupposes has been answered: *when does a system state description exist at all?*

---

## Definition

*Observable information* exists for a tuple (X, O, Δ, ε) if and only if:

1. The observable cover C_ε is **non-trivial**: |C_ε| > 1 (at least two distinct components exist), AND
2. Every cover element C ∈ C_ε is **Δ-stable**: sup_{x∈C} σ_Δ(x) < ε (no perturbation in Δ can move a point across a cover boundary)

When both conditions hold, there exists a stable, non-trivial partition of the state space at resolution ε. The system has distinct, robust observable states that can be distinguished by O at this resolution.

See [Cover Stability](Cover-Stability) for the formal definitions of C_ε, σ_Δ(x), and Δ-stability.

---

## Why This Is the Right Precondition

Classical information-theoretic measures — Shannon entropy, mutual information, channel capacity — all presuppose that a stable descriptive alphabet exists: a set of distinguishable outcomes with stable, well-defined probabilities. Observable information is that precondition made formal.

Without non-triviality, there are no distinct outcomes — all states are observationally equivalent. Without Δ-stability, the outcomes are not robust — a small perturbation can change the assignment of a state from one regime to another. Either failure means the "information" computed from O at this ε is formally meaningless.

Observable information must be established before:
- Shannon entropy or mutual information is computed
- An ARW partition is interpreted physically
- Transfer analysis (Φ) is applied

---

## Relationship to the ARW Scope

Observable information existing for (X_B, π, Δ, ε) is what it means for the scope S = (B, {π}, Δ, ε) to be valid for observable π.

The ARW admissible ε-interval I_ε is the set of all ε for which observable information exists:

$$I_\varepsilon = \big\{\varepsilon > 0 : \text{observable information exists for } (X_B, \pi, \Delta, \varepsilon)\big\}$$

Equivalently:

$$I_\varepsilon = \big\{\varepsilon : \sup_x \sigma_\Delta(x) < \varepsilon < \varepsilon^*(O, X_B)\big\}$$

The empirical ε-plateau (the stable interval N* in the N(ε) curve from the ε-sweep) is the empirical detection of I_ε. The plateau is not a heuristic — it is the signature of the interval where observable information is present.

---

## The Precondition Hierarchy

Observable information sits at the junction of two prior checks, forming a three-level precondition hierarchy:

```
Level 1 — Pre-scopal substrate (A0–A6)
   "Is the observable structurally computable and well-defined?"
   → Observable Theory / substrate analysis
   → Determines R(π) and Z(π)
   → Must pass before cover stability can be evaluated

Level 2 — Observable information
   "Does a non-trivial, stable cover exist?"
   → Cover Stability / stability mask
   → Determines I_ε and the working ε
   → Must hold before the partition is computed

Level 3 — Regime partition
   "What is the regime structure?"
   → Regime Partition / ε-sweep
   → Computes N*, θ*, partition result
   → Only meaningful when Levels 1 and 2 are satisfied
```

A failure at Level 1 (F0 — substrate failure) means observable information cannot exist regardless of ε. A failure at Level 2 (F1, F-gradient) means it does not hold at the chosen ε but may hold at a different ε or with a different Δ.

---

## Relationship to Topological Data Analysis

The observable cover C_ε is related to the Čech complex construction in topological data analysis. As ε varies, cover elements merge (topological events: component births and deaths). The sequence of these events forms a *persistence diagram*.

Observable information exists for ε values where no topological event occurs — the flat region of the persistence diagram where |C_ε| is constant. This is the interval I_ε.

The ARW [Cover Height](Cover-Height) construction approximates the integrated persistence signal: it accumulates cover-element membership weights across all ε values, producing a height function h(x) that reflects how persistently each point is embedded in a large, stable component.

The formal equivalence between ARW cover height and standard persistence diagrams remains an open research question (see Q-NEW-COVER-1 in `docs/notes/open_questions.md`).

---

## Implications for Scope Design

When choosing an observable for a new scope:

1. **Verify substrate (A0–A6)** across X_B. Determine R(π) and Z(π). An observable that fails substrate in a large fraction of X_B is not suitable.

2. **Compute the stability mask** (σ_Δ field). Check that the admissible resolution regime is non-empty: sup σ_Δ < ε*(O,X_B). If not, the (observable, Δ) pair cannot support a valid scope at any ε.

3. **Check for descriptive crossovers** within R(π). A large Z_cover(π,ε) at the planned working ε suggests either a need for larger ε or an observable with smaller Lipschitz constant in the affected region.

4. **Run the ε-sweep**. The plateau structure confirms observable information empirically and locates I_ε.
