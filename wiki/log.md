---
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Operation log

## 2026-07-09 — Ingest di `Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf` (Step 2, generate)

Prima ingestione del vault. Sorgente: lezione L7 (13 slide) sull'allineamento multiplo.
Piano approvato: `PLAN-20260709-023553.md`.

**Creato:**
- **Scaffold**: `wiki/{pages,glossary,sourcemaps}`, `index.md`, `study_path.md`, `log.md`.
- **18 glossary flat**: multiple-sequence-alignment, msa-uses-and-advantages,
  exact-msa-methods, progressive-alignment, clustalw, guide-tree, once-a-gap-always-a-gap,
  profile-profile-alignment, iterative-alignment-methods, muscle, mafft,
  consistency-based-alignment, t-coffee, probcons, expresso-structure-based-alignment,
  msa-benchmarking, balibase, msa-visualization-tools.
- **2 set a livelli** (`COMPLEXITY_LAYERS`, via `_skills/complexity-layers.md`):
  `feng-doolittle-algorithm.level1/2/3`, `profile-hmm.level1/2/3`.
- **2 esercizi**: number-of-pairwise-alignments, guide-tree-clustering-exercise.
- **Pagine**: teoria-l7-multiple-seq-align (riassunto sorgente), multiple-sequence-alignment
  (arc page), msa-method-families (concept page).
- **Recap arco a livelli** (`COMPLEXITY_LAYERS`):
  multiple-sequence-alignment-key-concepts.level1/2/3 (sostituisce la Key Concepts flat).
- **Source map**: sourcemaps/teoria-l7-multiple-seq-align.

**Totale**: 24 file glossary (18 flat + 6 livelli) + 2 esercizi + 6 pagine + 1 source map + 3
file di sistema.

**Decisioni (dai default del PLAN):**
- Esercizio guida-tree incluso in versione leggera (NJ dettagliato rimandato a modulo 2).
- profile-hmm tenuto in questo vault, focalizzato su ruolo MSA/Pfam/ProbCons; `PATH__/Math/Probability/HMM`.
- SP/TC score integrati dentro msa-benchmarking con nota "conoscenza esterna".
- clustalw e consistency-based-alignment tenuti **flat** (non a livelli).

**Note / gap aperti:**
- Nessuna figura embeddata (`raw/graphics/` assente; PDF non renderizzabile in immagini qui).
- Molti link cross-vault pendenti (needleman-wunsch, pam-blosum, gap) verso
  AllineamentiACoppie/Databases: attesi, fanno da segnalibro.
