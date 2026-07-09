---
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Source map — Teoria L7 — Multiple Seq Alignment

**Summary**: crosswalk raw→wiki della lezione **L7** (13 slide) sull'allineamento multiplo.
Copre definizione, usi, le famiglie di metodi (esatti/progressivi/iterativi/consistenza/
struttura) e il benchmarking. Riassunto discorsivo in
[[teoria-l7-multiple-seq-align|pagina della sorgente]].
**Sources**: [[raw/Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf|Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf]].

---

## Coverage table

| Raw span | Topic | Wiki targets | `PATH__` |
|----------|-------|--------------|----------|
| slide 1 | Schema lezione / famiglie di metodi | [[msa-method-families]] | `Bioinformatics/SequenceAnalysis` |
| slide 2 | Definizione di MSA; 30%≈50% | [[multiple-sequence-alignment]] | `Bioinformatics/SequenceAnalysis` |
| slide 3 | Usi/vantaggi; feature conservate | [[msa-uses-and-advantages]] | `Bioinformatics/SequenceAnalysis` |
| slide 4 | Metodi esatti / esplosione esponenziale | [[exact-msa-methods]] | `Bioinformatics/SequenceAnalysis` |
| slide 5 | Progressivi; Feng–Doolittle 3 fasi | [[progressive-alignment]], [[feng-doolittle-algorithm.level1]] | `Bioinformatics/SequenceAnalysis` |
| slide 6 | Fase 1; $n(n-1)/2$ coppie | [[feng-doolittle-algorithm.level2]], [[number-of-pairwise-alignments]] | `Bioinformatics/SequenceAnalysis` |
| slide 7 | Fase 2; albero guida, distanze | [[guide-tree]], [[guide-tree-clustering-exercise]] | `Bioinformatics/SequenceAnalysis` |
| slide 8 | Fase 2/3; profilo-profilo, indel fisse | [[profile-profile-alignment]], [[feng-doolittle-algorithm.level2]] | `Bioinformatics/SequenceAnalysis` |
| slide 9 | Output ClustalW; "un gap è per sempre" | [[clustalw]], [[once-a-gap-always-a-gap]] | `Bioinformatics/SequenceAnalysis` |
| slide 10 | Variabilità (5 programmi, istidina globine) | [[msa-benchmarking]], [[msa-method-families]] | `Bioinformatics/SequenceAnalysis` |
| slide 11 | Schede programmi (ClustalW/MUSCLE/ProbCons/T-Coffee) | [[clustalw]], [[muscle]], [[probcons]], [[t-coffee]] | `Bioinformatics/SequenceAnalysis` |
| slide 12 | Metodi iterativi (MAFFT, MUSCLE) | [[iterative-alignment-methods]], [[muscle]], [[mafft]] | `Bioinformatics/SequenceAnalysis` |
| slide 13 | Consistenza (T-Coffee/ProbCons); benchmarking; JalView/WebLogo | [[consistency-based-alignment]], [[t-coffee]], [[probcons]], [[msa-benchmarking]], [[balibase]], [[msa-visualization-tools]] | `Bioinformatics/SequenceAnalysis` · `Math/Probability/HMM` |
| slide 13 (HMM) | ProbCons usa le HMM | [[profile-hmm.level1]] | `Math/Probability/HMM` |

## Gaps / non ancora ingeriti

- **Figure**: la lezione contiene immagini (istidina distale/prossimale delle globine,
  esempio di clustering, output ClustalW a confronto, sequence logo di WebLogo). **Non
  embeddate**: `raw/graphics/` non esiste e il PDF non è renderizzabile in immagini in questo
  ambiente. Da recuperare in un secondo passaggio se servono.
- **Praline**: citato di sfuggita tra i 5 programmi; non ha una glossary dedicata (coperto in
  [[msa-method-families]] e [[iterative-alignment-methods]]).
- **Neighbor-joining (dettaglio)**: rimandato al **modulo 2** (filogenesi); qui solo in
  [[guide-tree]] a livello concettuale.
- **SP/TC score**: nomi integrati da conoscenza esterna (la slide descrive la strategia ma non
  li nomina) — vedi nota in [[msa-benchmarking]].
