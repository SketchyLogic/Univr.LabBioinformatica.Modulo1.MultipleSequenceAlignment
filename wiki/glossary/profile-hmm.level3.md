---
tags:
  - TYPE__/Concept/Model
  - PATH__/Math/Probability/HMM
  - MODULE__/MultipleSequenceAlignment
  - COMPLEXITY_LAYERS
  - EXAM_PREP
foundational: 4
prereqs: 5
density: 5
value: 4
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Profile-HMM — livello 3: la padronanza

> [!Info] Set a livelli · Precedente: [[profile-hmm.level2]]

Oltre al *come* ([[profile-hmm.level2|livello 2]]), i **dettagli formali**, i confronti e le
domande critiche.

**I due insiemi di parametri.**
- **Emissione** $e_k(a)$: probabilità che lo stato $k$ (un Match) emetta l'amminoacido $a$.
  Per uno stato Match della colonna "cisteina": $e_M(\text{C}) \approx 1$, gli altri $\approx 0$.
- **Transizione** $a_{kl}$: probabilità di passare dallo stato $k$ allo stato $l$ (es.
  $M_i \to M_{i+1}$, oppure $M_i \to D_{i+1}$ per saltare una colonna, o $M_i \to I_i$ per
  inserire). Gli stati **Delete** sono **silenti** (non emettono).
La probabilità che il modello generi una sequenza lungo un cammino di stati è il **prodotto**
di tutte le transizioni ed emissioni incontrate.

**Algoritmi (accenno).** Allineare una sequenza al modello = trovare il cammino di stati più
probabile → **Viterbi**; valutare quanto la sequenza appartiene alla famiglia = sommare su
tutti i cammini → **forward**. Sono varianti di programmazione dinamica, come
Needleman–Wunsch ma su stati probabilistici.

**Pair-HMM e ProbCons.** [[probcons|ProbCons]] usa un **pair-HMM**: un HMM che emette *coppie*
di residui e modella l'allineamento di **due** sequenze. Con l'algoritmo forward-backward
calcola la **probabilità a posteriori** $P(x_i \sim y_j \mid x, y)$ che due residui siano
allineati; la **trasformazione di consistenza** su terze sequenze raffina queste probabilità.
È lo stesso strumento (HMM) usato in Pfam per *rappresentare/cercare* famiglie e in ProbCons
per *guidare* l'allineamento.

**Domande critiche tipiche:**
- *"Perché un profile-HMM è meglio di PAM/BLOSUM?"* → cattura la conservazione
  **posizione-specifica** e modella esplicitamente **inserzioni/delezioni** con probabilità
  proprie, invece di un unico punteggio di gap.
- *"A cosa serve l'allineamento seed?"* → è il **training set** curato da cui si stimano i
  parametri; la qualità del modello dipende dalla sua qualità.
- *"HMM in generale, in Pfam, in ProbCons — che rapporto?"* → **stesso** strumento
  probabilistico, due scopi: **rappresentare/cercare** famiglie (Pfam) vs **guidare**
  l'allineamento (ProbCons).

# TLDR

Un profile-HMM ha parametri di emissione $e_k(a)$ e transizione $a_{kl}$; la probabilità di
una sequenza è il prodotto lungo il cammino di stati (Viterbi/forward per allineare/valutare).
ProbCons usa un pair-HMM per stimare le probabilità a posteriori di allineamento, poi le
raffina con la consistenza. Batte PAM/BLOSUM perché modella conservazione e indel
posizione-specifiche.

# Recitation Anchors

- Parametri: **emissione** $e_k(a)$ + **transizione** $a_{kl}$; Delete **silenti**
- Prob. sequenza = **prodotto** di transizioni × emissioni lungo il cammino
- Algoritmi: **Viterbi** (cammino migliore) · **forward** (somma su cammini)
- **Pair-HMM** (ProbCons): prob. a posteriori $P(x_i\sim y_j)$ via forward-backward + consistenza
- Vs PAM/BLOSUM: conservazione + indel **posizione-specifiche**
- Seed alignment = training set; HMM = **stesso** strumento in Pfam (cerca) e ProbCons (allinea)
