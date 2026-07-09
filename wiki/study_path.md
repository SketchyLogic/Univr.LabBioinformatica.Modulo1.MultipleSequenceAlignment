---
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Study path — Multiple Sequence Alignment

Ordine di studio consigliato. Per un ripasso veloce salta al recap a livelli.

## 1. Inquadramento (perché e cosa)
1. [[multiple-sequence-alignment]] — la definizione.
2. [[msa-uses-and-advantages]] — a cosa serve.
3. [[exact-msa-methods]] — perché servono le euristiche.

## 2. Il cuore: allineamento progressivo (ClustalW)
4. [[progressive-alignment]] — l'idea generale.
5. [[feng-doolittle-algorithm.level1|Feng–Doolittle L1]] → [[feng-doolittle-algorithm.level2|L2]] → [[feng-doolittle-algorithm.level3|L3]] — le 3 fasi, in profondità crescente.
6. [[guide-tree]] + esercizio [[guide-tree-clustering-exercise]].
7. [[profile-profile-alignment]] — unire i gruppi.
8. [[once-a-gap-always-a-gap]] — la regola e il difetto greedy.
9. [[clustalw]] + esercizio [[number-of-pairwise-alignments]].

## 3. Come si fa meglio di ClustalW
10. [[iterative-alignment-methods]] → [[muscle]] → [[mafft]].
11. [[consistency-based-alignment]] → [[t-coffee]] → [[probcons]].
12. [[profile-hmm.level1|profile-HMM L1]] → [[profile-hmm.level2|L2]] → [[profile-hmm.level3|L3]] — il modello probabilistico dietro ProbCons/Pfam.
13. [[expresso-structure-based-alignment]] — l'aggancio alla struttura 3D.

## 4. Scegliere e visualizzare
14. [[msa-benchmarking]] → [[balibase]].
15. [[msa-visualization-tools]] — JalView, WebLogo.

## 5. Sintesi e ripasso
16. [[msa-method-families]] — la tabella comparativa.
17. Recap a livelli: [[multiple-sequence-alignment-key-concepts.level1|L1]] →
    [[multiple-sequence-alignment-key-concepts.level2|L2]] →
    [[multiple-sequence-alignment-key-concepts.level3|L3]].

> [!Hint] Strategia d'esame.
> Prima di un esame, leggi il recap **L1** (essenziale), poi **L2** (funzionamento), poi
> **L3** (padronanza): tre passate a profondità crescente sullo stesso materiale.
