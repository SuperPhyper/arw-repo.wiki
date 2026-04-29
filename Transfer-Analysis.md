# Transfer Analysis

Transfer analysis compares the regime structures of two scopes S_A and S_B and quantifies how similar they are. It answers the question: *can the regime partition of case A be meaningfully transferred to case B?*

---

## What Transfer Measures

Transfer measures *observable* similarity, not *system* similarity. Two systems with identical physical structure but different observables may show low transfer admissibility. Two systems with very different physics may show high transfer admissibility if their observables project similar regime structures.

This is by design: ARW's unit of analysis is the scope, not the system. A scope includes its observable family Π, and the transfer comparison is relative to those observables.

**Implication:** Transfer reports must document the observable BC structures of both scopes (e.g., r_ss has BC structure R³·A·D; var_rel has BC structure R³·A²·S). Low Φ between two scopes can reflect a difference in observable BC structure rather than a difference in system dynamics.

---

## Transfer Metrics

### RCD — Regime Count Difference

$$\text{RCD} = |N_A - N_B|$$

The simplest metric: how many more (or fewer) regimes does one scope identify compared to the other? RCD = 0 is a necessary (not sufficient) condition for high transfer admissibility.

---

### TBS_norm — Normalized Transition Boundary Shift

$$\text{TBS\_norm} = \left| \frac{\theta^*_A}{\text{range}_A} - \frac{\theta^*_B}{\text{range}_B} \right|$$

The normalized shift in partition threshold: how far apart are the two scopes' transition boundaries, expressed as fractions of their respective BC sweep ranges?

**Requirement:** Both `Invariants.json` files must contain `sweep_range: [min, max]`. TBS_norm cannot be computed without it.

**ε-mismatch:** If the two scopes have different working ε values (and therefore potentially different N*), report both raw Φ and matched-ε Φ (recomputed with both scopes using a shared ε value).

---

### PCI — Partition Compatibility Index

$$\text{PCI} = \frac{|\text{overlap}(R_A, R_B)|}{|\text{union}(R_A, R_B)|}$$

The Jaccard-like overlap between the two partition regions (regime labels must be aligned first). Requires that the two scopes share a common BC parameterization or that BC coordinates can be mapped between them.

---

### SDI — ε-Stability Similarity

$$\text{SDI} = 1 - \frac{|w_A - w_B|}{\max(w_A, w_B)}$$

Where w is the width of the stable ε-plateau (log-scale). Two scopes with plateaus of similar width have similar resolution robustness.

---

### Φ — Composite Admissibility Score

Φ is a weighted composite of RCD, TBS_norm, PCI, and SDI. It produces a scalar admissibility verdict:

| Φ range | Verdict |
|---|---|
| Φ ≥ 0.8 | `highly_admissible` |
| 0.5 ≤ Φ < 0.8 | `partially_admissible` |
| Φ < 0.5 | `inadmissible` |

---

## Transfer Report Structure

Every transfer comparison lives under `cases/CASE-YYYYMMDD-####/transfer/<comparison>/` and contains:

- `TransferMetrics.json` — all metric values and Φ verdict
- `TransferReport.md` — narrative explanation including observable BC structures of both scopes

**Required fields in `TransferMetrics.json`:**
```json
{
  "case_A": "CASE-20260311-0001",
  "case_B": "CASE-20260311-0002",
  "RCD": 1,
  "TBS_norm": 0.167,
  "SDI": 0.83,
  "Phi_raw": 0.675,
  "Phi_matched_epsilon": 0.71,
  "admissibility_verdict": "partially_admissible",
  "observable_BC_structure_A": "R3·A·D",
  "observable_BC_structure_B": "R3·A2·S"
}
```

---

## Current Transfer Coverage

| Pair | Φ | Verdict | Notes |
|---|---|---|---|
| CASE-0001 ↔ CASE-0002 | 0.675 | partially_admissible | RCD=1, TBS_norm=0.167 |
| CASE-0001 ↔ CASE-0003 | 0.40 raw / ~0.95 at matched ε | partially_admissible at raw ε | ε-mismatch drives divergence; matched-ε Φ highly_admissible |
| CASE-0002 ↔ CASE-0001 | (documented in pendulum_vs_kuramoto/) | — | |
| CASE-0004 ↔ CASE-0001 | planned | — | First same-BC-class cross-system comparison |

---

## Interpreting Transfer Results

**High Φ, different systems:** The two scopes capture structurally similar regime distinctions through their observables. The underlying dynamical mechanisms may differ but project to similar structures in observable space.

**Low Φ, same BC class:** The observables' BC structures may differ even if the system BC classes are the same. Examine the observable BC structure signatures before concluding the systems are dynamically dissimilar.

**RCD = 0 but low Φ:** The regime counts agree but the transitions occur at different normalized positions (high TBS_norm) or the partitions are not compatible (low PCI). This typically indicates the observables see the same number of regimes but different aspects of the system's behavior.
