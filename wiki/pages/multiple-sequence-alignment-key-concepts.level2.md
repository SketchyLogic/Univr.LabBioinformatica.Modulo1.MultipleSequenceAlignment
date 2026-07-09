---
tags:
  - MODULE__/MultipleSequenceAlignment
  - COMPLEXITY_LAYERS
  - EXAM_PREP
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Key Concepts — Multiple Sequence Alignment · livello 2: il funzionamento

> [!Info] Set a livelli · Precedente: [[multiple-sequence-alignment-key-concepts.level1]] · Prossimo: [[multiple-sequence-alignment-key-concepts.level3]]

Oltre ai nomi ([[multiple-sequence-alignment-key-concepts.level1|livello 1]]): **come**
funzionano i metodi e **come** si migliorano a vicenda.

## Procedura — Feng–Doolittle / ClustalW

1. **Fase 1**: allinea **tutte le coppie** (NW) → % identità → distanze ($100-\text{SI}\%$) →
   **matrice delle distanze**. Costo: [[number-of-pairwise-alignments|$\frac{n(n-1)}{2}$]] coppie.
2. **Fase 2**: **neighbor-joining** sulla matrice → **[[guide-tree|albero guida]]** (ordine
   di unione).
3. **Fase 3**: allinea lungo l'albero, dalle 2 più simili in poi, unendo
   **[[profile-profile-alignment|profili]]** (score = media BLOSUM62 su tutte le coppie);
   [[once-a-gap-always-a-gap|gap fissi]].
   - La "**W**" di [[clustalw|ClustalW]] = pesi sulle sequenze + gap posizione-specifici +
     matrice scelta per divergenza.

## Come ogni famiglia migliora la precedente

- **Esatti → progressivi**: si rinuncia all'ottimo ($O(L^N)$) per un'euristica veloce, ma
  nasce il difetto **greedy** ([[once-a-gap-always-a-gap|"un gap è per sempre"]]).
- **Progressivi → iterativi**: [[iterative-alignment-methods|MUSCLE/MAFFT]] calcolano una
  bozza e la **raffinano** (riaprono i gap) finché lo score **converge**. MAFFT trova le
  regioni omologhe con la **FFT**; MUSCLE è progressivo+iterativo e velocissimo.
- **Progressivi → consistenza**: [[consistency-based-alignment|T-Coffee/ProbCons]] impongono
  $A\sim B, B\sim C \Rightarrow A\sim C$ usando **tutte** le sequenze. T-Coffee costruisce una
  **libreria** di vincoli (primari = similarità, estesi = coerenza via terzi); ProbCons usa
  **pair-HMM** + probabilità a posteriori.
- **+ struttura**: [[expresso-structure-based-alignment|Expresso]] aggiunge vincoli **3D**
  (la struttura si conserva più della sequenza).

## Procedura — benchmarking

1. Riferimenti a **struttura 3D nota** → definiscono i "veri" omologhi.
2. Testa su **casi diversi** (simili, divergenti, molti gap, outlier).
3. Confronta con **SP score** (coppie) e **TC score** (colonne); dataset
   **[[balibase|BAliBASE]]**.

## Perché è utile un profile-HMM

Un [[profile-hmm.level1|profile-HMM]] modella una **famiglia** posizione per posizione (stati
**Match/Insert/Delete**), più espressivo di PAM/BLOSUM: in **Pfam** rappresenta/cerca
famiglie, in **ProbCons** (pair-HMM) guida l'allineamento.

## Read aloud
Al secondo livello ci concentriamo sul come. ClustalW segue tre fasi: prima allinea tutte le
coppie e ne ricava una matrice di distanze, poi da questa costruisce l'albero guida con il
neighbor-joining, infine allinea le sequenze lungo l'albero, unendo gruppi già allineati che
chiamiamo profili, tenendo fissi i gap. La lettera W indica i miglioramenti: pesi sulle
sequenze, penalità di gap che cambiano con la posizione, e scelta della matrice in base alla
divergenza. Poi vediamo come ogni famiglia migliora la precedente: gli iterativi come MUSCLE e
MAFFT riaprono le scelte e raffinano finché la soluzione converge; quelli basati sulla
consistenza come T-Coffee e ProbCons pretendono coerenza su tutte le sequenze; e la struttura,
con Expresso, aggiunge l'informazione tridimensionale. Infine il benchmarking: si parte da
allineamenti di riferimento a struttura nota, si testano casi diversi, e si misura con i
punteggi SP e TC sul database BAliBASE.
