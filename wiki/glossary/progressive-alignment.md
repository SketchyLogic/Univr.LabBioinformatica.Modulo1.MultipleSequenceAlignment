---
tags:
  - TYPE__/Concept/Procedure
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 5
prereqs: 2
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

# progressive-alignment

L'**allineamento progressivo** è la principale euristica per il
[[multiple-sequence-alignment|MSA]]: invece di allineare tutte le sequenze in un colpo solo
(intrattabile, [[exact-msa-methods]]), le **combina una alla volta**, seguendo l'ordine di
un **albero guida** ([[guide-tree]]).

**Idea centrale**: si parte dalle due sequenze **più simili** (più facili da allineare
bene) e si aggiungono via via le altre, dalla più vicina alla più distante, unendo di volta
in volta allineamenti in **profili** ([[profile-profile-alignment]]). L'albero guida —
analogo a un albero filogenetico ma calcolato solo per stabilire l'ordine — dice **in che
sequenza procedere**.

Lo schema è quello di **[[feng-doolittle-algorithm|Feng–Doolittle (1987)]]**, in 3 fasi:
1. allineamenti a **coppie** globali → matrice delle **distanze**;
2. **albero guida** dalla matrice (neighbor-joining);
3. **allineamento progressivo** lungo l'albero, con la regola
   **[[once-a-gap-always-a-gap|"un gap è per sempre"]]** (le indel già poste restano fisse).

Capostipiti: **[[clustalw|ClustalW / Clustal Omega]]** e **[[muscle|MUSCLE]]**.

> [!Caution] Il difetto: è **greedy**.
> Ogni passo è una decisione **definitiva**: un errore commesso presto (allineando le
> sequenze vicine) si **propaga** e non viene più corretto. È il limite che i metodi
> [[iterative-alignment-methods|iterativi]] e [[consistency-based-alignment|di consistenza]]
> cercano di superare.

# TLDR

L'allineamento progressivo combina le sequenze una alla volta seguendo un albero guida —
dalle più simili alle più distanti — unendo profili; è veloce ma **greedy**, quindi gli
errori iniziali si propagano. Schema canonico: Feng–Doolittle in 3 fasi (ClustalW).

# Recitation Anchors

- Combina le sequenze **una alla volta**, non tutte insieme
- Ordine dato dall'**albero guida**: dalle più **simili** alle più **distanti**
- Unisce **profili** ([[profile-profile-alignment]])
- Schema **[[feng-doolittle-algorithm|Feng–Doolittle]]**: coppie → albero → progressione
- Regola **"un gap è per sempre"**
- **Greedy** → errori iniziali si **propagano**
- Esempi: **ClustalW/Clustal Omega**, **MUSCLE**

> [!Cool] Cool fact
> L'articolo originale di Feng & Doolittle (1987) che introdusse l'allineamento progressivo
> si intitolava *"Progressive sequence alignment as a prerequisite to correct phylogenetic
> trees"*: l'allineamento nacque esplicitamente **al servizio della filogenesi**, non come
> fine a sé stesso. [source](https://pubmed.ncbi.nlm.nih.gov/3118049/)

# Read aloud

KP.0.Definition: Cos'è l'allineamento progressivo.
L'allineamento progressivo è il trucco che usiamo per aggirare l'impossibilità di allineare
molte sequenze in un colpo solo. Invece di affrontarle tutte insieme, le combiniamo una
alla volta, seguendo un ordine deciso in anticipo.

KP.1.Concept: Dalle più simili alle più distanti.
L'ordine non è casuale: partiamo dalle due sequenze più simili tra loro, quelle che sappiamo
allineare bene con sicurezza, e poi aggiungiamo le altre una per una, dalla più vicina alla
più lontana. A dirci questo ordine è l'albero guida, che assomiglia a un albero filogenetico
ma serve solo a stabilire la sequenza dei passi.

KP.2.Procedure: Tre fasi.
Lo schema classico, quello di Feng e Doolittle del 1987, ha tre fasi: prima si allineano
tutte le coppie e si misura quanto sono distanti; poi da queste distanze si costruisce
l'albero guida; infine si allineano le sequenze progressivamente lungo l'albero, unendo di
volta in volta gruppi già allineati, che chiamiamo profili.

KP.3.Concept: Il difetto — è avido.
C'è però un prezzo. Ogni passo è una decisione definitiva: dove metti un gaps all'inizio,
lì resta per sempre. Questo rende il metodo avido, greedy: se sbagli presto, quando allinei
le sequenze vicine, l'errore si trascina fino alla fine senza essere più corretto. È
proprio questo limite che i metodi iterativi e quelli basati sulla consistenza cercano di
superare.

KP.4.CoolFact: Nato per la filogenesi.
E qui il fatto curioso: l'articolo che ha inventato l'allineamento progressivo si
intitolava, tradotto, "l'allineamento progressivo come prerequisito per alberi
filogenetici corretti". L'allineamento multiplo è nato esplicitamente al servizio della
filogenesi, non come scopo a sé.

# Question and Answer

Q. Qual è l'idea centrale dell'allineamento progressivo?
A. Combinare le sequenze **una alla volta**, seguendo un **albero guida**, partendo dalle
più simili e aggiungendo via via le più distanti.

Q. A cosa serve l'albero guida in questo contesto?
A. A stabilire **l'ordine** in cui unire sequenze e gruppi; non è (ancora) un albero
filogenetico definitivo, solo una guida procedurale.

Q. Perché si parte dalle sequenze più simili?
A. Perché sono le più **facili da allineare correttamente**: si fissano prima le decisioni
affidabili, riducendo gli errori che poi si propagherebbero.

Q. Cosa si intende dicendo che l'allineamento progressivo è "greedy"?
A. Che ogni passo prende una decisione **definitiva** e mai rivista: un errore iniziale si
**propaga** irreversibilmente.

Q. Quali sono le 3 fasi dello schema Feng–Doolittle?
A. (1) Allineamenti a coppie → matrice delle distanze; (2) albero guida; (3) allineamento
progressivo lungo l'albero. Dettaglio in [[feng-doolittle-algorithm]].

Q. Cita due programmi progressivi.
A. **ClustalW/Clustal Omega** e **MUSCLE**.

Q. Quali famiglie di metodi nascono per correggere il difetto greedy?
A. I metodi **iterativi** (ri-allineano finché migliora) e quelli **basati sulla
consistenza** (usano l'informazione di tutte le sequenze).
