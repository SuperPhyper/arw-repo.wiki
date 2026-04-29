# Active Cases

This page documents the ARW case registry. Each case represents a complete application of the ARW framework to a specific dynamical system and boundary constraint class, from scope definition through partition, transfer, and failure audit.

---

## Case Registry Overview

| Case ID | System | BC Class | Status | go_nogo | Primary Observable |
|---|---|---|---|---|---|
| CASE-20260311-0001 | Kuramoto | Coupling | complete | go | r_ss |
| CASE-20260311-0002 | Multi-Link Pendulum | Restriction | complete | go | var_rel |
| CASE-20260311-0003 | Double Pendulum | Coupling + Restriction | complete | go | E_rel |
| CASE-20260311-0004 | Stuart-Landau | Coupling | complete | go | PLV |
| CASE-20260429-0005 | Kuramoto 2D (κ,σ) | Coupling | in_progress | pending | r_ss |
| CASE-20260429-0006 | SIR Epidemic | Forcing | pending | pending | I_peak |
| CASE-20260429-0007 | Pitchfork Normal Form | Symmetry Breaking | pending | pending | x_ss |
| CASE-20260429-0008 | Coupled Lorenz | Coupling + Dissipation | pending | pending | TBD |
| CASE-20260429-0009 | Kuramoto–Sakaguchi | Coupling | pending | pending | r_ss |
| CASE-20260429-0010 | Multi-Link Pendulum 2D (κ,γ) | Restriction | pending | pending | var_rel |

---

## CASE-20260311-0001 — Kuramoto Oscillators (κ-sweep)

**System:** N=400 Kuramoto oscillators, fixed σ=1.0, sweep over κ ∈ [0.0, 3.0]

**Scope:** S = (B={κ∈[0,3], σ=1}, Π={r_ss}, Δ=IC±0.05, ε=0.09)

**BC class:** Coupling (κ scales the coupling operator ∘)

**Partition result:** N*=2 (incoherent / synchronized), θ* ≈ 1.475

**Working ε:** 0.09 (center of plateau [0.06, 0.12])

**Transfer coverage:** Paired with CASE-0002 and CASE-0003

---

### Key Findings

