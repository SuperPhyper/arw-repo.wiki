# Falsification Schema

The falsification schema classifies why a scope or observable fails to produce a valid, robust partition. It is used in ScopeSpec.yaml files, failure audits, and case records.

**Core principle:** Observable insufficiency ≠ scope rejection. Most failures call for adjusting the observable or the resolution — not abandoning the scope S = (B, Π, Δ, ε).

---

## Complete Schema

| ID | Trigger | Verdict | Recommended action | Severity |
|---|---|---|---|---|
| **F0** | Observable outside R(π): at least one substrate assumption A0–A6 fails in a region of X_B | Observable range violation — substrate failure | Replace observable (different functional class); scope unchanged | `observable_replacement` |
| **F1** | ε ≥ ε*(O,X_B): the cover C_ε is trivial at working ε. For connected-interval O(X_B): equivalent to span(π) < 2ε. | Observable insufficiency | Replace observable or decrease ε; scope unchanged | `observable_replacement` |
| **F1 (BC)** | All observables have span < ε | BC parameter has no detectable effect on any observable | Scope rejection — reconsider B or BC parameter | `scope_rejection` |
| **F2** | Partition threshold θ* not stable under Δ: two runs within Δ yield significantly different θ* | Partition not reproducible | Scope rejection | `scope_rejection` |
| **F3** | No stable ε-plateau for any observable in Π | Collective scope failure — no ε supports a valid partition | Scope rejection | `scope_rejection` |
| **F4** | θ* at or near the boundary of the BC sweep range | Boundary artefact — true transition may lie outside the swept domain | Extend sweep range | `sweep_refinement` |
| **F-gradient** | O ∈ R(π) everywhere, but σ_Δ(x) ≥ ε at some x ∈ X_B due to high \|∇O\| (descriptive crossover) | Local descriptive failure — sensitivity too high for chosen ε | Increase ε / reduce Δ / apply stability mask / replace observable | `scope_refinement` or `observable_replacement` |
| **Z_shared** | Phase transition, ergodicity failure, non-unique μ_stat, or critical slowing down present | Universal exclusion — no class-E observable can provide stable information here | Exclude region or use non-class-E observable | `universal_exclusion` |

---

## Category Descriptions

### F0 — Observable Range Violation

Triggered when the pre-scopal substrate (A0–A6) fails. The observable's own mathematical foundations break down in a region of X_B. No ε choice can recover valid information.

**Identification:** Substrate analysis — check each assumption A0–A6 explicitly. Which one fails, and where?

**Example:** r_ss (Kuramoto order parameter) at κ ≈ κ_c. Five substrate assumptions fail simultaneously at the phase transition: the time-average limit (A2), finite variance (A4), stationary distribution uniqueness (A5), and finite-T convergence (A6). Z(r_ss) = {κ ≈ κ_c}.

**Note:** F0 can also be diagnosed empirically through the stability mask (σ_Δ large in the failed region), but the substrate analysis is required to *explain* the failure and confirm it is structural.

---

### F1 — Observable Insufficiency

Triggered when the observable cover is trivial at the working ε: all states merge into a single component, so no regime structure can be detected.

**General condition:** ε ≥ ε*(O,X_B), the topology-dependent cover-collapse threshold. For connected-interval O(X_B): this simplifies to span(π) < 2ε. For fragmented observable images: ε*(O,X_B) can be much smaller than span/2 — the span check alone is insufficient.

**Resolution:** Replace the observable with one that has higher span (relative to ε), or reduce ε. Note that reducing ε below sup_x σ_Δ(x) will trigger Δ-instability.

**Example:** lambda_proxy in CASE-0002/0003 has span << 2ε. Additionally, its substrate fails at A6.1/A6.2 (finite integration time, small initial perturbation conditions), making this a combined F0 + F1 failure.

---

### F2 — Partition Instability

Triggered when the partition boundary θ* is not reproducible under admissible perturbations Δ. The scope claims to provide a robust partition, but the partition shifts significantly between runs within the declared Δ.

**Consequence:** Scope rejection. The (B, Π, Δ, ε) combination cannot support a robust regime analysis.

---

### F3 — Collective Failure

Triggered when no ε-plateau is found for any observable. There is no resolution at which a non-trivial, Δ-stable cover exists for the given (X_B, Δ) combination.

