# ARW Kanonische Knowledgebase

**Allgemeine Regime-Wissenschaft (ARW)** — Wiki-Übersicht

Dieses Wiki extrahiert das kanonische Wissen aus dem ARW-Forschungsrepository. Es ist als Nachschlagewerk strukturiert: von den Grundkonzepten über die formale Theorie bis zu den empirischen Fällen.

---

## Navigation

### Grundlagen
- [01 — Was ist ARW?](01_Was_ist_ARW.md) — Motivation, Kernidee, ARW vs. ART
- [02 — Das Scope-Tupel S = (B, Π, Δ, ε)](02_Scope_Tupel.md) — Die vier Komponenten einer Beschreibung
- [03 — Der ARW-Operator](03_ARW_Operator.md) — A(S) = R_S, formale Grundlage
- [04 — Regime und Regime-Partition](04_Regime_und_Partition.md) — Was ist ein Regime? Was ist eine Partition?

### Taxonomie
- [05 — BC-Taxonomie: Die sechs Randbedingungsklassen](05_BC_Taxonomie.md) — Restriction, Coupling, Symmetry Breaking, Dissipation, Forcing, Aggregation
- [06 — Partitionstypen](06_Partitionstypen.md) — Binär, Sequenziell, Geclustert, Multi-stabil, Hierarchisch

### Messung & Analyse
- [07 — Transfer-Metriken](07_Transfer_Metriken.md) — Φ, TBS_norm, RCD, PCI, SDI
- [08 — Falsifikationsschema](08_Falsifikationsschema.md) — F0 bis F4: Wann wird ein Regime-Anspruch abgelehnt?
- [09 — Observable-Analyse](09_Observable_Analyse.md) — R(π), Z(π), Pre-Scopal Substrate, Latente Freiheitsgrade

### Erweiterte Theorie
- [10 — Emergenz](10_Emergenz.md) — ARW-Definition, Emergenzsequenz, empirischer Fall
- [11 — ε und Scope-Auflösung](11_Epsilon_Auflösung.md) — Plateau-Struktur, Robustheitsfenster

### Empirische Cases
- [12 — Cases-Übersicht](12_Cases_Uebersicht.md) — Alle dokumentierten Cases, Status, BC-Klassen

---

## Kanonische Kernformeln auf einen Blick

```
Scope-Tupel:     S = (B, Π, Δ, ε)
ARW-Operator:    A(S) = R_S
Regime-Relation: x ~_S y  ⟺  d_Π(x,y) ≤ ε  für alle δ ∈ Δ
Partition:       R_S = X_B / ~_S
Admissibilität:  ∀i ∃j: Rᵢ ⊆ R'ⱼ  (jede Klasse liegt vollständig in der neuen Partition)
Emergenz:        ∃x: [x]_S ⊄ [x]_S'  (mindestens eine Klasse überspannt eine neue Grenze)
```

---

## Grundsatz

> Eine Regime-Partition ist **niemals** eine Eigenschaft des Systems allein.  
> Sie ist immer eine Eigenschaft des Tripels **(System, Observable, Auflösung)**.  
> Ein Regime-Anspruch ohne spezifiziertes S = (B, Π, Δ, ε) ist unvollständig.

---

*Extrahiert aus dem ARW-Forschungsrepository (github.com/superphyper/arw-repo). Alle kanonischen Definitionen aus `docs/glossary/scope.md`, alle BC-Klassendefinitionen aus `docs/bc_taxonomy/boundary_condition_classes.md`.*

