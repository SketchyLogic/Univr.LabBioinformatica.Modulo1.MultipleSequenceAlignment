---
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Teoria L7 — Multiple Sequence Alignment (riassunto della sorgente)

**Summary**: pagina-riassunto della lezione **L7** sull'allineamento multiplo di sequenze.
Definisce l'MSA, ne mostra gli usi, e percorre le **famiglie di metodi** (esatti →
progressivi → iterativi → consistenza → struttura) chiudendo con il benchmarking. Per la
mappa raw→wiki vedi il [[teoria-l7-multiple-seq-align|source map]].
**Sources**: [[raw/Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf|Teoria L7 — Multiple Seq Alignment]] (13 slide).

---

## Di cosa parla la lezione

La L7 risponde a tre domande: **cos'è** un allineamento multiplo, **come si genera**, e
**perché** è la base per gli alberi filogenetici.

- **Definizione e usi** — un MSA è una collezione di ≥3 sequenze con i residui omologhi
  incolonnati (omologia [[multiple-sequence-alignment|evolutiva *e* strutturale]]); è
  [[msa-uses-and-advantages|più sensibile del pairwise]] e serve a homology modeling, motivi,
  Pfam, regioni regolatrici, filogenesi.
- **Perché servono le euristiche** — l'MSA [[exact-msa-methods|esatto è $O(L^N)$]], quindi si
  usano metodi approssimati.
- **Le famiglie di metodi** (cuore della lezione) — [[msa-method-families|progressivi,
  iterativi, consistenza, struttura]]; l'esempio ricorrente è l'**istidina** delle globine,
  che programmi diversi allineano diversamente → *non esiste l'allineamento ottimo*.
- **Benchmarking e tool** — [[msa-benchmarking|come scegliere]] ([[balibase|BAliBASE]],
  SP/TC), e come [[msa-visualization-tools|visualizzare]] (JalView, WebLogo).

## Takeaway principali

1. Un MSA incolonna residui omologhi; non ne esiste uno solo "corretto".
2. L'ottimo esatto è intrattabile → euristiche.
3. **Feng–Doolittle / ClustalW**: 3 fasi (coppie → albero guida → progressione), "un gap è
   per sempre", difetto **greedy**.
4. Si migliora ClustalW **iterando** (MUSCLE, MAFFT) o con la **consistenza** (T-Coffee,
   ProbCons + HMM), o usando la **struttura** (Expresso).
5. **ProbCons** è il più accurato su BAliBASE, **MUSCLE** il più veloce: **nessun** programma
   è il migliore in assoluto.

## Dove studiare (percorso)

Segui l'arco [[multiple-sequence-alignment]] in ordine, oppure il ripasso a livelli
[[multiple-sequence-alignment-key-concepts.level1|Key Concepts]].

## Related pages
- [[multiple-sequence-alignment]] · [[msa-method-families]] ·
  [[multiple-sequence-alignment-key-concepts.level1|Key Concepts (recap)]]

## Other sources
- EBI Clustal Omega — https://www.ebi.ac.uk/jdispatcher/msa/clustalo
- Wikipedia, *Multiple sequence alignment* — https://en.wikipedia.org/wiki/Multiple_sequence_alignment

## Test yourself
- Elenca le 5 famiglie di metodi nell'ordine della lezione.
- Perché l'istidina delle globine è l'esempio scelto per mostrare la variabilità degli MSA?
- Chi vince su BAliBASE? Chi è il più veloce?

## Read aloud
La lezione sette è dedicata all'allineamento multiplo di sequenze e risponde a tre domande:
cos'è, come si costruisce, e perché è il punto di partenza per gli alberi filogenetici. Un
allineamento multiplo mette in colonna i residui omologhi di tre o più sequenze, ed è più
sensibile del confronto a coppie nel rivelare parentele lontane. Poiché calcolarlo in modo
esatto è impossibile, si usano euristiche. La prima è l'allineamento progressivo di ClustalW,
in tre fasi, con il difetto di essere avido. Da lì la lezione mostra come fare meglio:
iterando con MUSCLE e MAFFT, oppure imponendo la consistenza con T-Coffee e ProbCons, oppure
sfruttando la struttura tridimensionale con Expresso. L'esempio che ritorna è un'istidina
delle globine, che programmi diversi allineano in modi diversi, a dimostrare che non esiste
l'allineamento perfetto. E infatti la lezione chiude con il benchmarking su BAliBASE, dove
ProbCons risulta il più accurato e MUSCLE il più veloce, ma nessuno è il migliore in assoluto.
