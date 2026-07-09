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

# Key Concepts — Multiple Sequence Alignment · livello 1: l'essenziale

> [!Info] Set a livelli · Prossimo: [[multiple-sequence-alignment-key-concepts.level2]]

Il **minimo da sapere** per l'esame. Se ricordi questa pagina, prendi i punti base.

## Definizioni essenziali

- **[[multiple-sequence-alignment|MSA]]** — allineamento di **≥3** sequenze con i residui
  omologhi **in colonna**; omologia **evolutiva + strutturale**. Non esiste *l'*allineamento
  corretto.
- **[[progressive-alignment|Allineamento progressivo]]** — si allineano le sequenze **una
  alla volta**, dalle più **simili** alle più distanti, lungo un **albero guida**.
- **[[feng-doolittle-algorithm.level1|Feng–Doolittle]]** — lo schema in **3 fasi**:
  coppie/distanze → albero guida → progressione. È lo schema di **ClustalW**.
- **[[guide-tree|Albero guida]]** — l'albero che dà **l'ordine** di unione.
- **[[once-a-gap-always-a-gap|"Un gap è per sempre"]]** — le indel poste **restano fisse**;
  è il difetto **greedy**.

## Le 5 famiglie di metodi (una frase l'una)

1. **Esatti** — ottimo ma **impossibile** ($O(L^N)$).
2. **[[progressive-alignment|Progressivi]]** — ClustalW; veloci ma **greedy**.
3. **[[iterative-alignment-methods|Iterativi]]** — MUSCLE, MAFFT; **raffinano** finché converge.
4. **[[consistency-based-alignment|Consistenza]]** — T-Coffee, ProbCons; usano **tutte** le sequenze.
5. **[[expresso-structure-based-alignment|Struttura]]** — Expresso; usano la **3D**.

## I nomi da non sbagliare

- **[[clustalw|ClustalW]]** = capostipite progressivo (1994), il **riferimento**.
- **[[muscle|MUSCLE]]** = progressivo + iterativo, **velocissimo**.
- **[[probcons|ProbCons]]** = consistenza + HMM, **il più accurato** su [[balibase|BAliBASE]].
- **Conclusione**: **non esiste IL programma migliore**.

## Read aloud
L'essenziale sull'allineamento multiplo in tre minuti. Un allineamento multiplo mette in
colonna i residui omologhi di almeno tre sequenze, e non ne esiste uno solo corretto. Poiché
calcolarlo in modo esatto è impossibile, si usa l'allineamento progressivo: si uniscono le
sequenze una alla volta, dalle più simili alle più lontane, seguendo un albero guida. Lo
schema si chiama Feng–Doolittle, ha tre fasi, ed è quello di ClustalW; il suo difetto è essere
avido, perché un gap messo all'inizio resta per sempre. Da qui le famiglie di metodi: esatti,
impossibili; progressivi, come ClustalW; iterativi, come MUSCLE, che raffinano; basati sulla
consistenza, come ProbCons, che guardano tutte le sequenze; e basati sulla struttura, come
Expresso. Ricorda tre nomi: ClustalW il capostipite, MUSCLE il velocissimo, ProbCons il più
accurato. E la morale: non esiste il programma migliore in assoluto.
