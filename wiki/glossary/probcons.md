---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 3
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

# probcons

**ProbCons** è un allineatore [[consistency-based-alignment|basato sulla consistenza]] con
un'anima **probabilistica**: combina la consistenza con i [[profile-hmm|pair-HMM]]. È
considerato uno degli allineatori **più accurati** in assoluto (spesso il migliore su
[[balibase|BAliBASE]]).

**Come funziona (concetto).**
1. **Probabilità a posteriori.** Per ogni coppia di sequenze usa un **pair-HMM** per
   calcolare, per ogni coppia di residui $x_i, y_j$, la **probabilità a posteriori** che
   siano allineati — non un semplice sì/no, ma un valore di confidenza.
2. **Trasformazione di consistenza.** Applica poi la logica A–B–C: se $x_i$ si allinea con
   $z_k$ e $z_k$ con $y_j$, allora $x_i$ dovrebbe allinearsi con $y_j$. Usando **terze
   sequenze** ($z$) rinforza le probabilità coerenti e indebolisce quelle isolate.
3. **MSA.** Costruisce l'allineamento (progressivo + raffinamento) **massimizzando** queste
   probabilità trasformate.

ProbCons "incorpora elementi di prova da più sequenze per guidare la creazione di un
allineamento a coppie": è l'incontro tra **HMM** e **consistenza**. A lezione: "usa le HMM
e, con MUSCLE, sta guadagnando consensi".

> [!Hint] ProbCons = consistenza in versione probabilistica.
> Dove [[t-coffee|T-Coffee]] usa **punteggi/similarità** come vincoli, ProbCons usa
> **probabilità a posteriori** da pair-HMM. Stessa idea A–B–C, ma in linguaggio
> probabilistico.

# TLDR

ProbCons unisce consistenza e pair-HMM: calcola le probabilità a posteriori che coppie di
residui siano allineate, le rinforza con la trasformazione di consistenza (via terze
sequenze), e costruisce l'MSA massimizzandole. Tra i più accurati (spesso il migliore su
BAliBASE).

# Recitation Anchors

- Consistenza + **probabilità** (pair-HMM)
- Passo 1: **prob. a posteriori** di allineamento per ogni coppia di residui
- Passo 2: **trasformazione di consistenza** (A–B–C, via terze sequenze $z$)
- Passo 3: MSA che **massimizza** le probabilità trasformate
- Tra i **più accurati** (spesso il migliore su [[balibase|BAliBASE]])
- Usa le **HMM**; citato insieme a MUSCLE

> [!Cool] Cool fact
> Nei benchmark del corso la conclusione è netta: **ProbCons** dà i **migliori risultati**
> su BAliBASE tra i programmi confrontati — pur restando MUSCLE imbattibile per velocità.
> L'accuratezza record nasce proprio dall'unione di HMM probabilistici e consistenza.
> [source](https://genome.cshlp.org/content/15/2/330)

# Read aloud

KP.0.Definition: Cos'è ProbCons.
ProbCons è un allineatore multiplo basato sulla consistenza, ma con un'anima probabilistica.
Mette insieme due idee: la consistenza tra le sequenze e i modelli di Markov nascosti per
coppie, i cosiddetti pair-HMM. Il risultato è uno degli allineatori più accurati che
esistano, spesso il migliore nei test di riferimento.

KP.1.Procedure: Le probabilità a posteriori.
Il primo passo è particolare. Per ogni coppia di sequenze, ProbCons non decide in modo secco
se due residui sono allineati o no. Usa un pair-HMM per calcolare la probabilità che lo
siano: un valore di confidenza, non un sì o un no. Così ogni possibile appaiamento porta con
sé un grado di fiducia.

KP.2.Concept: La trasformazione di consistenza.
Poi entra in gioco la logica A, B, C. Se il residuo x si allinea con il residuo z, e z a sua
volta si allinea con y, allora anche x e y dovrebbero allinearsi. ProbCons usa queste terze
sequenze per rinforzare le probabilità coerenti e indebolire quelle isolate. È la
trasformazione di consistenza, tradotta in linguaggio probabilistico.

KP.3.Procedure: Costruire l'allineamento.
Infine costruisce l'allineamento multiplo, in modo progressivo e con raffinamento, scegliendo
di volta in volta gli appaiamenti che massimizzano queste probabilità trasformate. In
sostanza: prima misura quanto è probabile ogni appaiamento tenendo conto di tutte le
sequenze, poi costruisce l'allineamento più probabile.

KP.4.CoolFact: Il vincitore sui benchmark.
E qui la conclusione dei test del corso: tra i programmi confrontati, ProbCons dà i risultati
migliori su BAliBASE. La sua accuratezza da record nasce proprio dall'aver unito i modelli
probabilistici HMM con l'idea di consistenza. MUSCLE resta imbattibile per velocità, ma per
pura precisione ProbCons è in cima.

# Question and Answer

Q. Quali due idee combina ProbCons?
A. La **consistenza** e i **pair-HMM** (modelli probabilistici) → un metodo di consistenza
**probabilistico**.

Q. Cosa calcola ProbCons con il pair-HMM, come primo passo?
A. La **probabilità a posteriori** che ogni coppia di residui $x_i, y_j$ sia allineata (un
valore di confidenza, non un sì/no).

Q. In cosa consiste la "trasformazione di consistenza"?
A. Nell'usare **terze sequenze** ($z$): se $x_i\sim z_k$ e $z_k\sim y_j$ allora $x_i\sim y_j$
→ si rinforzano le probabilità coerenti.

Q. Qual è l'obiettivo dell'allineamento finale?
A. **Massimizzare** le probabilità (a posteriori, trasformate dalla consistenza).

Q. Rispetto a T-Coffee, in cosa differisce l'informazione usata come vincolo?
A. T-Coffee usa **similarità/punteggi**; ProbCons usa **probabilità a posteriori** da
pair-HMM.

Q. Cosa dicono i benchmark del corso su ProbCons?
A. Che dà i **migliori risultati** su BAliBASE tra i programmi confrontati (con MUSCLE
migliore per velocità).
