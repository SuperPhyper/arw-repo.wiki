# Regime Partition

The regime partition is the core output of an ARW scope analysis. It assigns each point in the BC sweep to a regime and locates the transition boundary between regimes.

---

## What Is a Regime?

A *regime* is a connected component of the observable cover C_ε at the working resolution ε. All states within a regime are mutually observable-indistinguishable (path-connected in the ε-adjacency graph G_ε(O)), and the component is Δ-stable — no admissible perturbation can move a state from one regime component to another.

Regimes are:
- **Observable-relative:** defined with respect to a specific observable π and resolution ε. A system can have different regime structures under different observables.
- **Resolution-relative:** the number and shape of regimes depend on ε. The admissible resolution regime I_ε is the interval of ε values where the regime count N* is stable.
- **Perturbation-robust:** regime assignments are guaranteed to be stable under all δ ∈ Δ, not just infinitesimal perturbations.

---

## The ε-Sweep Protocol

The ε-sweep is the empirical procedure for identifying the regime structure of a scope:

**Step 1 — Sweep.** Simulate the system at N points across the BC parameter range. Record the observable value O(b_i) at each grid point b_i.

**Step 2 — Sweep ε.** For each ε in a log-spaced range [ε_min, ε_max] (typically 100–300 values spanning 3–4 decades):
- Build the ε-adjacency graph G_ε(O) on the N grid points
- Count the number of connected components N(ε) = |C_ε|

**Step 3 — Find the plateau.** Identify the interval [ε_lo, ε_hi] where N(ε) = N* is constant. This is the *stable plateau*. N* is the regime count.

**Step 4 — Select working ε.** Choose the working ε within [ε_lo, ε_hi], typically at its center or at the center of the log-scale range. Document the choice in `epsilon_choice_note` in the ScopeSpec.

**Step 5 — Extract partition.** At the working ε, assign each BC grid point to its cover component. The partition boundary θ* is the BC value at which regime assignment changes.

---

## The Stable Plateau

The plateau structure is the signature of the admissible resolution regime (see [Cover Stability](Cover-Stability) and [Observable Information](Observable-Information)):

- **ε < ε_lo:** The resolution is too fine — σ_Δ(x) ≥ ε at some x ∈ X_B. The cover becomes Δ-unstable: perturbations can shift states across component boundaries. N(ε) may appear artificially inflated.

- **ε ∈ [ε_lo, ε_hi] (plateau):** The admissible resolution regime. The cover is non-trivial and Δ-stable. N(ε) = N* is constant. Observable information exists.

- **ε > ε_hi ≈ ε*(O,X_B):** The resolution is too coarse — cover components begin to merge. N(ε) decreases toward 1. The cover approaches trivial.

**Plateau width** reflects the robustness of the regime structure: a wide plateau indicates that the regime boundary is well-defined and clearly separated from the stability limits. A narrow plateau signals a fragile regime distinction.

**No plateau** (F3): if N(ε) has no stable interval, the observable provides no informative partition at any resolution. See [Falsification Schema](Falsification-Schema).

---

## Partition Threshold θ*

The *partition threshold* θ* is the BC parameter value at which the regime assignment changes. For a 1D BC sweep in parameter κ:

$$\theta^* = \arg\min_\kappa \{ \kappa : O(\kappa) \text{ crosses the regime boundary in } C_\varepsilon \}$$

**Robustness check (F2):** θ* must be stable under the perturbation class Δ. If two runs with slightly different conditions within Δ produce significantly different θ*, the partition is not reproducible and the scope fails with F2.

**Boundary check (F4):** If θ* lies at or very near the edge of the sweep range [κ_min, κ_max], this may indicate the true transition lies outside the swept domain. The sweep should be extended before interpreting θ* as a physical transition.

**Z(π) check:** If θ* lies within Z(π) (the exclusion zone), it is an artifact of the observable's substrate failure, not a physical regime boundary. This is a critical diagnostic step in every case analysis.

---

## Multi-Observable Partition

When multiple observables are in Π, each produces an independent N(ε) curve and a potentially different partition boundary θ*. The multi-observable partition protocol:

1. Run the ε-sweep independently for each observable
2. Identify the plateau for each: N*₁ at ε ∈ I_ε₁, N*₂ at ε ∈ I_ε₂, etc.
3. Check *agreement*: do all sufficient observables find the same N* and the same θ* (up to measurement tolerance)?
4. At a shared ε (chosen in the intersection of all I_εᵢ), extract the consensus partition

**ε-agreement rate:** The fraction of ε values in the union of all intervals where all observables agree on N*. A high agreement rate confirms the partition is observable-independent.

For a formal treatment of multi-observable scopes and the admissible ε-region in ℝᵏ, see [Multi-Observable Scopes](Multi-Observable-Scopes).

---

## From Partition to Invariants

The partition result is recorded in `PartitionResult.json` and `Invariants.json`:

```json
{
  "N_regimes": 2,
  "theta_star": 1.475,
  "epsilon_working": 0.09,
  "epsilon_plateau": [0.06, 0.12],
  "sweep_range": [0.0, 3.0],
  "go_nogo": "pending"
}
```

`sweep_range` is required for transfer metrics (TBS_norm computation). See [Transfer Analysis](Transfer-Analysis).

---

## Pipeline

```
sweep.py           → O(b_i) at all grid points
epsilon_sweep.py   → N(ε) curve, plateau detection
stability_mask.py  → σ_Δ(b_i), binary mask (run in parallel with sweep)
extract_partition.py → PartitionResult.json at working ε
invariants.py      → Invariants.json including sweep_range
```
