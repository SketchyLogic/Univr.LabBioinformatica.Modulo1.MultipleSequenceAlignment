---
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Multiple Sequence Alignment (arco)

**Summary**: pagina di navigazione dell'arco **MultipleSequenceAlignment** — dal problema
dell'MSA alle famiglie di metodi (progressivi, iterativi, consistenza, struttura) fino al
benchmarking. Percorso di studio in ordine.
**Sources**: [[raw/Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf|Teoria L7 — Multiple Seq Alignment]].

---

## 1. Il problema

Si parte dalla definizione e dal perché serve:

- [[multiple-sequence-alignment]] — cos'è un MSA (≥3 sequenze, residui omologhi in colonna;
  omologia evolutiva *e* strutturale; non esiste l'allineamento "corretto").
- [[msa-uses-and-advantages]] — perché è più sensibile del pairwise: homology modeling,
  motivi/Pfam, regioni regolatrici, input per la filogenesi.
- [[exact-msa-methods]] — perché l'ottimo esatto è intrattabile ($O(L^N)$, NP-completo) →
  servono euristiche.

## 2. Metodi progressivi (ClustalW)

Il capostipite delle euristiche:

- [[progressive-alignment]] — combinare le sequenze una alla volta lungo un albero guida.
- [[feng-doolittle-algorithm.level1|feng-doolittle-algorithm]] — le 3 fasi (set a livelli:
  [[feng-doolittle-algorithm.level1|L1]] · [[feng-doolittle-algorithm.level2|L2]] ·
  [[feng-doolittle-algorithm.level3|L3]]).
- [[guide-tree]] — l'albero che ordina i passi (da similarità a distanza, neighbor-joining).
- [[profile-profile-alignment]] — come si allineano due gruppi (score medio su BLOSUM62).
- [[once-a-gap-always-a-gap]] — la regola "un gap è per sempre" e il difetto greedy.
- [[clustalw]] — il programma capostipite e cosa aggiunge la "W".
- [[number-of-pairwise-alignments]] *(esercizio)* — $n(n-1)/2$ coppie.
- [[guide-tree-clustering-exercise]] *(esercizio)* — dalla matrice distanze all'albero guida.

## 3. Metodi iterativi

Correggono il difetto greedy ri-allineando:

- [[iterative-alignment-methods]] — raffinare finché converge.
- [[muscle]] — progressivo + iterativo, velocissimo.
- [[mafft]] — regioni omologhe via FFT.

## 4. Metodi basati sulla consistenza (e HMM)

Usano l'informazione di tutte le sequenze:

- [[consistency-based-alignment]] — il concetto A–B–C.
- [[t-coffee]] — vincoli primari/estesi da una libreria di coppie.
- [[probcons]] — consistenza + pair-HMM (il più accurato sui benchmark).
- [[profile-hmm.level1|profile-hmm]] — HMM di famiglia in Pfam e ProbCons (set a livelli:
  [[profile-hmm.level1|L1]] · [[profile-hmm.level2|L2]] · [[profile-hmm.level3|L3]]).

## 5. Struttura, benchmarking, tool

Come scegliere e visualizzare:

- [[expresso-structure-based-alignment]] — allineare con la struttura 3D (Expresso/T-Coffee).
- [[msa-benchmarking]] — la strategia di valutazione (SP/TC score).
- [[balibase]] — il database di riferimento.
- [[msa-visualization-tools]] — JalView, WebLogo.

## Related pages
- [[msa-method-families]] — tabella comparativa delle 4+1 famiglie di metodi.
- [[multiple-sequence-alignment-key-concepts.level1|Key Concepts (recap a livelli)]] — ripasso
  d'esame in 3 profondità.

## Other sources
- EBI Clustal Omega — https://www.ebi.ac.uk/jdispatcher/msa/clustalo
- EBI MUSCLE — https://www.ebi.ac.uk/Tools/msa/muscle/
- T-Coffee — https://tcoffee.org

## Test yourself
La batteria completa di domande è nel recap
[[multiple-sequence-alignment-key-concepts.level3|Key Concepts — livello 3]] e in fondo a
ciascuna glossary (`# Question and Answer`).

## Read aloud
Questa è una pagina di navigazione: per il ripasso parlato usa i `# Read aloud` delle singole
glossary o il recap a livelli. In breve, l'arco racconta una sola storia: allineare molte
sequenze in modo esatto è impossibile, quindi si usano euristiche. La prima è l'allineamento
progressivo di ClustalW, che unisce le sequenze una alla volta seguendo un albero guida, ma è
avido e propaga gli errori. I metodi iterativi come MUSCLE e MAFFT correggono ri-allineando;
quelli basati sulla consistenza come T-Coffee e ProbCons usano tutte le sequenze insieme; e
quando c'è la struttura 3D la si sfrutta con Expresso. Alla fine, per scegliere, si fa
benchmarking su BAliBASE — e la morale è che non esiste il programma migliore in assoluto.
