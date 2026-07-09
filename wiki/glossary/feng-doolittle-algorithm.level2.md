---
tags:
  - TYPE__/Concept/Procedure
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - COMPLEXITY_LAYERS
  - EXAM_PREP
foundational: 4
prereqs: 3
density: 3
value: 5
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Feng–Doolittle — livello 2: il funzionamento

> [!Info] Set a livelli · Precedente: [[feng-doolittle-algorithm.level1]] · Prossimo: [[feng-doolittle-algorithm.level3]]

Oltre a *quali* sono le 3 fasi ([[feng-doolittle-algorithm.level1|livello 1]]), ecco **cosa
fa e perché** ciascuna.

**Fase 1 — allineamenti a coppie → distanze.** Si allineano **tutte le coppie** di sequenze
con [[needleman-wunsch|Needleman–Wunsch]] (allineamento globale, programmazione dinamica) e
se ne valuta lo score, tipicamente in **% di identità**. Le similarità si **convertono in
distanze** (es. $d = 100 - \text{SI}\%$, la percentuale di residui diversi) perché è più
semplice e intuitivo lavorare con le distanze. Risultato: la **matrice delle distanze**.

**Fase 2 — albero guida.** Dalla matrice si costruisce l'**[[guide-tree|albero guida]]** con
un clustering (**neighbor-joining**): le sequenze più vicine finiscono su rami adiacenti.
L'albero dice **in che ordine** unire le sequenze.

**Fase 3 — allineamento progressivo.** Si segue l'albero:
- si parte dalle **due sequenze più simili**;
- si aggiunge la sequenza (o il **gruppo**) successivo più vicino, e così via, finché tutte
  sono nell'MSA;
- unire due gruppi è un [[profile-profile-alignment|allineamento profilo-profilo]]: stessa
  DP dei due-sequenze, ma lo score di cella è la **media** dei punteggi (BLOSUM62) su tutte
  le coppie di residui delle due colonne;
- vale **[[once-a-gap-always-a-gap|"un gap è per sempre"]]**: le indel già poste restano
  fisse.

> [!Example] Perché convertire in distanza?
> Due sequenze con 82% di identità distano $100 - 82 = 18$. Più due sequenze sono simili,
> più la loro distanza è piccola → nell'albero finiscono vicine, e vengono allineate per
> prime.

# TLDR

Fase 1: NW su tutte le coppie → % identità → distanze ($100-\text{SI}\%$) → matrice. Fase 2:
neighbor-joining sulla matrice → albero guida. Fase 3: si allinea lungo l'albero unendo
profili (score = media BLOSUM62 sulle coppie), tenendo fissi i gap.

# Recitation Anchors

- Fase 1: **NW** su tutte le coppie → % identità → **distanza** $100-\text{SI}\%$ → matrice
- Fase 2: **neighbor-joining** → albero guida (ordine di unione)
- Fase 3: parti dalle 2 più simili, aggiungi il gruppo più vicino, ...
- Unione gruppi = **profilo-profilo** (score = **media** BLOSUM62 su tutte le coppie)
- **Gap fissi** durante tutta la progressione
