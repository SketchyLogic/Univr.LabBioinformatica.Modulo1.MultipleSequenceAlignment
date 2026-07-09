---
tags:
  - TYPE__/Concept/Procedure
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - COMPLEXITY_LAYERS
  - EXAM_PREP
foundational: 4
prereqs: 5
density: 5
value: 5
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Feng–Doolittle — livello 3: la padronanza

> [!Info] Set a livelli · Precedente: [[feng-doolittle-algorithm.level2]]

Oltre al *come* ([[feng-doolittle-algorithm.level2|livello 2]]), i **dettagli critici**, i
numeri e i limiti — ciò che distingue chi ha studiato bene.

**Il costo della fase 1.** Per $n$ sequenze servono **tutti** gli allineamenti a coppie:
$$ \binom{n}{2} = \frac{n(n-1)}{2} $$
→ 5 sequenze = 10 coppie; **200 sequenze = 19 900 coppie**
([[number-of-pairwise-alignments|esercizio]]). È il motivo per cui ClustalW diventa **lento**
su molte sequenze e si preferiscono metodi più veloci (MUSCLE). Da qui in poi il costo è
dominato da questa fase quadratica, non dalla progressione.

**Perché è greedy — e dove sbaglia.** La fase 3 prende decisioni **definitive**:
- ogni gap posto è **irreversibile** ([[once-a-gap-always-a-gap|"un gap è per sempre"]]);
- gli errori commessi **presto** (sulle sequenze vicine) si **propagano** a tutto l'MSA;
- l'allineamento dipende dall'**albero guida**: un albero impreciso → ordine di unione
  sbagliato → allineamento peggiore. L'albero guida usa distanze **approssimate**, quindi
  non è garantito ottimo.

**Lo score profilo-profilo, in dettaglio.** Allineando due profili la cella $S_{ij}$ è
$$ S_{ij} = \frac{1}{|R_i|\,|C_j|}\sum_{a \in R_i}\sum_{b \in C_j} s(a,b), $$
media dei punteggi (es. BLOSUM62) su **tutte** le coppie di residui delle colonne $i,j$; poi
si cerca il percorso ottimo con la stessa DP. ClustalW **raffina** questo schema base con
pesi sulle sequenze, gap penalty posizione-specifiche e matrice scelta per divergenza
([[clustalw|la "W"]]).

**Domande critiche tipiche:**
- *"Perché convertire similarità in distanza?"* → è matematicamente più semplice/intuitivo,
  e le distanze alimentano direttamente il clustering.
- *"Feng–Doolittle garantisce l'ottimo globale?"* → **no**: è un'euristica greedy; l'ottimo
  esatto è [[exact-msa-methods|$O(L^N)$/NP-completo]].
- *"Come si superano i suoi limiti?"* → metodi [[iterative-alignment-methods|iterativi]]
  (riaprono gli allineamenti) e [[consistency-based-alignment|di consistenza]] (usano tutte
  le sequenze insieme).

# TLDR

Fase 1 costa $\frac{n(n-1)}{2}$ coppie (200 seq → 19 900): il collo di bottiglia. L'algoritmo
è greedy — gap irreversibili, errori propagati, dipendenza dall'albero guida approssimato —
e non garantisce l'ottimo; lo score profilo-profilo è una media su BLOSUM62. Iterativi e
consistency lo migliorano.

# Recitation Anchors

- Costo fase 1 = $\binom{n}{2}=\frac{n(n-1)}{2}$ → 5→10, **200→19 900**
- Greedy: gap **irreversibili**, errori **propagati**, dipende dall'**albero guida** approssimato
- **Non** garantisce l'ottimo (esatto = $O(L^N)$, NP-completo)
- Score profilo-profilo = **media BLOSUM62** su tutte le coppie
- ClustalW aggiunge pesi + gap posizione-specifici + matrice per divergenza ("W")
- Superato da **iterativi** e **consistency-based**