**Scope transition at θ* ≈ 1.475.** The observable r_ss violates A2, A4, and A5 at the Kuramoto synchronization transition — this is a scope transition (boundary in BC space where the observable's substrate changes), not a simple regime boundary. The θ* value is recorded in Invariants.json and used in all transfer calculations.

**Theoretical alignment.** θ* ≈ 1.475 corresponds to the theoretical critical coupling κ_c = √(8/π)·σ ≈ 1.596 at σ=1. The ~8% gap is attributable to finite-N effects (N=400) and the fixed initial condition seed. At N→∞, the partition boundary converges to κ_c.

**σ_Δ behavior.** The perturbation spread σ_Δ(κ) is minimal in the incoherent and synchronized regimes and peaks sharply near κ_c. This peak is predicted by Corollary 1 (|∂r_ss/∂κ| diverges at the transition) and confirms the stability mask correctly flags the transition region.

**1D slice limitation.** The κ-sweep at fixed σ=1 is a one-dimensional cross-section of the full (κ,σ) stability structure. The theoretical stability band κ_c(σ) = √(8/π)·σ is linear in σ, which is only verifiable in 2D. This motivates CASE-0005.

**Observable sufficiency.** r_ss: sufficient. lambda_proxy: insufficient (F0 — substrate fails near κ_c; Z(lambda_proxy) ⊃ {κ : κ ≈ κ_c}).

**Falsification entries:** F0 (r_ss at κ_c, severity: observable_replacement), F4 (θ* near κ_max=1.5, severity: sweep_refinement).

---

## CASE-20260311-0002 — Multi-Link Pendulum

**System:** Multi-link mechanical pendulum, sweep over damping κ and driving frequency γ

**Scope:** S = (B={κ, γ}, Π={var_rel, lambda_proxy}, Δ=IC-norm, ε=working)

**BC class:** Restriction (γ constrains motion via frequency boundary)

**Partition result:** N*=2, θ* at diagonal in (κ,γ) space

**Transfer coverage:** Paired with CASE-0001 and CASE-0003

---

### Key Findings

**Diagonal boundary in 2D.** Cover height analysis in (κ,γ) space reveals that the regime boundary is a diagonal line — neither κ nor γ alone determines the regime. This is a characteristic signature of the Restriction BC class, where the constraint parameter and the response parameter jointly define the regime boundary. No 1D sweep can capture this structure.

**ε-agreement.** var_rel and lambda_proxy agree on N* for ~30% of ε values in the sweep range. lambda_proxy is F0 by substrate (structurally insufficient in the multi-link regime), which explains the disagreement. After excluding lambda_proxy, var_rel is the sole sufficient observable.

**Cover height structure.** h(b_i) contour lines run diagonally in (κ,γ) space, confirming the joint-parameter nature of the boundary. Deep-interior points (high h) are clustered away from the anti-diagonal; near-boundary points (low h) form a diagonal band.

**Falsification entries:** F1 (lambda_proxy, insufficient by F0-substrate, severity: observable_replacement).

---

## CASE-20260311-0003 — Double Pendulum

**System:** Double pendulum, sweep over coupling κ and energy injection rate γ

**Scope:** S = (B={κ, γ}, Π={E_rel}, Δ=energy-norm, ε=working)

**BC class:** Coupling + Restriction

**Partition result:** N*=2 primary regimes; secondary ridge structure detected

**Transfer coverage:** Paired with CASE-0001 and CASE-0002

---

### Key Findings

**Secondary ridge (F-gradient event).** At E ≈ ω₀² in the energy landscape, a secondary ridge appears where σ_Δ(b_i) approaches ε_working. This is classified as an F-gradient event: E_rel has a valid substrate (A0–A6 satisfied everywhere), but the observable gradient |∂E_rel/∂κ| is elevated in this sub-region. The ridge does not falsify the scope — it is documented as a descriptive crossover and flagged as Z_cover(E_rel, ε_working).

**F-gradient vs. F0 distinction.** The ridge was initially suspected to be a substrate failure (F0). Analysis confirmed: E_rel satisfies all substrate conditions throughout B, the gradient is high but finite, and reducing ε_working by 15% eliminates the ridge from Z_cover while preserving the partition. Classified F-gradient, severity: scope_refinement.

**Falsification entries:** F-gradient (E_rel at E≈ω₀², Z_cover characterization; severity: scope_refinement).

---

## CASE-20260311-0004 — Coupled Stuart-Landau Oscillators

**System:** Two coupled Stuart-Landau oscillators, sweep over coupling K, fixed λ=0.7

**Scope:** S = (B={K∈[0,0.3]}, Π={PLV, amp_asym}, Δ=IC±0.01, ε=0.12)

**BC class:** Coupling (K scales the coupling operator ∘)

**Partition result:** N*=2 (phase-incoherent / phase-locked), θ* ≈ K*=0.055

**Working ε:** 0.12 (center of PLV plateau [0.082, 0.805])

**Transfer coverage:** Paired with CASE-0001 (Kuramoto — both Coupling class)

---

### Key Findings

**First ARW emergence case.** CASE-0004 is the first case in which a local observable (amp_asym) is intentionally insufficient and its insufficiency defines the lower bound of the emergence window. This establishes the emergence analysis protocol for future cases.

**Emergence window.** ε ∈ [0.082, 0.805], width = 0.723. This is a wide, robust window: the PLV cover is non-trivial and Δ-stable across a range of resolution values that is nearly an order of magnitude wide, while amp_asym remains trivial throughout.

**amp_asym: F1 by design.** Amplitude asymmetry is the local observable. Its span across the K-sweep is far below 2ε for all admissible ε. This is not a scope failure — it is the intended local-observable role. The F1 entry in the ScopeSpec is annotated accordingly.

**PLV sufficiency.** PLV satisfies A0–A6 everywhere in B. Z(PLV) = ∅ for the K range studied. The N(ε) curve shows a stable plateau at N*=2 for ε ∈ [0.082, 0.805].

**λ-robustness.** The emergence window is stable for λ ∈ [0.4, 1.3]. For λ > 1.3 at weak K, the PLV plateau collapses. This λ-boundary is an open scope extension (CASE-0008 or CASE-0009).

**Coupling class transfer with CASE-0001.** RCD, TBS_norm, and Φ between CASE-0001 and CASE-0004 are interpretable because both are Coupling class. The observable-level transfer (K-coupling in Stuart-Landau vs. κ-coupling in Kuramoto) differs, but the BC class signature is shared.

**Falsification entries:** F1 (amp_asym, intentionally insufficient; severity: observable_replacement with annotation: local observable by design).

---

## Pending Cases

The following cases are scoped but not yet fully executed. ScopeSpec_signature_first.md documents are complete for CASE-0005 and CASE-0006.

| Case ID | System | Motivation | Blocking issue |
|---|---|---|---|
| CASE-0005 | Kuramoto 2D (κ,σ) | Verify linear κ_c(σ) band in 2D; extend CASE-0001 | Sweep runtime (36×36 grid) |
| CASE-0006 | SIR Epidemic | First Forcing-class case; I_peak as observable | Observable sufficiency pre-check needed |
| CASE-0007 | Pitchfork Normal Form | First Symmetry Breaking case; test Z_shared behavior | BC class assignment under review |
| CASE-0008 | Coupled Lorenz | Coupling + Dissipation combined class; chaotic regime | Observable selection open |
| CASE-0009 | Kuramoto–Sakaguchi | Phase frustration parameter as BC; extension of CASE-0001 | ScopeSpec_signature_first in progress |
| CASE-0010 | Multi-Link Pendulum 2D | Extend CASE-0002 to joint (κ,γ); verify diagonal boundary | Awaiting CASE-0005 runtime lessons |

---

## Transfer Coverage Matrix

Φ scores are composite admissibility scores; values ≥ 0.7 indicate admitted transfer.

| From \ To | CASE-0001 | CASE-0002 | CASE-0003 | CASE-0004 |
|---|---|---|---|---|
| CASE-0001 | — | Φ computed | Φ computed | Φ computed |
| CASE-0002 | Φ computed | — | Φ computed | n/a (class mismatch) |
| CASE-0003 | Φ computed | Φ computed | — | n/a (class mismatch) |
| CASE-0004 | Φ computed | n/a | n/a | — |

For detailed transfer metrics including RCD, TBS_norm, PCI, SDI, and interpretation, see the individual `transfer/` subdirectories in each case folder and the [Transfer Analysis](Transfer-Analysis) reference page.

---

## Further Reading

- [Case Anatomy](Case-Anatomy) — directory structure, artifact schemas, naming convention
- [Pipeline Reference](Pipeline-Reference) — execution order and module details
- [Transfer Analysis](Transfer-Analysis) — transfer metrics and interpretation
- [Emergence Analysis](Emergence-Analysis) — CASE-0004 emergence protocol
- [Cover Height](Cover-Height) — 2D BC analysis (relevant to CASE-0002, CASE-0003, CASE-0005)
