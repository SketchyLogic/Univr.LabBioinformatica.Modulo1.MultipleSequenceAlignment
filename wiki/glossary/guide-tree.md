---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 4
prereqs: 3
density: 3
value: 4
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# guide-tree

L'**albero guida** (*guide tree*) è l'albero che stabilisce **l'ordine** con cui
l'[[progressive-alignment|allineamento progressivo]] unisce le sequenze: prima le più
**vicine** (simili), poi progressivamente le più **distanti**. È la fase 2 di
[[feng-doolittle-algorithm|Feng–Doolittle]].

**Come si costruisce:**
1. **Da similarità a distanza.** I punteggi di similarità degli allineamenti a coppie si
   convertono in **distanze** — è più semplice e intuitivo lavorare con le distanze. Una
   definizione tipica: $d = 100 - \text{SI}\%$ (100 meno la percentuale di identità), cioè
   la **percentuale di residui diversi**. Si ottiene così la **matrice delle distanze**.
2. **Clustering.** Dalla matrice si costruisce l'albero con un metodo di clustering,
   tipicamente **neighbor-joining** (il dettaglio del metodo è argomento del *modulo 2* di
   filogenesi). Le sequenze più simili finiscono su rami vicini.

> [!Hint] Guida ≠ filogenesi.
> L'albero *guida* serve **solo a ordinare** i passi dell'allineamento: è veloce e
> approssimato. L'albero **filogenetico** vero e proprio si costruisce **dopo**, a partire
> dall'MSA finito, con metodi più accurati (protdist/neighbor, *modulo 2*).

Un albero guida sbagliato porta a un ordine di unione sbagliato e, dato che il progressivo è
[[progressive-alignment|greedy]], a errori che si propagano: per questo la qualità
dell'albero guida conta.

# TLDR

L'albero guida ordina l'allineamento progressivo dalle sequenze più simili alle più
distanti. Si costruisce convertendo le similarità in distanze ($d = 100 - \text{SI}\%$) e
applicando un clustering (neighbor-joining). È solo una guida procedurale, distinta
dall'albero filogenetico finale.

# Recitation Anchors

- Stabilisce **l'ordine** di unione: vicine → distanti
- **Fase 2** di [[feng-doolittle-algorithm|Feng–Doolittle]]
- Similarità → distanza: $d = 100 - \text{SI}\%$ (% residui diversi) → **matrice distanze**
- Clustering: **neighbor-joining** (dettaglio in *modulo 2*)
- Albero **guida** ≠ albero **filogenetico** (quest'ultimo dopo, dall'MSA finito)

> [!Cool] Cool fact
> Per gli allineamenti di *migliaia* di sequenze il collo di bottiglia è proprio l'albero
> guida: **Clustal Omega** ha reso possibile scalare a centinaia di migliaia di sequenze
> sostituendo il clustering classico con la procedura approssimata **mBed**, che evita di
> calcolare tutte le distanze a coppie. [source](https://www.embopress.org/doi/full/10.1038/msb.2011.75)

# Read aloud

KP.0.Definition: Cos'è l'albero guida.
L'albero guida è la mappa che dice all'allineamento progressivo in che ordine procedere:
prima unisci le sequenze più simili tra loro, poi aggiungi via via le più lontane. È la
seconda delle tre fasi dello schema Feng–Doolittle.

KP.1.Procedure: Da similarità a distanza.
Per costruirlo si parte dai punteggi degli allineamenti a coppie, ma li si trasforma in
distanze, perché con le distanze è più comodo e intuitivo ragionare. Una definizione tipica
è: cento meno la percentuale di identità, cioè la percentuale di residui diversi tra due
sequenze. Mettendo insieme tutte queste distanze si ottiene la matrice delle distanze.

KP.2.Procedure: Il clustering.
Dalla matrice delle distanze si costruisce l'albero con un metodo di clustering, di solito
il neighbor-joining, il cui dettaglio si vede nel modulo di filogenesi. L'idea è semplice:
le sequenze più vicine finiscono su rami adiacenti.

KP.3.Connection: Guida non vuol dire filogenesi.
Attenzione a non confondere: questo albero serve solo a ordinare i passi dell'allineamento,
è veloce e approssimato. L'albero filogenetico vero, quello che descrive la storia
evolutiva, si costruisce dopo, partendo dall'allineamento già finito, con metodi più
accurati.

KP.4.CoolFact: Il collo di bottiglia delle migliaia di sequenze.
E qui il fatto interessante: quando le sequenze sono migliaia, è proprio l'albero guida a
diventare il collo di bottiglia. Clustal Omega è riuscito a scalare fino a centinaia di
migliaia di sequenze proprio grazie a una procedura furba che evita di calcolare tutte le
distanze a coppie.

# Question and Answer

Q. A cosa serve l'albero guida nell'allineamento progressivo?
A. A stabilire **l'ordine** di unione delle sequenze: dalle più simili alle più distanti.

Q. Come si converte una similarità in distanza, nell'esempio del corso?
A. $d = 100 - \text{SI}\%$: 100 meno la percentuale di identità, cioè la percentuale di
residui **diversi**.

Q. Quale metodo di clustering costruisce l'albero guida?
A. Il **neighbor-joining** (dettagliato nel modulo 2 di filogenesi).

Q. Perché si lavora con le distanze anziché con le similarità?
A. Perché è **matematicamente più semplice e più intuitivo**.

Q. Che differenza c'è tra albero guida e albero filogenetico?
A. L'albero **guida** è approssimato e serve solo a ordinare l'allineamento; l'albero
**filogenetico** si costruisce **dopo**, dall'MSA finito, con metodi accurati.

Q. Perché la qualità dell'albero guida è importante?
A. Perché l'ordine di unione influenza un processo **greedy**: un albero sbagliato
introduce errori che poi si propagano e non si correggono.
