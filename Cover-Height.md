# Cover Height

Cover height is a multi-scale analysis method that quantifies, for each point in parameter space, how persistently it is embedded in a large, stable cover element across all resolution scales simultaneously. It produces a continuous *depth map* of the regime structure without committing to a single ε.

---

## Motivation

The standard ε-sweep fixes ε and counts regimes N(ε). It requires choosing ε in advance and reveals the partition structure at that resolution. Cover height addresses two complementary questions:

1. Which BC parameter values are deep inside a regime (far from any transition), and which are near a boundary?
2. Are there regime structures that are only visible within a narrow ε-window — "invisible regimes" that a fixed-ε analysis might miss?

---

## Construction

Given N simulation points with BC coordinates b_i and observable values O(b_i):

**Step 1 — Sort by observable value.** Order all points: O(b_{(1)}) ≤ O(b_{(2)}) ≤ ... ≤ O(b_{(N)}).

**Step 2 — Define ε range.** Estimate Δπ = median positive step in the sorted sequence. Set ε over [Δπ/10, span(O)] log-spaced (recommended: 200 steps).

**Step 3 — Build groups.** For each ε, group consecutive sorted points into maximal intervals. Points i and i+1 are in the same group iff |O(b_{(i+1)}) − O(b_{(i)})| ≤ ε. Groups break wherever a gap > ε appears in the sorted sequence.

**Step 4 — Accumulate height.** For each point b_i, accumulate across all ε levels:

$$h(b_i) = \sum_\varepsilon \sum_{C \ni b_i} (|C| - 1)$$

where |C| is the number of members in the group containing b_i at that ε. The weight (|C|−1) is zero for isolated points and grows with group size.

**Step 5 — Map to BC space.** Plot h(b_i) as a function of BC coordinates (κ, σ, ...).

---

## Interpretation

**High h(b_i):** The point is embedded in large groups across many ε scales — it lies deep inside a stable regime. The observable is insensitive to BC perturbations of typical size at this location.

**Low h(b_i):** The point is isolated at most ε scales — it lies near a regime transition, where the observable changes steeply with BC. Cover elements are small near boundaries.

**Contour lines of h:** In BC space, contour lines of h run roughly parallel to the regime boundary. h encodes *distance from the transition*, not regime identity.

---

## Relationship to the Cover-Stability Criterion

The ARW cover-height construction uses contiguous interval grouping in sorted observable space. This is an operationally efficient approximation to the formal path-connected cover C_ε (see [Cover Stability](Cover-Stability)).

**Where they agree:** For monotone observables along the BC axis — where sorting by observable value and sorting by BC value produce the same ordering — the two constructions are equivalent. All four active ARW cases (r_ss, var_rel, PLV) are approximately monotone in their primary sweep directions.

**Where they may differ:** For non-monotone observables or multi-branch BC spaces, two BC-distant points with similar observable values may be grouped together by the Čech cover but separated by the ARW construction (if an intermediate sorted point breaks the contiguity chain).

**Conclusion:** The ARW construction is adequate for all current cases and computationally efficient. For cases with complex non-monotone observable profiles, the formal C_ε construction should be preferred.

---

## 2D BC Sweeps

Cover height extends naturally to 2D parameter spaces: the observable grid is simply flattened to a 1D array, height is computed identically, and the result is projected back to the 2D BC plane.

The 2D analysis reveals features invisible in any 1D sweep: whether regime boundaries are axis-aligned or diagonal in BC space.

**Example — Kuramoto 2D:** Cover height in (κ, σ) space shows contours that track the theoretical stability band κ_c(σ) = √(8/π)·σ — a *linear* relationship between κ and σ that is invisible in any single 1D κ-sweep at fixed σ.

**Example — CASE-0004 Stuart-Landau:** PLV contours in (K, λ) space trace the synchronization boundary K_c ≈ λ. This BC interaction is detectable only in the 2D cover height map.

**Example — CASE-0002 Pendulum:** Cover height contours run diagonally in (κ, γ) space, indicating that the regime boundary is a joint condition on both BCs — neither κ nor γ alone determines the regime.

---

## Invisible Regimes

A regime that exists only within a narrow ε-window — too narrow for a standard ε-sweep to reliably detect — still contributes to h(b_i). A local elevation in the cover height map can flag narrow-window regimes even when no individual ε shows a stable plateau.

This is the primary motivation for cover height: it is a pre-filter for the ε-sweep, suggesting where interesting ε values might be concentrated.

**Open question:** Do local maxima of h(b_i) in BC space correspond systematically to stable ε-plateaus in the N(ε) curve? If yes, cover height could automate the selection of ε candidates for the standard sweep (see Q_NEW_13 in `docs/notes/open_questions.md`).

---

## Implementation

```
Simulationen/cover_observable_space.py   — 1D cover height
Simulationen/sweep_2d_all_cases.py       — 2D BC sweep
Simulationen/cover_2d_all_cases.py       — 2D cover height
```

Key empirical result (Kuramoto 2D sweep, 2026-03-27): h_min = 62299, h_max = 117322, dynamic range 57%. Height is highest in the incoherent regime (flat observable landscape) and lowest at the transition (steep gradient, small cover elements).
