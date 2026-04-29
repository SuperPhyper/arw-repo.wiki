Allgemeine Regime Wissenschaft (ARW) / General Regime Science

# ARW — Allgemeine Regime-Wissenschaft

Welcome to the ARW knowledge base. This wiki is the authoritative reference for the ARW framework and the `arw-repo` repository.

**ARW (Allgemeine Regime-Wissenschaft)** is a formal, domain-neutral meta-framework for the analysis of stable behavioral patterns in dynamical systems. It provides a unified vocabulary for identifying regime boundaries, classifying the conditions under which they arise, and comparing regime structures across different systems.

**ART (Allgemeine Regime-Theorie)** is the domain-specific instantiation of ARW for a concrete system. ARW is the theory; ART is the application.

---

## Core Idea

A *regime* is a region of parameter space within which a system behaves in a structurally indistinguishable way at a given resolution. Regime analysis asks: given a set of boundary conditions, which parameter configurations belong to the same behavioral regime, and where do transitions between regimes occur?

ARW answers this question through a formal *scope tuple* S = (B, Π, Δ, ε) that specifies the domain, the observables, the admissible perturbations, and the resolution. The framework then provides:

- A formal criterion for when observables provide valid information at a given resolution ([Cover Stability](Cover-Stability))
- A protocol for empirically identifying regime structures ([Regime Partition](Regime-Partition))
- A taxonomy for classifying why a scope or observable fails ([Falsification Schema](Falsification-Schema))
- A system for comparing regime structures across different cases ([Transfer Analysis](Transfer-Analysis))

---

## Navigation

### Framework
| Page | What it covers |
|---|---|
| [Scope Tuple](Scope-Tuple) | S = (B, Π, Δ, ε) — the central formal object |
| [Observable Theory](Observable-Theory) | R(π), Z(π), pre-scopal substrate A0–A6 |
| [Cover Stability](Cover-Stability) | σ_Δ, C_ε, admissible resolution regime, Corollary 1 |
| [Observable Information](Observable-Information) | When a scope is valid at all |
| [Regime Partition](Regime-Partition) | ε-sweep, plateau, working ε selection |
| [Falsification Schema](Falsification-Schema) | F0–F4, F-gradient, Z_shared — complete taxonomy |

### Advanced Topics
| Page | What it covers |
|---|---|
| [BC Taxonomy](BC-Taxonomy) | Six boundary condition classes and their signatures |
| [Transfer Analysis](Transfer-Analysis) | Φ, TBS_norm, RCD, PCI, SDI |
| [Emergence Analysis](Emergence-Analysis) | Emergence windows, local vs. relational collapse |
| [Cover Height](Cover-Height) | Multi-scale observable-space analysis |
| [Multi-Observable Scopes](Multi-Observable-Scopes) | ε-vectors and the admissible region in ℝᵏ |

### Repository Guide
| Page | What it covers |
|---|---|
| [Case Anatomy](Case-Anatomy) | ScopeSpec, BCManifest, CaseRecord, artifact structure |
| [Pipeline Reference](Pipeline-Reference) | All pipeline modules, inputs, outputs, sequencing |
| [Active Cases](Active-Cases) | Current case status and key findings |

### Reference
| Page | What it covers |
|---|---|
| [Glossary](Glossary) | All terms A–Z with definitions and links |

---

## Quick Concepts

**Scope tuple** — S = (B, Π, Δ, ε): defines the domain (B), the observables (Π), the perturbations (Δ), and the resolution (ε) for a regime analysis.

**Observable cover C_ε** — the partition of parameter space into connected components of the ε-adjacency graph G_ε(O). Each component is a regime candidate.

**Perturbation spread σ_Δ(x)** — sup_{δ∈Δ} |O(x+δ) − O(x)|: the worst-case observable shift at x under all admissible perturbations. The central diagnostic for cover stability.

**Admissible resolution regime** — sup_x σ_Δ(x) < ε < ε*(O,X): the interval of ε values for which the cover is both non-trivial and Δ-stable. Corresponds to the empirical ε-plateau.

**F-gradient** — a failure mode in which the observable is structurally valid but too sensitive to perturbations at a specific location for the chosen ε. Distinct from F0 (substrate failure).

---

## Repository Structure

```
arw-repo/
├── docs/          — framework documentation (ARW level)
├── cases/         — case artifacts (ART level)
├── pipeline/      — analysis pipeline
├── schemas/       — YAML/JSON schemas
├── experiments/   — executable workflows
└── figures/       — figure files
```

All contributions must be written in English regardless of conversation language.

---

## Paper Reference

[Well_defined_system_states.pdf](https://github.com/user-attachments/files/27199678/Well_defined_system_states.pdf)
> Felder, R. (2026). *When Does a System Have a Well-Defined State? Cover Stability as a Necessary Condition for Observable Information.* April 29, 2026. 

Key sections for ARW:
- §3–4: σ_Δ, admissible resolution regime, Corollary 1 (v2), Remark 4 (v2)
- §5–6: Kuramoto and conservative pendulum case studies
- §6.2 (v2): Secondary ridge / descriptive crossover
- §8: Multi-observable generalization outlook
- Appendix A: Kuramoto analytic reference lines (Gaussian vs. Lorentzian)
