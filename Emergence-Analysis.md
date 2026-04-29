# Emergence Analysis

Emergence analysis studies the relationship between local (individual-level) and relational (collective-level) observables within a single scope. It captures the transition from incoherent local behavior to coherent collective behavior — phenomena that neither level can fully characterize on its own.

---

## The Core Question

Standard regime analysis asks: *which parameter configurations belong to the same regime?* Emergence analysis asks a different question: *at what resolution does a collective property first become distinguishable from the individual properties that generate it?*

This requires comparing at least two observables of different structural types within the same scope: one local observable that captures individual-level behavior, and one relational observable that captures collective-level structure.

---

## Observable Classification

| Type | Definition | Example |
|---|---|---|
| **Local observable** | Captures individual-unit behavior; computable from a single component without reference to others | amp_asym — amplitude asymmetry of a single oscillator |
| **Relational observable** | Captures collective structure; requires reference to interactions or ensemble statistics | PLV — Phase Locking Value, measures phase coherence across all oscillators |

The distinction is structural: a local observable has BC structure dominated by Restriction or Dissipation operators; a relational observable has BC structure dominated by Coupling or Aggregation operators.

---

## The Emergence Window

The *emergence window* is the interval of ε values within which:
- The local observable's cover is trivial or insufficient: the local description cannot distinguish regimes
- The relational observable's cover is non-trivial and Δ-stable: the collective description can distinguish regimes

$$\varepsilon \in [\varepsilon_{\text{local collapse}}, \varepsilon_{\text{relational collapse}}]$$

Within the emergence window, the collective property is observable but the individual property is not informative. This is the signature of emergence in the ARW framework: the relational structure has been "created" — it becomes distinguishable — at a resolution where the local structure is still unresolvable.

**Width of the emergence window:** A wide window indicates a clear and robust emergence — a large range of resolutions at which collective but not individual behavior is informative. A narrow window indicates emergence is marginal or resolution-sensitive.

---

## Collapse Ordering

The *collapse ordering* — which observable loses its cover non-triviality first as ε increases — determines the direction of emergence:

**Local collapse precedes relational collapse** (standard emergence):
The local observable's cover becomes trivial at ε_local < ε_relational. The collective property persists at resolutions where the individual property is already invisible. This is the canonical signature of bottom-up emergence.

**Relational collapse precedes local collapse** (reverse ordering):
Rare; suggests the collective structure is less robust than the individual behavior, possibly indicating that the "emergence" is an artefact of the observable choice.

---

## CASE-0004: The First ARW Emergence Case

CASE-0004 (Coupled Stuart-Landau oscillators, K-sweep) is the first empirical ARW emergence case.

**Observables:**
- `amp_asym` (amplitude asymmetry) — local observable; insufficient by design across most of the sweep
- `PLV` (Phase Locking Value) — relational observable; sufficient above K*

**Results:**
- amp_asym: insufficient for all K in the sweep (F1 by design — span << 2ε). The local amplitude structure is not informative about coupling-driven regime transitions.
- PLV: sufficient for K above K* ≈ 0.055. Below K*, the oscillators are phase-incoherent; above K*, phase-locked collective oscillation emerges.

**Emergence window:** ε ∈ [0.082, 0.805], width = 0.723. This is a wide, robust window.

**Λ-robustness:** The emergence window is stable for λ ∈ [0.4, 1.3]. For λ > 1.3 at weak K, the window collapses.

**Interpretation:** At the coupling threshold K*, a relational property (phase locking) emerges that has no individual-level counterpart. The system transitions from individually-oscillating, collectively-incoherent components to a collectively phase-locked state. This emergence is visible only through the relational observable PLV — the local observable amp_asym remains uninformative throughout.

---

## ScopeSpec for Emergence Cases

Emergence cases require a special `emergence_docs` field in the CaseRecord:

```yaml
# CaseRecord.yaml
emergence_docs:
  - docs/advanced/arw_emergence_bc_relative.md

scientific_value:
  primary: "First empirical ARW emergence case: local-to-relational collapse ordering confirmed."
  secondary: "Emergence window width 0.723 is robust across lambda ∈ [0.4, 1.3]."
```

The ScopeSpec must declare both the local (primary: false) and relational (primary: true) observables, and must document the local observable's F1 failure:

```yaml
Pi:
  - observable_key: PLV
    primary: true
  - observable_key: amp_asym
    primary: false

falsification:
  - id: F1
    observable: amp_asym
    severity: observable_replacement
    note: "amp_asym is intentionally insufficient — it is the local observable whose
           insufficiency defines the emergence window lower bound."
```
