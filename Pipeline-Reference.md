# Pipeline Reference

The ARW pipeline transforms a ScopeSpec into a partition result and transfer metrics. All modules live under `pipeline/`.

---

## Recommended Execution Order

```
sweep.py
    ↓
stability_mask.py  ←── (parallel with or after sweep)
    ↓
epsilon_sweep.py
    ↓
epsilon_kappa_map.py
epsilon_multi_observable.py  ←── (if multiple observables)
    ↓
extract_partition.py
    ↓
invariants.py
    ↓
transfer.py  ←── (requires Invariants.json from both cases)
    ↓
validate.py
audit.py
```

---

## Module Reference

### `sweep.py` — Raw Sweep Execution

Simulates the system at all BC grid points defined in `BCManifest.yaml`. Writes observable values for each (b_i, observable_key) pair.

**Inputs:** BCManifest.yaml, ScopeSpec.yaml (for observable keys)
**Outputs:** `results/sweep/sweep_data.json` — observable values at all grid points

---

### `stability_mask.py` — Perturbation Spread and Stability Mask

Computes σ_Δ(b_i) for each grid point by evaluating the observable at finitely perturbed BC coordinates. Produces the binary stability mask {b_i : σ_Δ(b_i) < ε} and the Lipschitz bound comparison.

**Inputs:** sweep data, perturbation class Δ (from ScopeSpec), ε
**Outputs:**
- σ_Δ field (heatmap)
- Binary stability mask
- `results/partition/stability_mask_summary.json` — unstable fraction, σ_Δ statistics

**Figures:** σ_Δ heatmap, binary mask overlay, Lipschitz bound comparison (|∇O|·r vs. σ_Δ)

**Note:** The gradient proxy |∂O/∂κ| (from `epsilon_kappa_map.py`) is the leading-order Lipschitz upper bound on σ_Δ per Corollary 1. When exact σ_Δ computation is expensive, the gradient proxy is a conservative first approximation. `stability_mask.py` computes the exact σ_Δ where the proxy indicates potential issues.

---

### `epsilon_sweep.py` — N(ε) Curve and Plateau Detection

For each ε in a log-spaced range, builds the ε-adjacency graph G_ε(O) over the grid points and counts connected components N(ε).

**Inputs:** sweep data, ε range (auto-computed from observable value range)
**Outputs:**
- N(ε) curve
- Detected plateau [ε_lo, ε_hi] and N*
- Recommended working ε

**Figures:** N(ε) plot with plateau shading

---

### `epsilon_kappa_map.py` — Observable Gradient Map

Computes the gradient |∂O/∂κ| across the (κ, ε) parameter space. High-gradient regions are candidates for F-gradient failure; they correspond to the leading-order Lipschitz bound on σ_Δ (Corollary 1 approximation).

**Inputs:** sweep data, ε range
**Outputs:** gradient field heatmap over (κ, ε) space

**Note:** This module's output is formally the Lipschitz upper bound on σ_Δ. For a direct stability assessment, combine with `stability_mask.py`.

---

### `epsilon_multi_observable.py` — Multi-Observable ε Agreement

Computes the N(ε) curve for each observable in Π, identifies individual plateaus I_εᵢ, and computes the agreement rate across observables.

**Inputs:** sweep data for all observables, ε range
**Outputs:**
- Per-observable N(ε) curves
- Agreement rate across ε
- Consensus plateau (intersection of all sufficient observables' intervals)

---

### `extract_partition.py` — Partition at Working ε

At the working ε (from ScopeSpec), assigns each grid point to its cover component. Detects the partition boundary θ*.

**Inputs:** sweep data, working ε, stability mask (optional — unstable points flagged)
**Outputs:** `results/partition/PartitionResult.json` — regime assignment for each grid point

---

### `invariants.py` — Invariants.json

Computes and writes the core partition invariants.

**Inputs:** PartitionResult.json, ScopeSpec.yaml
**Outputs:** `results/partition/Invariants.json`

**Required fields:**
```json
{
  "N_regimes": 2,
  "theta_star": 1.475,
  "epsilon_working": 0.09,
  "epsilon_plateau": [0.06, 0.12],
  "sweep_range": [0.0, 3.0]
}
```

`sweep_range` is mandatory for TBS_norm. Without it, transfer metrics cannot be computed.

---

### `transfer.py` — Transfer Metrics

Computes RCD, TBS_norm, PCI, SDI, and the composite admissibility score Φ between two cases.

**Inputs:** Invariants.json from both cases, PartitionResult.json from both cases
**Outputs:** `transfer/<comparison>/TransferMetrics.json`

**ε-mismatch handling:** If the two cases have different working ε values, report both raw Φ and matched-ε Φ (recomputed with both cases at a shared ε).

---

### `validate.py` — Schema Validation

Validates all case artifacts against their schemas in `schemas/`.

**Inputs:** All case artifacts
**Outputs:** Validation report; exits non-zero on schema violations

---

### `audit.py` — Failure Audit

Runs the falsification checklist (F0–F4, F-gradient) against the partition results. Generates `FailureAudit_Phase{N}.md` for each phase with unexpected results.

**Inputs:** PartitionResult.json, Invariants.json, ScopeSpec.yaml, stability_mask_summary.json
**Outputs:** `audits/FailureAudit_Phase{N}.md`

---

### `new_case.py` — Case Scaffold

Scaffolds a new case directory with template ScopeSpec.yaml, BCManifest.yaml, and CaseRecord.yaml.

```bash
python pipeline/new_case.py --system Kuramoto --bc-class Coupling --date 20260429
```

---

## Key Invariants and Dependencies

| Downstream module | Requires |
|---|---|
| `epsilon_sweep.py` | `sweep.py` output |
| `stability_mask.py` | `sweep.py` output, Δ specification in ScopeSpec |
| `extract_partition.py` | `epsilon_sweep.py` output (for working ε), `stability_mask.py` output (optional) |
| `invariants.py` | `extract_partition.py` output |
| `transfer.py` | `invariants.py` output from **both** cases, including `sweep_range` |
| `audit.py` | All partition outputs + ScopeSpec |
