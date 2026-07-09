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

# Key Concepts — Multiple Sequence Alignment · livello 3: la padronanza

> [!Info] Set a livelli · Precedente: [[multiple-sequence-alignment-key-concepts.level2]]

Oltre al funzionamento ([[multiple-sequence-alignment-key-concepts.level2|livello 2]]): le
**domande critiche**, i **numeri** e i **trade-off** che distinguono chi ha studiato bene.

## Numeri da ricordare

- Costo esatto: $O(L^N)$, **NP-completo**; già **~5 sequenze** = intrattabile.
- Coppie in fase 1: $\frac{n(n-1)}{2}$ → **5→10**, **200→19 900**.
- **30% identità di sequenza ≈ 50% residui** strutturalmente sovrapponibili.
- ClustalW **1994**; Feng–Doolittle **1987**; T-Coffee **2000**.
- Metriche: **SP** (coppie) e **TC** (colonne) su **BAliBASE**.

## Domande & risposte critiche

Q. Perché l'MSA esatto è impraticabile, e come si classifica formalmente?
A. Costa $O(L^N)$ (ipercubo a $N$ dimensioni) ed è **NP-completo**; da ~5 sequenze è
intrattabile → euristiche.

Q. In che senso il progressivo è "greedy" e dove sbaglia?
A. Ogni gap è **irreversibile** ([[once-a-gap-always-a-gap|"un gap è per sempre"]]); errori
sulle sequenze vicine si **propagano**; dipende da un [[guide-tree|albero guida]] approssimato.

Q. Come, esattamente, iterativi e consistenza correggono il progressivo?
A. Gli **iterativi** riaprono e ri-allineano finché converge; la **consistenza** impone
$A\sim B, B\sim C \Rightarrow A\sim C$ usando tutte le sequenze ([[t-coffee|libreria di
vincoli]] / [[probcons|pair-HMM + posteriori]]).

Q. Perché un [[profile-hmm.level3|profile-HMM]] batte PAM/BLOSUM?
A. Modella la conservazione **posizione-specifica** e le indel con probabilità proprie
(Match/Insert/Delete), non un punteggio unico.

Q. Qual è il rapporto tra HMM "in generale", in Pfam e in ProbCons?
A. **Stesso** strumento probabilistico: in Pfam **rappresenta/cerca** famiglie, in ProbCons
(pair-HMM) **guida** l'allineamento.

Q. "Qual è il programma migliore?" — risposta da lode.
A. **Nessuno in assoluto**: [[probcons|ProbCons]] è il più accurato su BAliBASE, MUSCLE è
velocissimo e preciso, ClustalW è il più usato ma superato; gli output divergono soprattutto
su proteine divergenti o DNA. La scelta dipende dai dati e, se c'è, dalla struttura 3D.

## Trade-off da saper discutere

| Asse | Estremi |
|------|---------|
| Velocità ↔ accuratezza | [[muscle\|MUSCLE]]/MAFFT veloci · [[probcons\|ProbCons]] accurato |
| Greedy ↔ globale | progressivo (un passo) · consistenza (tutte le sequenze) |
| Sequenza ↔ struttura | ClustalW (solo seq) · [[expresso-structure-based-alignment\|Expresso]] (3D) |

## Read aloud
Al terzo livello puntiamo alla padronanza, quella che distingue una lode. Parti dai numeri:
l'allineamento esatto costa in modo esponenziale ed è NP-completo, impraticabile già con
cinque sequenze; la prima fase di ClustalW richiede n per n meno uno diviso due allineamenti a
coppie, cioè diecimila per cinque sequenze e quasi ventimila per duecento; e ricorda che basta
il trenta per cento di identità perché metà dei residui sia sovrapponibile nello spazio. Poi
le domande critiche: perché il progressivo è avido e dove sbaglia, come iterativi e
consistenza lo correggono, perché un profile-HMM batte una matrice fissa, e che rapporto c'è
tra HMM in generale, in Pfam e in ProbCons, che è sempre lo stesso strumento usato per scopi
diversi. E la domanda che chiude il cerchio: qual è il programma migliore? La risposta giusta
è nessuno in assoluto; ProbCons è il più accurato, MUSCLE il più veloce, e la scelta dipende
dai dati e dalla struttura, quando c'è. Sapere discutere questi tre trade-off, velocità contro
accuratezza, avido contro globale, sequenza contro struttura, è ciò che ti fa padroneggiare
l'argomento.
