---
tags:
  - TYPE__/Concept/Procedure
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - COMPLEXITY_LAYERS
  - EXAM_PREP
foundational: 4
prereqs: 1
density: 1
value: 5
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Feng–Doolittle — livello 1: l'essenziale

> [!Info] Set a livelli · Prossimo: [[feng-doolittle-algorithm.level2]]

L'**algoritmo di Feng–Doolittle (1987)** è lo schema alla base dell'
[[progressive-alignment|allineamento progressivo]] (quello di [[clustalw|ClustalW]]). Fa un
allineamento multiplo in **3 fasi**, da memorizzare:

1. **Allineamenti a coppie** di tutte le sequenze → **matrice delle distanze**.
2. **Albero guida** costruito dalla matrice delle distanze.
3. **Allineamento progressivo** lungo l'albero: prima le sequenze più **simili**, poi le più
   distanti.

E una regola d'oro: **[[once-a-gap-always-a-gap|"un gap è per sempre"]]** — le indel già
inserite non si tolgono più.

> [!Hint] Mnemonico.
> **Coppie → Albero → Progressione.** "Prima misuro tutte le distanze, poi disegno l'albero,
> poi allineo seguendolo, dalle sequenze gemelle alle più lontane."

# TLDR

Feng–Doolittle allinea molte sequenze in 3 fasi — (1) coppie → matrice distanze, (2) albero
guida, (3) allineamento progressivo dalle più simili alle più distanti — tenendo fissi i gap
già posti.

# Recitation Anchors

- **3 fasi**: coppie/distanze → albero guida → progressione
- Ordine: **simili prima, distanti poi**
- Regola **"un gap è per sempre"**
- È lo schema di **ClustalW** (1987, Feng & Doolittle)
