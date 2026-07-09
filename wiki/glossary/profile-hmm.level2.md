---
tags:
  - TYPE__/Concept/Model
  - PATH__/Math/Probability/HMM
  - MODULE__/MultipleSequenceAlignment
  - COMPLEXITY_LAYERS
  - EXAM_PREP
foundational: 4
prereqs: 3
density: 3
value: 4
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Profile-HMM — livello 2: il funzionamento

> [!Info] Set a livelli · Precedente: [[profile-hmm.level1]] · Prossimo: [[profile-hmm.level3]]

Oltre a *cos'è* ([[profile-hmm.level1|livello 1]]), ecco **com'è fatto** un profile-HMM e
**come si usa**.

**I tre tipi di stato.** Un profile-HMM ha, per ogni posizione (colonna) dell'allineamento,
tre stati che modellano ciò che l'evoluzione può fare:
- **Match (M)** — posizione **conservata**: emette un amminoacido secondo le sue frequenze
  in quella colonna (es. quasi sempre cisteina → alta probabilità per C).
- **Insert (I)** — **inserzione**: residui extra non presenti nel modello di famiglia.
- **Delete (D)** — **delezione**: una posizione del modello **saltata** (stato "silente",
  non emette).

Passando da uno stato al successivo (probabilità di **transizione**) ed emettendo residui
(probabilità di **emissione**), il modello genera — con probabilità diverse — tutte le
sequenze compatibili con la famiglia.

**Come si costruisce e si usa (Pfam).** Da un **allineamento seed** curato si stima il
profile-HMM (con **HMMER**): le colonne conservate diventano stati Match con le loro
frequenze, le regioni variabili stati Insert/Delete. Poi il modello **cerca** in un database:
una nuova sequenza che "matcha" con **buon punteggio** appartiene a quella famiglia/dominio.

**Perché batte una matrice fissa.** [[pam-blosum|PAM/BLOSUM]] usa **lo stesso** punteggio
ovunque; il profile-HMM sa che *questa* colonna tollera solo cisteina e *quest'altra* è
libera → cattura il **pattern di conservazione specifico** della famiglia.

# TLDR

Un profile-HMM ha per ogni colonna tre stati — Match (conservato, emette), Insert
(inserzioni), Delete (delezioni, silente) — con probabilità di transizione ed emissione. In
Pfam si stima da un allineamento seed (HMMER) e si usa per cercare/classificare sequenze;
batte PAM/BLOSUM perché modella la conservazione colonna per colonna.

# Recitation Anchors

- Tre stati per colonna: **Match** (conservato, emette) · **Insert** (inserzioni) · **Delete** (delezione, silente)
- Probabilità di **transizione** (stato→stato) + **emissione** (stato→residuo)
- **Pfam**: stimato da **allineamento seed** con **HMMER**; cerca/classifica sequenze
- "Match con buon punteggio" ⇒ appartiene alla **famiglia/dominio**
- Vantaggio su PAM/BLOSUM: conservazione **posizione-specifica**, non fissa