**Consequence:** Scope rejection. Either the system has no stable regime structure at this parameter range, or the entire observable family Π is unsuitable.

---

### F4 — Boundary Artefact

Triggered when the partition threshold θ* falls at or near the boundary of the BC sweep range.

**Consequence:** Not a scope failure — the scope may be entirely valid. The sweep range is too narrow to capture the full transition. Extend the sweep before drawing conclusions.

---

### F-gradient — Descriptive Crossover

Triggered when the observable is structurally valid (within R(π)) but σ_Δ(x) ≥ ε at some x ∈ X_B due to high observable gradient. The description fails *locally* not because of substrate failure but because the observable is too sensitive to perturbations at this location for the chosen ε.

**Formal trigger:** Z_cover(π, ε) = {x ∈ X_B : σ_Δ(x) ≥ ε} ∩ R(π) ≠ ∅.

**Key distinction from F0:**

| | F0 | F-gradient |
|---|---|---|
| Observable in R(π)? | No | Yes |
| Substrate assumption fails? | Yes | No |
| ε-dependent? | No | Yes |
| Can ε increase help? | No | Yes |
| Diagnostic tool | Substrate analysis (A0–A6) | Stability mask (σ_Δ field) |

**Example:** ω(E,ω₀) (pendulum frequency) at E ≈ ω₀² (anharmonic crossover). The observable is within R(ω) — no A0–A6 failure. But ∂ω/∂E is large enough that σ_Δ ≈ 0.36 >> ε = 0.05. Increasing ε to ~0.15 resolves this region. The primary separatrix ridge at E_sep = 2ω₀² is a separate F0/Z_shared failure (ω is undefined there).

**Resolution options:**
1. Apply stability mask — exclude Z_cover from partition computation; treat as a local exclusion zone
2. Increase ε — coarser partition in exchange for stability
3. Reduce r — tighten the perturbation class if scientifically justified
4. Replace observable — choose one with smaller Lipschitz constant L in the affected region

---

### Z_shared — Universal Exclusion

Not an F-category — a cross-cutting exclusion that applies to all class-E observables (time-average, ensemble-average) simultaneously.

**Trigger:** Any of: ergodicity failure, non-unique stationary distribution μ_stat, critical slowing down (diverging relaxation time).

**Consequence:** No class-E observable can provide stable information in this region at any ε. Only non-class-E observables (Lyapunov exponents, topological invariants) can characterize behavior in Z_shared.

**Relationship to F0:** Z_shared is a system-level property. F0 is observable-specific. For any class-E observable π: Z(π) ⊆ Z_shared.

---

## Decision Procedure

```
Observable produces unexpected result or plateau failure
│
├─ Does the stability mask show σ_Δ(x) ≥ ε anywhere in X_B?
│  │
│  YES → Run substrate analysis on the instability region
│     │
│     ├─ Any A0–A6 assumption fails? → F0 (observable_replacement)
│     │
│     └─ All A0–A6 pass? → F-gradient (scope_refinement or observable_replacement)
│
├─ Is N(ε) = 1 at all ε in the sweep?
│  YES → F1 if span(π) < 2ε or ε ≥ ε*(O,X_B)
│
├─ Does θ* shift across runs within Δ? → F2 (scope_rejection)
│
├─ No plateau for any observable? → F3 (scope_rejection)
│
└─ θ* at sweep boundary? → F4 (sweep_refinement)
```

---

## ScopeSpec.yaml Reference

```yaml
falsification:
  - id: F0
    location: "kappa ∈ [1.3, 1.7]"
    severity: observable_replacement
    note: "r_ss violates A2, A4, A5 at phase transition. Z(r_ss) here."

  - id: F-gradient
    location: "E ∈ [0.8, 1.2] J"
    severity: scope_refinement
    note: "ω within R(ω). σ_Δ ≈ 0.36 >> ε = 0.05 due to high |∂ω/∂E|. Resolved at ε = 0.15."

  - id: F4
    location: "theta_star ≈ 1.475 near kappa_max = 1.5"
    severity: sweep_refinement
    note: "Extend sweep to kappa = 2.0."
```

Valid `id` values: `F0 | F1 | F1_BC | F2 | F3 | F4 | F-gradient`

Valid `severity` values: `observable_replacement | scope_rejection | sweep_refinement | scope_refinement | universal_exclusion`
