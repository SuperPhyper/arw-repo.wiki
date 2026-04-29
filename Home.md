---
title: "Felder 2026 → ARW Migration Wiki"
date: 2026-04-29
paper: "Rico Felder, When Does a System Have a Well-Defined State? Cover Stability as a Necessary Condition for Observable Information, April 2026 (v1 + v2)"
status: active
---

# Felder 2026 → ARW Canon Migration

This wiki documents the full migration from the paper *When Does a System Have a Well-Defined State?* (Felder 2026) into the ARW canon. It covers inconsistency analysis, action items, priority decisions, and what the paper explicitly confirms.

The migration is a **grounding**, not a replacement: the paper provides the formal foundational layer that ARW's regime-partition machinery presupposes but never explicitly stated.

---

## How to Read This Wiki

| File | Contents |
|---|---|
| `00_index.md` | This page — overview, navigation, executive summary |
| `01_inconsistency_catalogue.md` | All 13 INC items with severity ratings |
| `02_block_A_foundational.md` | Action Block A — new core docs and glossary entries |
| `03_block_B_falsification.md` | Action Block B — falsification schema corrections |
| `04_block_C_literature.md` | Action Block C — related fields and literature |
| `05_block_D_cases.md` | Action Block D — case updates (CASE-0001, CASE-0003) |
| `06_block_E_pipeline.md` | Action Block E — pipeline module additions |
| `07_block_F_G_hygiene.md` | Action Blocks F + G — open questions, journal, DOC_INDEX |
| `08_priority_matrix.md` | Full priority matrix (P1–P4) |
| `09_confirmed_canon.md` | What the paper confirms and does NOT change |

---

## Executive Summary

The paper establishes a formal mathematical foundation that largely *underwrites* the existing ARW canon. The key contributions and their ARW consequences:

**Formal concepts introduced by the paper:**

- **Observable cover C_ε** — partition via path-connected components of the ε-adjacency graph G_ε(O). Resolves the sorites/transitivity problem implicit in ARW's direct ε-indistinguishability.
- **Perturbation spread σ_Δ(x)** — formally named, pointwise worst-case observable shift under Δ. Corresponds to ARW's unnamed "ε-Δ consistency condition".
- **Admissible resolution regime** — `sup_x σ_Δ(x) < ε < ε*(O,X)`. Formalizes ARW's I_ε interval; upper bound is topology-dependent.
- **ε*(O,X)** — smallest ε at which C_ε collapses to a single component. Topology-dependent; corrects ARW's span-based F1 criterion.
- **Observable information (Def 6)** — exists iff cover is non-trivial AND Δ-stable. Answers ARW open questions Q3 (partially) and Q4.
- **Corollary 1** (v2) — Lipschitz bound: if O is L-Lipschitz and ‖δ‖ ≤ r, then σ_Δ(x) ≤ L·r. Formally justifies the pipeline's gradient proxy.
- **Descriptive crossover** (v2) — cover-stability failure within R(π) due to high |∇O|, without substrate failure. New ARW falsification category: F-gradient.

**Consequence count:**

| Severity | INC items | Action items |
|---|---|---|
| Critical | 2 | 3 (A-1, A-2, A-6) |
| High | 7 | 7 (A-3, A-4, A-7, B-1, B-2, C-1, E-2) |
| Medium | 3 | 6 (D-1, D-2, D-3, E-1, F-4, F-5) |
| Low | 1 | 4 (F-1, F-2, F-3, G-1) |

**P1 items (do first):** A-1, A-2, A-4, A-6 (part of A-1), A-7, B-1, B-2

---

## Paper Reference

> Felder, R. (2026). *When Does a System Have a Well-Defined State? Cover Stability as a Necessary Condition for Observable Information.* April 29, 2026. (v1: original submission; v2: same date, adds Corollary 1, Remark 4, secondary ridge in §6.2, multi-observable outlook in §8.)

Key sections for ARW:
- §3–4: σ_Δ, admissible resolution regime, Corollary 1 (v2), Remark 4 (v2)
- §5–6: Kuramoto and conservative pendulum case studies
- §6.2 (v2): Secondary ridge / descriptive crossover
- §8: Multi-observable generalization outlook
- Appendix A: Kuramoto analytic reference lines (Gaussian vs. Lorentzian)
