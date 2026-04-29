# Case Anatomy

Every ARW case lives under `cases/CASE-YYYYMMDD-####/` and contains a standardized set of artifacts that document the scope definition, simulation results, partition outcome, transfer analysis, and failure audits.

---

## Directory Structure

```
cases/CASE-YYYYMMDD-####/
├── ScopeSpec.yaml                    ← Scope definition: S = (B, Π, Δ, ε)
├── BCManifest.yaml                   ← BC class, sweep program, fixed parameters
├── CaseRecord.yaml                   ← Envelope: status, go_nogo, artifact registry
├── ScopeSpec_signature_first.md      ← Pre-pipeline BC inference (newer cases)
│
├── results/partition/
│   ├── PartitionResult.json          ← Regime assignments at working ε
│   └── Invariants.json               ← N*, θ*, ε_working, sweep_range
│
├── transfer/<comparison>/
│   ├── TransferMetrics.json          ← RCD, TBS_norm, PCI, SDI, Φ
│   └── TransferReport.md             ← Narrative analysis
│
└── audits/
    └── FailureAudit_Phase{N}.md      ← Failure analysis at each pipeline phase
```

---

## ScopeSpec.yaml

The ScopeSpec is the formal definition of the scope. It is the primary artifact — all other files derive from it.

```yaml
---
status: working-definition
layer: cases/CASE-20260311-0001/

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
  norm_bound: 0.05

epsilon: 0.09
epsilon_choice_note: "Center of plateau [0.06, 0.12]. See epsilon_sweep output."

observable_sufficiency:
  r_ss: sufficient
  lambda_proxy: insufficient

falsification:
  - id: F0
    location: "kappa ≈ 1.475"
    severity: observable_replacement
    note: "r_ss violates A2, A4, A5 at the Kuramoto transition. Scope transition, not regime boundary."
  - id: F4
    location: "theta_star near kappa_max = 1.5"
    severity: sweep_refinement
    note: "Consider extending sweep to kappa = 2.5."
```

**Pi-block rules:**
- Exactly one observable must have `primary: true`
- Every observable must have an entry in `observable_sufficiency`
- Every falsification must have an `id` from {F0, F1, F1_BC, F2, F3, F4, F-gradient} and a `severity`

---

## BCManifest.yaml

Documents the BC class assignment and sweep program.

```yaml
bc_class: Coupling
sweep_parameter: kappa
sweep_range: [0.0, 3.0]
sweep_points: 36
fixed_parameters:
  N_oscillators: 400
  T_simulation: 150
  sigma: 1.0
  seed: 42
```

---

## CaseRecord.yaml

The envelope: tracks status, go/no-go verdict, and links all artifacts.

```yaml
case_id: CASE-20260311-0001
system: Kuramoto
status: in_progress    # open | in_progress | complete | failed | archived
go_nogo: pending       # go | pending | no_go (with date and reason)

artifacts:
  scopespec: ScopeSpec.yaml
  bcmanifest: BCManifest.yaml
  partition: results/partition/PartitionResult.json
  invariants: results/partition/Invariants.json

related_cases:
  - CASE-20260311-0002
  - CASE-20260311-0003

scientific_value:
  primary: "First ARW case; establishes r_ss sufficiency for Kuramoto coupling regime."
  secondary: "Kuramoto κ-sweep is a σ-fixed slice of the full 2D stability structure κ_c(σ) = sqrt(8/pi)·σ."
  open_questions:
    - id: Q-0001-2D
      question: "Full 2D (κ,σ) sweep needed to confirm linearity of stability band."
```

---

## Invariants.json

Contains the core partition invariants. `sweep_range` is mandatory for TBS_norm computation.

```json
{
  "N_regimes": 4,
  "theta_star": 1.475,
  "epsilon_working": 0.09,
  "epsilon_plateau": [0.06, 0.12],
  "sweep_range": [0.0, 3.0],
  "go_nogo": "pending"
}
```

---

## ScopeSpec_signature_first.md

Newer cases begin with a `ScopeSpec_signature_first.md` before any simulation. This pre-pipeline artifact:
- Identifies state spaces and primitive operators
- Assigns the BC class from operator signatures
- Predicts the expected partition structure
- Selects candidate observables with justification
- Drafts the scope tuple

This document serves as a pre-registered prediction. Deviations between prediction and simulation results are scientifically informative and should be documented.

**Sections required:**
1. System ID and description
2. State spaces
3. Primitive operators present (∘, ×, π, ⊗, E[·|G])
4. Derived BC signatures
5. BC class assignment with evidence
6. Expected partition structure
7. Observable selection rationale
8. Draft scope tuple

---

## FailureAudit

For each pipeline phase that produces an unexpected result, a `FailureAudit_Phase{N}.md` documents:
- Which check failed (from the falsification schema)
- The evidence (observable values, stability mask, sweep output)
- The classification (F0–F4 or F-gradient)
- The recommended action

---

## Naming Convention

Case IDs follow the format `CASE-YYYYMMDD-####`:
- `YYYYMMDD` — the date the case was created
- `####` — a zero-padded sequential number

Example: `CASE-20260311-0001` — first case created on 2026-03-11.
