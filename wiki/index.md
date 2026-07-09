---
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Index — Multiple Sequence Alignment

Table of contents del vault. Percorso di studio consigliato: [[study_path]].

## Pagine (`wiki/pages/`)

- [[teoria-l7-multiple-seq-align]] — riassunto della sorgente L7.
- [[multiple-sequence-alignment]] — **arc page**: percorso completo dell'arco.
- [[msa-method-families]] — pagina-concetto: tabella comparativa delle 5 famiglie di metodi.
- **Key Concepts (recap a livelli)** — ripasso d'esame in 3 profondità:
  [[multiple-sequence-alignment-key-concepts.level1|L1 essenziale]] ·
  [[multiple-sequence-alignment-key-concepts.level2|L2 funzionamento]] ·
  [[multiple-sequence-alignment-key-concepts.level3|L3 padronanza]].

## Glossary — fondamenti

- [[multiple-sequence-alignment]] — cos'è un MSA (≥3 seq, residui omologhi in colonna).
- [[msa-uses-and-advantages]] — perché è più sensibile del pairwise; usi.
- [[exact-msa-methods]] — l'ottimo esatto è $O(L^N)$/NP-completo.

## Glossary — metodi progressivi

- [[progressive-alignment]] — unire le sequenze una alla volta lungo l'albero guida.
- **feng-doolittle-algorithm** *(set a livelli 🔺)*:
  [[feng-doolittle-algorithm.level1|L1]] · [[feng-doolittle-algorithm.level2|L2]] ·
  [[feng-doolittle-algorithm.level3|L3]] — le 3 fasi.
- [[guide-tree]] — l'albero che ordina i passi.
- [[profile-profile-alignment]] — allineare due gruppi (score medio BLOSUM62).
- [[once-a-gap-always-a-gap]] — la regola "un gap è per sempre" (greedy).
- [[clustalw]] — il capostipite progressivo e la "W".

## Glossary — metodi iterativi

- [[iterative-alignment-methods]] — raffinare finché converge.
- [[muscle]] — progressivo + iterativo, velocissimo.
- [[mafft]] — regioni omologhe via FFT.

## Glossary — consistenza e HMM

- [[consistency-based-alignment]] — il concetto A–B–C.
- [[t-coffee]] — vincoli primari/estesi da libreria.
- [[probcons]] — consistenza + pair-HMM (più accurato).
- **profile-hmm** *(set a livelli 🔺)*: [[profile-hmm.level1|L1]] ·
  [[profile-hmm.level2|L2]] · [[profile-hmm.level3|L3]] — HMM di famiglia (Pfam/ProbCons).

## Glossary — struttura, benchmarking, tool

- [[expresso-structure-based-alignment]] — allineare con la struttura 3D.
- [[msa-benchmarking]] — strategia di valutazione (SP/TC).
- [[balibase]] — il database di riferimento.
- [[msa-visualization-tools]] — JalView, WebLogo.

## Esercizi (`Executable/Exercise`)

- [[number-of-pairwise-alignments]] — quante coppie per $n$ sequenze ($\frac{n(n-1)}{2}$).
- [[guide-tree-clustering-exercise]] — dalla matrice distanze all'albero guida.

## Source maps (`wiki/sourcemaps/`)

- [[teoria-l7-multiple-seq-align]] — crosswalk raw→wiki della lezione L7.

---

**Legenda** — 🔺 = *set a livelli* ([`complexity-layers`](../_skills/complexity-layers.md)):
un concetto in 3 file `.level1/2/3`, da *essenziale* a *padronanza*.
