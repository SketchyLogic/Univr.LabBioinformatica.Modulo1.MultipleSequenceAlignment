---
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Le famiglie di metodi per l'MSA

**Summary**: pagina-concetto che confronta le **quattro (più una) famiglie** di algoritmi
per il [[multiple-sequence-alignment|MSA]] — esatti, progressivi, iterativi, consistenza,
struttura — con idea, esempi, pro e contro. Rispecchia lo schema della lezione L7.
**Sources**: [[raw/Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf|Teoria L7 — Multiple Seq Alignment]].

---

Lo schema della lezione elenca le famiglie in ordine di "sofisticazione": si parte
dall'ideale (esatto, ma impossibile) e si aggiungono trucchi per fare meglio del progressivo
puro.

| Famiglia | Idea | Esempi | Pro / Contro |
|----------|------|--------|--------------|
| **Esatti** | Programmazione dinamica su $N$ dimensioni | (teorici) | Ottimo garantito **ma** $O(L^N)$, NP-completo → impraticabile già con ~5 seq. Vedi [[exact-msa-methods]] |
| **Progressivi** | Unire le sequenze una alla volta lungo un [[guide-tree\|albero guida]] | [[clustalw\|ClustalW]], Clustal Omega | Veloci, semplici **ma** [[once-a-gap-always-a-gap\|greedy]]: gli errori iniziali si propagano. Schema [[feng-doolittle-algorithm.level1\|Feng–Doolittle]] |
| **Iterativi** | Raffinare una bozza finché **converge** (riaprono i gap) | [[muscle\|MUSCLE]], [[mafft\|MAFFT]] | Più accurati e spesso **velocissimi** (MUSCLE); correggono il greedy |
| **Consistenza** | Coerenza su **tutte** le sequenze ($A\sim B, B\sim C \Rightarrow A\sim C$) | [[t-coffee\|T-Coffee]], [[probcons\|ProbCons]] | I **più accurati** (ProbCons su BAliBASE) **ma** più lenti |
| **Struttura** | Usare la **3D** (conservata più della sequenza) | [[expresso-structure-based-alignment\|Expresso]] | Ottimo per proteine **divergenti** con struttura nota |

> [!Hint] Come li distingui a colpo d'occhio.
> **ClustalW** = progressivo puro. **MUSCLE** = progressivo + iterativo (veloce). **MAFFT** =
> FFT + iterativo. **T-Coffee** = consistenza da libreria di coppie. **ProbCons** =
> consistenza + [[profile-hmm.level1|HMM]]. **Expresso** = consistenza + struttura 3D.

**Il filo conduttore.** Ogni famiglia dopo la prima nasce per rimediare a un limite della
precedente: gli esatti sono impossibili → i progressivi li approssimano ma sono greedy → gli
iterativi riaprono le scelte → la consistenza guarda tutte le sequenze → la struttura aggiunge
l'informazione 3D. E la [[msa-benchmarking|conclusione]] è che **non esiste IL programma
migliore**: dipende dai dati.

## Related pages
- [[multiple-sequence-alignment]] — l'arco completo.
- [[msa-benchmarking]] — come si sceglie tra questi metodi.

## Other sources
- Wikipedia, *Multiple sequence alignment* — https://en.wikipedia.org/wiki/Multiple_sequence_alignment

## Test yourself
- Per ciascuna famiglia: idea in una frase, un esempio, un pro e un contro.
- Perché i progressivi sono greedy e come iterativi/consistenza lo correggono?
- Quale famiglia è la più accurata sui benchmark? Quale la più veloce?

## Read aloud
Questa pagina mette in fila le famiglie di metodi per l'allineamento multiplo come le presenta
la lezione. Si parte dall'ideale: i metodi esatti darebbero l'allineamento ottimo, ma costano
in modo esponenziale e sono impraticabili già con cinque sequenze. Allora si passa ai metodi
progressivi, come ClustalW, che uniscono le sequenze una alla volta seguendo un albero guida:
veloci, ma avidi, perché gli errori iniziali si propagano. I metodi iterativi, come MUSCLE e
MAFFT, rimediano riaprendo le scelte e raffinando finché la soluzione converge. I metodi
basati sulla consistenza, come T-Coffee e ProbCons, fanno un passo in più: pretendono che
l'allineamento sia coerente su tutte le sequenze insieme, e sono i più accurati. Infine, se
conosci la struttura tridimensionale, la usi con Expresso, perché la forma si conserva più
della sequenza. La morale, ripetuta anche nel benchmarking, è che non c'è un vincitore
assoluto: dipende dai dati che hai davanti.
